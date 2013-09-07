### Motivation

This fork contains various changes. Please read the gwork branch [README][1] for details.

I hope to:

* Fix warnings and bugs.
  * GWEN contains a lot of warnings if you use the default settings on most compilers. Many of these are turned off using pragmas in MSVC.
* Use some C++11 features, e.g. :-
  * override - helps avoid accidental virtual mismatches (of which there are a few).
  * lambda functions.
* Add documentation to aid my terrible memory :-
  * I have added doxygen documentation generation.
  * Hope to add _partial_ documentation, mostly for layout.
* Reduce memory footprint of each control.
* Add more controls.
* Improved [Unicode Support](wiki/Unicode%20Support).

### SDL2

* Build locally static (without shared libs): `./configure --enable-shared=no`
* Macports:
  * `sudo port install libsdl2 libsdl2_image libsdl2_ttf libsdl2_mixer +universal`  32/64 bit versions
* iconv [64/32 bit issues](http://blog.wwwjfy.net/2011/03/02/compile-vim-7-3-in-mac-os-x-10-6-6/)

[1]: https://github.com/billyquith/GWEN/blob/gwork/README.md "Gwork details"