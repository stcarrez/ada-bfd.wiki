#Debian build instruction

The BFD Ada Binding was compiled for Ubuntu 14.04, Ubuntu 13.04, Debian 7.1.
(See latest build: [Ubuntu 14.04 build](http://jenkins.vacs.fr/view/Trusty/job/Ubuntu-Trusty-Ada-BFD))

## Prequisites

Before you build the library, the following packages must be installed:

```
sudo apt-get install binutils-dev
sudo apt-get install libiberty-dev
```


## Configuration

You must configure by using:
```
./configure
```

## Build

Use *make* to build:
```
make test
```

All the tests should pass:

```
Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008184000
```

## Install

Install by using the *make* install target:

```
make install
```
