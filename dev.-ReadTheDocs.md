# ReadTheDocs

Currently on every push to `wradlib/wradlib` the docs are built on ReadTheDocs. On PullRequests a PR build is triggered on ReadTheDocs.

For this to work two environment variables are added to the `wradlib/wradlib` repository secrets:

- RTD_TOKEN_NEW - secret RTD Token from [wradlib project](https://readthedocs.org/projects/wradlib/)
- RTD_URL_NEW - webhook url of RTD