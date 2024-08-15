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

transcript_json_corrected, willisdiarize_status = ow.diarization_correction_aws(transcript_json = ‘’, endpoint_name = ‘’, region = ‘’, access_key = ’’, secret_key = ’’, parallel_processing = ‘’)
```



---


## 2 - Methods 

This function allows use of the speaker diarization correction model presented in [Efstathiadis et al. (2024)](https://arxiv.org/abs/2406.04927).

It assumes the user has already deployed the WillisDiarize model as a SageMaker endpoint. For instructions on how to do this, see the  [Getting Started](https://github.com/bklynhlth/openwillis/wiki/Getting-started) page.

JSON outputs from the Speech Transcription WhisperX and Speech Transcription AWS functions are supported.

This function can also be called from within the Speech Transcription AWS function.

By default the `willisdiarize_parallel` parameter is set to 1 (which indicates parallel processing is in place), but it can be set to 0 to disable that and process the segments iteratively.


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



### 3.2 – `endpoint_name`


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



### 3.3 – `region`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; default is ‘<code>us-east-1</code>’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>AWS region code
   </td>
  </tr>
</table>



### 3.4 – `access_key`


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



### 3.5 – `secret_key`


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



### 3.6 – `parallel_processing`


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



### 4.2 – `willisdiarize_status`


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


## 5 – Dependencies

There are no dependencies required for this function. 


---



## 6 - References


Efstathiadis, G., Yadav, V., & Abbas, A. (2024). LLM-based speaker diarization correction: A generalizable approach. arXiv.org. https://arxiv.org/abs/2406.04927