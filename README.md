# Murad

I find Arabic text bugs in other people's software and leave a test that proves them.

**[arabic-shaping-conformance](https://github.com/muradpasha2003/arabic-shaping-conformance)** ·
**[harf](https://github.com/muradpasha2003/harf)**

Most renderers paint one code point at a time, so Arabic has to be shaped before they ever see it:
letters joined into their Unicode presentation forms, and one line put into visual order. The part
that breaks first is small enough to test exactly. So I wrote the cases first, with expected values
generated from Unicode's own data files instead of copied from any implementation, and then ran them
against libraries people already ship.

## The kit

37 vectors in 10 categories. An adapter is one line in and one line out, so any implementation can
be checked in about 40 lines. One case where two outputs are defensible is marked disputed and shows
both. The results table is generated from real runs, and CI fails when it goes stale.

## What it found

Each line links to the issue or pull request that holds the reproduction.

| Project | Defect |
| --- | --- |
| [soimy/arabic-persian-reshaper](https://github.com/soimy/arabic-persian-reshaper/issues/12), about 416,000 npm downloads a month | alef maksura's final form pointed at a Uighur ligature code point; ZWJ did not join; a mark between lam and alef was dropped and the alef drawn twice. [Fix for the first, merged 14 Dec 2026](https://github.com/soimy/arabic-persian-reshaper/pull/13), the first change to that library since January 2020; [the other two](https://github.com/soimy/arabic-persian-reshaper/pull/14) take it from 30 to 33 of 37 vectors, the four left over being bidi reordering it does not do |
| [LVGL](https://github.com/lvgl/lvgl/issues/11199) | U+0621 HAMZA never gets its isolated presentation form, so it draws as a missing glyph in a presentation-forms font |
| [louy/Javascript-Arabic-Reshaper](https://github.com/louy/Javascript-Arabic-Reshaper/issues/10) | ZWJ is not join-causing, so the letters either side stay isolated |
| [vectojs](https://github.com/vectojs/vectojs/issues/878) | The same ZWJ gap |
| [naqqash](https://github.com/anis-marrouchi/naqqash/issues/1) | The same ZWJ gap, and the Farsi letters missing from its table ([pull request 2](https://github.com/anis-marrouchi/naqqash/pull/2)) |
| [go-arabic-reshaper](https://github.com/ravarage/go-arabic-reshaper/issues/1) | The last letter of a string is forced to its isolated form ([pull request 2](https://github.com/ravarage/go-arabic-reshaper/pull/2)) |

Found by using the tool, not by the vectors:

- [adhan-js](https://github.com/batoulapps/adhan-js/pull/251): a method's minute adjustments could move dhuhr and asr into the same minute while the schedule still reported valid. Merged 16 Dec 2026.
- [pipx](https://github.com/pypa/pipx/pull/2765): `pipx expose` reported a manual page as available for a second environment while the link already pointed into the first. The maintainer rewrote part of the patch; the thread starts at [issue 2764](https://github.com/pypa/pipx/issues/2764).
- [sunnah-com/api](https://github.com/sunnah-com/api/pull/4691): `fix_html` dropped every element whose content starts with a child tag, losing the paragraph.
- [camel_tools](https://github.com/CAMeL-Lab/camel_tools/pull/188): `dediac_ar` leaves the Arabic Extended-A vowel signs in place.
- [waraqa](https://github.com/ieasybooks/waraqa/issues/12): the Word export writes footnotes as body paragraphs, with no footnotes part and no footnote reference in the document.

Two upstream merges so far: [soimy/arabic-persian-reshaper 13](https://github.com/soimy/arabic-persian-reshaper/pull/13) and [adhan-js 251](https://github.com/batoulapps/adhan-js/pull/251). Everything else above is an open issue or pull request with a reproduction in it, and none of it is counted as a contribution until a maintainer acts on it.

## Bidi

Unicode publishes 96,465 conformance cases for the bidi algorithm; 91,610 of them apply to one
paragraph with no characters removed by rule X9. Compared on resolved embedding levels, ICU 70
misses 7, bidi-js 1.1.0 misses 0, and python-bidi 0.6.12 on its Python path misses 14,532. A
mismatch is a disagreement with Unicode's file, not automatically a bug, and the table names the
exact path measured: [bidi/RESULTS.md](https://github.com/muradpasha2003/arabic-shaping-conformance/blob/main/bidi/RESULTS.md).

## harf

The C shaper the vectors were built against: shaping and one line of bidi, no dependencies, no
malloc, 6,274 bytes of `.text` with `gcc -Os`. It passes 37/37, and so does the independent Python
arabic-reshaper — which is the point, the vectors are satisfiable. harf is new, it has no users, and
it exists so the vectors had something to be right against.

## Start here

Run the vectors against your own Arabic code:
**[arabic-shaping-conformance](https://github.com/muradpasha2003/arabic-shaping-conformance)**
