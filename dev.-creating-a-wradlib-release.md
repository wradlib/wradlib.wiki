# Releasing
### To draft a new release the following steps are mandatory:

Since commit [dce9693](https://github.com/wradlib/wradlib/commit/dce9693c7a3df86d27eedb900e5b709f495de459) wradlib uses `setuptools_scm` to get the version from the git archive tag.

1. In [wradlib/wradlib](https://github.com/wradlib/wradlib/):

    1. Check that all needed/new files are mentioned in MANIFEST.in

    1. Draft a new release by going to `<code>`, then `releases` and then clicking the green button [Draft a new release](https://github.com/wradlib/wradlib/releases/new)

    1. Set the tag version to X.Y.Z (where X, Y and Z are MAJOR, MINOR and PATCH version)

    1. Add a release title, eg. `wradlib vX.Y.Z` or `Test release` and add a description  
       If this is a pre-release, check the box below

    1. Publish release if everything is fine

    If these steps are carried out in this order, a new release/tag will be created. On CI the release is installed and tested once more. A source tarball and universal wheel of the release is deployed with [PyPI - the Python Package Index](https://pypi.python.org/pypi/wradlib) as well.

1. In [wradlib/wradlib-notebooks](https://github.com/wradlib/wradlib-notebooks):

    1. Start a new render workflow from GitHub Actions, to render the notebooks with the just created X.Y.Z wradlib release. The notebooks will be rendered in a dedicated named branch (X.Y.Z)

    1. Create a release analog to the created release in `wradlib/wradlib` from the named branch (X.Y.Z) and tag it with `vX.Y.Z` to not interfere with the named branch.

1. In [wradlib/wradlib-docs](https://github.com/wradlib/wradlib-docs):

    1. Update [wradlib-docs/source/release_notes.rst](https://github.com/wradlib/wradlib-docs/blob/master/source/release_notes.rst) according to the changes reflected in the release.

    1. Create a release analog to the created release in `wradlib/wradlib` from the latest commit and tag it with X.Y.Z.

    1. The project and API Documentation is then created via [[ReadTheDocs workflow | dev. ReadTheDocs]]. After creation the wradlib documentation is available at https://docs.wradlib.org.

1. In [wradlib/wradlib-docker](https://github.com/wradlib/wradlib-docker):

    1. Create a release analog to the created release in `wradlib/wradlib` from the latest commit and tag it with X.Y.Z.

    This creates new docker images labeled with X.Y.Z-min and X.Y.Z-full and uploads them to docker hub.

The whole process can be further automated using CI, but the changes to the [wradlib-docs/source/release_notes.rst](https://github.com/wradlib/wradlib-docs/blob/master/source/release_notes.rst) need to be added by hand. 
