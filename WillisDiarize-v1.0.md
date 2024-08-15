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
   <td>Georgios Efstathiadis, Vijay Yadav
   </td>
  </tr>
</table>



---



## 1 – Syntax


```
import openwillis as ow

transcript_json_corrected = ow.diarization_correction(transcript_json = '', model_name = '', huggingface_token = '')
```



---


## 2 – Methods

This function allows use of the speaker diarization correction model presented in [Efstathiadis et al. (2024)](https://arxiv.org/abs/2406.04927). As of right now, it can only be executed on devices with a CUDA-enabled GPU. We’re working on future versions that will utilize the chips some of the newer laptops are coming out with.

To use this function, you must first request access to the model at [https://huggingface.co/bklynhlth](https://huggingface.co/bklynhlth). You currently have two models to choose from; we recommend the quantized version. The function will download the weights of the selected model and host it on your local machine. It will then use the hosted model to carry out the diarization correction as described in the manuscript referenced above.

JSON outputs from the Speech Transcription WhisperX and Speech Transcription AWS functions are supported. This function can also be called from within the Speech Transcription WhisperX function.


---


## 3 – Inputs


### 3.1 – `transcript_json`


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
   <td>output from speech transcription function
   </td>
  </tr>
</table>



### 3.2 – `model_name`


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
   <td>Which model to use from <a href="https://huggingface.co/bklynhlth">https://huggingface.co/bklynhlth</a> for diarization correction
<ul>

<li><code>bklynhlth/WillisDiarize-v1</code>

<li><code>bklynhlth/WillisDiarize-v1-quantized</code>
</li>
</ul>
   </td>
  </tr>
</table>



### 3.3 – `huggingface_token`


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
   <td>HuggingFace account token (https://huggingface.co/docs/hub/en/security-tokens)
   </td>
  </tr>
</table>



---


## 4 – Outputs


### 4.1 – `transcript_json_corrected`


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
   <td>Same format json as output from speech transcription function, but improved speaker labeling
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
   <td><a href="https://github.com/huggingface/transformers">Transformers</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>To access the diarization correction model from HuggingFace.
   </td>
  </tr>
</table>



---


## 6 – References


Efstathiadis, G., Yadav, V., & Abbas, A. (2024). LLM-based speaker diarization correction: A generalizable approach. arXiv.org. https://arxiv.org/abs/2406.04927