* Go to your branch from which you want to create the release(make sure all changes are commited)
* Run this command: `make release` (you can optionally provide `VERSION`: `VERSION=nahid-test make release`)
  * This will create a tag and trigger a github action
  * Once that github action completes successfully you can use that tag as release version
  * This will also trigger e2e tests on circle ci(https://app.circleci.com/pipelines/github/convox/rack)