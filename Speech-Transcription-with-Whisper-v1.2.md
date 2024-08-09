<!-----



Conversion time: 1.82 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β36
* Wed May 29 2024 11:36:23 GMT-0700 (PDT)
* Source doc: Speech transcription with Whisper v1.1 methods
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>July 31, 2024
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>OpenWillis v2.2
   </td>
  </tr>
  <tr>
   <td>Researcher / Developer
   </td>
   <td>Vijay Yadav, Anzar Abbas, Georgios Efstathiadis
   </td>
  </tr>
</table>



---


## 1 – Use


```
import openwillis as ow

transcript_json, transcript_text = ow.speech_transcription_whisper(filepath = '', model = '', compute_type = '', batch_size = '', hf_token = '', language = '', min_speakers = '', max_speakers = '', context = '', willisdiarize = '')
```



---


## 2 – Methods

This function transcribes speech into text using [WhisperX](https://github.com/m-bain/whisperX), an open source library built atop [Whisper](https://github.com/openai/whisper#readme), a speech transcription model developed by [OpenAI](https://openai.com/research/whisper). The function allows for offline speech transcription where computational resources are available. It is best suited for researchers transcribing speech on institutional or cloud-based machines, ideally with GPU access.

The function allows for multiple models, `tiny`, `small`, `medium`, `large` `and` `large-v2`. 



* The tiny model, with 39M parameters, is suitable for personal machines and can handle relatively short audio files. 
* The small model, with 244M parameters, offers a balance of performance and file length. 
* The medium model, with 769M parameters, is a step up for processing longer audio files. 
* On the other hand, the large and large-v2 models, with 1550M parameters, demand GPU resources for efficient processing of large recordings. 

Naturally, transcription accuracy will be higher with the larger models. There is also the option to change the default compute type and batch size for the transcription. Refer to the WhisperX [instruction set](https://github.com/m-bain/whisperX#setup-%EF%B8%8F) for further information on the computational resources required.

The user will also need a Hugging Face token to access the underlying models. To acquire a token, they will need to create an account on Hugging Face, accept user conditions for the [segmentation](https://huggingface.co/pyannote/segmentation), [voice activity detection](https://huggingface.co/pyannote/voice-activity-detection), and [diarization](https://huggingface.co/pyannote/speaker-diarization) models, and go to account settings to access their token.

Whisper can support several languages/dialects, namely Afrikaans, Arabic, Armenian, Azerbaijani, Belarusian, Bosnian, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Marathi, Maori, Nepali, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swahili, Swedish, Tagalog, Tamil, Thai, Turkish, Ukrainian, Urdu, Vietnamese, and Welsh. The language codes for each can be found below.

If no language is specified, Whisper will automatically detect the language and process it as such. However, language classification accuracy may vary depending on the language and its similarity to other languages. We recommend always specifying the language, if known.


#### 2.2.1 – Transcription only

In case of a straightforward transcription, the function simply passes the source audio through Whisper.

In `transcript_json`, a word-by-word and phrase-by-phrase transcript is saved as a JSON.

In `transcript_text`, a string of the entire transcript, including punctuation, is saved.


#### 2.2.2 – Transcription + Speaker labeling

When the source audio contains multiple speakers, the function will automatically label each speaker in the output JSON as `speaker0`, `speaker1`, `speaker2`, and so on at both the word and the phrase level.

If the number of speakers in the source audio is known to the user, they may specify `max_speakers = n` to limit the number of speakers that will be labeled. Please note that this is only an upper limit. If the model detects fewer than the expected number of speakers, it will output the JSON as such.

As is to be expected, speaker labeling is not 100% accurate.

For phrases that are labeled as one speaker but contain words labeled for more than one speaker, each word’s speaker label will be reassigned to the phrase-level identification if it does not match the phrase’s speaker label.


#### 2.2.3 – Transcription + Speaker labeling + Speaker identification

If the source audio is a recording of a structured clinical interview, the user may specify the scale being administered using the `context` parameter and the function will automatically identify which of the speakers is the clinician and which of the speakers is the participant.

Then, at the word and phrase level, the speaker label is changed to either `clinician` or `participant`. 

When context is specified, the user must set `speaker_labels = 'True'` and `max_speakers = 2`.

Currently supported contexts are the following clinical scales:



* MADRS, conducted in accordance with SIGMA, for which `context = 'madrs'`.
* PANSS, conducted in accordance with the SCI-PANSS, for which `context = 'panss'`.
* HAM-A, conducted in accordance with Hamilton Anxiety Rating Scale (SIGH-A), for which `context = 'ham-a'`.
* CAPS past week conducted in accordance with DSM-5 (CAPS-5) Past Week Version, for which `context = 'caps-past-week'`.
* CAPS past month conducted in accordance with DSM-5 (CAPS-5) Past Month Version, for which `context = 'caps-past-month'`.
* CAPS DSM IV conducted in accordance with Clinician-Administered PTSD Scale For DSM-IV, for which `context = 'caps-iv'`.
* MINI conducted in accordance with Version 7.0.2 for DSM-5, for which `context = 'mini'`.
* CAINS conducted in accordance with CAINS (v1.0), for which `context = 'cains'`.

Speaker identification is done by comparing the transcribed text with expected rater prompts from the clinical scale. This comparison is done using a pre-trained multilingual [sentence transformer](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) model, which works by mapping different sentences to the pre-trained embedding space, based on their underlying meaning. The embeddings are compared using cosine similarity. The closer the embeddings are in similarity, the more similar they are in meaning. The speaker whose audio more closely matches the expected rater prompts is labeled as the `clinician`, while the other speaker is labeled as the `participant`. This comparison is done in a manner that is agnostic of the language the speech is in.


#### 2.2.4 – Transcription + Speaker labeling + Speaker Diarization Correction (+ Speaker identification)

If `willisdiarize` is set to a HuggingFace model, WillisDiarize v1.0 will also be used to correct speaker labeling across the json transcription output by downloading the model from HuggingFace. In the background it uses an LLM fine-tuned for speaker diarization (methods used to fine-tune that LLM can be found at Efstathiadis et al. 2024).

Options can be found at https://huggingface.co/bklynhlth. To use this function, request model access specifically for the model you are looking to use.

---


## 3 – Inputs


### 3.1 – `filepath`


<table>
  <tr>
   <td>Type
   </td>
   <td>String
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A local path to the file that the user wants to process. Most audio and video file types are supported.
   </td>
  </tr>
</table>



### 3.2 – `model`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; default is <code>tiny</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Name of model the user wants to utilize, with the options being <code>tiny, small, medium, large and large-v2</code>.
   </td>
  </tr>
</table>



### 3.3 – `compute_type`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; default is <code>int16</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The type of computation to be used during transcription. Only if running on CPU, if running on GPU <code>compute_type</code> will be <code>float16</code>.
   </td>
  </tr>
</table>



### 3.4 – `batch_size`


<table>
  <tr>
   <td>Type
   </td>
   <td>Integer; default is <code>16</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The number of audio samples to be processed together in one batch during transcription. Adjusting this can help manage memory usage and processing speed.
   </td>
  </tr>
</table>



### 3.5 – `hf_token`


<table>
  <tr>
   <td>Type
   </td>
   <td>String
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The user’s Hugging Face token as described in the function methods
   </td>
  </tr>
</table>



### 3.6 – `language`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional – if left empty; resorts to auto-detection
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Language of the source audio file
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>english
   </td>
   <td><code>en</code>
   </td>
  </tr>
  <tr>
   <td>chinese
   </td>
   <td><code>zh</code>
   </td>
  </tr>
  <tr>
   <td>german
   </td>
   <td><code>de</code>
   </td>
  </tr>
  <tr>
   <td>spanish
   </td>
   <td><code>es</code>
   </td>
  </tr>
  <tr>
   <td>russian
   </td>
   <td><code>ru</code>
   </td>
  </tr>
  <tr>
   <td>korean
   </td>
   <td><code>ko</code>
   </td>
  </tr>
  <tr>
   <td>french
   </td>
   <td><code>fr</code>
   </td>
  </tr>
  <tr>
   <td>japanese
   </td>
   <td><code>ja</code>
   </td>
  </tr>
  <tr>
   <td>portuguese
   </td>
   <td><code>pt</code>
   </td>
  </tr>
  <tr>
   <td>turkish
   </td>
   <td><code>tr</code>
   </td>
  </tr>
  <tr>
   <td>polish
   </td>
   <td><code>pl</code>
   </td>
  </tr>
  <tr>
   <td>catalan
   </td>
   <td><code>ca</code>
   </td>
  </tr>
  <tr>
   <td>dutch
   </td>
   <td><code>nl</code>
   </td>
  </tr>
  <tr>
   <td>arabic
   </td>
   <td><code>ar</code>
   </td>
  </tr>
  <tr>
   <td>swedish
   </td>
   <td><code>sv</code>
   </td>
  </tr>
  <tr>
   <td>italian
   </td>
   <td><code>it</code>
   </td>
  </tr>
  <tr>
   <td>indonesian
   </td>
   <td><code>id</code>
   </td>
  </tr>
  <tr>
   <td>hindi
   </td>
   <td><code>hi</code>
   </td>
  </tr>
  <tr>
   <td>finnish
   </td>
   <td><code>fi</code>
   </td>
  </tr>
  <tr>
   <td>vietnamese
   </td>
   <td><code>vi</code>
   </td>
  </tr>
  <tr>
   <td>hebrew
   </td>
   <td><code>he</code>
   </td>
  </tr>
  <tr>
   <td>ukrainian
   </td>
   <td><code>uk</code>
   </td>
  </tr>
  <tr>
   <td>greek
   </td>
   <td><code>el</code>
   </td>
  </tr>
  <tr>
   <td>malay
   </td>
   <td><code>ms</code>
   </td>
  </tr>
  <tr>
   <td>czech
   </td>
   <td><code>cs</code>
   </td>
  </tr>
  <tr>
   <td>romanian
   </td>
   <td><code>ro</code>
   </td>
  </tr>
  <tr>
   <td>danish
   </td>
   <td><code>da</code>
   </td>
  </tr>
  <tr>
   <td>hungarian
   </td>
   <td><code>hu</code>
   </td>
  </tr>
  <tr>
   <td>tamil
   </td>
   <td><code>ta</code>
   </td>
  </tr>
  <tr>
   <td>norwegian
   </td>
   <td><code>no</code>
   </td>
  </tr>
  <tr>
   <td>thai
   </td>
   <td><code>th</code>
   </td>
  </tr>
  <tr>
   <td>urdu
   </td>
   <td><code>ur</code>
   </td>
  </tr>
  <tr>
   <td>croatian
   </td>
   <td><code>hr</code>
   </td>
  </tr>
  <tr>
   <td>bulgarian
   </td>
   <td><code>bg</code>
   </td>
  </tr>
  <tr>
   <td>lithuanian
   </td>
   <td><code>lt</code>
   </td>
  </tr>
  <tr>
   <td>latin
   </td>
   <td><code>la</code>
   </td>
  </tr>
  <tr>
   <td>maori
   </td>
   <td><code>mi</code>
   </td>
  </tr>
  <tr>
   <td>malayalam
   </td>
   <td><code>ml</code>
   </td>
  </tr>
  <tr>
   <td>welsh
   </td>
   <td><code>cy</code>
   </td>
  </tr>
  <tr>
   <td>slovak
   </td>
   <td><code>sk</code>
   </td>
  </tr>
  <tr>
   <td>telugu
   </td>
   <td><code>te</code>
   </td>
  </tr>
  <tr>
   <td>persian
   </td>
   <td><code>fa</code>
   </td>
  </tr>
  <tr>
   <td>latvian
   </td>
   <td><code>lv</code>
   </td>
  </tr>
  <tr>
   <td>bengali
   </td>
   <td><code>bn</code>
   </td>
  </tr>
  <tr>
   <td>serbian
   </td>
   <td><code>sr</code>
   </td>
  </tr>
  <tr>
   <td>azerbaijani
   </td>
   <td><code>az</code>
   </td>
  </tr>
  <tr>
   <td>slovenian
   </td>
   <td><code>sl</code>
   </td>
  </tr>
  <tr>
   <td>kannada
   </td>
   <td><code>kn</code>
   </td>
  </tr>
  <tr>
   <td>estonian
   </td>
   <td><code>et</code>
   </td>
  </tr>
  <tr>
   <td>macedonian
   </td>
   <td><code>mk</code>
   </td>
  </tr>
  <tr>
   <td>breton
   </td>
   <td><code>br</code>
   </td>
  </tr>
  <tr>
   <td>basque
   </td>
   <td><code>eu</code>
   </td>
  </tr>
  <tr>
   <td>icelandic
   </td>
   <td><code>is</code>
   </td>
  </tr>
  <tr>
   <td>armenian
   </td>
   <td><code>hy</code>
   </td>
  </tr>
  <tr>
   <td>nepali
   </td>
   <td><code>ne</code>
   </td>
  </tr>
  <tr>
   <td>mongolian
   </td>
   <td><code>mn</code>
   </td>
  </tr>
  <tr>
   <td>bosnian
   </td>
   <td><code>bs</code>
   </td>
  </tr>
  <tr>
   <td>kazakh
   </td>
   <td><code>kk</code>
   </td>
  </tr>
  <tr>
   <td>albanian
   </td>
   <td><code>sq</code>
   </td>
  </tr>
  <tr>
   <td>swahili
   </td>
   <td><code>sw</code>
   </td>
  </tr>
  <tr>
   <td>galician
   </td>
   <td><code>gl</code>
   </td>
  </tr>
  <tr>
   <td>marathi
   </td>
   <td><code>mr</code>
   </td>
  </tr>
  <tr>
   <td>punjabi
   </td>
   <td><code>pa</code>
   </td>
  </tr>
  <tr>
   <td>sinhala
   </td>
   <td><code>si</code>
   </td>
  </tr>
  <tr>
   <td>khmer
   </td>
   <td><code>km</code>
   </td>
  </tr>
  <tr>
   <td>shona
   </td>
   <td><code>sn</code>
   </td>
  </tr>
  <tr>
   <td>yoruba
   </td>
   <td><code>yo</code>
   </td>
  </tr>
  <tr>
   <td>somali
   </td>
   <td><code>so</code>
   </td>
  </tr>
  <tr>
   <td>afrikaans
   </td>
   <td><code>af</code>
   </td>
  </tr>
  <tr>
   <td>occitan
   </td>
   <td><code>oc</code>
   </td>
  </tr>
  <tr>
   <td>georgian
   </td>
   <td><code>ka</code>
   </td>
  </tr>
  <tr>
   <td>belarusian
   </td>
   <td><code>be</code>
   </td>
  </tr>
  <tr>
   <td>tajik
   </td>
   <td><code>tg</code>
   </td>
  </tr>
  <tr>
   <td>sindhi
   </td>
   <td><code>sd</code>
   </td>
  </tr>
  <tr>
   <td>gujarati
   </td>
   <td><code>gu</code>
   </td>
  </tr>
  <tr>
   <td>amharic
   </td>
   <td><code>am</code>
   </td>
  </tr>
  <tr>
   <td>yiddish
   </td>
   <td><code>yi</code>
   </td>
  </tr>
  <tr>
   <td>lao
   </td>
   <td><code>lo</code>
   </td>
  </tr>
  <tr>
   <td>uzbek
   </td>
   <td><code>uz</code>
   </td>
  </tr>
  <tr>
   <td>faroese
   </td>
   <td><code>fo</code>
   </td>
  </tr>
  <tr>
   <td>haitian creole
   </td>
   <td><code>ht</code>
   </td>
  </tr>
  <tr>
   <td>pashto
   </td>
   <td><code>ps</code>
   </td>
  </tr>
  <tr>
   <td>turkmen
   </td>
   <td><code>tk</code>
   </td>
  </tr>
  <tr>
   <td>nynorsk
   </td>
   <td><code>nn</code>
   </td>
  </tr>
  <tr>
   <td>maltese
   </td>
   <td><code>mt</code>
   </td>
  </tr>
  <tr>
   <td>sanskrit
   </td>
   <td><code>sa</code>
   </td>
  </tr>
  <tr>
   <td>luxembourgish
   </td>
   <td><code>lb</code>
   </td>
  </tr>
  <tr>
   <td>myanmar
   </td>
   <td><code>my</code>
   </td>
  </tr>
  <tr>
   <td>tibetan
   </td>
   <td><code>bo</code>
   </td>
  </tr>
  <tr>
   <td>tagalog
   </td>
   <td><code>tl</code>
   </td>
  </tr>
  <tr>
   <td>malagasy
   </td>
   <td><code>mg</code>
   </td>
  </tr>
  <tr>
   <td>assamese
   </td>
   <td><code>as</code>
   </td>
  </tr>
  <tr>
   <td>tatar
   </td>
   <td><code>tt</code>
   </td>
  </tr>
  <tr>
   <td>hawaiian
   </td>
   <td><code>haw</code>
   </td>
  </tr>
  <tr>
   <td>lingala
   </td>
   <td><code>ln</code>
   </td>
  </tr>
  <tr>
   <td>hausa
   </td>
   <td><code>ha</code>
   </td>
  </tr>
  <tr>
   <td>bashkir
   </td>
   <td><code>ba</code>
   </td>
  </tr>
  <tr>
   <td>javanese
   </td>
   <td><code>jw</code>
   </td>
  </tr>
  <tr>
   <td>sundanese
   </td>
   <td><code>su</code>
   </td>
  </tr>
</table>



### 3.7 – `max_speakers`


<table>
  <tr>
   <td>Type
   </td>
   <td>Integer; optional
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>This parameter sets the maximum number of speakers to be identified and labeled in audio or video transcriptions.
   </td>
  </tr>
</table>



### 3.8 – `context`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>In case the source audio is the recording of a known clinical scale, specification of the clinical scale. If scale is provided, <code>num_speakers</code> is assumed to be 2.
   </td>
  </tr>
</table>



### 3.9 – `willisdiarize`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>HuggingFace model to use for diarization correction. If left empty no diarization correction occurs. Options are ‘’, ‘WillisDiarize-GPTQ’ and ‘WillisDiarize’.
   </td>
  </tr>
</table>






---


## 4 – Outputs


### 4.1 – `transcript_json`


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
   <td>This is a word-wise and phrase-wise transcript saved as a JSON
   </td>
  </tr>
</table>



### 4.2 – `transcript_text`


<table>
  <tr>
   <td>Type
   </td>
   <td>String
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The transcription, compiled into a string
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
   <td><a href="https://github.com/m-bain/whisperX">WhisperX</a>
   </td>
   <td>BSD-4
   </td>
   <td>Library for transcribing and diarizing speakers in recordings.
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/openai/whisper">Whisper</a>
   </td>
   <td>MIT
   </td>
   <td>Library for transcribing speech
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/pyannote/pyannote-audio">Pyannote</a>
   </td>
   <td>MIT
   </td>
   <td>Library for speaker diarization
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/UKPLab/sentence-transformers">SentenceTransformer</a> 
   </td>
   <td>Apache 2.0
   </td>
   <td>A pre-trained BERT-based sentence transformer model to compute the similarity between the speech.
   </td>
  </tr>
</table>

