<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.779 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Thu Oct 05 2023 09:23:55 GMT-0700 (PDT)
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
   <td>Vijay Yadav
   </td>
  </tr>
</table>



---


## 1 – Use


### 1.1 – JSON from Vosk


```
import openwillis as ow

signal_label = ow.speaker_separation(filepath = '', json_response = '', model = 'pyannote', hf_token = '', c_scale = '')
```


To use the `signal_label` output to save the separated audio files:


```
ow.to_audio(filepath = '', signal_label = '', out_dir = '')
```



### 1.2 – JSON from WhisperX


```
import openwillis as ow

signal_label = ow.speaker_separation(filepath = '', json_response = '', model = 'whisperx')
```


To use the `signal_label` output to save the separated audio files:


```
ow.to_audio(filepath = '', signal_label = '', output_dir = '')
```



---


## 2 – Methods

This function uses the JSON output from the Speech Transcription function and splits an audio file with multiple speakers into individual files for each speaker.

If the JSON output from the Vosk model in the Speech Transcription function is provided, this function can conduct subsequent speaker labeling and identification. 

If the JSON output from the WhisperX model in the Speech Transcription function is provided, it simply separates the source audio based on the speaker labels in the JSON.


### 2.1 – JSON from Vosk

When `model='pyannote'`, the function assumes the JSON was acquired using the Vosk model in the Speech Transcription function. It then utilizes [PyAnnote](https://github.com/pyannote/pyannote-audio) to conduct speaker separation. Current functionality only supports audio files with two speakers.

The user will need a Hugging Face token to access the underlying models. To acquire a token, create an account on Hugging Face, accept the user conditions for the PyAnnote [Segmentation](https://huggingface.co/pyannote/segmentation), [Embedding](https://huggingface.co/pyannote/embedding), and [Speaker Diarization](https://huggingface.co/pyannote/speaker-diarization) models and go to your account settings to create or access your token.


#### 2.1.1 – Speaker separation

If a clinical scale is not specified, the function simply uses the underlying model to identify two speakers in the source audio and save those timepoints in the `signal_label` output. This output can then be fed into the `to_audio` function to save a separated audio file for each speaker. The files will be saved as `[filename]_speaker0` and `[filename]_speaker1`, with `filename` being the name of the source audio file. These audio files can then be used as inputs in the Vocal Acoustics function in OpenWillis.


#### 2.1.3 – Speaker separation + Speaker identification

If the source audio is a recording of a structured clinical interview, the user may specify the scale being administered using the `c_scale` parameter and the function will automatically identify which of the speakers is the clinician and which of the speakers is the participant.

Currently supported clinical scales are:



* MADRS, conducted in accordance with SIGMA, for which c_`scale = 'madrs'`.
* PANSS, conducted in accordance with the SCI-PANSS, for which c_`scale = 'panss'`.

Speaker identification is done by comparing a transcription of each speaker’s speech with expected rater prompts from the clinical scale. The speaker whose audio more closely matches the expected rater prompts is labeled as the `clinician`, while the other speaker is labeled as the `participant`. This comparison is done in a manner that is agnostic of the language the speech is in.


### 2.2 – JSON from WhisperX

When `model='whisperx'`, the function assumes the JSON was acquired using the WhisperX model in the Speech Transcription function. It then simply uses the labels in the JSON to produce the `signal_label` output, which can then be used in the `to_audio` function to save individual WAV files for each speaker. The naming convention for these files is “`[filename]_[speakerlabel]`”, with "`filename`" indicating the original audio source's name and "`speakerlabel`" denoting the respective speaker's label from the JSON output.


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
   <td>Path to audio file to be separated
   </td>
  </tr>
</table>



### 3.2 – `json_response`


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
   <td>JSON output from the Speech Transcription function
   </td>
  </tr>
</table>



### 3.3 – `model`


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
   <td>Model to be used, the two options being vosk and <code>whisperx</code>
   </td>
  </tr>
</table>



### 3.4 – `hf_token`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; only needed if <code>model = 'pyannote'</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The user’s Hugging Face token as described in the function methods
   </td>
  </tr>
</table>



### 3.5 – `c_scale`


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
   <td>In case the source audio is the recording of a known clinical scale, specification of the clinical scale. Current options are <code>madrs</code> and <code>panss</code>. 
   </td>
  </tr>
</table>



---


## 4 – Outputs


### 4.1 – `signal_label`


<table>
  <tr>
   <td>Type
   </td>
   <td>Dictionary
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A dictionary with the speaker label as the key and the audio signal numpy array as the value.
   </td>
  </tr>
</table>

