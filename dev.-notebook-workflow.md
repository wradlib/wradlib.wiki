# Notebook Workflow
### Here is a short write-up of the new wradlib notebook workflow

* All future examples, tutorials and code recipes will be written as jupyter notebooks. They are available in the dedicated repository [wradlib-notebooks](https://github.com/wradlib/wradlib-notebooks).

* Within GitHub Actions the notebooks are rendered and pushed to the branches `devel` or `X.Y.Z` (MAJOR.MINOR.PATCH). The rendering is done with the help of package ``nbconvert``.

* The notebooks are rendered using `pytest` in combination with `conftest.py`. Code coverage can be measured in the same process.

* For incorporation into docs the rendered notebooks will be pulled in by [wradlib](https://github.com/wradlib/wradlib) into the `doc` directory. Developers should add a link to the notebook in the main [overview.ipynb](https://github.com/wradlib/wradlib-notebooks/blob/master/notebooks/overview.ipynb) or any other appropriate notebook. Sphinx-extension ``nbsphinx`` transforms the rendered notebook to the doc-html output.


