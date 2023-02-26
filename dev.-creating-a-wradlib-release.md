# Releasing
### To draft a new release the following steps are mandatory:

Since commit [dce9693](https://github.com/wradlib/wradlib/commit/dce9693c7a3df86d27eedb900e5b709f495de459) wradlib uses `setuptools_scm` to get the version from the git archive tag.

1. In [wradlib/wradlib](https://github.com/wradlib/wradlib/):

    1. Check that all needed/new files are mentioned in MANIFEST.in
    
    1. Check that the release has it's own Heading in doc/release_notes.md

    1. Draft a new release by going to `<code>`, then `releases` and then clicking the green button [Draft a new release](https://github.com/wradlib/wradlib/releases/new)

    1. Set the tag version to X.Y.Z (where X, Y and Z are MAJOR, MINOR and PATCH version)
       Make sure to use bump PATCH-version only on release branches

    1. Add a release title, eg. `wradlib vX.Y.Z` or `Test release` and add a description  
       If this is a pre-release, check the box below

    1. Publish release if everything is fine

    If these steps are carried out in this order, a new release/tag will be created. On CI the release is installed and tested once more. The notebooks are rendered and pushed to a X.Y.Z-branch at [wradlib/wradlib-notebooks](https://github.com/wradlib/wradlib-notebooks). The ReadTheDocs build is triggered an the documentation is built, which will be available at https://docs.wradlib.org. A source tarball and universal wheel of the release is deployed with [PyPI - the Python Package Index](https://pypi.org/project/wradlib/) as well.
