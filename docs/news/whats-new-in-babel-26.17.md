# What's new in babel 26.17

2026-12-22

(Most of the changes in this version consist of an internal
refactoring.)

<del>**Known issue.** The style for Hungarian redefines a core `babel` macro
  and it’s incompatible with this release. I haven’t found a workaroud,
  but with `\@@magyar@active@grave@false` no error is raised.</del> [It
  seems it has been fixed. See
  [babel-magyar](https://github.com/tibortomacs/babel-hungarian).]

## `\unselectlanguage` 

This new macro unselects the *current* language, by restoring the
previous one. For large spans of text, an environment can be
inconvenient because anything inside is local. Furthermore, very often
you want to restore the previous language whatever this may be.

Use it in vertical mode.

## Dari

* There is a new locale for Dari, contributed by [Amer
Amikhteh](https://github.com/gambi-shah). See the [page on
Dari](https://latex3.github.io/babel/guides/locale-dari.html)

## Other changes


* Improved the Hebrew counter `letters`, the string for `\enclname`
  and the transform `transliteration.cj` by Udi Fogiel.

* Some fixes in the `ini` file for Kazakh


