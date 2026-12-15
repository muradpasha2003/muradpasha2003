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

| Project | Vectors | Defect |
| --- | --- | --- |
| soimy/arabic-persian-reshaper, about 416,000 npm downloads a month | 28/36, 29/36 after the fix | alef maksura's final form pointed at a Uighur ligature code point; ZWJ did not join; a mark between lam and alef was dropped. [Issue 12](https://github.com/soimy/arabic-persian-reshaper/issues/12), [fix merged 14 Dec 2026](https://github.com/soimy/arabic-persian-reshaper/pull/13) — the first change to that library since January 2020 |
| LVGL | 30/36 | U+0621 HAMZA never gets its isolated presentation form, so it draws as a missing glyph in a presentation-forms font. [Issue 11199](https://github.com/lvgl/lvgl/issues/11199) |
| louy/Javascript-Arabic-Reshaper | 29/36 | ZWJ is not join-causing, so the letters either side stay isolated. [Issue 10](https://github.com/louy/Javascript-Arabic-Reshaper/issues/10) |

Found by reading the code, not by the vectors:

- [python-arabic-reshaper](https://github.com/mpcabd/python-arabic-reshaper/pull/109): KeyError when
  every ligature is disabled, and [a ligature that starts inside a skipped candidate](https://github.com/mpcabd/python-arabic-reshaper/pull/110).
- [adhan-js](https://github.com/batoulapps/adhan-js/pull/248): a method's minute adjustments could
  move dhuhr and asr into the same minute while the schedule still reported valid.

Eight defects reported so far, across five upstream projects, one of them merged. Every one is a
public issue or pull request with a reproduction.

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
