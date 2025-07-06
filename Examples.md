---
title: Examples
---

# F. Chopin - Mazurka in A-flat major, op. 24, no. 3

* TiLiA file: [chopin_24-3_example.tla](https://github.com/MusicalForm/annotation_pilot/blob/chopin_model/chopin_model/chopin_24-3_example.tla) (`chopin_model` branch)
* [Recording](https://github.com/MusicalForm/annotation_pilot/blob/chopin_model/chopin_model/Chopin_-_Mazurka_No._16_in_A-flat_major%2C_Op._24_No._3_(Edward_Neeman).flac.mp3) in the same folder (by Edward Neeman, downloaded from [IMSLP](https://imslp.org/wiki/Special:ReverseLookup/477313))


# J.S. Bach – Sarabande from BWV 1007

* TiLiA file: [TiLiA/BWV1007_04_Sarabande.tla](https://github.com/MusicalForm/annotation_pilot/blob/bach_model/TiLiA/BWV1007_04_Sarabande.tla) (`bach_model` branch)

![First eight bars of IV. Sarabande from BWV 1007 with two alternative readings.](figs/BWV1007_04_Sarabande.png){#fig-sarabande}

This example presents two different analytical interpretations of this Suite movement's first section. Whereas the second one,
labeled as "Alternative", uses our standard vocabulary, the first one is an experimental attempt to using the term 
`Fortspinnungstypus`, a staple in German-speaking Baroque theory. Here, the traditional three-part structure 
(Initiale, Fortspinnung, Kadenz; i.e. "beginning", "continuation", "cadential") has been hierarchised into a 
`pres` + `cont` where the middle of the whole (Fortspinnung) is the beginning of the continuation and the `cad` is the
ending of both the `cont` and the whole. This conceptualisation makes this type recognizable as a subtype of `sent`.

Whereas this perspective groups the first part as `[8 2 [6 2 [4 2 2] ] ]`, the second describes a symmetric `[8 [4 2 2] [4 2 2] ]`
grouping (in this notation, each `[` marks the parent node of a sub-branch, followed by its children and `]`).
Verbally, the first view sets the initial of the piece as apart and accounts for its being a relatively self-contained,
chiastic `open-close` (or `departure-arrival`) motion which can stand for itself, like a motto.
The second interpretation highlights the expositional character of the first four bars by grouping them under an 
overarching `pres` phrase. Contrary to the first view, the second compound basic idea is marked as a variation of the 
first one (`cbi'`) because of a vague sense of return of the chiasmus. The first interpretation does not include 
the `'` in the interest of reinforcing the sense of separation between measure 2 and 3.

On a minor note, the `cad` has been split on the lowest level to indicate the rhythmic-harmonic acceleration towards
the cadence but no labels have been applied.

# F. Schubert - German Dance in D major, D. 790, no. 3

This piece exhibits a number of typical features of a dance movement: It is 16 bars long and structured into two main groups of 8 bars. Each of these groups can be further subdivided into groups of 4 bars, which can themselves be segmented into 2-bar units, or even 1-bar units with unique musical material. The subdivision of the piece is thus hierarchical and exhaustive. 

This reveals two important general features of musical form: (1) exhaustive segmentation or grouping and (2) the hierarchical ordering of segments. Since
the segments also exhibit simple subdivisions of larger units, such as 8+8 or 4+4 (with upbeats stealing time from previous segments), and bear implications for hypermetrical accentuation, such as a strong accent at the first beats of odd-numbered bars, this entails another main feature of
musical form: (3) metric-rhythmical organisation of segments.




