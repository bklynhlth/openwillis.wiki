<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.812 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Wed Jun 14 2023 13:38:06 GMT-0700 (PDT)
* Source doc: Speech characteristics v1.1 methods 
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>June 13, 2023
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>OpenWillis v1.2
   </td>
  </tr>
  <tr>
   <td>Researcher / Developer
   </td>
   <td>Vijay Yadav, Georgios Efstathiadis
   </td>
  </tr>
</table>



---


### 1 – Use


```
import openwillis as ow

word_labels, summary = ow.speech_characteristics(json_conf = 'json', language = 'en-us', speaker_label = 'speaker0')
```



---


### 2 – Methods

Quantifying speech characteristics using the JSON output from the speech transcription function. 

In the case the cloud-based speech transcription was used to acquire the transcript with speaker labels from two speakers in the audio file, the user can use optional argument _speaker_label_. By doing so, they can filter the speech characteristics that are calculated by this function to only that speaker.

Some characteristics are language-independent. For those:



* The utterance start and end times are used to calculate a set of timing variables. These are saved in the **summary** output.
    * Number of pauses per minute (pause_rate)
    * Mean pause duration (pause_meandur)
    * Silence-to-speech ratio (silence_ratio)
    * Rate of speech in words per minute (rate_of_speech)

Other characteristics can currently only be calculated in English.



* The [NLTK](https://github.com/nltk/nltk) library is used to add labels for each word i.e. specify whether it is a pronoun, verb, adjective, or noun. This information is stored in the **word_labels** output. This information is compiled in the **summary** output:
    * Noun rate (noun_rate)
    * Verb rate (verb_rate)
    * Adjective rate (adj_rate)
    * Pronoun rate (pronoun_rate)
* The [vaderSentiment](https://github.com/cjhutto/vaderSentiment) library is used to apply a pretrained model to predict emotional valence of speech. Four variables are saved in the **summary** output directly:
    * Degree of positive valence (sentiment_pos), ranging from 0-1
    * Degree of negative valence (sentiment_neg), ranging from 0-1
    * Degree of neutral valence (sentiment_neu), ranging from 0-1
    * Degree of overall valence (sentiment_overall), ranging from 0-1
* Finally, the L[exicalRichness](https://github.com/LSYS/LexicalRichness) library is used to calculate [moving average type token ratio (MATTR)](https://www.tandfonline.com/doi/abs/10.1080/09296171003643098), a score of lexical diversity, also saved directly in the summary output.


---


### 3 – Inputs


#### 3.1 – `json_conf`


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



#### 3.2 – `language`


<table>
  <tr>
   <td>Type
   </td>
   <td>str, optional, default = en-us
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>the language for which speech characteristics will be calculated. if the language is english, all shown variables will be calculated. if the language is not english, only language-independent variables will be calculated (e.g., pause characteristics).
   </td>
  </tr>
</table>



#### 3.3 – `speaker_label`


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
   <td>the speaker label from the JSON file for which the speech characteristics are calculated; only applicable for AWS transcripts. in case only speaker separation was done with no identification, this will be either ‘speaker0’ or ‘speaker1’.in case speaker identification was also done by specification of a clinical scale, the labels will be ‘clinician’ or ‘rater’.
   </td>
  </tr>
</table>



---


### 4 – Outputs


#### 4.1 – `word_labels`


<table>
  <tr>
   <td>Type
   </td>
   <td>data type
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>list of words in json along with label, where PRP* labels refer to pronouns, VB* labels refer to verbs, JJ* labels refer to adjectives, and NN labels refer to nouns.
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td>word
   </td>
   <td>label
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



#### 4.2 – `summary`


<table>
  <tr>
   <td>Type
   </td>
   <td>data type
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>summary of speech characteristics from inputted json file
   </td>
  </tr>
</table>


What a transpose of the data frame looks like: 


<table>
  <tr>
   <td>tot_words
   </td>
   <td>← total words spoken
   </td>
  </tr>
  <tr>
   <td>verb_rate
   </td>
   <td>← verb rate
   </td>
  </tr>
  <tr>
   <td>adj_rate
   </td>
   <td>← adjective rate
   </td>
  </tr>
  <tr>
   <td>pronoun_rate
   </td>
   <td>← pronoun rate
   </td>
  </tr>
  <tr>
   <td>noun_rate
   </td>
   <td>← noun rate
   </td>
  </tr>
  <tr>
   <td>sentiment_neg
   </td>
   <td>← negative sentiment of speech
   </td>
  </tr>
  <tr>
   <td>sentiment_neu
   </td>
   <td>← neutral sentiment of speech
   </td>
  </tr>
  <tr>
   <td>sentiment_pos
   </td>
   <td>← positive sentiment of speech
   </td>
  </tr>
  <tr>
   <td>sentiment_overall
   </td>
   <td>← overall sentiment of speech
   </td>
  </tr>
  <tr>
   <td>mattr
   </td>
   <td>← moving average type token ratio
   </td>
  </tr>
  <tr>
   <td>rate_of_speech
   </td>
   <td>← rate of speech in words per minute
   </td>
  </tr>
  <tr>
   <td>pause_rate
   </td>
   <td>← pause rate i.e. number of pauses per minute
   </td>
  </tr>
  <tr>
   <td>pause_meandur
   </td>
   <td>← mean duration of pauses in seconds
   </td>
  </tr>
  <tr>
   <td>silence_ratio
   </td>
   <td>← silence percentage 
   </td>
  </tr>
</table>



---


### 5 – Example use


```
import openwillis as ow

word_labels, summary = ow.speech_characteristics(json_conf = json_config, language = 'en-us', speaker_label = 'speaker0')
```



```
word_labels
```



<table>
  <tr>
   <td>word
   </td>
   <td>label
   </td>
  </tr>
  <tr>
   <td>When
   </td>
   <td>WRB
   </td>
  </tr>
  <tr>
   <td>would
   </td>
   <td>MD
   </td>
  </tr>
  <tr>
   <td>you
   </td>
   <td>Pronoun
   </td>
  </tr>
  <tr>
   <td>say
   </td>
   <td>Verb
   </td>
  </tr>
  <tr>
   <td>…
   </td>
   <td>…
   </td>
  </tr>
</table>



```
summary
```



<table>
  <tr>
   <td>tot_words
   </td>
   <td>verb_rate
   </td>
   <td>adj_rate
   </td>
   <td>pronoun_rate
   </td>
   <td>noun_rate
   </td>
   <td>sentiment_neg
   </td>
   <td>sentiment_neu
   </td>
   <td>sentiment_pos
   </td>
   <td>sentiment_overall
   </td>
   <td>mattr
   </td>
   <td>rate_of_speech
   </td>
   <td>pause_rate
   </td>
   <td>pause_meandur
   </td>
   <td>silence_ratio
   </td>
  </tr>
  <tr>
   <td>138
   </td>
   <td>0.195652
   </td>
   <td>0.065217
   </td>
   <td>0.137681
   </td>
   <td>0.115942
   </td>
   <td>0.26
   </td>
   <td>0.675
   </td>
   <td>0.065
   </td>
   <td>-0.9877
   </td>
   <td>0.045369
   </td>
   <td>212.880833
   </td>
   <td>186.656383
   </td>
   <td>0.021446
   </td>
   <td>0.071488
   </td>
  </tr>
</table>



---


### 6 – Dependencies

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

