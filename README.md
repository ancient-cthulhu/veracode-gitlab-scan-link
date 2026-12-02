# Veracode GitLab Upload and Scan link

GitLab CI/CD component. Runs after your Veracode Upload and Scan job and outputs the Veracode Platform link for the build it just submitted. Policy and sandbox scans.

Not for Pipeline Scan. Pipeline Scan results never reach the Platform, so there is no link to resolve.

## Pick your setup

| Your setup | Go to |
|---|---|
| Your own Upload and Scan job | [Quick start](#quick-start) |
| Upload job has `rules` | [Rules](#rules) |
| veracode-ci component | [With veracode-ci](#with-veracode-ci) |
| Policy on default branch, sandbox on other branches | [Policy and sandbox](#policy-and-sandbox) |
| GitLab 16.11 to 16.x, or no component support | [Without components](#without-components) |
| GitLab Self-Managed | [Prerequisites](#prerequisites), then any of the above |

## Placeholders

| In examples | Replace with |
|---|---|
| `my-group/veracode-gitlab-scan-link` | Path where you host this repo |
| `@1.0.0` | A tag you pushed to this repo |
| `my-app` | Exact Veracode application profile name |
| `target/app.war` | Your build artifact |

## Prerequisites

- GitLab 17.0+ for `include: component`. 16.11+ for `include: project`.
- This repo on the same GitLab instance as your pipelines. Components can't cross instances. On Self-Managed, import or mirror this repo onto your instance and use that path.
- Linux runner with a POSIX shell.
- Upload and Scan job in the same pipeline, with an explicit `-version` that is unique per scan.
- API credentials as masked CI/CD variables. Default names `VERACODE_API_KEY_ID` / `VERACODE_API_KEY_SECRET`, others via `api_key_id` / `api_key_secret`. Protected variables only reach protected branches and tags.
- API roles:

| Account | Upload job | This component |
|---|---|---|
| API service account | Upload and Scan API + scan type role (e.g. `apisubmitstaticscan`) | Results API |
| User account | Creator or Security Lead | Security Lead |

- Team-restricted accounts: the application must belong to one of the account's teams.
- Runner reaches Veracode for your region (`analysiscenter.veracode.*`, `api.veracode.*`) and PyPI, or `image` has `requests` and `veracode-api-signing` preinstalled.

## Quick start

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
      # sandbox_name: my-sandbox                  # sandbox scans only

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

The job log ends with a summary. Policy scans show the scan link. Sandbox scans show the sandbox name and profile link, plus the scan link once results are ready:

```text
========================================================================
  VERACODE POLICY SCAN
========================================================================
  App      my-app
  Build    601 (Scan In Process)
  Policy   Calculating...
  Results  https://analysiscenter.veracode.com/auth/index.jsp#StaticOverview:...
========================================================================
```

```text
========================================================================
  VERACODE SANDBOX SCAN
========================================================================
  App      my-app
  Sandbox  feature-x
  Build    601 (Scan In Process)
  Policy   Calculating...
  Profile  https://analysiscenter.veracode.com/auth/index.jsp#HomeAppProfile:...
========================================================================
```

All output variables are in a collapsed "Veracode output variables" section above it. Set `NO_COLOR=1` to drop the colored title.

Later jobs get the link as a variable:

```yaml
notify:
  needs: ["veracode-scan-link"]
  script:
    - 'echo "Veracode results: $VERACODE_RESULTS_URL"'
```

## Inputs

| Input | Default | Notes |
|---|---|---|
| `upload_job` | required | Upload and Scan job name |
| `app_name` | required | Exact app profile name (`-appname`) |
| `scan_version` | required | `-version` the upload job used |
| `scan_version_match` | `exact` | `prefix`: match versions starting with `scan_version`, newest wins |
| `sandbox_name` | `""` | Empty = policy scan |
| `region` | `commercial` | `commercial`, `eu`, `federal` |
| `results_wait_minutes` | `0` | Poll for results. Sandbox scans need this for an exact link. Counts against job timeout |
| `allow_latest_build` | `false` | Use newest build if no version match. Can pick another pipeline's scan |
| `api_key_id` | `$VERACODE_API_KEY_ID` | Your API ID variable |
| `api_key_secret` | `$VERACODE_API_KEY_SECRET` | Your API key variable |
| `output_prefix` | `VERACODE_` | Change when including twice |
| `job_name` | `veracode-scan-link` | Job name added to your pipeline |
| `stage` | `test` | Must exist in your pipeline |
| `upload_job_optional` | `false` | `true` if the upload job does not run in every pipeline |
| `rules` | see [Rules](#rules) | Job rules |
| `allow_failure` | `false` | `true` so a Veracode outage does not fail the pipeline |
| `image` | `python:3.12-slim` | Linux image with Python 3.10+ |

## Rules

Default: runs wherever a job with no rules runs (no MR pipelines), with `when: always` so the link resolves even when the scan fails policy.

```yaml
- if: $CI_PIPELINE_SOURCE == "merge_request_event"
  when: never
- when: always
```

If your upload job has `rules`, pass the same conditions with `when: always`:

```yaml
    inputs:
      rules:
        - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
          when: always
```

Never use a bare `- when: always` as the only rule. It also runs in MR pipelines and creates duplicate pipelines.

## Outputs

Dotenv variables for later jobs (default prefix), plus `veracode_links.json` artifact.

| Variable | Value |
|---|---|
| `VERACODE_RESULTS_URL` | This build's scan page, else the app profile. Never an older build |
| `VERACODE_RESULTS_URL_EXACT` | `true` if `VERACODE_RESULTS_URL` is this build, `false` if it fell back to the profile |
| `VERACODE_APP_PROFILE_URL` | App profile |
| `VERACODE_LATEST_POLICY_RESULTS_URL` | Latest completed policy scan, may be an older build |
| `VERACODE_APP_PROFILE_NAME`, `VERACODE_SANDBOX_NAME` | Names as they appear in Veracode |
| `VERACODE_BUILD_ID`, `VERACODE_APP_ID`, `VERACODE_SANDBOX_ID`, `VERACODE_APP_GUID` | IDs for API calls |
| `VERACODE_SCAN_STATUS`, `VERACODE_RESULTS_READY`, `VERACODE_POLICY_STATUS` | Status when the job ran |

When the link is exact:

| Scan | In progress | Results ready |
|---|---|---|
| Policy | Exact (scan page with progress) | Exact |
| Sandbox | Profile | Exact |

For an exact sandbox link, set `results_wait_minutes` or let the upload job wait (`-scantimeout`).

## Setups

### With veracode-ci

Its `veracode-policy-scan` job uses version `"<branch> <pipeline IID>.<its job ID>"`, so match on the prefix. Use its credential variables and rules:

```yaml
include:
  - component: $CI_SERVER_FQDN/veracode-appsec/veracode-ci/veracode@1.0.0

  - component: $CI_SERVER_FQDN/my-group/veracode-gitlab-scan-link/veracode-scan-link@1.0.0
    inputs:
      upload_job: veracode-policy-scan
      app_name: $CI_PROJECT_PATH                  # or the app_name you give veracode-ci
      scan_version: "${CI_COMMIT_REF_NAME} ${CI_PIPELINE_IID}."
      scan_version_match: prefix
      api_key_id: $VERACODE_API_ID
      api_key_secret: $VERACODE_API_KEY
      rules:
        - if: $CI_PIPELINE_SOURCE == "push" && $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
          when: always
        - if: $CI_PIPELINE_SOURCE == "web"
          when: always
        - if: $CI_PIPELINE_SOURCE == "merge_request_event" && $CI_MERGE_REQUEST_TARGET_BRANCH_NAME == $CI_DEFAULT_BRANCH
          when: always
```

- In web and MR pipelines the policy scan is manual. This job runs after you press it.
- The veracode-ci service account also needs the Results API role.
- If you change veracode-ci's `scan_stage`, set `stage` to match.

### Policy and sandbox

Include twice with different `job_name` and `output_prefix`. Anchors keep rules in sync with the upload jobs:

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
  # uploadandscan -appname my-app -version "$CI_PIPELINE_ID"

veracode-sandbox-scan:
  rules: [*sandbox-if]
  # uploadandscan -appname my-app -version "$CI_PIPELINE_ID" -sandboxname "$CI_COMMIT_REF_SLUG" -createsandbox true
```

### Without components

Same inputs, file included directly:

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

### Other job settings

`tags`, `timeout` and other keys: redefine `veracode-scan-link:` in your pipeline. Jobs merge by name.

### Offline runners

Set `image` to one with `requests` and `veracode-api-signing`. The pip install is skipped when both import.

## Edge cases

| Case | Do this |
|---|---|
| Upload job has no `-version` | Add one. The wrapper's generated name can't be matched. `allow_latest_build: true` works but can pick another pipeline's scan |
| Version includes a value this job can't know (e.g. upload job's `$CI_JOB_ID`) | `scan_version_match: prefix` with the known part |
| `uploadandscanbyappid` | Set `app_name` to the profile's name in the Platform |
| Upload job in a child, downstream or separate pipeline | Not supported. `needs` only works within one pipeline |
| Several apps in one repo | Include once per app with different `job_name` and `output_prefix` |
| Windows or PowerShell runner | Not supported |

## Troubleshooting

| Error | Fix |
|---|---|
| `No build with version ...` | `scan_version` must equal the upload job's `-version`, or use `scan_version_match: prefix` |
| `Application profile ... not found` | Check `app_name` spelling. Team-restricted account: add the app to its team |
| `Sandbox ... not found` | `sandbox_name` must equal `-sandboxname` |
| HTTP 401 / 403 | Wrong credential variables, or missing Results API role |
| `... job needs ... but ... was not added to the pipeline` | `rules` don't match the upload job's. Mirror them, or set `upload_job_optional: true` |
| `chosen stage does not exist` | Set `stage` to a stage in your pipeline |
| `VERACODE_RESULTS_URL` empty in a later job | Add `needs: ["veracode-scan-link"]` to that job. Fallback: `veracode_links.json` |
| Duplicate pipelines on MR pushes | A bare `- when: always` rule. See [Rules](#rules) |

## How it works

1. Applications REST API: finds the profile by name (exact, else unique case-insensitive).
2. `getsandboxlist.do`: finds the sandbox.
3. `getbuildlist.do`: finds the build by version. Fails if none, so it never links the wrong scan.
4. `getbuildinfo.do`: checks `results_ready`, optionally polls.
5. Link: policy scans use the Applications API `scan_url` when its build ID matches, even mid-scan. Otherwise `summaryreport.do` once results are ready. Otherwise the profile.

GET calls retry on HTTP 429 and 5xx.

## Publishing

1. Push this repo to GitLab.
2. `git tag 1.0.0 && git push --tags`
3. Reference `.../veracode-gitlab-scan-link/veracode-scan-link@1.0.0`

No Catalog needed. To list it: add a project description, enable CI/CD Catalog project (Settings > General), release from a CI job with the `release` keyword.

## References

- [getbuildinfo.do](https://docs.veracode.com/r/r_getbuildinfo), [getbuildlist.do](https://docs.veracode.com/r/r_getbuildlist), [getsandboxlist.do](https://docs.veracode.com/r/r_getsandboxlist), [summaryreport.do](https://docs.veracode.com/r/r_summaryreport)
- [GitLab CI/CD components](https://docs.gitlab.com/ci/components/), [inputs](https://docs.gitlab.com/ci/inputs/), [job rules](https://docs.gitlab.com/ci/jobs/job_rules/)
