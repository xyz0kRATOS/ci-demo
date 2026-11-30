## TASK - 2
## CI/CD Workflow with GitHub Actions

-> did in this task: 
   A small Python app is tested automatically on every push and pull request, built once, and deployed to production only after approval.

// --FILES-- //
 - calc.py - ( small app )

 - test_calc.py - ( pytest tests )

 - requirements.txt

 - .github/workflows/ci.yml - ( ci workflow )

// --WORKFLOW-- //

- on: push and on: pull_request with branches: [main]. Pull requests are tested before merging, and pushes are tested after.

- two runtime versions

  GitHub creates every combination: 2 x 2 = 4 parallel jobs.

  runs-on: ${{ matrix.os }} and python-version: ${{ matrix.python }} read the values. fail-fast: false lets the other combinations finish even if one fails, so I can see all failures at once.

- actions/setup-python with cache: pip saves pip's download cache after the first run, keyed on a hash of requirements.txt, and restores it on later runs. If requirements.txt changes, the key changes and a new cache is made.

- needs: test makes build wait for all four test jobs and run only if they pass. It copies the app into dist/ and uploads it with actions/upload-artifact.

- Pass the version from build to deploy as a job output

- A job with environment: production pauses at "Waiting for approval" until a reviewer approves.
deploy-production also has needs: deploy-staging, so production comes after staging.

- concurrency: group: ci-${{ github.ref }} with cancel-in-progress: true cancels an older run of the same branch when a newer push arrives, saving minutes.
timeout-minutes: 10 on every job stops a hung job (default is 360 minutes) from wasting runner time.

// --RESULTS-- //

- All four matrix jobs green, then build and staging, with production approval
<img src="./screenshots/01.png" width="750">


- Cache comparison (first run vs cached run):

<img src="./screenshots/01.png" width="750">
<img src="./screenshots/02.png" width="750">

// --Observation - the cached run was faster. The log of the setup-python step shows "Cache restored" on the second run. //

- Artifact uploaded by the build job:
<img src="./screenshots/03.png" width="750">


- Pull request checks are green:
<img src="./screenshots/05.png" width="750">
