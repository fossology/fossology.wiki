# License/Copyright scanning automation using FOSSology in CI tools

License and copyright scanning can be put into continuous job allowing developers to find out underlying license in the code and fix it as early as possible. This will greatly reduce the work at final clearance from OSS team and also will reduce rework need to be done in case of OSS license violation.

To aid with the task, FOSSology CI scanner image can be used with the GitLab CI, GitHub Actions and Travis CI. The image can be pulled from Docker Hub using `fossology/fossology:scanner`

## Scanners in CI
The current runner image ships with following scanners:
1. nomos
1. ojo
1. copyright
1. keyword

This provides a good set of license scanning tool set. Also, with the help of copyright and keyword scanner, potential violations can be identified and resolved at the earliest.

### Scanning modes
Due to various stages and operations over SDLC, various scanning modes are required. Thus, the image provides following two scanning modes:
1. Diff scan
    - Scans only diff between two branch (merge request).
    - Good choice to run with existing job on CI for every push.
    - Provide early detection at commit level.
1. Repo scan
    - Scans complete repo, not just the diffs.
    - Good to run at every release tag and scheduled builds.
    - Provides good overview of the repository.

1. Differential scan
    - Scans the changes between two tags (`differential --tags TAG1 TAG2`).
1. Directory scan
    - Scans one directory (`scan-dir --dir-path DIR`).
1. Dependency scan
    - Scans only the dependencies listed in a CycloneDX SBOM (`scan-only-deps --sbom-path FILE`). With `repo` and `--sbom-path`, the dependencies are scanned together with the repo. Supported: Python, npm, PHP (Composer), Maven, Go, GitHub and Debian packages.

The scanning modes can be easily set as a command line argument, explained below.

## Allowlisting
Since a repo can contain test sets and development dependency list which are not shipped in a release, an allowlist is setup in the scanners to ignore such file/folders.

Also, since the license scanners do not know which licenses are good or bad for the project, they can also be listed in the allowlist and will not be reported.

### Format

Sample allowlist file can be found at [`utils/automation/allowlist.sample.json`](https://github.com/fossology/fossology/blob/master/utils/automation/allowlist.sample.json). The allowlist file must be stored at root of repo and named `allowlist.json`, or passed with `--allowlist-path`. The old name `whitelist.json` is still read, with a deprecation warning.

The license scanners (nomos and ojo) read the allowed licenses from the file and every scanner reads the list of files to be ignored from the file.

The file is a JSON document with two arrays:
1. `licenses`
    - Licenses to be ignored from scanning.
    - Case sensitive.
1. `exclude`
    - Files to be ignored from scanning.
    - Understands wild characters like `*`

### Explanation
```json
{
  "licenses": [
    "GPL-2.0-or-later",
    "GPL-2.0-only",
    "LGPL-2.1-or-later"
  ],
  "exclude": [
    "*/agent_tests/*",
    "src/vendor/*"
  ]
}
```
The above allowlist file will have the following effects on the scanning:
1. The licenses `GPL-2.0-or-later`, `GPL-2.0-only` and `LGPL-2.1-or-later` will be ignored if found during a scan. You should place your main licenses here.
1. Any file with `/agent_tests/` in its path will be ignored from scanning. Example of test cases being ignored.
1. Any file under `src/vendor/` folder will be ignored from scanning. Example of development artifacts.

## Setting up GitLab CI
The CI setup is pretty simple. However, there are some constraints which must be taken care of.

### The diff for the Merge Requests
The diff are fetched by the [GitLab API](https://docs.gitlab.com/ee/api/merge_requests.html) which requires authentication. To set this up, you must create a [Personal Access Token](https://gitlab.com/profile/personal_access_tokens) with at least `read_api` privilege and put it as an environment variable in CI/CD settings.

The name of the variable should be `API_TOKEN` and the `Protected` flag should not be set, otherwise the pipeline will fail for non-protected branches.

**Note:** Every fork should set the `API_TOKEN` as forks can not read variables from main repo.

### Repo scan
Repo scan does not interact with other entities and thus do not require any other authentication methods.

### Sample configuration
The sample CI file can be found at [`utils/automation/.gitlab-ci.sample.yml`](https://github.com/fossology/fossology/blob/master/utils/automation/.gitlab-ci.sample.yml).

## Setting up GitHub Actions
The scanner reads the pull request through the GitHub API. Pass these variables to the container:

```yaml
      - name: Run Scanners
        run: |
          docker run --rm --name "fossologyscanner" -w "/opt/repo" -v ${PWD}:/opt/repo \
            -e GITHUB_TOKEN=${{ github.token }} \
            -e GITHUB_PULL_REQUEST=${{ github.event.number }} \
            -e GITHUB_REPOSITORY=${{ github.repository }} \
            -e GITHUB_API=${{ github.api_url }} \
            -e GITHUB_REPO_URL=${{ github.repositoryUrl }} \
            -e GITHUB_REPO_OWNER=${{ github.repository_owner }} \
            -e GITHUB_ACTIONS \
            fossology/fossology:scanner "/bin/fossologyscanner" nomos ojo
```

### Sample configuration
A complete sample with allowlist, keywords and differential scans is in [`utils/automation/.github-workflow.yml`](https://github.com/fossology/fossology/blob/master/utils/automation/.github-workflow.yml). Note: in that file the two steps with `ALLOWLIST_PATH` miss a `\` at the end of the `-v` line, and conditions written as `${{ a }} && ${{ b }}` are always true; write `${{ a && b }}` instead.

## Setting up Travis CI
The Travis CI does not require additional steps to be followed for public projects.

### The diff for Pull Requests
The diff can only be fetched from GitHub API for now. So projects not hosted on GitHub will not work.

### Repo scan
Repo scan does not interact with APIs, so can be used by any repository.

### Sample configuration
The sample CI file can be found at [`utils/automation/.travis.sample.yml`](https://github.com/fossology/fossology/blob/master/utils/automation/.travis.sample.yml).

## Docker image
The CI jobs should use the image created by the `utils/automation/Dockerfile.ci` or pulled from Docker Hub as `fossology/fossology:scanner` image to get the scanners.

The scanner (at `/bin/fossologyscanner`) accept following parameters:
1. `nomos`
    - Run `nomos` scanner
1. `ojo`
    - Run `ojo` scanner
1. `copyright`
    - Run `copyright` scanner
1. `keyword`
    - Run `keyword` scanner
1. `repo`
    - Run on whole repo (if not provided, the diff scan is done)
1. `differential --tags TAG1 TAG2`, `scan-dir --dir-path DIR`, `scan-only-deps --sbom-path FILE`
    - See the scanning modes above.

Options:
* `--report FORMAT`: `TEXT` (default), `SPDX_JSON`, `SPDX_RDF`, `SPDX_TAG_VALUE`, `SPDX_YAML`, `SPDX3_JSON`, `SPDX3_TTL` or `SPDX3_RDF`.
* `--allowlist-path FILE`: allowlist in another place.
* `--keyword-conf FILE`: your own keyword list for the `keyword` scanner.
* `--sbom-path FILE`: CycloneDX SBOM for dependency scans.

Results are written to the `results` folder (for example `licenses.txt`, `copyrights.txt`, `keywords.txt`), together with a summary `dashboard.md`. On GitHub Actions the summary is also shown on the job page.

All the parameters can be used in any combination to get the desired functionality.

#### Merge commit scans
To scan commits at creation of every merge request, you can add the following steps to your pipeline:

**GitLab**

```yaml
stages:
  - license

license_check:
  stage: license
  image: fossology/fossology:scanner
  script:
    - /bin/fossologyscanner nomos ojo
  only: [merge_requests]
  artifacts:
    paths:
    - results
    expire_in: 1 week
    when: on_failure

copyright_check:
  stage: license
  image: fossology/fossology:scanner
  script:
    - /bin/fossologyscanner copyright keyword
  only: [merge_requests]
  artifacts:
    paths:
    - results
    expire_in: 1 week
    when: on_failure
```
**Travis**

```yaml
    - stage: Compliance
      name: copyright_check
      services: docker
      script:
        - >-
          if [ "$TRAVIS_PULL_REQUEST" != "false" ]; then
          docker pull fossology/fossology:scanner
          && docker run --name "fossologyscanner" -w "/opt/repo" -v ${PWD}:/opt/repo
          -e TRAVIS=${TRAVIS} -e TRAVIS_REPO_SLUG=${TRAVIS_REPO_SLUG}
          -e TRAVIS_PULL_REQUEST=${TRAVIS_PULL_REQUEST}
          fossology/fossology:scanner "/bin/fossologyscanner" copyright keyword ;
          fi
    - stage: Compliance
      name: license_check
      services: docker
      script:
        - >-
          if [ "$TRAVIS_PULL_REQUEST" != "false" ]; then
          docker pull fossology/fossology:scanner
          && docker run --name "fossologyscanner" -w "/opt/repo" -v ${PWD}:/opt/repo
          -e TRAVIS=${TRAVIS} -e TRAVIS_REPO_SLUG=${TRAVIS_REPO_SLUG}
          -e TRAVIS_PULL_REQUEST=${TRAVIS_PULL_REQUEST}
          fossology/fossology:scanner "/bin/fossologyscanner" nomos ojo ;
          fi
```

It will create a new stage in your pipeline with two jobs namely `license_check` to scan for licenses using `nomos` and `ojo` scanner and `copyright_check` to scan with `copyright` and `keyword` scanner. Make sure you have the `only: [merge_requests]` in place otherwise the diff could not be recreated in GitLab.

For Travis, the scan artifacts will be created under **results** folder.

#### Repo scan
Repo scan can be done in a similar way by just adding `repo` as another argument.
```yaml
stages:
  - license

repo_license_scan:
  stage: license
  image: fossology/fossology:scanner
  script:
    - /bin/fossologyscanner repo nomos ojo
  only: [tags]

repo_copyright_check:
  stage: license
  image: fossology/fossology:scanner
  script:
    - /bin/fossologyscanner copyright keyword repo
  only: [tags]
```
These jobs will be similar to the jobs created above with one exception. The jobs now run with `repo` argument. Since, it is a nice idea to run this scan at every release, the `only: [tags]` will run the jobs only at releases (tagging).