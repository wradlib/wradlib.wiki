# Releasing
### To draft a new release the following steps are mandatory:

* Update [wradlib/doc/source/release_notes.rst](https://github.com/wradlib/wradlib/blob/master/doc/source/release_notes.rst)  
    This should be done within a dedicated pull request

* Set `ISRELEASED` in [wradlib/setup.py](https://github.com/wradlib/wradlib/blob/master/setup.py#L56) to `TRUE`, check correct version number  
    This can be done directly at the master branch

* Draft a new release by going to `<code>`, then `releases` and then clicking the green button [Draft a new release](https://github.com/wradlib/wradlib/releases/new)

* set the tag version to vX.Y.Z (where X, Y and Z are MAJOR, MINOR and MICRO version) according to the settings in setup.py

* Add a release title, eg. `Test Release` or Version X.Y.Z and add a description  
   If this is a pre-release, check the box below

* Publish release if everything is fine

* Set `ISRELEASED` in [wradlib/setup.py](https://github.com/wradlib/wradlib/blob/master/setup.py#L56) to `FALSE`, check correct version number  
    This can be done directly at the master branch, increase version number

If these steps are carried out in this order, a new release/tag will be created. On Travis-CI the release is installed and tested once more. The docs are created and uploaded to http://wradlib.org/wradlib-docs. A source tarball of the release is deployed with [PyPI - the Python Package Index](https://pypi.python.org/pypi/wradlib) as well.