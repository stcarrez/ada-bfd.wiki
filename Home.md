# Ada BFD Library

`Ada BFD` is an Ada binding for the [GNU Binutils](http://www.gnu.org/software/binutils/) BFD library.

It allows to read binary ELF, COFF files by using the GNU BFD.

The `Ada BFD` library allows to:

  * list and scan the ELF sections of an executable or object file,
  * get the content of the ELF sections,
  * get access to the symbol table,
  * use the BFD disassembler

## NEWS
### Version 1.1.0 - May 2015
  * Add support to use the demangler

### Version 1.0.1 - Dec 2014
  * Fix build with binutils > 2.24
  * Add support for debian package creation

### Version 1.0 - Nov 2012
  * Fixed installation of library
  * Added examples for BfdAda
  * Add support to use the disassembler

## Installing and compiling `Ada BFD`

The `Ada BFD` package has been ported on [Debian] and [NetBSD].
To compile `Ada BFD` you'll need:

  * an Ada compiler (GNAT or gcc 4.6).

  * the binutils 2.22 installed for development (you need the bfd.h include; see binutils-dev package on Debian or Ubuntu)

Run the GNU configure command and build the library:

```
  ./configure
  make
  make check
```

You can install the library by using:

```
  make install
```


## Compiling the `Ada BFD` samples

Several samples are provided to show how to use the `Ada BFD` library.
To build them, use:
```
  make samples
```

## Documentation and articles

[Reading a program symbol table with Ada BFD](http://blog.vacs.fr/index.php?post/2012/11/03/Reading-a-program-symbol-table-with-Ada-Bfd)

[bfd.ads](../blob/master/src/bfd.ads) Global definitions, error handlers

[bfd-files.ads](../blob/master//src/bfd-files.ads) Opening and managing BFD files

[bfd-sections.ads](../blob/master/src/bfd-sections.ads) Reading the ELF/COFF sections

[bfd-symbols.ads](../blob/master/src/bfd-symbols.ads) Reading and getting access to the symbol table

[bfd-disassembler.ads](../blob/master/src/bfd-disassembler.ads) Using the binutils opcodes disassembler

