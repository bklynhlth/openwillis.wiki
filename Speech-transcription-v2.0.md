<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 1.135 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Thu Oct 05 2023 09:22:58 GMT-0700 (PDT)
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
   <td>OpenWillis v1.5
   </td>
  </tr>
  <tr>
   <td>Researcher / Developer
   </td>
   <td>Vijay Yadav, Anzar Abbas
   </td>
  </tr>
</table>



---


## 1 – Use


### 1.1 – Vosk


```
import openwillis as ow

transcript_json, transcript_text = ow.speech_transcription(filepath = '', model = 'vosk', language = '', transcribe_interval = '')
```



### 1.2 – Whisper


```
import openwillis as ow

transcript_json, transcript_text = ow.speech_transcription (filepath = '', model = 'whisperx', hf_token = '', num_speakers = '', c_scale = '', del_model = '')
```



---


## 2 – Methods

This function transcribes speech into text using one of two models, [Vosk](https://github.com/alphacep/vosk-api) or [WhisperX](https://github.com/m-bain/whisperX).

Vosk can be run on most machines but supports fewer languages and always assumes a single speaker in the source audio. In case of source audio with multiple speakers, speaker separation and identification can be performed using the dedicated Speaker Separation function in OpenWillis.

WhisperX requires greater computational resources but in return supports most commonly used languages and is able to distinguish between different speakers in the source audio during the transcription. The subsequent Speaker Separation function then simply uses the speaker labels in the transcript to save individual audio files for each speaker.


### 2.1 – Vosk

When `model='vosk'`, the [Vosk Speech Recognition Toolkit](https://github.com/alphacep/vosk-api) is used for transcription.

Vosk supports several languages. The function’s default assumption is that the source audio is in US English. Other languages can be specified using the codes below.


<table>
  <tr>
   <td>Indian English
   </td>
   <td><code>en-in</code>
   </td>
  </tr>
  <tr>
   <td>Chines
   </td>
   <td><code>cn</code>
   </td>
  </tr>
  <tr>
   <td>Russian
   </td>
   <td><code>ru</code>
   </td>
  </tr>
  <tr>
   <td>French
   </td>
   <td><code>fr</code>
   </td>
  </tr>
  <tr>
   <td>German
   </td>
   <td><code>de</code>
   </td>
  </tr>
  <tr>
   <td>Spanish
   </td>
   <td><code>es</code>
   </td>
  </tr>
  <tr>
   <td>Portuguese or Brazilian Portuguese
   </td>
   <td><code>pt</code>
   </td>
  </tr>
  <tr>
   <td>Greek
   </td>
   <td><code>gr</code>
   </td>
  </tr>
  <tr>
   <td>Turkish
   </td>
   <td><code>tr</code>
   </td>
  </tr>
  <tr>
   <td>Vietnamese
   </td>
   <td><code>vn</code>
   </td>
  </tr>
  <tr>
   <td>Italian
   </td>
   <td><code>it</code>
   </td>
  </tr>
  <tr>
   <td>Dutch
   </td>
   <td><code>nl</code>
   </td>
  </tr>
  <tr>
   <td>Catalan
   </td>
   <td><code>ca</code>
   </td>
  </tr>
  <tr>
   <td>Arabic
   </td>
   <td><code>ar</code>
   </td>
  </tr>
  <tr>
   <td>Farsi
   </td>
   <td><code>fa</code>
   </td>
  </tr>
  <tr>
   <td>Filipino
   </td>
   <td><code>ph</code>
   </td>
  </tr>
  <tr>
   <td>Ukrainian
   </td>
   <td><code>uk</code>
   </td>
  </tr>
  <tr>
   <td>Kazakh
   </td>
   <td><code>kz</code>
   </td>
  </tr>
  <tr>
   <td>Swedish
   </td>
   <td><code>sv</code>
   </td>
  </tr>
  <tr>
   <td>Japanese
   </td>
   <td><code>ja</code>
   </td>
  </tr>
  <tr>
   <td>Esperanto
   </td>
   <td><code>eo</code>
   </td>
  </tr>
  <tr>
   <td>Hindo
   </td>
   <td><code>hi</code>
   </td>
  </tr>
  <tr>
   <td>Czech
   </td>
   <td><code>cz</code>
   </td>
  </tr>
  <tr>
   <td>Polish
   </td>
   <td><code>pl</code>
   </td>
  </tr>
</table>


Optionally, the user may specify a section of the source audio they want to transcribe by entering `transcribe_interval = [a,b]`, where `a` is the start time and `b` is the end time, both in seconds.

From the transcription, two outputs are provided:

The first is the `transcript_json` output, which contains start and end time labels for each word as well as a confidence score on the transcription itself. The second output is the `transcript_text`, which is simply a string of the entire transcription with no punctuation included.


### 2.2 – WhisperX

When `model='whisperx',`the [WhisperX](https://github.com/m-bain/whisperX) library, built on top of [Whisper](https://github.com/openai/whisper#readme) by OpenAI, is used. 

Refer to the WhisperX [instruction set](https://github.com/m-bain/whisperX#setup-%EF%B8%8F) for information on the computational resources required.

You will also need a Hugging Face token to access the underlying models. To acquire a token, create an account on Hugging Face, accept user conditions for the [segmentation](https://huggingface.co/pyannote/segmentation), [voice activity detection](https://huggingface.co/pyannote/voice-activity-detection), and [diarization](https://huggingface.co/pyannote/speaker-diarization) models, and go to your account settings to create or access your token.

Whisper automatically detects the language in the source audio and outputs the JSON in that language. Hence, you do not need to specify a language; it will be ignored by the function.

The following languages are supported: Afrikaans, Arabic, Armenian, Azerbaijani, Belarusian, Bosnian, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Marathi, Maori, Nepali, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swahili, Swedish, Tagalog, Tamil, Thai, Turkish, Ukrainian, Urdu, Vietnamese, and Welsh.

The underlying model is large. If you want to conserve resources, you may specify `del_model='True'`, in which case the function will clear the model after use. However, by default, `del_model='False'`.


#### 2.2.1 – Transcription only

In case of a straightforward transcription, the function simply passes the source audio through Whisper.

In `transcript_json`, a word-by-word transcript is saved as a JSON. It also identifies phrases.

In `transcript_text`, a string of the entire transcript including punctuation is saved.


#### 2.2.2 – Transcription + Speaker labeling

When the source audio contains multiple speakers, you should specify the number of speakers using the `num_speakers` parameter. 

When this is done, the JSON output will label each speaker in the source audio word-by-word and phrase-by-phrase as `speaker0`, `speaker1`, `speaker2`, and so on.

If the `num_speakers` parameter is left empty, the function will simply output as many speakers as it detects. Specifying the number of speakers in advance forces the function to merge similar speakers as one label.

As can be expected, speaker labeling is not 100% accurate. It may be the case that a phrase labeled as one speaker may contain individual words that were labeled for another speaker.


#### 2.2.3 – Transcription + Speaker labeling + Speaker identification

If the source audio is a recording of a structured clinical interview, you may specify the scale being administered using the `c_scale` parameter and the function will automatically identify which of the speakers is the clinician and which of the speakers is the participant.

Then, at the phrase-by-phrase level, the speaker label is changed to either `clinician` or `participant`. Importantly, the function does not adjust word-by-word labels to maintain a higher level of accuracy for downstream analysis. 

Note: When a scale is specified, the function assumes that the source audio contains two speakers and `num_speakers` is automatically set to 2. It does not need to be specified by the user.

Currently supported clinical scales are:



* MADRS, conducted in accordance with SIGMA, for which c_`scale = 'madrs'`.
* PANSS, conducted in accordance with the SCI-PANSS, for which c_`scale = 'panss'`.

Speaker identification is done by comparing the transcribed text with expected rater prompts from the clinical scale. The speaker whose audio more closely matches the expected rater prompts is labeled as the `clinician`, while the other speaker is labeled as the `participant`. This comparison is done in a manner that is agnostic of the language the speech is in.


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
   <td>String
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Name of model the user wants to utilize, with the options being <code>vosk</code> or <code>whisperx</code>.
   </td>
  </tr>
</table>



### 3.3 – `language`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional, default is US English
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Language of the source audio file
   </td>
  </tr>
</table>



### 3.4 – `transcribe_interval`


<table>
  <tr>
   <td>Type
   </td>
   <td>List; optional, default is <code>[0]</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>List specifying the start and end time (in seconds) of the audio file that the user wants to transcribe. For example, the user can input <code>[0, 10]</code> if they want to transcribe the first 10 seconds, <code>[11, 20]</code> if they want to transcribe a chunk in the middle of the video, or <code>[20]</code> if they want to transcribe everything after 20 seconds. 
   </td>
  </tr>
</table>



### 3.5 – `hf_token`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; only needed if WhisperX is the model
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The user’s Hugging Face token as described in the function methods
   </td>
  </tr>
</table>



### 3.6 – num_speakers


<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional, default is 1
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>
   </td>
  </tr>
</table>



### 3.7 – `c_scale`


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
   <td>In case the source audio is the recording of a known clinical scale, specification of the clinical scale. Current options are <code>madrs</code> and <code>panss</code>. If scale is provided, <code>num_speakers</code> is assumed to be 2.
   </td>
  </tr>
</table>



### 3.8 – `del_model`


<table>
  <tr>
   <td>Type
   </td>
   <td>Boolean; optional, default is False
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The user should set this to True if they need to conserve computational resources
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
   <td>This is a word-by-word transcript saved as a JSON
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
   <td>The transcription compiled into a string.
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
</table>

