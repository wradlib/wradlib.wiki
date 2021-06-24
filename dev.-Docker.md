# Wradlib Docker Images

Creation of wradlib docker images is within the [wradlib-docker](https://github.com/wradlib/wradlib-docker.git) repository.

The images main-min and main-full are build via GitHub Actions CI, so they will have the latest available conda-forge packages and the latest wradlib github-main. The images X.Y.Z-min and X.Y.Z.-full are build by GHA too and will contain the available conda-forge packages at build time and the wradlib X.Y.Z tagged version.

For this to work two environment variables are added to the `wradlib/wradlib-docker` repo:

- DOCKER_ID - wradlibbot docker id
- DOCKER_PW - token of wradlibbot