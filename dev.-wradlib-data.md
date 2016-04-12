# Wradlib Data Repository
### How to use the wradlib-data repository

The wradlib data files (radar data in various flavour and additional data, like shapefiles and DEM data) have their own repository at [wradlib-data](https://github.com/wradlib/wradlib-data).

The user need to download this data repo in order to facilitate the notebooks and examples. The `WRADLIB_DATA` environment variable need to point to this repo on the local system on which `wradlib` is running.

The data files can be retrieved by using the `wradlib.util`-functions `get_wradlib_data_path()` and `get_wradlib_data_file()`. Developers should use these functions, if they need to get hold of wradlib data.