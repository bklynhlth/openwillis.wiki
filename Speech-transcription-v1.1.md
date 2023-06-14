<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.582 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Wed Jun 14 2023 13:41:35 GMT-0700 (PDT)
* Source doc: Speech transcription v1.1 methods 
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>June 14, 2023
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
   <td>Vijay Yadav
   </td>
  </tr>
</table>



---


### 1 – Use


```
import openwillis as ow

json, transcript = ow.speech_transcription(filepath = 'file.wav', language = 'en-us', transcribe_interval = [a, b])
```



---


### 2 – Methods

This function uses pre-trained speech transcription models to convert speech into text. The objective is to use this function as a precursor to the [speech characteristics](https://docs.google.com/document/d/1ZtnhgDg00-_H3iD0eVW_Sd4ZcRWmVBKatMTVr91DZfw/edit#heading=h.ms9pl2pmmwrz) function, which takes the `json` output of this function as an input.

The transcription is done using the[Vosk Speech Recognition Toolkit](https://github.com/alphacep/vosk-api), which runs locally on the user’s system. It can transcribe English, Indian English, German, French, Spanish, Portuguese, Chinese, Russian, Turkish, Vietnamese, Italian, Dutch, Catalan, Arabic, Greek, Farsi, Filipino, Ukrainian, Kazakh, Swedish, Japanese, Esperanto, Hindi, Czech, and Polish.

From the transcription, two outputs are provided:

The first is the `json` output, which contains start and end time labels for each word as well as a confidence score on the transcription itself. This output also serves as the input to the [speech characteristics](https://docs.google.com/document/d/1ZtnhgDg00-_H3iD0eVW_Sd4ZcRWmVBKatMTVr91DZfw/edit#heading=h.ms9pl2pmmwrz) function. The second output is the `transcript`, which is simply a string of the transcription (no punctuation is included currently).


---


### 3 – Inputs


#### 3.1 – `filepath`


<table>
  <tr>
   <td>Type
   </td>
   <td>str
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>path to audio file; can only support .wav files for now
   </td>
  </tr>
</table>



#### 3.2 – `language`


<table>
  <tr>
   <td>Type
   </td>
   <td>str; optional, default is ‘en-us’ i.e. US English;
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>string specifying desired language (case sensitive). for language codes in vosk, visit the following link: <a href="https://alphacephei.com/vosk/models">https://alphacephei.com/vosk/models</a>. 
   </td>
  </tr>
</table>



#### 3.3 – `transcribe_interval`


<table>
  <tr>
   <td>Type
   </td>
   <td>List; optional, default is [0]
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>list specifying the start and end time (in seconds) of the audio file that the user wants to transcribe. For example, the user can input [0, 10] if they want to transcribe the first 10 seconds, [11, 20] if they want to transcribe a chunk in the middle of the video, or [20] if they want to transcribe everything after 20 seconds. 
   </td>
  </tr>
</table>



---


### 4 – Outputs


#### 4.1 – `json`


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
   <td>json output that lists each word transcribe, the confidence level associated with that word’s transcription, its utterance start time, and its utterance end time. 
   </td>
  </tr>
</table>



#### 4.2 – `transcript`


<table>
  <tr>
   <td>Type
   </td>
   <td>str
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>string with entire transcription and no punctuation 
   </td>
  </tr>
</table>



---


### 5 – Dependencies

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
   <td><a href="https://github.com/alphacep/vosk-api">Vosk</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>The library can support multiple languages and also provides a json output similar to what AWS Transcribe does. 
   </td>
  </tr>
</table>

