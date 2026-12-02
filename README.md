# Veracode GitLab Upload and Scan link

GitLab CI/CD component. Add it after your Veracode Upload and Scan job and it resolves the Veracode Platform link for the build that job just submitted. Works for policy and sandbox scans.

## Quick start

```yaml
include:
  - component: $CI_SERVER_FQDN/my-group/veracode-gitlab-scan-link/veracode-scan-link@1.0.0
    inputs:
      upload_job: veracode-upload-scan      # your Upload and Scan job
      app_name: my-app                      # same as -appname
      scan_version: $CI_PIPELINE_ID         # same as -version
      # sandbox_name: my-sandbox            # same as -sandboxname, omit for policy scans
```

Your upload job must use the same `-appname`, `-version` and `-sandboxname`. The link job adds `VERACODE_RESULTS_URL` and friends to later jobs:

```yaml
notify:
  needs: ["veracode-scan-link"]
  script:
    - 'echo "Veracode results: $VERACODE_RESULTS_URL"'
```

Replace `my-group` with where you host this repo and `1.0.0` with a tag you pushed.

## Full example

```yaml
variables:
  VERACODE_APP_NAME: "my-app"
  VERACODE_SCAN_VERSION: "${CI_PROJECT_NAME}-${CI_PIPELINE_ID}"

include:
  - component: $CI_SERVER_FQDN/my-group/veracode-gitlab-scan-link/veracode-scan-link@1.0.0
    inputs:
      upload_job: veracode-upload-scan
      app_name: $VERACODE_APP_NAME
      scan_version: $VERACODE_SCAN_VERSION

veracode-upload-scan:
  stage: test
  image: veracode/api-wrapper-java:latest
  script:
    - >-
      java -jar /opt/veracode/api-wrapper.jar
      -vid "$VERACODE_API_KEY_ID" -vkey "$VERACODE_API_KEY_SECRET"
      -action uploadandscan
      -appname "$VERACODE_APP_NAME" -createprofile false
      -version "$VERACODE_SCAN_VERSION"
      -filepath target/app.war
```

## Inputs

| Input | Default | Notes |
|---|---|---|
| `upload_job` | required | Upload and Scan job name |
| `app_name` | required | Exact app profile name |
| `scan_version` | required | `-version` the upload job used |
| `sandbox_name` | `""` | Empty = policy scan |
| `region` | `commercial` | `commercial`, `eu`, `federal` |
| `results_wait_minutes` | `0` | Poll for results. Use if the upload job runs without `-scantimeout` |
| `allow_latest_build` | `false` | Use newest build if no version match |
| `api_key_id` | `$VERACODE_API_KEY_ID` | Point at your own variable, e.g. `$VID` |
| `api_key_secret` | `$VERACODE_API_KEY_SECRET` | Point at your own variable, e.g. `$VKEY` |
| `output_prefix` | `VERACODE_` | Change when including twice |
| `job_name` | `veracode-scan-link` | Job name added to your pipeline |
| `stage` | `test` | Must exist in your pipeline |
| `upload_job_optional` | `false` | `true` if the upload job does not always run |
| `rules` | see below | Job rules. Pass your upload job's condition |
| `allow_failure` | `false` | `true` so a Veracode API outage does not fail the pipeline |
| `image` | `python:3.12-slim` | Any Linux image with Python 3.10+ |

Default `rules` matches a job with no rules (skips merge request pipelines) and uses `when: always`, so the link resolves even when the scan fails policy:

```yaml
- if: $CI_PIPELINE_SOURCE == "merge_request_event"
  when: never
- when: always
```

If your upload job has `rules`, pass the same condition with `when: always`. Don't use a bare `- when: always` as your only rule. GitLab then also runs the job in merge request pipelines and you get duplicate pipelines.

## Outputs

Dotenv variables for later jobs (default prefix shown), plus `veracode_links.json` as an artifact.

| Variable | Notes |
|---|---|
| `VERACODE_RESULTS_URL` | This build's results if ready, otherwise the app profile. Never an older build |
| `VERACODE_APP_PROFILE_URL` | App profile page |
| `VERACODE_LATEST_POLICY_RESULTS_URL` | Latest completed policy scan, which may be an older build |
| `VERACODE_BUILD_ID`, `VERACODE_APP_ID`, `VERACODE_SANDBOX_ID`, `VERACODE_APP_GUID` | IDs for follow-up API calls |
| `VERACODE_SCAN_STATUS`, `VERACODE_RESULTS_READY`, `VERACODE_POLICY_STATUS` | Status when the job ran |

## More setups

**Policy on the default branch, sandbox on other branches.** Include twice with different job names and prefixes:

```yaml
.policy-if: &policy-if
  if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
.sandbox-if: &sandbox-if
  if: $CI_COMMIT_BRANCH && $CI_COMMIT_BRANCH != $CI_DEFAULT_BRANCH

include:
  - component: $CI_SERVER_FQDN/my-group/veracode-gitlab-scan-link/veracode-scan-link@1.0.0
    inputs:
      job_name: veracode-link-policy
      upload_job: veracode-policy-scan
      upload_job_optional: true
      app_name: my-app
      scan_version: $CI_PIPELINE_ID
      output_prefix: VC_POLICY_
      rules:
        - <<: *policy-if
          when: always
  - component: $CI_SERVER_FQDN/my-group/veracode-gitlab-scan-link/veracode-scan-link@1.0.0
    inputs:
      job_name: veracode-link-sandbox
      upload_job: veracode-sandbox-scan
      upload_job_optional: true
      app_name: my-app
      scan_version: $CI_PIPELINE_ID
      sandbox_name: $CI_COMMIT_REF_SLUG
      output_prefix: VC_SANDBOX_
      rules:
        - <<: *sandbox-if
          when: always

veracode-policy-scan:
  rules: [*policy-if]
  # ... uploadandscan -appname my-app -version "$CI_PIPELINE_ID"

veracode-sandbox-scan:
  rules: [*sandbox-if]
  # ... uploadandscan -appname my-app -version "$CI_PIPELINE_ID" -sandboxname "$CI_COMMIT_REF_SLUG" -createsandbox true
```

**Without components.** Include the file directly with the same inputs:

```yaml
include:
  - project: my-group/veracode-gitlab-scan-link
    ref: 1.0.0
    file: /templates/veracode-scan-link.yml
    inputs:
      upload_job: veracode-upload-scan
      app_name: my-app
      scan_version: $CI_PIPELINE_ID
```

**Other job settings** (`tags`, `timeout`): redefine `veracode-scan-link:` in your pipeline. Jobs merge by name.

**Offline runners:** set `image` to one with `requests` and `veracode-api-signing` preinstalled. The pip install is skipped when both import.

## How it works

1. Applications REST API: finds the profile by name (exact, else a unique case-insensitive match).
2. `getsandboxlist.do`: finds the sandbox (sandbox scans only).
3. `getbuildlist.do`: finds the build whose version equals `scan_version`. Fails if none, so it never links the wrong scan.
4. `getbuildinfo.do`: checks `results_ready`, optionally polls.
5. `summaryreport.do`: gets the analysis IDs and builds the deep link. If it fails, links the profile with a warning.

GET calls retry on HTTP 429 and 5xx with backoff.

## Requirements

- GitLab 17.0+ (components GA). The `rules` array input needs 16.11+.
- Linux runner with a POSIX shell.
- Python 3.10+ in the image.
- Veracode API user with roles to read app profiles, sandboxes, builds and reports.
- Runner can reach the Veracode domains for your region, and PyPI unless the image has the deps.

## Publishing

Components work by tag or commit SHA, no Catalog needed:

1. Push this repo to GitLab.
2. Tag a release: `git tag 1.0.0 && git push --tags`.
3. Reference it as `.../veracode-gitlab-scan-link/veracode-scan-link@1.0.0`.

Optional, to list it in the CI/CD Catalog: give the project a description, mark it as a Catalog project (Settings > General), and create releases from a CI job with the `release` keyword.

## Caveats

- The exact build link (`ViewReportsDetailedReport`) uses a URL format from a Veracode Community answer, not a documented API. The profile link comes from the API.
- Check on the first run that `VERACODE_RESULTS_URL` reaches later jobs intact. `veracode_links.json` has the same data as a backup.
- `results_wait_minutes` counts against the job timeout.

## References

- [GitLab CI/CD components](https://docs.gitlab.com/ci/components/), [inputs](https://docs.gitlab.com/ci/inputs/), [job rules](https://docs.gitlab.com/ci/jobs/job_rules/)
- [Veracode region domains](https://docs.veracode.com/r/Region_Domains_for_Veracode_APIs)
- [getbuildinfo.do](https://docs.veracode.com/r/r_getbuildinfo), [getbuildlist.do](https://docs.veracode.com/r/r_getbuildlist), [getsandboxlist.do](https://docs.veracode.com/r/r_getsandboxlist), [summaryreport.do](https://docs.veracode.com/r/r_summaryreport)
