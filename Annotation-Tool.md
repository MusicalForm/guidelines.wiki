---
title: TiLiA
---

# For annotators

As our main annotation tool, we use the TimeLineAnnotator (aka. TiLiA). For each piece in the corpus, a .tla file will be provided, which includes a recording aligned with a score element (musicXML), a complete beat grid, and an empty hierarchy timeline for creating the form analysis. 

The newest version of the TiLiA app can be downloaded [here](https://tilia-ad98d.web.app/downloads) or [built from source](https://github.com/TimeLineAnnotator/desktop?tab=readme-ov-file#build-from-source) using [PyInstaller](https://pyinstaller.org/en/stable/). 

Basic information about how to install and use TiLiA can be found at

* [TiLiA Website](https://tilia-ad98d.web.app/help)
* [TiLiA Youtube Channel](https://www.youtube.com/@tilia-app)
* [TiLiA GitHub](https://github.com/TimeLineAnnotator/desktop)

# For curators

## Preparing a new TiLiA file for analysis

### Aligning a score with an audio recording

#### Generate an aligned beat grid

The first step is to generate a `<filename>.tilia.csv` file containing a beat grid for the score,
mapped to the corresponding timecodes in the recording.

What you need:

* a working Python environment with Python 3.10 or newer (we recommend [Miniconda](https://docs.anaconda.com/miniconda/))
* a MuseScore file of the piece in question
* an audio recording, possibly one in the public domain so that it can be shared
  * first stop: [IMSLP](https://imslp.org/)
  * [Creative Commons Search](https://search.creativecommons.org/)
  * [MusOpen](https://musopen.org/) (requires log-in)
  * [archive.org](https://archive.org/)
  * [Musical Heritage Organization](https://pool.musicalheritage.org)

Then you can:

* head to [johentsch/ms3_realtime](https://github.com/johentsch/ms3_realtime/) and do the 
  [first-time setup](https://github.com/johentsch/ms3_realtime/#first-time-setup)
* follow the instructions under [Deriving timelines from aligned notes](https://github.com/johentsch/ms3_realtime/#deriving-timelines-from-aligned-notes)

#### Import the beatgrid into the TiLiA file

Instructions are in the [same document over there @ ms3_realtime](https://github.com/johentsch/ms3_realtime/?tab=readme-ov-file#create-a-tilia-file).

#### Import the score

1. If the score contains annotations, you first need to remove them.

### Re-align an existing TiLiA analyses

1. What you need:
   * the TiLiA project exported to JSON
   * the audio file to re-align the project to
   * a MuseScore file corresponding to the recording (e.g. when someone does not play repeats, these repeats need to be removed from the score)