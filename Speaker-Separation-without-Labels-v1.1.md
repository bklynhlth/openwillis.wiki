<table>
  <tr>
   <td>Date completed
   </td>
   <td>Sep 26, 2024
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
   <td>Vijay Yadav, Georgios Efstathiadis
   </td>
  </tr>
</table>



---


## 1 – Syntax


```
import openwillis as ow

speaker_dict = ow.speaker_separation_nolabels(filepath = '', transcript_json = '', hf_token = '', context = '', volume_normalization = '')
```


Use the `speaker_dict` output to save the separated audio files:


```
ow.to_audio(filepath = '', speaker_dict = '', output_dir = '')
```



---


## 2 – Methods

This function splits an audio file with multiple speakers into individual files for each speaker, without requiring prior speaker labeling or identification. It is meant to work alongside the [Speech Transcription with Vosk](https://github.com/bklynhlth/openwillis/wiki/Speech-Transcription-with-Vosk-v1.0) function in OpenWillis. 


### 2.1 – Speaker separation only

The function uses the [pyannote](https://github.com/pyannote/pyannote-audio) speech diarization model to determine timepoints for when each speaker starts and finishes speaking. It relies on the JSON from the Speech Transcription with Vosk function to get timepoints for each word spoken, which it uses as guides when separating audio signals for each speaker. The output of this function is a dictionary called `speaker_dict` with labels `speaker0`, `speaker1`, etc. The parameter `volume_normalization` can be set to the user’s desired level of dBFS average loudness for volume standardization. 

The user will also need a Hugging Face token to access the underlying models. To acquire a token, they will need to create an account on Hugging Face, accept user conditions for the [segmentation](https://huggingface.co/pyannote/segmentation) and [diarization](https://huggingface.co/pyannote/speaker-diarization) models, and go to account settings to access their token.


### 2.2 – Speaker separation + Speaker identification

If the source audio is a recording of a structured clinical interview, the user may specify the scale being administered using the `context` parameter and the function will automatically identify which of the speakers is the clinician and which of the speakers is the participant.

Then, at the word-by-word level, the speaker label is changed to either `clinician` or `participant`.

This function currently supports the following clinical scales (structured interviews noted as relevant) as input for the `context` parameter: 



* MADRS (SIGMA structured interview)
* PANSS (SCI-PANSS structured interview) 
* HAM-A (SIGH-A structured interview)
* M.I.N.I. (MINI International Neuropsychiatric Interview for DSM-5)
* CAPS-IV 
* CAPS-5 past month 
* CAPS-5 past week 
* CAINS 

Speaker identification is done by comparing the transcribed text with expected rater prompts from the clinical scale. This comparison is done using a pre-trained multilingual [sentence transformer](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) model, which works by mapping different sentences to the pre-trained embedding space, based on their underlying meaning. The embeddings are compared using cosine similarity. The closer the embeddings are in similarity, the more similar they are in meaning. The speaker whose audio more closely matches the expected rater prompts is labeled as the `clinician`, while the other speaker is labeled as the `participant`. This method should work regardless of the language spoken in the interview. 


### 2.3 – Saving the audio files 

After obtaining the dictionary, the user can use the `to_audio` function to now save the separated audio as individual WAV files. Each WAV file (for both speakers) is saved in the specified output directory with a unique name in the format of `filename_speakerlabel.wav`, where `filename` refers to the original file name, and `speakerlabel` represents the label of the speaker.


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



### 3.2 – `transcript_json`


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
   <td>JSON output from the Speech Transcription with Vosk function
   </td>
  </tr>
</table>



### 3.3 – `hf_token`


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



### 3.4 – `context`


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
   <td>In case the source audio is the recording of a known clinical scale, specification of the clinical scale. Current options are: <code>madrs</code>, <code>panss</code>, <code>ham-a</code>, <code>mini</code>, <code>caps-iv</code>, <code>caps-5-past-month</code>, <code>caps-5-past-week</code>, <code>cains</code>
   </td>
  </tr>
</table>



### 3.5 – `volume_normalization`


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
   <td>This is set to adjust the volume levels of the separated audio files to the desired average dBFS volume. Default is <code>None</code>, which does not perform volume normalization.
   </td>
  </tr>
</table>



---


## 4 – Outputs


### 4.1 – `speaker_dict`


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
  <tr>
   <td><a href="https://github.com/jiaaro/pydub">Pydub</a>
   </td>
   <td>MIT License
   </td>
   <td>Open source and accurate methods for analysis of audio files; using it to adjust volume levels.
   </td>
  </tr>
</table>