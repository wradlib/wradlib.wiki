# Devel Releases
### To generate a new devel release the following step is needed:

* Bump version number, increase `MICRO`-part by one in [wradlib/setup.py](https://github.com/wradlib/wradlib/blob/master/setup.py#L52)
    + This can be done directly at the master branch or
    + in a dedicated PR

On Travis-CI the devel release is installed and tested. The docs are created and uploaded to http://wradlib.org/wradlib-docs. A source tarball of the release is deployed with [Test PyPI - the Python Package Index](https://testpypi.python.org/pypi/wradlib) as well.
