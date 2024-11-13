<table>
  <tr>
   <td>Date completed
   </td>
   <td>Sep 20, 2024
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>OpenWillis v2.3
   </td>
  </tr>
  <tr>
   <td>Researcher / Developer
   </td>
   <td>Georgios Efstathiadis, Vijay Yadav, Michelle Worthington
   </td>
  </tr>
</table>



---


## 1 – Syntax


```
import openwillis as ow

words, turns, summary = ow.speech_characteristics(json_conf = '', language = '', speaker_label = '', min_turn_length = '', min_coherence_turn_length = '', option = 'coherence')
```



---


## 2 – Methods

This function measures speech characteristics from a transcript of an individual’s speech. The transcript inputted is the JSON output from any OpenWillis speech transcription function (Vosk, Whisper, or AWS).

By default, the function assumes the transcript contains speech in English and all measures listed below will be populated. If the transcript is not in English, the user must specify the language argument as something other than English and only language-independent measures will be populated.

By default, the function also assumes the transcript contains speech from one speaker and all measures below are calculated from the entire transcript. Per-turn measures are not populated in this case.

In the case of multiple speakers labeled in the transcript, the user must define which speaker they want to quantify speech characteristics from using the `speaker_label` argument. All measures calculated will be only for that speaker. When a speaker is specified, per-turn measures are indeed calculated.

The user may wish to calculate per-turn measures only on turns meeting a minimum length requirement to focus on more substantive speech samples (for example, to avoid including one-word responses such as “yes” or “OK”). To do so, they may specify the minimum number of words a turn must have using `min_turn_length`. If `'coherence'` measures are also calculated, then the user can also specify whether they want to apply a minimum number of words filter for calculating the coherence measures only, using `min_coherence_turn_length`. By default this is set to 5, since most of these measures are only relevant when calculated on larger text segments.

The option parameter can be set to `'simple'`, where it calculates most of the measures here which are computationally inexpensive. It can also be set to `'coherence'`(default value) which will also calculate the higher order linguistic variables related to speech coherence.


### 2.1 – Per-word measures

The function’s first output is a `words` dataframe, which contains a row for each word and measures specific to that word. This includes:



* Pause time before the word in seconds (`pre_word_pause`) \
Individual word timestamps in the input JSON are used to calculate pause lengths before each word. To avoid measurement of potentially long silences prior to the start of speech in an audio file, the `pre_word_pause` for the *first* word in every file is set to `NaN`. To distinguish `pre_word_pause` from `pre_turn_pause` as defined later in this document, `pre_word_pause` for the first word in each turn is also set to `NaN`.
* Number of syllables, identified using [NLTK](https://github.com/nltk/nltk)’s SyllableTokenizer (`num_syllables`). This is an English-only measure.
* Part of speech associated with the word, identified using [NLTK](https://github.com/nltk/nltk), as specified in the `part_of_speech` column (Andreasen & Pfohl, 1976; Tang et al., 2021); these are English only measures:
    * `noun `
    * `verb`
    * `adjective`
    * `pronoun`
    * `adverb`
    * `determiner`
* Flag to identify whether the word is a first-person singular pronoun, i.e.  'I,' 'me,' 'my,' or 'mine’ (Andreasen & Pfohl, 1976; Tang et al., 2021). This is an English-only measure. (`first_person`)
* Tense of verbs identified using [NLTK](https://github.com/nltk/nltk), i.e. whether the verb is in the past or present tense. This is an English-only measure. (`verb_tense`)
* Speech coherence measures are also calculated at the word level (*These measures are only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)*):
    * LLM measure of word coherence, indicating semantic similarity of each word to the immediately preceding word (Parola et al., 2023). (`word_coherence`)
    * LLM measure of word coherence (5-word window), indicating semantic similarity of each word in 5-words window (Parola et al., 2023). (`word_coherence_5`)
    * LLM measure of word coherence (10-word window), indicating semantic similarity of each word in 10-words window (Parola et al., 2023). (`word_coherence_10`)
    * LLM measure of word-to-word variability at k inter-word distances (for k from 2 to 10), indicating semantic similarity between each word and the next following word at k inter-word distance (Parola et al., 2023). (`word_coherence_variability_k` for k from 2 to 10)


### 2.2 – Per-turn measures

When a `speaker_label` is specified, per-turn measures will be populated.

A turn is defined as a segment of speech by one speaker, i.e., everything that individual says before a different speaker starts speaking. The turn-level output contains a row for each turn over the course of the file. Note phrase related measures work for other languages, but are better suited for English. Per-turn measures include:



* Pause time before the turn in seconds (`pre_turn_pause`) \
In case the first turn for the speaker is also the first turn in the audio file, this is set to NaN to correct for any potential delays between the start of the recording and the first detection of speech.
* Total length of the turn in minutes (`turn_length_minutes`) \
This is the time between the beginning of the first word in the turn to the end of the last word in the turn, meaning it considers both words spoken and the pauses between those words.
* Total number of words in the turn (`turn_length_words`) \
This is simply a count of the number of words detected in the turn.
* Rate of speech in words per minute (`words_per_min`) \
This is calculated by simply dividing `turn_length_words` by `turn_length_minutes` . 
* Articulation rate, i.e., syllables per minute (`syllables_per_min`) \
This is calculated by summing `num_syllables` from the per-word measures and dividing the sum by `turn_length_minutes`. This is an English-only measure.
* Speech percentage i.e., time spoken over total time (`speech_percentage`) \
This is the sum of time taken to speak every word in the turn divided by `turn_length_minutes` to quantify how much of the turn was spent speaking versus in the silences between words.
* Mean pause time between words in seconds (`mean_pause_length`) \
This is the mean of all the `pre_word_pause` measurements for all words in the turn.
* Pause variability in seconds (`pause_variability`) \
This is the variance of all the `pre_word_pause` measurements for all words in the turn
* Emotional valence associated with the turn, calculated using [vaderSentiment](https://github.com/cjhutto/vaderSentiment):  \
To use these measures, we recommend that the `min_turn_length` argument be set to at least 5 words. These are English-only measures.
    * Degree of positive valence ranging from 0-1 (`sentiment_pos`)
    * Degree of negative valence ranging from 0-1 (`sentiment_neg`)
    * Degree of neutral valence ranging from 0-1 (`sentiment_neu`)
    * Degree of overall valence ranging from 0-1 (`sentiment_overall`)
* Lexical diversity as measured by the moving average type token ratio (MATTR) score with different window sizes (`mattr_5`, `mattr_10`, `mattr_25`, `mattr_50`, `mattr_100`) \
This is calculated by first lemmatizing words with `nltk`. To use this measure, we recommend that the `min_turn_length` argument be set to at least 5 words. This is an English-only measure.
* First-person singular pronouns percentage, measured as the percentage of pronouns in the utterance that are first-person singular pronouns (`first_person_percentage`)
* First-person singular pronouns percentage x sentiment separated, measuring the interaction between the speech’s sentiment and the use of first person pronounce split into two variables (Dikaios et al., 2023)
    * Positive measured as `(100-first_person_percentage)*sentiment_pos`.(`first_person_sentiment_positive`)
    * Negative measured as `first_person_percentage*sentiment_neg`. (`first_person_sentiment_negative`)
* Repeated words percentage, measured as the percentage of words in the utterance that are repeated (Stasak et al., 2019). (`word_repeat_percentage`) \
This is calculated by using a sliding window of 10 words to adjust for utterance length
* Repeated phrase percentage, measured as the percentage of phrases in the utterance that are repeated (Stasak et al., 2019). (`phrase_repeat_percentage`) \
This is calculated by using a sliding window of 3 phrases to adjust for utterance length
* Speech coherence measures calculated at the turn level:
    * LLM measure of sentence tangentiality, measured as the average semantic similarity of each phrase in the turn to the previous phrase in the turn (Tang et al., 2021; He et al., 2024; Elvevåg et al., 2007; Parola et al., 2023). (`first_order_sentence_tangeniality`)

        This measure aims to answer the question: How much sense do consecutive sentences make? Do they veer off-topic, failing to address the original point or question?


        *This measure is only calculated if language is in [this list](https://www.sbert.net/docs/pretrained_models.html#:~:text=We%20used%20the%20following%2050%2B%20languages%3A%20ar%2C%20bg%2C%20ca%2C%20cs%2C%20da%2C%20de%2C%20el%2C%20en%2C%20es%2C%20et%2C%20fa%2C%20fi%2C%20fr%2C%20fr%2Dca%2C%20gl%2C%20gu%2C%20he%2C%20hi%2C%20hr%2C%20hu%2C%20hy%2C%20id%2C%20it%2C%20ja%2C%20ka%2C%20ko%2C%20ku%2C%20lt%2C%20lv%2C%20mk%2C%20mn%2C%20mr%2C%20ms%2C%20my%2C%20nb%2C%20nl%2C%20pl%2C%20pt%2C%20pt%2Dbr%2C%20ro%2C%20ru%2C%20sk%2C%20sl%2C%20sq%2C%20sr%2C%20sv%2C%20th%2C%20tr%2C%20uk%2C%20ur%2C%20vi%2C%20zh%2Dcn%2C%20zh%2Dtw.)*

    *  LLM measure of second-order sentence tangentiality, same as above, but instead of consecutive sentences we look at sentences that are separated from one sentence in the middle (Parola et al., 2023). (`second_order_sentence_tangeniality`)

        *This measure is only calculated if language is in [this list](https://www.sbert.net/docs/pretrained_models.html#:~:text=We%20used%20the%20following%2050%2B%20languages%3A%20ar%2C%20bg%2C%20ca%2C%20cs%2C%20da%2C%20de%2C%20el%2C%20en%2C%20es%2C%20et%2C%20fa%2C%20fi%2C%20fr%2C%20fr%2Dca%2C%20gl%2C%20gu%2C%20he%2C%20hi%2C%20hr%2C%20hu%2C%20hy%2C%20id%2C%20it%2C%20ja%2C%20ka%2C%20ko%2C%20ku%2C%20lt%2C%20lv%2C%20mk%2C%20mn%2C%20mr%2C%20ms%2C%20my%2C%20nb%2C%20nl%2C%20pl%2C%20pt%2C%20pt%2Dbr%2C%20ro%2C%20ru%2C%20sk%2C%20sl%2C%20sq%2C%20sr%2C%20sv%2C%20th%2C%20tr%2C%20uk%2C%20ur%2C%20vi%2C%20zh%2Dcn%2C%20zh%2Dtw.)*

    * LLM measure of response to the other speaker similarity, measured as the semantic similarity of current turn to previous turn of the other speaker (Tang et al., 2021). (`turn_to_turn_tangeniality`)

        This measure makes more sense in a clinical interview context where the analysis is being run on the participant and aims to answer the question: How much sense does an answer to a question of the interviewer make? \
*This measure is only calculated if language is in [this list](https://www.sbert.net/docs/pretrained_models.html#:~:text=We%20used%20the%20following%2050%2B%20languages%3A%20ar%2C%20bg%2C%20ca%2C%20cs%2C%20da%2C%20de%2C%20el%2C%20en%2C%20es%2C%20et%2C%20fa%2C%20fi%2C%20fr%2C%20fr%2Dca%2C%20gl%2C%20gu%2C%20he%2C%20hi%2C%20hr%2C%20hu%2C%20hy%2C%20id%2C%20it%2C%20ja%2C%20ka%2C%20ko%2C%20ku%2C%20lt%2C%20lv%2C%20mk%2C%20mn%2C%20mr%2C%20ms%2C%20my%2C%20nb%2C%20nl%2C%20pl%2C%20pt%2C%20pt%2Dbr%2C%20ro%2C%20ru%2C%20sk%2C%20sl%2C%20sq%2C%20sr%2C%20sv%2C%20th%2C%20tr%2C%20uk%2C%20ur%2C%20vi%2C%20zh%2Dcn%2C%20zh%2Dtw.)*

    * LLM measure of [semantic perplexity](https://www.sciencedirect.com/science/article/pii/S0165178124000398#eqn0002), measured as the pseudo-perplexity of the turn and indicating how predictable the turn is (Parola et al., 2023). The exact mathematical formula used to calculate this measure is

        

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: equation: use MathJax/LaTeX if your publishing platform supports it. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

, where 

<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: equation: use MathJax/LaTeX if your publishing platform supports it. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

 is the tokenized turn and 

<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: equation: use MathJax/LaTeX if your publishing platform supports it. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

 is the language model probability model used (BERT). (`semantic_perplexity`) \
*This measure is only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)*

    * LLM measure of [semantic perplexity](https://www.sciencedirect.com/science/article/pii/S0165178124000398#eqn0002) using a window of 5 words. (`semantic_perplexity_5`) \
*This measure is only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)* \

    * LLM measure of [semantic perplexity](https://www.sciencedirect.com/science/article/pii/S0165178124000398#eqn0002) using a window of 11 words. (`semantic_perplexity_11`) \
*This measure is only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)* \

    * LLM measure of [semantic perplexity](https://www.sciencedirect.com/science/article/pii/S0165178124000398#eqn0002) using a window of 15 words. (`semantic_perplexity_15`) \
*This measure is only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)*
* Flag for pre-turn pauses that are zero or negative, i.e. interruptions (`interrupt_flag`) \
This is set to `True` if pre-turn pause is negative or zero (indicative of an interruption) and otherwise, it is set to `False`. This variable is used in the `summary` output to calculate `num_interrupts`.


### 2.3 – Summary

The `summary` dataframe compiles file-level information. In the case of a single speaker, these measures are calculated by compiling information from the per-word measures output. In the case of multiple speakers, these are calculated by compiling information from the per-turn measures output. Note phrase related measures work for other languages, but are better suited for English.



* File length (`file_length`) \
This is the total length of the audio file in minutes
* Total length of speech in minutes (`speech_length_minutes`) \
*Single speaker: time from the beginning of the first word to the end of the last word \
Multiple speakers: sum of <code>turn_length_minutes</code> across all turns</em>
* Total number of words spoken (<code>speech_length_words</code>) across the whole file \
<em>Single speaker: total count of words in the file \
Multiple speakers: sum of <code>turn_length_words</code> across all turns</em>
* Rate of speech in words per minute (<code>words_per_min</code>) across the whole file \
<code>speech_length_words</code> / <code>speech_length_minutes</code>
* Articulation rate i.e. syllables per minute (<code>syllables_per_min</code>) across the whole file \
<em>Single speaker: <code>num_syllables</code> from all words / <code>speech_length_minutes \
</code>Multiple speakers: <code>num_syllables</code> from filtered turns / <code>speech_length_minutes</code></em>
* Speech percentage i.e., time spoken over total time (<code>speech_percentage</code>) \
<code>speech_length_minutes</code> / <code>file_length</code>
* Mean pause time between words in seconds (<code>mean_pause_length</code>) \
Mean of <code>pre_word_pause</code> across all words in file
* Pause variability in seconds (<code>mean_pause_variability</code>) \
Variability of <code>pre_word_pause</code> across all words in file
* Emotional valence associated with the turn, calculated using [vaderSentiment](https://github.com/cjhutto/vaderSentiment) \
Calculated on a string of the entire transcript \
To use these measures, we recommend that the <code>min_turn_length</code> argument be set to at least 5 words. These are English-only measures.
    * Degree of positive valence ranging from 0-1 (<code>sentiment_pos</code>)
    * Degree of negative valence ranging from 0-1 (<code>sentiment_neg</code>)
    * Degree of neutral valence ranging from 0-1 (<code>sentiment_neu</code>)
    * Degree of overall valence ranging from 0-1 (<code>sentiment_overall</code>)
* Lexical diversity as measured by the moving average type token ratio (MATTR) score with different window sizes (<code>mattr_5, mattr_10, mattr_25, mattr_50, mattr_100</code>) \
Calculated on a string of the entire transcript \
This is an English-only measure.
* First-person singular pronouns percentage, measured as the percentage of pronouns in the speech that are first-person singular pronouns (<code>first_person_percentage</code>)

    Calculated on a string of the entire transcript

* First-person singular pronouns percentage x sentiment separated, measuring the interaction between the speech’s sentiment and the use of first person pronounce split into two variables (Dikaios et al., 2023)
    * Positive measured as `(100-first_person_percentage)*sentiment_pos`.(`first_person_sentiment_positive`)
    * Negative measured as `first_person_percentage*sentiment_neg`. (`first_person_sentiment_negative`)
    * Overall measured as mixed average of other two measures (i.e. `first_person_sentiment_positive` if a turn is positive or `first_person_sentiment_negative` if turn is negative averaged across turns if multiple speakers or across entire text) (`first_person_sentiment_overall`)

    *Single speaker: calculated using summary measures*


    *Multiple speakers: averaged measure across turns (more meaningful when multiple utterances/turns)*

* Repeated words percentage, measured as the percentage of words in the speech that are repeated. (`word_repeat_percentage`)

    *Single speaker: calculated using full text*


    *Multiple speakers: averaged measure across turns*

* Repeated phrase percentage, measured as the percentage of phrases in the speech that are repeated. (`phrase_repeat_percentage`)

    *Single speaker: calculated using full text*


    *Multiple speakers: averaged measure across turns*

* Means and variances of speech coherence measures calculated at the word level (*These measures are only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)*):
    * LLM measure of word coherence, indicating semantic similarity of each word to the immediately preceding word. (`word_coherence_mean` and `word_coherence_var`)
    * LLM measure of word coherence (5-word window), indicating semantic similarity of each word in 5-words window. (`word_coherence_5_mean` and `word_coherence_5_var`)
    * LLM measure of word coherence (10-word window), indicating semantic similarity of each word in 10-words window. (`word_coherence_10_mean` and `word_coherence_10_var`)
    * LLM measure of word-to-word variability at k inter-word distances (for k from 2 to 10), indicating semantic similarity between each word and the next following word at k inter-word distance. (`word_coherence_variability_k_mean` and `word_coherence_variability_k_var` for k from 2 to 10)

In addition to the variables above, files with multiple speakers and identified turns will also have the following variables populated:



* Number of turns that met the minimum length threshold (`num_turns`)
* Number of one-word turns (`num_one_word_turns`)  \
**variable not interpretable when min turn length is larger than 1*
* Mean length of turns in minutes (`mean_turn_length_minutes`)
* Mean length of turns in words spoken (`mean_turn_length_words`)
* Mean pause time before each turn (`mean_pre_turn_pause`)
* Speaker percentage (`speaker_percentage`) \
This is the percentage of the entire file that contained speech from this speaker rather than other speakers. It is calculated by dividing `speech_length_minutes` from the `summary` output by `file_length`. \
**variable not interpretable when min turn length is larger than 1*
* Means and variances of speech coherence measures calculated at the turn level:
    * LLM measure of sentence tangentiality, measured as the average semantic similarity of each phrase in the turn to the previous phrase in the turn. (`first_order_sentence_tangeniality_mean` and `first_order_sentence_tangeniality_var`)

        This measure aims to answer the question: How much sense do consecutive sentences make? Do they veer off-topic, failing to address the original point or question? \
*This measure is only calculated if language is in [this list](https://www.sbert.net/docs/pretrained_models.html#:~:text=We%20used%20the%20following%2050%2B%20languages%3A%20ar%2C%20bg%2C%20ca%2C%20cs%2C%20da%2C%20de%2C%20el%2C%20en%2C%20es%2C%20et%2C%20fa%2C%20fi%2C%20fr%2C%20fr%2Dca%2C%20gl%2C%20gu%2C%20he%2C%20hi%2C%20hr%2C%20hu%2C%20hy%2C%20id%2C%20it%2C%20ja%2C%20ka%2C%20ko%2C%20ku%2C%20lt%2C%20lv%2C%20mk%2C%20mn%2C%20mr%2C%20ms%2C%20my%2C%20nb%2C%20nl%2C%20pl%2C%20pt%2C%20pt%2Dbr%2C%20ro%2C%20ru%2C%20sk%2C%20sl%2C%20sq%2C%20sr%2C%20sv%2C%20th%2C%20tr%2C%20uk%2C%20ur%2C%20vi%2C%20zh%2Dcn%2C%20zh%2Dtw.)*

    *  LLM measure of second-order sentence tangentiality, same as above, but instead of consecutive sentences we look at sentences that are separated from one sentence in the middle. (`second_order_sentence_tangeniality_mean` and `second_order_sentence_tangeniality_var`) \
*This measure is only calculated if language is in [this list](https://www.sbert.net/docs/pretrained_models.html#:~:text=We%20used%20the%20following%2050%2B%20languages%3A%20ar%2C%20bg%2C%20ca%2C%20cs%2C%20da%2C%20de%2C%20el%2C%20en%2C%20es%2C%20et%2C%20fa%2C%20fi%2C%20fr%2C%20fr%2Dca%2C%20gl%2C%20gu%2C%20he%2C%20hi%2C%20hr%2C%20hu%2C%20hy%2C%20id%2C%20it%2C%20ja%2C%20ka%2C%20ko%2C%20ku%2C%20lt%2C%20lv%2C%20mk%2C%20mn%2C%20mr%2C%20ms%2C%20my%2C%20nb%2C%20nl%2C%20pl%2C%20pt%2C%20pt%2Dbr%2C%20ro%2C%20ru%2C%20sk%2C%20sl%2C%20sq%2C%20sr%2C%20sv%2C%20th%2C%20tr%2C%20uk%2C%20ur%2C%20vi%2C%20zh%2Dcn%2C%20zh%2Dtw.)*
    * LLM measure of response to the other speaker similarity, measured as the semantic similarity of current turn to previous turn of the other speaker. (`turn_to_turn_tangeniality_mean` and `turn_to_turn_tangeniality_var`)

        This measure makes more sense in a clinical interview context where the analysis is being run on the participant and aims to answer the question: How much sense does an answer to a question of the interviewer make? \
*This measure is only calculated if language is in [this list](https://www.sbert.net/docs/pretrained_models.html#:~:text=We%20used%20the%20following%2050%2B%20languages%3A%20ar%2C%20bg%2C%20ca%2C%20cs%2C%20da%2C%20de%2C%20el%2C%20en%2C%20es%2C%20et%2C%20fa%2C%20fi%2C%20fr%2C%20fr%2Dca%2C%20gl%2C%20gu%2C%20he%2C%20hi%2C%20hr%2C%20hu%2C%20hy%2C%20id%2C%20it%2C%20ja%2C%20ka%2C%20ko%2C%20ku%2C%20lt%2C%20lv%2C%20mk%2C%20mn%2C%20mr%2C%20ms%2C%20my%2C%20nb%2C%20nl%2C%20pl%2C%20pt%2C%20pt%2Dbr%2C%20ro%2C%20ru%2C%20sk%2C%20sl%2C%20sq%2C%20sr%2C%20sv%2C%20th%2C%20tr%2C%20uk%2C%20ur%2C%20vi%2C%20zh%2Dcn%2C%20zh%2Dtw.)*

    * LLM measure of [semantic perplexity](https://www.sciencedirect.com/science/article/pii/S0165178124000398#eqn0002), measured as the pseudo-perplexity of the turn and indicating how predictable the turn is. The exact mathematical formula used to calculate this measure is

        

<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: equation: use MathJax/LaTeX if your publishing platform supports it. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

, where 

<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: equation: use MathJax/LaTeX if your publishing platform supports it. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

 is the tokenized turn and 

<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: equation: use MathJax/LaTeX if your publishing platform supports it. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

 is the language model probability model used (BERT). (`semantic_perplexity_mean` and `semantic_perplexity_var`)


        *This measure is only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans) \
*

    * LLM measure of [semantic perplexity](https://www.sciencedirect.com/science/article/pii/S0165178124000398#eqn0002), but using a window of 5 words. (`semantic_perplexity_5_mean` and `semantic_perplexity_5_var`) \
*This measure is only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)* \

    * LLM measure of [semantic perplexity](https://www.sciencedirect.com/science/article/pii/S0165178124000398#eqn0002), but using a window of 11 words. (`semantic_perplexity_11_mean` and `semantic_perplexity_11_var`) \
*This measure is only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)* \

    * LLM measure of [semantic perplexity](https://www.sciencedirect.com/science/article/pii/S0165178124000398#eqn0002), but using a window of 15 words. (`semantic_perplexity_15_mean` and `semantic_perplexity_15_var`) \
*This measure is only calculated if language is in [this list](https://github.com/google-research/bert/blob/master/multilingual.md#:~:text=stripping%20accent%20markers.-,List%20of%20Languages,because%20they%20are%20the%20top%20100%20languages%20with%20the%20largest%20Wikipedias%3A,-Afrikaans)*
* LLM measure of response to the other speaker similarity slope, calculated as the slope of the `turn_to_turn_tangeniality` measure on the duration of the interview (`turn_to_turn_tangeniality_slope`)

    Aims to answer the question: Does the response to interviewer similarity degrade over time? \
*This measure is only calculated if language is in [this list](https://www.sbert.net/docs/pretrained_models.html#:~:text=We%20used%20the%20following%2050%2B%20languages%3A%20ar%2C%20bg%2C%20ca%2C%20cs%2C%20da%2C%20de%2C%20el%2C%20en%2C%20es%2C%20et%2C%20fa%2C%20fi%2C%20fr%2C%20fr%2Dca%2C%20gl%2C%20gu%2C%20he%2C%20hi%2C%20hr%2C%20hu%2C%20hy%2C%20id%2C%20it%2C%20ja%2C%20ka%2C%20ko%2C%20ku%2C%20lt%2C%20lv%2C%20mk%2C%20mn%2C%20mr%2C%20ms%2C%20my%2C%20nb%2C%20nl%2C%20pl%2C%20pt%2C%20pt%2Dbr%2C%20ro%2C%20ru%2C%20sk%2C%20sl%2C%20sq%2C%20sr%2C%20sv%2C%20th%2C%20tr%2C%20uk%2C%20ur%2C%20vi%2C%20zh%2Dcn%2C%20zh%2Dtw.)*

* Number of interruptions, i.e. negative pre-turn pauses (`num_interrupts`); the sum of interrupt flags from the `turns `summary.


---


## 3 – Inputs


### 3.1 – `json_conf`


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



### 3.5 – `min_coherence_turn_length`


<table>
  <tr>
   <td>Type
   </td>
   <td>Integer, optional, default = 5
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The minimum length in words a turn needs to be for coherence measures to be calculated
   </td>
  </tr>
</table>



### 3.6 – `option`


<table>
  <tr>
   <td>Type
   </td>
   <td>String, optional, default = ‘coherence’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>String that determines measures calculated; can be ‘simple’ or ‘coherence’
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Option
   </td>
   <td>List of variables calculated
   </td>
  </tr>
  <tr>
   <td>simple
   </td>
   <td>Amount of speech, pause measures, sentiment, lexical richness, part of speech and repetition measures
   </td>
  </tr>
  <tr>
   <td>coherence
   </td>
   <td>Simple measures + speech coherence measures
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



### 4.2 – `turns`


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



### 4.3 – `summary`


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
  <tr>
   <td><a href="https://huggingface.co/docs/transformers/en/index">transformers</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>Library for accessing pre-trained language models. Used for calculation of word coherence measures and semantic perplexity.
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/UKPLab/sentence-transformers">sentence_transformers</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>Library for accessing pre-trained language models for sentences and paragraphs. Used for calculation of sentence and turn tangentiality measures.
   </td>
  </tr>
  <tr>
   <td><a href="https://spacy.io/">spacy</a>
   </td>
   <td>MIT
   </td>
   <td>Natural language processing library used for lemmatizing words in MATTR calculation.
   </td>
  </tr>
</table>



## 6 – References


    Andreasen, N., & Pfohl, B. (1976). Linguistic Analysis of Speech in Affective Disorders. *Archives of General Psychiatry*, *33*(11), 1361. https://doi.org/10.1001/archpsyc.1976.01770110089009


    Dikaios, K., Rempel, S., Dumpala, S. H., Oore, S., Kiefte, M., & Uher, R. (2023). Applications of Speech Analysis in Psychiatry. *Harvard Review of Psychiatry*, *31*(1), 1–13. https://doi.org/10.1097/hrp.0000000000000356


    Elvevåg, B., Foltz, P. W., Weinberger, D. R., & Goldberg, T. E. (2007). Quantifying incoherence in speech: An automated methodology and novel application to schizophrenia. *Schizophrenia Research*, *93*(1–3), 304–316. https://doi.org/10.1016/j.schres.2007.03.001


    He, R., Palominos, C., Zhang, H., Alonso-Sánchez, M. F., Palaniyappan, L., & Hinzen, W. (2024). Navigating the semantic space: unraveling the structure of meaning in psychosis using different computational language models. *Psychiatry Research*, *333*, 115752. https://doi.org/10.1016/j.psychres.2024.115752


    Parola, A., Lin, J. M., Simonsen, A., Bliksted, V., Zhou, Y., Wang, H., Inoue, L., Koelkebeck, K., & Fusaroli, R. (2023). Speech disturbances in schizophrenia: Assessing cross-linguistic generalizability of NLP automated measures of coherence. *Schizophrenia Research*, *259*, 59–70. https://doi.org/10.1016/j.schres.2022.07.002


    Stasak, B., Epps, J., & Goecke, R. (2019). Automatic depression classification based on affective read sentences: Opportunities for text-dependent analysis. *Speech Communication*, *115*, 1–14. https://doi.org/10.1016/j.specom.2019.10.003


    Tang, S. X., Kriz, R., Cho, S., Park, S. J., Harowitz, J., Gur, R. E., Bhati, M. T., Wolf, D. H., Sedoc, J., & Liberman, M. (2021). Natural language processing methods are sensitive to sub-clinical linguistic differences in schizophrenia spectrum disorders. *Npj Schizophrenia*, *7*(1). https://doi.org/10.1038/s41537-021-00154-3