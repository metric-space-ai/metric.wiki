## Overview
We provide binaries for Linux, OS X, and Windows systems.
To build these binaries we use separate repository [metric-wheel](https://github.com/jura-gresko/metric-wheels).

We mainly use [Travis CI](https://travis-ci.com/) to build binaries for OS X and Linux. 

For Windows, we use [Appveyor CI](https://www.appveyor.com/) because Travis CI still has don't have stable support of it and has many issues (like secure variables),

It is questionable if it is possible to build Linux builds and OS X also in Appveyor (images are quite old there). 

Another factor is that free package in Appveyor has only one concurrent job when Travis CI gives you up to 5 jobs.

## Why not GitHub or GitLab?
Unfortunately, as of 2020-04-09, the state of OS X and Windows runners is not ready for production use. If this will change in the nearest future we can easily migrate from one to another as configuration looks pretty much similar.