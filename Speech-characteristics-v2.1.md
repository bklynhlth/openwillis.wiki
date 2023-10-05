<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 1.873 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Thu Oct 05 2023 09:25:06 GMT-0700 (PDT)
* Source doc: Untitled document
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>October 5, 2023
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>v1.5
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

words, phrases, turns, summary = ow.speech_characteristics(json_conf = '', language = '', speaker_label = '')
```



---


## 2 – Methods

This function measures language characteristics from a transcript of an individual’s speech. The transcript inputted is the JSON output from the Speech Transcription function.

This version of the function only supports JSON files acquired through the Vosk or WhisperX models from the Speech Transcription function.

By default, the function assumes the transcript contains speech from one speaker. Consequently, all variables below are calculated from the entire transcript and the per-turn measures are not populated.

In the case of multiple speakers labeled in the JSON transcript, the user must define which speaker they want to quantify speech characteristics from by using the `speaker_label` argument. Only when a speaker is specified are per-turn measures calculated.

If a language other than English (`language = 'en'`) is specified, a subset of the variables below dependent on pre-trained models that are limited to the English language will not be calculated. 


### 2.1 – Per-word measures

The function’s first output is a `words` dataframe, which contains characteristics specific to each word spoken by the speaker. This includes:



* Pause time before the word in seconds (`pre_word_pause`)  \
 \
Individual word timestamps in the input JSON are used to calculate pause lengths before each word. To avoid measurement of potential long silences prior to the start of speech in an audio file, the `pre_word_pause` for the _first_ word in every file is set to `NaN`. To distinguish `pre_word_pause` from `pre_phrase_pause` and `pre_turn_pause` as defined later in this document, `pre_word_pause` for the first word in each phrase and turn is also set to `NaN`. \

* Number of syllables, identified using [NLTK](https://github.com/nltk/nltk)’s SyllableTokenizer (`num_syllables`) \

* Part of speech associated with the word, identified using [NLTK](https://github.com/nltk/nltk), as specified in the `part_of_speech` column:
    * `noun `
    * `verb`
    * `adjective`
    * `pronoun \
`
* Emotional valence associate with each word is calculated using the [vaderSentiment](https://github.com/cjhutto/vaderSentiment) library:
    * Degree of positive valence ranging from 0-1 (`sentiment_pos`)
    * Degree of negative valence ranging from 0-1 (`sentiment_neg`)
    * Degree of neutral valence ranging from 0-1 (`sentiment_neu`)
    * Degree of overall valence ranging from 0-1 (`sentiment_overall`)


### 2.2 - Per-phrase measures

In case the input JSON file also identifies phrases (which is indeed the case if the user employed the `speech_transcription_cloud` function and used Amazon Transcribe to conduct the transcription), then the function will populate output phrase-level characteristics in a** `phrases`** dataframe. This includes:



* Pause time before the phrase in seconds (`pre_phrase_pause`) \
 \
The `pre_phrase_pause` for phrases at the beginning of a file and at the beginning of a turn is specified to NaN to remove the effect of long silences at the beginning of audio files and distinguish this variable from `pre_turn_pause` respectively. \

* Total length of the phrase in minutes (`phrase_length_minutes`)
* Total number of words in the phrase (`phrase_length_words`)
* Rate of speech in words per minute (`words_per_min`)
* Articulation rate, i.e., syllables per minute (`syllables_per_min`)
* Pause rate in pauses per minute (`pauses_per_min`)
* Pause variability in seconds (`pause_variability`)
* Mean pause time between words in seconds (`mean_pause_length`)
* Speech percentage i.e., time spoken over total time (`speech_percentage`)
* Parts of speech used in the entire phrase, with a column each for:
    * `noun_percentage`
    * `verb_percentage`
    * `adjective_percentage`
    * `pronoun_percentage`
* Emotional valence associated with the phrase:
    * Degree of positive valence ranging from 0-1 (`sentiment_pos`)
    * Degree of negative valence ranging from 0-1 (`sentiment_neg`)
    * Degree of neutral valence ranging from 0-1 (`sentiment_neu`)
    * Degree of overall valence ranging from 0-1 (`sentiment_overall`)
* Lexical diversity as measured by the moving average type token ratio (MATTR) score, calculated using the [LexicalRichness](https://github.com/LSYS/LexicalRichness) library (`mattr`)


### 2.3 – Per-turn measures

A turn is a single speech segment by a speaker. 

For a single-speaker file, a turn covers the entire speech and hence this output will be populated with NaNs and can be disregarded.

When there are multiple speakers marked in the JSON, a turn consists of everything a speaker says before the next one starts. Therefore, a one-speaker JSON has a single turn, while a multi-speaker JSON has multiple, alternating turns. Accordingly, this function provides a `turns` dataframe, detailing turn-level speech and language characteristics. This includes:



* Pause time before the turn in seconds (`pre_turn_pause`) \
 \
This is set to NaN for turns at the beginning of the audio file to remove the effect of potential long silences at the beginning of an audio file. \

* Total length of the turn in minutes (`turn_length_minutes`)
* Total number of words in the turn (`turn_length_words`)
* Rate of speech in words per minute (`words_per_min`)
* Articulation rate, i.e., syllables per minute (`syllables_per_min`)
* Pause rate in pauses per minute (`pauses_per_min`)
* Pause variability in seconds (`pause_variability`)
* Mean pause time between words in seconds (`mean_pause_length`)
* Speech percentage i.e., time spoken over total time (`speech_percentage`)
* Parts of speech used in the entire turn, with a column each for:
    * `noun_percentage `
    * `verb_percentage`
    * `adjective_percentage`
    * `pronoun_percentage`
* Emotional valence associated with the phrase:
    * Degree of positive valence ranging from 0-1 (`sentiment_pos`)
    * Degree of negative valence ranging from 0-1 (`sentiment_neg`)
    * Degree of neutral valence ranging from 0-1 (`sentiment_neu`)
    * Degree of overall valence ranging from 0-1 (`sentiment_overall`)
* Lexical diversity as measured by the moving average type token ratio (MATTR) score (`mattr`)
* Flag for negative pre-turn pause, i.e. interrupt (`interrupt_flag`) \


	Set to `True `if pre-turn pause is negative otherwise it is set to `False`.


### 2.4 – Summary

Finally, the function outputs a `summary` dataframe, which compiles file-level information.



* Total length of speech in minutes (`speech_length_minutes`)
* Total number of words spoken (`speech_length_words`)
* Rate of speech in words per minute (`words_per_min`)
* Articulation rate i.e. syllables per minute (`syllables_per_min`)
* Pause rate in pauses per minute (`pauses_per_min`)
* Pre-word pause mean in seconds (`word_pause_length_mean`)
* Pre-word variability in seconds (`word_pause_variability`)
* Pre-phrase pause mean in seconds (`phrase_pause_length_mean`)
* Pre-phrase variability in seconds (`phrase_pause_variability`)
* Speech percentage i.e., time spoken over total time (`speech_percentage`)
* Parts of speech used in the entire file, with a column each for:
    * `noun_percentage `
    * `verb_percentage`
    * `adjective_percentage`
    * `pronoun_percentage`
* Emotional valence associated with the speech:
    * Degree of positive valence ranging from 0-1 (`sentiment_pos`)
    * Degree of negative valence ranging from 0-1 (`sentiment_neg`)
    * Degree of neutral valence ranging from 0-1 (`sentiment_neu`)
    * Degree of overall valence ranging from 0-1 (`sentiment_overall`)
* Lexical diversity as measured by the moving average type token ratio (MATTR) score (`mattr`)

In case the source JSON contains more than one speaker, we assume each speaker will have more than one turn. Hence, the following turn summary statistics will also be included (otherwise set to NaN): 



* Total number of turns (`num_turns`)
* Mean length of turns in minutes (`mean_turn_length_minutes`)
* Mean length of turns in words spoken (`mean_turn_length_words`)
* Mean pause time before each turn (`mean_pre_turn_pause`)
* Number of one-word turns (`num_one_word_turns`)
* Number of interrupts, i.e. negative pre-turn pauses (`num_interrupts`) \
 \
The sum of interrupt flags from the `turns `summary.


---


## 3 – Inputs


### 3.1 – `transcript_json`


<table>
  <tr>
   <td>Type
   </td>
   <td>json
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
   <td>str, optional, default = ‘en’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>the language for which speech characteristics will be calculated. if the language is english, all shown variables will be calculated. if the language is not english, only language-independent variables will be calculated (e.g., pause characteristics).
   </td>
  </tr>
</table>



### 3.3 – `speaker_label`


<table>
  <tr>
   <td>Type
   </td>
   <td>str, optional, default = None
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>the speaker label from the JSON file for which the speech characteristics are calculated
   </td>
  </tr>
</table>



---


## 4 – Outputs


### 4.1 – words


<table>
  <tr>
   <td>Type
   </td>
   <td><code>pandas.DataFrame</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td><code>summary of speech characteristics from inputted json file (word-level)</code>
   </td>
  </tr>
</table>


What a transpose of the data frame looks like: 


<table>
  <tr>
   <td><code>pre_word_pause</code>
   </td>
   <td>← duration of pre-word pause in seconds 
   </td>
  </tr>
  <tr>
   <td><code>no_syllables</code>
   </td>
   <td>← number of syllables 
   </td>
  </tr>
  <tr>
   <td><code>part_of_speech </code>
   </td>
   <td>← whether the word is noun, verb, adjective or pronoun
   </td>
  </tr>
  <tr>
   <td><code>sentiment_neg</code>
   </td>
   <td>← negative sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_neu</code>
   </td>
   <td>← neutral sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_pos</code>
   </td>
   <td>← positive sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_overall</code>
   </td>
   <td>← overall sentiment of speech
   </td>
  </tr>
</table>



### 4.2 – phrases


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
   <td>summary of speech characteristics from inputted json file (phrase-level)
   </td>
  </tr>
</table>


What a transpose of the data frame looks like: 


<table>
  <tr>
   <td><code>pre_phrase_pause</code>
   </td>
   <td>← duration of pre-phrase pause in seconds 
   </td>
  </tr>
  <tr>
   <td><code>phrase_length_minutes</code>
   </td>
   <td>← total time of phrase
   </td>
  </tr>
  <tr>
   <td><code>phrase_length_words</code>
   </td>
   <td>← total words spoken
   </td>
  </tr>
  <tr>
   <td><code>words_per_min</code>
   </td>
   <td>← rate of speech in words per minute
   </td>
  </tr>
  <tr>
   <td><code>syllables_per_min</code>
   </td>
   <td>← articulation rate i.e. syllables per minute
   </td>
  </tr>
  <tr>
   <td><code>pauses_per_min</code>
   </td>
   <td>← pause rate i.e. number of pauses per minute
   </td>
  </tr>
  <tr>
   <td><code>pause_variability</code>
   </td>
   <td>← pause variability in seconds
   </td>
  </tr>
  <tr>
   <td><code>mean_pause_length</code>
   </td>
   <td>← mean pause time between words in seconds
   </td>
  </tr>
  <tr>
   <td><code>speech_percentage</code>
   </td>
   <td>← speech percentage i.e., time spoken over total time 
   </td>
  </tr>
  <tr>
   <td><code>noun_percentage</code>
   </td>
   <td>← noun percentage
   </td>
  </tr>
  <tr>
   <td><code>verb_percentage</code>
   </td>
   <td>← verb percentage
   </td>
  </tr>
  <tr>
   <td><code>adj_percentage</code>
   </td>
   <td>← adjective percentage
   </td>
  </tr>
  <tr>
   <td><code>pronoun_percentage</code>
   </td>
   <td>← pronoun percentage
   </td>
  </tr>
  <tr>
   <td><code>sentiment_neg</code>
   </td>
   <td>← negative sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_neu</code>
   </td>
   <td>← neutral sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_pos</code>
   </td>
   <td>← positive sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_overall</code>
   </td>
   <td>← overall sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>mattr</code>
   </td>
   <td>← moving average type token ratio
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
   <td>summary of speech characteristics from inputted json file (turn-level), only populated in case of multiple speakers
   </td>
  </tr>
</table>


What a transpose of the data frame looks like: 


<table>
  <tr>
   <td><code>pre_turn_pause</code>
   </td>
   <td>← duration of pre-turn pause in seconds 
   </td>
  </tr>
  <tr>
   <td><code>turn_length_minutes</code>
   </td>
   <td>← total time of turn in minutes
   </td>
  </tr>
  <tr>
   <td><code>turn_length_words</code>
   </td>
   <td>← total words spoken
   </td>
  </tr>
  <tr>
   <td><code>words_per_min</code>
   </td>
   <td>← rate of speech in words per minute
   </td>
  </tr>
  <tr>
   <td><code>syllables_per_min</code>
   </td>
   <td>← articulation rate i.e. syllables per minute
   </td>
  </tr>
  <tr>
   <td><code>pauses_per_min</code>
   </td>
   <td>← pause rate i.e. number of pauses per minute
   </td>
  </tr>
  <tr>
   <td><code>pause_variability</code>
   </td>
   <td>← pause variability in seconds 
   </td>
  </tr>
  <tr>
   <td><code>mean_pause_length</code>
   </td>
   <td>← mean pause time between words in seconds
   </td>
  </tr>
  <tr>
   <td><code>speech_percentage</code>
   </td>
   <td>← speech percentage i.e., time spoken over total time 
   </td>
  </tr>
  <tr>
   <td><code>noun_percentage</code>
   </td>
   <td>← noun percentage
   </td>
  </tr>
  <tr>
   <td><code>verb_percentage</code>
   </td>
   <td>← verb percentage
   </td>
  </tr>
  <tr>
   <td><code>adj_percentage</code>
   </td>
   <td>← adjective percentage
   </td>
  </tr>
  <tr>
   <td><code>pronoun_percentage</code>
   </td>
   <td>← pronoun percentage
   </td>
  </tr>
  <tr>
   <td><code>sentiment_pos</code>
   </td>
   <td>← positive sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_neg</code>
   </td>
   <td>← negative sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_neu</code>
   </td>
   <td>← neutral sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_overall</code>
   </td>
   <td>← overall sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>mattr</code>
   </td>
   <td>← moving average type token ratio
   </td>
  </tr>
  <tr>
   <td><code>interrupt_flag</code>
   </td>
   <td>← Flag for negative pre-turn pause, i.e. interrupt (interrupt_flag)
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
   <td>summary of speech characteristics from inputted json file (file-level)
   </td>
  </tr>
</table>


What a transpose of the data frame looks like: 


<table>
  <tr>
   <td><code>speech_length_minutes</code>
   </td>
   <td>← total length of speech in minutes
   </td>
  </tr>
  <tr>
   <td><code>speech_length_words</code>
   </td>
   <td>← total words spoken
   </td>
  </tr>
  <tr>
   <td><code>words_per_min</code>
   </td>
   <td>← rate of speech in words per minute
   </td>
  </tr>
  <tr>
   <td><code>syllables_per_min</code>
   </td>
   <td>← articulation rate i.e. syllables per minute
   </td>
  </tr>
  <tr>
   <td><code>pauses_per_min</code>
   </td>
   <td>← pauses per minute
   </td>
  </tr>
  <tr>
   <td><code>word_pause_length_mean</code>
   </td>
   <td>← mean duration of pre-word pauses in seconds 
   </td>
  </tr>
  <tr>
   <td><code>word_pause_variability</code>
   </td>
   <td>← Variability of pre-word pauses in seconds 
   </td>
  </tr>
  <tr>
   <td><code>phrase_pause_length_mean</code>
   </td>
   <td>← mean duration of pre-phrase pauses in seconds 
   </td>
  </tr>
  <tr>
   <td><code>phrase_pause_variability</code>
   </td>
   <td>← Variability of pre-phrase pauses in seconds 
   </td>
  </tr>
  <tr>
   <td><code>speech_percentage</code>
   </td>
   <td>← speech percentage i.e., time spoken over total time  
   </td>
  </tr>
  <tr>
   <td><code>noun_percentage</code>
   </td>
   <td>← noun percentage
   </td>
  </tr>
  <tr>
   <td><code>verb_percentage</code>
   </td>
   <td>← verb percentage
   </td>
  </tr>
  <tr>
   <td><code>adj_percentage</code>
   </td>
   <td>← adjective percentage
   </td>
  </tr>
  <tr>
   <td><code>pronoun_percentage</code>
   </td>
   <td>← pronoun percentage
   </td>
  </tr>
  <tr>
   <td><code>sentiment_pos</code>
   </td>
   <td>← positive sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_neg</code>
   </td>
   <td>← negative sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_neu</code>
   </td>
   <td>← neutral sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>sentiment_overall</code>
   </td>
   <td>← overall sentiment of speech
   </td>
  </tr>
  <tr>
   <td><code>mattr</code>
   </td>
   <td>← moving average type token ratio
   </td>
  </tr>
  <tr>
   <td><code>num_turns</code>
   </td>
   <td>← total number of turns
   </td>
  </tr>
  <tr>
   <td><code>mean_turn_length_minutes</code>
   </td>
   <td>← mean length of turns in minutes
   </td>
  </tr>
  <tr>
   <td><code>mean_turn_length_words</code>
   </td>
   <td>← mean length of turns in words spoken 
   </td>
  </tr>
  <tr>
   <td><code>turn_pause_length_mean</code>
   </td>
   <td>← mean pause time before each turn
   </td>
  </tr>
  <tr>
   <td><code>num_one_word_turns</code>
   </td>
   <td>← number of one-word turns 
   </td>
  </tr>
  <tr>
   <td><code>num_interrupts</code>
   </td>
   <td>← number of interrupts, i.e. negative pre-turn pauses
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

