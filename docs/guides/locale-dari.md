# Persian

<blockquote>
  <p><em>Improve this page! Feel free to draft a pull request <a href="https://github.com/latex3/babel/tree/docs/docs">on GitHub</a>.<br>
  <a href="https://www.google.com/search?q=site%3Alatex3.github.io%2Fbabel+Persian">Search this site for more on Persian</a>.</em></p>
</blockquote>

This page offers basic guidance on typesetting a LaTeX document in the
Dari (Afghan Persian) language using the Arabic script. The locale is
intended for LuaLaTeX and XeLaTeX. It has been contributed by [Amer
Amikhteh](https://github.com/gambi-shah).

## Loading the locale

With LuaLaTeX (and with English as secondary language):

```latex
\usepackage[english,dari,bidi=basic]{babel}
\babelfont[dari]{rm}{Amiri}
```

With XeLaTeX (and with English as secondary language)::

```latex
\usepackage[english,dari,bidi=bidi-r]{babel}
\babelfont[dari]{rm}{Amiri}
```

Any suitable Unicode OpenType font with Arabic-script support may be used
instead of Amiri. The font must contain the Dari characters required by the
document.

## Digits

The locale defines native Persian digits. Babel provides the language-specific
command:

```latex
\daridigits{1234567890}
```

## Dates and calendars

The preferred calendar is the Afghan Solar Hijri calendar, represented by
CLDR's `persian` calendar type. Its month names are the Afghan forms:

`حمل، ثور، جوزا، سرطان، اسد، سنبله، میزان، عقرب، قوس، جدی، دلو، حوت`.

The Gregorian calendar remains available as an alternative. For example:

```latex
\localedate[calendar=gregorian]{2026}{1}{15}
\localedate[calendar=persian]{1405}{1}{1}
```

The second command formats a date whose year, month, and day are already
expressed in the Solar Hijri calendar. To convert a Gregorian date, Babel's
built-in Persian-calendar converter can be requested with `convert`, for
example:

```latex
\localedate[calendar=persian,convert]{2026}{3}{21}
```

**Range limitation:** Babel's built-in Persian-calendar converter currently
supports Gregorian years 2013–2050. The locale supplies Afghan month names;
it does not implement a separate calendar-conversion algorithm. The
conversion behavior should therefore be revisited if Babel extends or changes
its Persian-calendar implementation.

## Hyphenation

This locale does not provide a separate set of Dari hyphenation patterns.
Hyphenation availability depends on the patterns configured in the TeX
installation; the locale data itself does not install or claim Dari-specific
patterns.

## Data sources and licensing

Date, number, and character data are based on the Unicode Common Locale Data
Repository (CLDR), primarily `fa_AF`, with inherited values from `fa` where
applicable:

- <https://github.com/unicode-org/cldr/blob/main/common/main/fa_AF.xml>
- <https://github.com/unicode-org/cldr/blob/main/common/main/fa.xml>

CLDR data is distributed under the Unicode License:

- <https://www.unicode.org/license.txt>

The Dari caption translations and locale-specific adaptations are contributed
for this locale. The BCP 47 language subtag is documented in the IANA Language
Subtag Registry:

- <https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry>

The OpenType language-system tag is documented in Microsoft's OpenType
specification:

- <https://learn.microsoft.com/en-us/typography/opentype/spec/languagetags>

## Tests

The accompanying `lua-dari.tex` and `xe-dari.tex` sample documents exercise
locale loading, RTL text, captions, language switching, native digits, and
calendar formatting/conversion. Compile them from the Babel repository root
with:

```sh
TEXINPUTS="$PWD/locale/prs//:" lualatex -halt-on-error samples/lua-dari.tex
TEXINPUTS="$PWD/locale/prs//:" xelatex -halt-on-error samples/xe-dari.tex
```

The `Amiri` font must be installed. The tests should be run with the Babel
version intended for the contribution, not only with an older system copy.