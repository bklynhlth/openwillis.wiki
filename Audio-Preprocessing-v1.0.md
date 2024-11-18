<table>
  <tr>
   <td>Date completed
   </td>
   <td>Sep 19, 2024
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
   <td>Georgios Efstathiadis
   </td>
  </tr>
</table>



---


## 1 – Syntax


```
import openwillis as ow

signal_dict = audio_preprocess(audio_in = 'audio.wav')
```


To use the `signal_dict` output to save the preprocessed audio file:


```
ow.to_audio(filepath = 'audio.wav', speaker_dict = 'signal_dict', output_dir = '', cleaned = True)
```



---


## 2 – Methods

This function applies preprocessing to audio files to enhance audio quality, which, in turn, improves the performance of downstream functions such as transcription and vocal acoustics. Preprocessing with this function consists of the following steps: 



* **Resampling**: the audio file is resampled to 44.1 kHz to ensure consistent sampling rate across files. Different devices may record at different frequencies, so it’s important to resample audios to a consistent frame rate for comparative analysis. 
* **DC offset**: the audio’s average value is adjusted to ensure the waveform is centered around the zero amplitude level. Various factors may result in DC bias in the signal from imperfect recording equipment electronics to poor audio format conversion, so we need to adjust this to ensure good audio quality.
* **Volume Normalization**: the volume levels are adjusted to a consistent level, namely -20 dBFS. Distance from the microphone and the environment where the recording takes place may impact the average volume of different recordings which in turn may impact the subsequent vocal measures extracted, so it’s important to standardize the audio to a consistent average level for comparative analysis. 

This dictionary can then be fed into the `to_audio` function to save the preprocessed audio file in the specified output directory `output_dir`. Make sure to use `cleaned = True` as a parameter, because the output frame rate will be different from the input frame rate. Without this parameter, the returned audio file may be corrupted. The naming convention for these files is `filename_clean`, with `filename` indicating the original audio source's name. 


---


## 3 – Inputs


### 3.1 – `audio_in`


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
   <td>File path for input audio file
   </td>
  </tr>
</table>



---


## 4 – Outputs


### 4.1 – `signal_dict`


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
   <td>A dictionary with ‘clean’ as the key and the audio signal numpy array as the value.
   </td>
  </tr>
</table>



---


## 6 – Dependencies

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
   <td><a href="https://github.com/jiaaro/pydub">pydub</a>
   </td>
   <td>MIT
   </td>
   <td>Audio processing library used for loading and doing basic manipulations of audio signals.
   </td>
  </tr>
</table>
