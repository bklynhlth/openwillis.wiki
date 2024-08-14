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



### 1 – Use


```
import openwillis as ow

transcript_json_corrected = ow.diarization_correction(transcript_json = '', model_name = '', huggingface_token = '')
```



---


### 2 - Methods 

This function allows use of the speaker diarization correction model reported in [Efstathiadis et al. (2024)](https://arxiv.org/abs/2406.04927). In this version it is supported only on devices with a CUDA-enabled GPU.

To use this function request model access at [https://huggingface.co/bklynhlth](https://huggingface.co/bklynhlth). and specifically for the model you are looking to use. We have made publicly available the weights of the ensemble model from Efstathiadis et al. 2024 and its quantized version using GPTQ. The function then downloads the weights of the model selected and hosts it on the local machine. It then uses that hosted model to correct diarization of the transcription JSON input.


#### 2.1 - Speaker Diarization Correction

This function corrects speaker labeling across json transcription output from WhisperX or AWS transcribe. In the background it uses an LLM fine-tuned for speaker diarization (methods used to fine-tune that LLM can be found at Efstathiadis et al. 2024). The function extracts words and speaker labels from the transcription JSON, segments it into smaller transcription-prompts, passes each segment through the LLM, recombines the outputs of the LLM and recreates the JSON by changing the necessary speaker labels in the same format as the input.

By default the `willisdiarize_parallel` parameter is set to 1 (which indicates parallel processing is in place), but it can be set to 0 to disable that and process the segments iteratively.


---



### 3 - Inputs 

#### 3.1 - `transcript_json`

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

#### 3.2 - `model_name`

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

<li>bklynhlth/WillisDiarize-v1

<li>bklynhlth/WillisDiarize-v1-quantized
</li>
</ul>
   </td>
  </tr>
</table>


#### 3.3 - `huggingface_token`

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



### 4 - Outputs

#### 4.1 - `transcript_json_corrected`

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
   <td>Same format json as output from speech transcription function, but with modified speaker labels
   </td>
  </tr>
</table>



---



### 5 - Dependencies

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
   <td><a href="https://github.com/UKPLab/sentence-transformers">sentence_transformers</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>A pre-trained BERT-based sentence transformer model to compute the similarity between the speech for speaker identification.
   </td>
  </tr>
  <tr>
   <td><a href="https://huggingface.co/docs/transformers/en/index">transformers</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>To access the diarization correction model from HuggingFace.
   </td>
  </tr>
</table>



---



### 6 - References


Efstathiadis, G., Yadav, V., & Abbas, A. (2024). LLM-based speaker diarization correction: A generalizable approach. arXiv.org. https://arxiv.org/abs/2406.04927