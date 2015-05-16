# NetBSD build instruction

The BFD Ada Binding was compiled for NetBSD 5.1 and NetBSD 6.1.
(See latest build: [NetBSD-Ada-BFD build](http://jenkins.vacs.fr/view/NetBSD/job/NetBSD-Ada-BFD/))

## Prequisites

Before you build the library, the following packages must be installed:

```
sudo pkgin install gnat-aux-20130412nb1
sudo pkgin install gprbuild-aux-20120510
sudo pkgin install binutils-2.24nb3
sudo pkgin install gettext-lib-0.19.2
```


## Configuration

You must configure by using:
```
export PATH=/usr/pkg/bin:$PATH
./configure
```

## Build

Use *gmake* to build:
```
gmake test
```

All the tests should pass:

```
Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.046821000
```

## Install

Install by using the *gmake* install target:

```
gmake install
```