---
title: TiLiA
---

# For annotators

## Installing TiLiA
As our main annotation tool, we use the TimeLineAnnotator (aka. TiLiA), a GUI for producing and displaying complex annotations with video and audio files. For each piece in the corpus, a .tla file will be provided, which includes a recording aligned with a score element (musicXML), a complete beat grid, and an empty hierarchy timeline for creating the form analysis. 

The newest version of the TiLiA app can be downloaded [here](https://tilia-ad98d.web.app/downloads) or [built from source](https://github.com/TimeLineAnnotator/desktop?tab=readme-ov-file#build-from-source) using [PyInstaller](https://pyinstaller.org/en/stable/). Please reference the [installation guide](https://tilia-app.com/help/installation/) to troubleshoot common installation issues, such as safety settings blocking installation.


## Ressources for learning TiLiA
Basic information about how to use TiLiA and its different features can be found at:

* [TiLiA Website](https://tilia-ad98d.web.app/help)
* [TiLiA Youtube Channel](https://www.youtube.com/@tilia-app)
* [TiLiA GitHub](https://github.com/TimeLineAnnotator/desktop)

Miscellaneous Workflow Advice:
* Make sure that the file is saved in a non-temporary folder.
* The saved .tla files cannot be opened by simply clicking on them. This means you always have to open the app first and then the file from the app.
* Save your file regularly to avoid losing progress. You may also track changes via git to better remedy file corruption.
* If the app crashes while you have not saved for a long time, you can check whether a file has been saved in the ‘Autosaves’ folder (File => Open Autosaves Folder => Copy path; then File => Open => Select path to Autosaves folder and open the last saved version)
* Depending on what you find easier for the music, you may either proceed from larger sections to smaller ones in a top-down way (=> create child, then split the child, shortcut: s), or identify small formal units and group them upwards (shortcut: g).

Please refer to the **Principles** page for more detailed guidance on how to use the app in the context of this project.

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