<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.655 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Tue Nov 14 2023 14:45:47 GMT-0800 (PST)
* Source doc: Speech transcription with Vosk v1.0 methods
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>October 18, 2023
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

transcript_json, transcript_text = ow.speech_transcription_vosk(filepath = '', language = '', transcribe_interval = '')
```



---


## 2 – Methods

This function transcribes speech into text using the [Vosk Speech Recognition Toolkit](https://github.com/alphacep/vosk-api), an open source model that allows for offline speech transcription without needing significant computational resources. It is best suited for researchers transcribing speech on their personal machines.

A limitation of this function is that it assumes the source audio contains speech from a single speaker only. The transcription output does not contain speaker labels and will not be able to distinguish speech from multiple speakers. For this functionality, see the Speech Transcription with Whisper or Speech Transcription with AWS functions in OpenWillis.

Vosk supports several languages/dialects, namely English, Indian English, German, French, Spanish, Portuguese, Chinese, Russian, Turkish, Vietnamese, Italian, Dutch, Catalan, Arabic, Greek, Farsi, Filipino, Ukrainian, Kazakh, Swedish, Japanese, Esperanto, Hindi, Czech, and Polish. 

By default, the function assumes the input language is English, the language code for which is `en`. See below for all other language codes.

Optionally, the user may specify a section of the source audio they want to transcribe by entering `transcribe_interval = [a,b]`, where `a` is the start time and `b` is the end time, both in seconds.

From the transcription, two outputs are provided: The first is the `transcript_json` output, which contains start and end time labels for each word as well as a confidence score on the transcription itself. The second output is the `transcript_text`, which is simply a string of the entire transcription, not including any punctuation.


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



### 3.2 – `language`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional, default is English, i.e., <code>en</code>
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
   <td>English
   </td>
   <td><code>en</code>
   </td>
  </tr>
  <tr>
   <td>Indian English
   </td>
   <td><code>en-in</code>
   </td>
  </tr>
  <tr>
   <td>Chinese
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



### 3.3 – `transcribe_interval`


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
   <td>The transcription compiled into a string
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
   <td><a href="https://github.com/alphacep/vosk-api">vosk-api</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>Open source model for offline speech transcription that is the backbone of this function
   </td>
  </tr>
</table>

