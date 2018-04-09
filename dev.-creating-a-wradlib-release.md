# Releasing
### To draft a new release the following steps are mandatory:

* Update [wradlib-docs/source/release_notes.rst](https://github.com/wradlib/wradlib-docs/blob/master/source/release_notes.rst)

* Confirm that MAJOR, MINOR and PATCH in setup.py are at the correct values

* Draft a new release by going to `<code>`, then `releases` and then clicking the green button [Draft a new release](https://github.com/wradlib/wradlib/releases/new)

* set the tag version to X.Y.Z (where X, Y and Z are MAJOR, MINOR and PATCH version) according to the settings in setup.py

* Add a release title, eg. `Test Release` or Version X.Y.Z and add a description  
   If this is a pre-release, check the box below

* Publish release if everything is fine

If these steps are carried out in this order, a new release/tag will be created. On Travis-CI the release is installed and tested once more. A source tarball of the release is deployed with [PyPI - the Python Package Index](https://pypi.python.org/pypi/wradlib) as well.

The project and API Documentation is created via [wradlib-docs repo](https://github.com/wradlib/wradlib-docs/). The tags need to be incorporated into readthedocs workflow for the docs to be created. After creation they are available at http://docs.wradlib.org.
