# TiLiA Layout

Each TiLiA File is made up of the following timeline elements:
* One or more Hierarchy Timelines for the form analysis itself
* Beat Timeline
* A Marker timelines (for Cadences)
* optional: Harmony Timeline
* optional: Marker Timeline for notes and comments
* Score Time with MusicXML

# Using Hierarchy Timelines to encode a form analysis

## Rule 1: Every hierarchical form analysis must have a top level, spanning across the entire annotated section uninterrupted.

![grafik](https://github.com/user-attachments/assets/4b82e494-f160-4f6d-a62a-8c1e00ff36fe)

Should become:

![grafik](https://github.com/user-attachments/assets/5f0e0983-9e1a-4ce8-96a4-04f3b3db2645)

The part before the pipe symbol should be used to identify the music in the context 

**Examples**:
* `mov2|minuet+trio` - The third movement of a sonata cycle, realized as a minuet with trio.
* `track04|strophic` - The fourth track in a rock album, which happens to be written in a strophic form.
* `exp|continuous` - here the analysis only deals with the exposition section of a movement, so that is the head level.

If the piece is understood to be independent of any larger context, we can use generic names such as "piece", "track", "song" etc.

## Rule 2: The lowest level of the hierarchy should correspond to _individual musical ideas_. For example in a Caplin Style: `bi` (basic idea), `ci` (contrasting idea), `cad` (cadential), `mod` (model of a sequence), `seq`... 

## Rule 3: Labeling 

`"main_theme": theme|sent`

main_theme: Assigned label
theme: Formal function
sent: Formal Type

## Rule: Repeated sections should be obvious from the context. In general, a % sign should imply that the entire section to the left of the label on the same hierarchical level, is repeated verbatim.

In this example, the first % is clearly refering to the "A" section, however, the second (marked) one is actually refering to the previous two red sections infront of it, which is only apparent to the human eye, taking into account the length:

![grafik](https://github.com/user-attachments/assets/5f54ccb5-8cf5-4a0d-85b7-ac75fa003e72)

I suggest grouping the sections up in this case (both the repeated As and the BA in the second part).

![grafik](https://github.com/user-attachments/assets/8969b5ba-ebea-45f1-8f3f-46e9e3087428)

However, this solution is also inconsistent, as the repeated 2nd section is not grouped up. To align the levels, we would need to leave one level out in the first part: 

## Rule: Segments of the same type of level (section, phrase, idea...) should be aligned with each other, even if it means skipping a level for one of the elements:

![grafik](https://github.com/user-attachments/assets/364f5ddb-491a-44d4-991a-cb8d4a7c2a50)

Now there is some awkwardness regarding the naming and the pipe symbols. 2nd contains "2nd" and its repeat, so maybe it makes sense to add a "section_repeat" as a type of realisation for an overarching segment?:

![grafik](https://github.com/user-attachments/assets/75d24297-95c5-434e-aae7-3e9488aa78f2)