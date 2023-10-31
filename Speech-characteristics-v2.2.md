<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 1.656 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Tue Oct 31 2023 05:35:07 GMT-0700 (PDT)
* Source doc: Speech characteristics v2.2 methods 
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>v1.6
   </td>
  </tr>
  <tr>
   <td>Researcher / Developer
   </td>
   <td>Georgios Efstathiadis, Vijay Yadav
   </td>
  </tr>
</table>



---


## 1 – Use


```
import openwillis as ow

words, phrases, turns, summary = ow.speech_characteristics(transcript_json = '', language = '', speaker_label = '', min_turn_length = '')
```



---


## 2 – Methods

This function measures speech characteristics from a transcript of an individual’s speech. The transcript inputted is the JSON output from any OpenWillis speech transcription function (Vosk, Whisper, or AWS).

By default, the function assumes the transcript contains speech in English and all measures listed below will be populated. If the transcript is not in English, the user must specify  `'not english'` in the `language` parameter and only language-independent measures will be populated.

By default, the function also assumes the transcript contains speech from one speaker and all measures below are calculated from the entire transcript. Per-turn measures are not populated in this case.

In the case of multiple speakers labeled in the transcript, the user may define which speaker they want to quantify speech characteristics from using the `speaker_label` argument. All measures calculated will be only for that speaker. When a speaker is specified, per-turn measures are calculated.

The user may wish to calculate per-turn measures only on turns meeting a minimum length requirement. To do so, they may specify the minimum number of words a turn must have using `min_turn_length`.


### 2.1 – Per-word measures

The function’s first output is a `words` dataframe, which contains a row for each word and measures specific to that word. This includes:



* Pause time before the word in seconds (`pre_word_pause`) \
 \
Individual word timestamps in the input JSON are used to calculate pause lengths before each word. To avoid measurement of potential long silences prior to the start of speech in an audio file, the `pre_word_pause` for the _first_ word in every file is set to `NaN`. To distinguish `pre_word_pause` from `pre_turn_pause` as defined later in this document, `pre_word_pause` for the first word in each turn is also set to `NaN`.
* Number of syllables, identified using [NLTK](https://github.com/nltk/nltk)’s SyllableTokenizer (`num_syllables`). This is an English-only measure.
* Part of speech associated with the word, identified using [NLTK](https://github.com/nltk/nltk), as specified in the `part_of_speech` column; these are English only measures:
    * `noun `
    * `verb`
    * `adjective`
    * `pronoun`


### 2.2 – Per-turn measures

When a `speaker_label` is specified, per-turn measures will be populated.

A turn is defined as a segment of speech by one speaker, i.e., everything that individual says before a different speaker starts speaking. The turn-level output contains a row for each turn over the course of the file. Per-turn measures include:



* Pause time before the turn in seconds (`pre_turn_pause`) \
 \
In case the first turn for the speaker is also the first turn in the audio file, this is set to NaN to correct for any potential delays between the start of the recording and the first detection of speech.
* Total length of the turn in minutes (`turn_length_minutes`) \
 \
This is the time between the beginning of the first word in the turn to the end of the last word in the turn, meaning it considers both words spoken and the pauses between those words.
* Total number of words in the turn (`turn_length_words`) \
 \
This is simply a count of the number of words detected in the turn.
* Rate of speech in words per minute (`words_per_min`) \
 \
This is calculated by simply dividing `turn_length_words` by `turn_length_minutes` . 
* Articulation rate, i.e., syllables per minute (`syllables_per_min`) \
 \
This is calculated by summing `num_syllables` from the per-word measures and dividing the sum by `turn_length_minutes`. This is an English-only measure.
* Speech percentage i.e., time spoken over total time (`speech_percentage`) \
 \
This is the sum of time taken to speak every word in the turn divided by `turn_length_minutes` to quantify how much of the turn was spent speaking versus in silence.
* ~~Pause rate in pauses per minute (`pauses_per_min`)~~
* Mean pause time between words in seconds (`mean_pause_length`) \
 \
This is the mean of all the `pre_word_pause` measurements for all words in this turn.
* Pause variability in seconds (`pause_variability`) \
 \
This is the variability of all the `pre_word_pause` measurements for all words in this turn.
* ~~Parts of speech used in the entire turn, with a column each for:~~
    * `~~noun_percentage ~~`
    * `~~verb_percentage~~`
    * `~~adjective_percentage~~`
    * `~~pronoun_percentage~~`
* Emotional valence associated with the phrase, calculated using [vaderSentiment](https://github.com/cjhutto/vaderSentiment):  \
 \
To use these measures, we recommend that the `min_turn_length` argument be set to at least 5 words. These are English-only measures.
    * Degree of positive valence ranging from 0-1 (`sentiment_pos`)
    * Degree of negative valence ranging from 0-1 (`sentiment_neg`)
    * Degree of neutral valence ranging from 0-1 (`sentiment_neu`)
    * Degree of overall valence ranging from 0-1 (`sentiment_overall`)
* Lexical diversity as measured by the moving average type token ratio (MATTR) score (`mattr`) \
 \
To use this measure, we recommend that the min_turn_length argument be set to at least 5 words. This is an English-only measure.
* Flag for negative pre-turn pause, i.e. interrupt (`interrupt_flag`) \
 \
This is set to `True` if pre-turn pause is negative (indicative of an interruption) and otherwise, it is set to `False`. This variable is used in the `summary` output to calculate `num_interrupts`.


### 2.3 – Summary

The `summary` dataframe compiles file-level information. In the case of a single speaker, these measures are calculated by compiling information from the per-word measures output. In the case of multiple speakers, these are calculated by compiling information from the per-turn measures output.



* File length (`file_length`) \
 \
This is the total length of the audio file in minutes
* Total length of speech in minutes (`speech_length_minutes`) \
 \
Single speaker: time from the beginning of the first word to the end of the last word \
Multiple speakers: sum of `turn_length_minutes` across all turns
* Total number of words spoken (`speech_length_words`) across the whole file \
 \
Single speaker: total count of words in the file \
Multiple speakers: sum of `turn_length_words` across all turns
* Rate of speech in words per minute (`words_per_min`) across the whole file \
 \
Single speaker: `speech_length_words` / `speech_length_minutes` \
Multiple speakers: mean `words_per_min` across all turns.
* Articulation rate i.e. syllables per minute (`syllables_per_min`) across the whole file \
 \
Single speaker: `num_syllables` from all words / `speech_length_minutes \
`Multiple speakers: mean `syllables_per_min` across all turns.
* Speech percentage i.e., time spoken over total time (`speech_percentage`) \
 \
Single speaker: Length of all words divided by `speech_length_minutes` \
Multiple speakers: Mean `speech_percentage` across all turns
* ~~Pause rate in pauses per minute (`pauses_per_min`) across the whole file.~~
* Mean pause time between words in seconds (`mean_pause_length`) \
 \
Single speaker: Mean of `pre_word_pause` across all words in file \
Multiple speakers: Mean of `mean_pause_length` across all turns in file 
* Pause variability in seconds (`mean_pause_variability`) \
 \
Single speaker: Variability of `pre_word_pause` across all words in file \
Multiple speakers: Mean of `pause_variability` across all turns in file 
* ~~Parts of speech used in the entire file, with a column each for:~~
    * `~~noun_percentage ~~`
    * `~~verb_percentage~~`
    * `~~adjective_percentage~~`
    * `~~pronoun_percentage~~`
* Emotional valence associated with the phrase, calculated using [vaderSentiment](https://github.com/cjhutto/vaderSentiment) \
 \
Single speaker: Calculated on a string of the entire transcript \
Multiple speakers: Mean value across all turns in the file \
 \
To use these measures, we recommend that the `min_turn_length` argument be set to at least 5 words. These are English-only measures.
    * Degree of positive valence ranging from 0-1 (`sentiment_pos`)
    * Degree of negative valence ranging from 0-1 (`sentiment_neg`)
    * Degree of neutral valence ranging from 0-1 (`sentiment_neu`)
    * Degree of overall valence ranging from 0-1 (`sentiment_overall`)
* Lexical diversity as measured by the moving average type token ratio (MATTR) score (`mattr`) \
 \
Single speaker: Calculated on a string of the entire transcript \
Multiple speakers: Mean value across all turns in the file \
 \
To use this measure, we recommend that the min_turn_length argument be set to at least 5 words. This is an English-only measure.

In addition to the variables above, files with multiple speakers and identified turns will also have the following variables populated:



* Number of turns that met the minimum length threshold (`num_turns`)
* Number of turns that did not meet the minimum length threshold (`num_turns_under_thresh`); this is left to NaN if the `min_turn_length` parameter was not defined.
* Number of one-word turns (`num_one_word_turns`)
* Mean length of turns in minutes (`mean_turn_length_minutes`)
* Mean length of turns in words spoken (`mean_turn_length_words`)
* Mean pause time before each turn (`mean_pre_turn_pause`)
* Speaker percentage (`speaker_percentage`) \
 \
This is the percentage of the entire file that contained speech from this speaker rather than other speakers. It is calculated by dividing `speech_length_minutes` from the `summary` output by `file_length`.
* Number of interrupts, i.e. negative pre-turn pauses (`num_interrupts`); the sum of interrupt flags from the `turns `summary.


---


## 3 – Inputs


### 3.1 – `transcript_json`


<table>
  <tr>
   <td>Type
   </td>
   <td>JSON
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>output from speech transcription function
   </td>
  </tr>
</table>



### 3.2 – `language`


<table>
  <tr>
   <td>Type
   </td>
   <td>String, optional, default = <code>'en'</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The language for which speech characteristics will be calculated. If the language is English, all shown variables will be calculated. If the language is not English, only language-independent variables will be calculated
   </td>
  </tr>
</table>



### 3.3 – `speaker_label`


<table>
  <tr>
   <td>Type
   </td>
   <td>String, optional, default = None
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The speaker label from the JSON file for which the speech characteristics are calculated
   </td>
  </tr>
</table>



### 3.4 – `min_turn_length`


<table>
  <tr>
   <td>Type
   </td>
   <td>Integer, optional, default = 1
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The minimum length in words a turn needs to be for per-turn measures to be calculated
   </td>
  </tr>
</table>



---


## 4 – Outputs


### 4.1 – `words`


<table>
  <tr>
   <td>Type
   </td>
   <td>pandas.DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Per-word measures of speech characteristics
   </td>
  </tr>
</table>



### 4.3 – `turns`


<table>
  <tr>
   <td>Type
   </td>
   <td>pandas.DataFrame or None
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Per-turn measures of speech characteristics in case the input JSON contains speech from multiple speakers and a speaker is identified using the <code>speaker_label</code> parameter
   </td>
  </tr>
</table>



### 4.4 – `summary`


<table>
  <tr>
   <td>Type
   </td>
   <td>pandas.DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>File-level measures of speech characteristics
   </td>
  </tr>
</table>



---


## 5 – Dependencies

Below are dependencies specific to calculation of this measure.


<table>
  <tr>
   <td>Dependency
   </td>
   <td>License
   </td>
   <td>Justification
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/nltk/nltk">NLTK</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>Well-established library for commonly measured natural language characteristics
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/LSYS/LexicalRichness">LexicalRichness</a>
   </td>
   <td>MIT
   </td>
   <td>Straightforward implementation of methods for calculation of MATTR score
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/cjhutto/vaderSentiment">vaderSentiment</a>
   </td>
   <td>MIT
   </td>
   <td>Widely used library for sentiment analysis, trained on a large and heterogeneous dataset
   </td>
  </tr>
</table>

