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

transcript_json_corrected, willisdiarize_status = ow.diarization_correction_aws(transcript_json = ‘’, endpoint_name = ‘’, region = ‘’, access_key = ’’, secret_key = ’’, parallel_processing = ‘’)
```



---


### 2 - Methods 

This function allows use of the speaker diarization correction model reported in [Efstathiadis et al. (2024)](https://arxiv.org/abs/2406.04927).

This function assumes that you have already deployed the WillisDiarize model as a SageMaker endpoint. To deploy the SageMaker endpoint, follow the instructions found at the [Getting started page](https://github.com/bklynhlth/openwillis/wiki/Getting-started).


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

#### 3.2 - `endpoint_name`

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
   <td>Name of the deployed SageMaker endpoint (LLM) for diarization correction
   </td>
  </tr>
</table>

#### 3.3 - `region`

<table>
  <tr>
   <td>Type
   </td>
   <td>String; default is ‘us-east-1’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>AWS region code
   </td>
  </tr>
</table>

#### 3.4 - `access_key`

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
   <td>The unique credential used to authenticate and authorize access to AWS resources and services. In case the user is running from their AWS account (e.g., from within their EC2 instance), they do not need to enter this. Only enter if running from a local machine.
   </td>
  </tr>
</table>

#### 3.5 - `secret_key`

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
   <td>A unique credential used to authenticate and authorize access to AWS resources and services. In case the user is  running from their AWS account (e.g., from within their EC2 instance), they do not need to enter this. Only enter if running from a local machine.
   </td>
  </tr>
</table>

#### 3.6 - `parallel_processing`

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
   <td>Option for parallel processing of chunks created during preprocessing. Set to 1 for parallel and to 0 for iterative processing. Default is 1.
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

#### 4.2 - `willisdiarize_status`

<table>
  <tr>
   <td>Type
   </td>
   <td>Boolean
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>True if diarization correction was performed successfully, False if failed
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
</table>



---



### 6 - References


Efstathiadis, G., Yadav, V., & Abbas, A. (2024). LLM-based speaker diarization correction: A generalizable approach. arXiv.org. https://arxiv.org/abs/2406.04927