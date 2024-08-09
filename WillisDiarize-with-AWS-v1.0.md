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

transcript_json_corrected, willisdiarize_status = ow.diarization_correction_aws(transcript_json = ‘’, endpoint_name = ‘’, context = ‘’, region = ‘’, access_key = ’’, secret_key = ’’, parallel_processing = ‘’)
```



---


### 2 - Methods 

Note: When running this function for diarization correction, the transcription will be transferred to AWS server of Brooklyn Health for processing.


#### 2.1 - Speaker Diarization Correction 

This function corrects speaker labeling across json transcription output from WhisperX or AWS transcribe. In the background it uses an LLM fine-tuned for speaker diarization (methods used to fine-tune that LLM can be found at Efstathiadis et al. 2024). The function can be thought of as a process of 3 steps; pre-processing, LLM correction and post-processing.

The user will need to specify the AWS region as well as the endpoint name of the deployed LLM. Most importantly, the user will need to provide their AWS access key and secret key to be able to successfully call the function. The only exception to this is if the user is running the function from within an EC2 instance that by default has SageMaker access. The user can also specify whether they want to process all the segments of the transcription in parallel or iteratively (due to machine constraints).

During **pre-processing**, transcribed words and their speaker labels are extracted from the ASR output. The text is standardized by removing all punctuation and lower casing the text. The pairs of word-labels are then split into a set of smaller chunks (each chunk with approximately 2,000 words) to pass through the LLM. Each chunk is then diarized and formatted using the prompt template which was used during fine-tuning.

Example prompt:

“””
_### Instruction_

_In the speaker diarization transcript below, some words are potentially misplaced. Please correct those words and move them to the right speaker. Directly show the corrected transcript without explaining what changes were made or why you made those changes:_


_<spk:1> hi there what’s your name my name_
_<spk:2> is john what about you i’m_
_<spk:1> jack how do you do_

_### Answer_
_“””_


By default the `parallel_processing` parameter is set to 1 (which indicates parallel processing is in place), but it can be set to 0 to disable that and process the segments iteratively.

To perform the **correction using the fine-tuned LLM**, we call on an API of the deployed model in SageMaker and iterate across all prompts. Then we return the results from the API to perform post-processing. Details for the model methods used in correcting speaker labeling are described in Efstathiadis et al. 2024.

To properly parse the results we need to perform a few steps in **post-processing**. First we use the completion parser (Efstathiadis et al. 2024) to extract only the relevant part of the LLM output (everything that was generated after the ‘### Answer’ part) and extract from that (in a process that is the opposite of the diarization) the words and speaker labels of the modified transcription. Sometimes LLMs tend to hallucinate and (1) modify some words or (2) continue to expand the transcript beyond what was given at input. For issue number 2 there is not much we can do and if we detect the output is more than 1.5 times the input in number of words we simply don’t modify that part. For issue number 1, we apply the Transcript-Preserving Speaker Transfer (TPST) algorithm (Wang et al., 2024) to transfer the speaker labels from the modified prompt to the original prompt in order to ensure the words remain the same and the two only differ in speaker labeling. Finally we combine the speaker labels across each chunk to create the corrected speaker labels for the entire transcription.

Final step is to change the speaker labels in the json output of the ASR, so that the original words and timings remain the same and we only change the assigned speaker. The output of the function is in the same format as the original json input, which can be used for downstream processing.



#### 2.2 - Speaker Diarization Correction + Speaker Identification 

If the source audio is a recording of a structured clinical interview, the user may specify the scale being administered using the context parameter and the function will automatically identify which of the speakers is the clinician and which of the speakers is the participant.

Then, at the individual word level, the speaker label is changed to either `clinician` or `participant`. 

Currently supported contexts are the following clinical scales:

* MADRS, conducted in accordance with SIGMA, for which `context` = `'madrs'`.
* PANSS, conducted in accordance with the SCI-PANSS, for which `context` = `'panss'`.
* HAM-A, conducted in accordance with Hamilton Anxiety Rating Scale (SIGH-A), for which `context` = `'ham-a`'.
* CAPS past week conducted in accordance with DSM-5 (CAPS-5) Past Week Version, for which `context` = `'caps-past-week`'.
* CAPS past month conducted in accordance with DSM-5 (CAPS-5) Past Month Version, for which `context` = `'caps-past-month`'.
* CAPS DSM IV conducted in accordance with Clinician-Administered PTSD Scale For DSM-IV, for which `context` = `'caps-iv`'.
* MINI conducted in accordance with Version 7.0.2 for DSM-5, for which `context` = `'mini`'.
* CAINS conducted in accordance with CAINS (v1.0), for which `context` = `'cains`'.

Speaker identification is done by comparing the transcribed text with expected rater prompts from the clinical scale. This comparison is done using a pre-trained multilingual [sentence transformer](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) model, which works by mapping different sentences to the pre-trained embedding space, based on their underlying meaning. The embeddings are compared using cosine similarity. The closer the embeddings are in similarity, the more similar they are in meaning. The speaker whose audio more closely matches the expected rater prompts is labeled as the `clinician`, while the other speaker is labeled as the `participant`. This comparison is done in a manner that is agnostic of the language the speech is in.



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

#### 3.3 - `context`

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
   <td>In case the source audio is the recording of a known clinical scale, specification of the clinical scale. Current options are shown in methods above.
   </td>
  </tr>
</table>

#### 3.4 - `region`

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

#### 3.5 - `access_key`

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

#### 3.6 - `secret_key`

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

#### 3.7 - `parallel_processing`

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

Wang, Q., Huang, Y., Zhao, G., Clark, E., Xia, W., & Liao, H. (2024). DiarizationLM: Speaker Diarization Post-Processing with Large Language Models. arXiv (Cornell University). https://doi.org/10.48550/arxiv.2401.03506
