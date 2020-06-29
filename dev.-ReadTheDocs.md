# ReadTheDocs

Currently on every push to `wradlib/wradlib` the [wradlib-docs project](https://readthedocs.org/projects/wradlib-docs/) on readthedocs is triggered. Then the wradlib documentation is build using the latest wradlib/wradlib-commit.

For this to work two environment variables are added to the `wradlib/wradlib` [travis-CI project](https://travis-ci.com/wradlib/wradlib/):

- RTD_TOKEN - secret RTD Token from [wradlib-docs project](https://readthedocs.org/projects/wradlib-docs/)
- RTD_URL - webhook url of RTD