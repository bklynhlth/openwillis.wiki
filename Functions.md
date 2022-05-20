**table of contents**

1. facial landmarks
2. facial emotions
3. eye movement
4. head movement
5. voice acoustics
6. speech transcription
7. speech characteristics

# facial landmarks

calculation of facial landmark location and displacement. this function uses mediapipe for facial landmark detection.

`[framewise_loc, framewise_disp, summary] = ow.faciallandmarks(‘filename.mp4’, ‘baseline.mp4’, [a:b])`

`framewise_loc` is a table where rows are frames in the input file and columns are individual facial landmarks further split into x, y, and z coordinates. In this table and all framewise tables, there is also a time column that lists the time in seconds of the frame.

|`frame `|`time  `|`lmk01x`|`lmk01y`|`lmk01z`|`lmk02x`|`lmk02y`|`lmk02z`|`...   `|
|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|:------:|
|`0     `|        |        |        |        |        |        |        |        |
|`1     `|        |        |        |        |        |        |        |        |
|`...   `|        |        |        |        |        |        |        |        |

# facial emotions

# eye movement

# head movement

# voice acoustics

# speech transcription

# speech characteristics


