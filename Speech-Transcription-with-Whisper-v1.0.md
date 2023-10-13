<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.857 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Fri Oct 13 2023 12:47:07 GMT-0700 (PDT)
* Source doc: Speech transcription with Whisper v1.0 methods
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
   <td>OpenWillis v1.6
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


```
import openwillis as ow

transcript_json, transcript_text = ow.speech_transcription_whisper(filepath = '', model = '', hf_token = '', num_speakers = '', c_scale = '')
```



---


## 2 – Methods

This function transcribes speech into text using [WhisperX](https://github.com/m-bain/whisperX), an open source library built atop [Whisper](https://github.com/openai/whisper#readme), a speech transcription model developed by [OpenAI](https://openai.com/research/whisper). The function allows for offline speech transcription where computational resources are available. It is best suited for researchers transcribing speech on institutional or cloud-based machines, ideally with GPU access.

That being said, this function allows for two models, `tiny` or `large`. As the name suggests, the former model, which is [describe model size] could be run on personal machines, albeit on relatively short audio files. The latter model, which is [describe model size] requires [describe computational resources needed]. Naturally, transcription accuracy will be higher with the larger model. Refer to the WhisperX [instruction set](https://github.com/m-bain/whisperX#setup-%EF%B8%8F) for further information on the computational resources required. 

The user will also need a Hugging Face token to access the underlying models. To acquire a token, create an account on Hugging Face, accept user conditions for the [segmentation](https://huggingface.co/pyannote/segmentation), [voice activity detection](https://huggingface.co/pyannote/voice-activity-detection), and [diarization](https://huggingface.co/pyannote/speaker-diarization) models, and go to account settings to create or access the token.

Whisper automatically detects the language in the source audio and outputs the JSON in that language. The following languages are supported: Afrikaans, Arabic, Armenian, Azerbaijani, Belarusian, Bosnian, Bulgarian, Catalan, Chinese, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, Galician, German, Greek, Hebrew, Hindi, Hungarian, Icelandic, Indonesian, Italian, Japanese, Kannada, Kazakh, Korean, Latvian, Lithuanian, Macedonian, Malay, Marathi, Maori, Nepali, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Serbian, Slovak, Slovenian, Spanish, Swahili, Swedish, Tagalog, Tamil, Thai, Turkish, Ukrainian, Urdu, Vietnamese, and Welsh.


#### 2.2.1 – Transcription only

In case of a straightforward transcription, the function simply passes the source audio through Whisper.

In `transcript_json`, a word-by-word transcript is saved as a JSON. It also identifies phrases.

In `transcript_text`, a string of the entire transcript, including punctuation, is saved.


#### 2.2.2 – Transcription + Speaker labeling

When the source audio contains multiple speakers, the user must specify the number of speakers using the `num_speakers` parameter. 

When this is done, the JSON output will label each speaker in the source audio word-by-word and phrase-by-phrase as `speaker0`, `speaker1`, `speaker2`, and so on.

As can be expected, speaker labeling is not 100% accurate. It may be the case that a phrase labeled as one speaker may contain individual words that were labeled for another speaker.


#### 2.2.3 – Transcription + Speaker labeling + Speaker identification

If the source audio is a recording of a structured clinical interview, the user may specify the scale being administered using the `c_scale` parameter and the function will automatically identify which of the speakers is the clinician and which of the speakers is the participant.

Then, at the phrase-by-phrase level, the speaker label is changed to either `clinician` or `participant`. Importantly, the function does not adjust word-by-word labels to maintain a higher level of accuracy for downstream analysis. 

Note: When a scale is specified, the function assumes that the source audio contains two speakers and `num_speakers` is automatically set to 2. It does not need to be specified by the user.

Currently supported clinical scales are:



* MADRS, conducted in accordance with SIGMA, for which c_`scale = 'madrs'`.
* PANSS, conducted in accordance with the SCI-PANSS, for which c_`scale = 'panss'`.

Speaker identification is done by comparing the transcribed text with expected rater prompts from the clinical scale. This comparison is done using the [name and hyperlink model] model, which works by [explain how it works and why it’s not just a string comparison]. The speaker whose audio more closely matches the expected rater prompts is labeled as the `clinician`, while the other speaker is labeled as the `participant`. This comparison is done in a manner that is agnostic of the language the speech is in.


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

Given the underlying models are large, if the user wants to conserve resources, they may specify `del_model='True'`, in which case the function will clear the model after use. However, by default, `del_model='False'`.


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
  <tr>
   <td> 
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>

