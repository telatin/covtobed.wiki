## CircleCI

[![TravisCI Build Status](https://travis-ci.org/telatin/covtobed.svg?branch=master)](https://travis-ci.org/telatin/covtobed)

This repository is automatically tested at each release by [TravisCI](https://travis-ci.org/telatin/covtobed). The automatic tests will ensure that the code compiles correctly, and the production of different outputs from a test file.

## Manual testing

To perform autonomously the tests, there is a script called `./test/test.sh` that assumes:
 - To be invoked from the root of the repository (this is not required, but it's the way TravisCI will invoke it)
 - That a binary called `covtobed` is placed at the root of the repository. This is important, should the binary not being at the root of the repository the test script will attempt copying a pre-compiled binary from the `./binaries` directory. This is not the recommended way, unless a pre-compiled binary is to be tested. 