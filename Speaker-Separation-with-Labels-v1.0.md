<table>
  <tr>
   <td>Date completed
   </td>
   <td>November 14th, 2023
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
   <td>Vijay Yadav
   </td>
  </tr>
</table>



---


## 1 – Syntax


```
import openwillis as ow

speaker_dict = ow.speaker_separation_labels(filepath = '', transcript_json = '')
```


To use the `speaker_dict` output to save the separated audio files:


```
ow.to_audio(filepath = '', speaker_dict = '', output_dir = '')
```



---


## 2 – Methods

This function splits an audio file with multiple speakers into individual files for each speaker, assuming prior speaker labeling during transcription. It is meant to work alongside the Speech transcription with AWS and Speech transcription with Whisper functions in OpenWillis. 

The user must provide the source audio file that was originally transcribed and the JSON output from the speech transcription function they used. In return, the function will output a speaker dictionary, named `speaker_dict`. 

This dictionary can then be fed into the `to_audio` function to save the separated audio files in the specified output directory `output_dir`. The naming convention for these files is `filename_speakerlabel`, with `filename` indicating the original audio source's name and `speakerlabel` denoting the respective speaker's label from the JSON output. 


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
   <td>JSON output from the Speech transcription with AWS/Whisper functions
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

