# Notebook Workflow
### Here is a short write-up of the new wradlib notebook workflow

* All future examples, tutorials and code recipes will be written as jupyter notebooks.

* Within Travis-CI the raw notebooks are converted to python scripts as well as rendered with output to be incorporated into the docs. The conversion is done with the help of package ``nbconvert``. Rendering is done via ``runipy``.

* The converted notebook script (inside notebooks-folder) is employed by testrunner.py to be runned as unittest.

* For incorporation into docs the rendered notebook will be placed into the doc/sources directory by Travis-CI. Developers should add the notebook in the `toc` of the respective rst-file. Sphinx-extension ``nbsphinx`` transforms the rendered notebook to the doc-html output.


