# Notebook Workflow
### Here is a short write-up of the new wradlib notebook workflow

* All future examples, tutorials and code recipes will be written as jupyter notebooks. They are available in the dedicated repository [wradlib-notebooks](https://github.com/wradlib/wradlib-notebooks).

* Within Travis-CI the notebooks are rendered and pushed to the branches `devel` or `X.Y.Z` (MAJOR.MINOR.PATCH). The rendering is done with the help of package ``nbconvert``.

* Two options to render:
    - while running the notebooks as unittest with ``testrunner`` using ``nbconvert`` API. Code coverage can be measured in the same process.
    - while using `pytest` in combination with `conftest.py`. This is the preferred method.

* For incorporation into docs the rendered notebooks will be pulled in by [wradlib-docs](https://github.com/wradlib/wradlib-docs) into the `sources` directory by Travis-CI. Developers should add a link to the notebook in the main [overview.ipynb](https://github.com/wradlib/wradlib-notebooks/blob/master/notebooks/overview.ipynb) or any other appropriate notebook. Sphinx-extension ``nbsphinx`` transforms the rendered notebook to the doc-html output.


