# Github Action Installation

Any merge done on the main (HEAD) will trigger the [Github Action](https://github.com/chessz/fargate-go-webapp/actions). This requires a secrets to be created in order to get a green pipeline.

## Create Secrets in Github Actions
You need to specify your AWS account in here.

[[https://github.com/chessz/fargate-go-webapp/blob/main/docs/images/github-action-secrets.png|alt=octocat]]


## Show the pipeline of the Github Actions
When something merge to main, we will have the following pipeline.

[[https://github.com/chessz/fargate-go-webapp/blob/main/docs/images/github_actions_pipeline.png|alt=octocat]]
