<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 1.483 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Fri Oct 27 2023 06:05:47 GMT-0700 (PDT)
* Source doc: Speech transcription with AWS v1.0 methods
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>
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


## 1 – Use


```
import openwillis as ow

transcript_json, transcript_text, transcript_summary = ow.speech_transcription_aws(s3uri = '', language = '', region = '', job_name = '', access_key = '', secret_key = '', speaker_labels = '', max_speakers = '', context = '')
```



---


## 2 – Methods

This function transcribes speech into text using [Amazon Transcribe](https://aws.amazon.com/transcribe/). It assumes the user has (a) an AWS account and (b) the source audio saved in an S3 bucket on AWS. It is best suited for researchers whose data is stored on AWS S3 and who are conducting their work using EC2 instances. To learn about how to set up AWS, [visit their documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html).

The user will need to provide the S3 URI for the source audio they are trying to transcribe.

The user will also need to specify the language in the file; the default is US English. To see a list of supported languages and associated codes, see the [AWS supported languages documentation](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html).

The user will need to specify the AWS region as well as a job name. The job name can be any string the user wishes to describe their transcription job. 

Most importantly, the user will need to provide their AWS access key and secret key to be able to successfully call the function. The only exception to this is if the user is running the function from within an EC2 instance that by default has Amazon Transcribe access.


#### 2.2.1 – Transcription only

In case of a straightforward transcription, the function simply passes the source audio through the Amazon Transcribe API.

In `transcript_json`, a word-by-word transcript is saved as a JSON.

In `transcript_text`, a string of the entire transcript, including punctuation, is saved.


#### 2.2.2 – Transcription + Speaker labeling

When the source audio contains multiple speakers, the user may specify `speaker_labels = 'True'` to enable speaker labeling in the output JSON. The default value here is set to `'False'`.

When speaker labeling is enabled, the JSON output will label each speaker in the source audio word-by-word as `speaker0`, `speaker1`, `speaker2`, and so on. AWS limits labeling to 10 speakers.

If the number of speakers in the source audio is known to the user, they may specify `max_speakers = n` to limit the number of speakers that will be labeled. Please note that this is only an upper limit. If the model detects fewer than the expected number of speakers, it will output the JSON as such.

As is to be expected, speaker labeling is not 100% accurate.

To allow for troubleshooting, when speaker labeling is occurring, the function will output a `transcript_summary`, a pandas dataframe with details on the speaker labeling conducted:


<table>
  <tr>
   <td><code>speaker</code>
   </td>
   <td><code>words</code>
   </td>
   <td><code>percentage</code>
   </td>
  </tr>
  <tr>
   <td><code>speaker0</code>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>speaker1</code>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>...</code>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>


In this table, there will be a row for each speaker, with the `words` column specifying the number of words that were assigned to that speaker. The `percentage` column will divide the number of words spoken by that speaker by the total number of words in the source audio; all rows in this column should add up to 100.


#### 2.2.3 – Transcription + Speaker labeling + Speaker identification

If the source audio is a recording of a structured clinical interview, the user may specify the scale being administered using the `context` parameter and the function will automatically identify which of the speakers is the clinician and which of the speakers is the participant.

Then, at the individual word level, the speaker label is changed to either `clinician` or `participant`. 

Note: When context is specified, the function assumes that the source audio contains two speakers and sets `speaker_labels = 'True'` and `max_speakers = 2`. These no longer need to be specified by the user.

Currently supported contexts are two clinical scales:



* MADRS, conducted in accordance with SIGMA, for which `context = 'madrs'`.
* PANSS, conducted in accordance with the SCI-PANSS, for which `context = 'panss'`.

Speaker identification is done by comparing the transcribed text with expected rater prompts from the clinical scale. This comparison is done using a pre-trained multilingual [sentence transformer](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) model, which works by mapping different sentences to the pre-trained embedding space, based on their underlying meaning. The embeddings are compared using cosine similarity. The closer the embeddings are in similarity, the more similar they are in meaning. The speaker whose audio more closely matches the expected rater prompts is labeled as the `clinician`, while the other speaker is labeled as the `participant`. This comparison is done in a manner that is agnostic of the language the speech is in.


---


## 3 – Inputs


### 3.1 – `s3uri`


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
   <td>URI path to audio file on S3 bucket; include all files format supported by AWS
   </td>
  </tr>
</table>



### 3.2 – `language`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; default is ‘<code>en-US</code>’ i.e. US English; 
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Amazon transcribe language codes: <a href="https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html">https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html</a>. 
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



### 3.4 – `job_name`


<table>
  <tr>
   <td>Type
   </td>
   <td>String; default is ‘<code>transcribe_job_01</code>’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Name of the transcription job, required by AWS
   </td>
  </tr>
</table>



### 3.5 – `access_key`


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



### 3.6 – `secret_key`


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



### 3.7 – `speaker_labels`


<table>
  <tr>
   <td>Type
   </td>
   <td>Boolean; optional, default is False
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Identifies and labels different speakers in audio or video transcriptions 
   </td>
  </tr>
</table>



### 3.8 – `max_speakers`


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
   <td>This parameter sets the maximum number of speakers to be identified and labeled in audio or video transcriptions.
   </td>
  </tr>
</table>



### 3.9 – `context`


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


### 4.1 – `transcript_json`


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
   <td>This is a word-by-word transcript saved as a JSON
   </td>
  </tr>
</table>



### 4.2 – `transcript_text`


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
   <td>The transcription compiled into a string.
   </td>
  </tr>
</table>



### 4.3 – `transcript_summary`


<table>
  <tr>
   <td>Type
   </td>
   <td>Pandas dataframe
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A dataframe that contains speaker labeling details 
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
   <td><a href="https://github.com/UKPLab/sentence-transformers">SentenceTransformer</a> 
   </td>
   <td>Apache 2.0
   </td>
   <td>A pre-trained BERT-based sentence transformer model to compute the similarity between the speech.
   </td>
  </tr>
</table>

