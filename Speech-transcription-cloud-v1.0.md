<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 2.469 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Wed Jun 14 2023 13:40:52 GMT-0700 (PDT)
* Source doc: Speech transcription cloud v1.0 methods 
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>July 13, 2023
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>OpenWillis v1.2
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


### 1 – Use


```
import openwillis as ow

json, transcript = ow.speech_transcription_cloud(filepath = 's3://bucket/file.wav', model = 'aws', language = 'en-US', region = 'us-east-1', job_name = 'test', ShowSpeakerLabels = True,
MaxSpeakerLabels = 2, access_key = 'xxxx', secret_key = 'xxxx', c_scale = 'panss')
```



---


### 2 – Methods

This function uses [Amazon Transcribe](https://aws.amazon.com/transcribe/) to transcribe speech into text. Future versions of it will give the user flexibility to utilize other cloud-based transcription tools such as those offered by Azure or Google Cloud Platform.

Compared to the locally-running `speech_transcription` function, the cloud-based version can support [more languages](https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html), multiple speakers, and is arguably more accurate. However, the user is expected to have AWS configured on their system and input access and secret keys that will allow the function to utilize their AWS account. To learn about how to set up AWS, [check out their documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html).

The function has two outputs. The `json` output contains start times, end times, transcription confidence scores, and (in case `ShowSpeakerLabels` is true) speaker labels. The `json` also serves as an input to both the `speaker_separation` and `speech_characteristics` functions. The transcript output is simply a string of the entire transcription.

 


#### 2.1 – Speaker separation

In the case of two speakers, each word in the output `json` is by default labeled either `speaker0` or `speaker1`. This is done automatically by AWS. Using these labels, the user can process only the speech of a specific speaker for speech characteristics using the `speech_characteristics` function, which allows for filtering of the input `json` by speaker label before further processing.


#### 2.2 – Speaker identification

In case the audio file is of a structured clinical interview such as the [PANSS](https://en.wikipedia.org/wiki/Positive_and_Negative_Syndrome_Scale), the user can input the name of the scale in the `c_scale` argument and the function will use what it knows about the PANSS to automatically label the `clinician` and the `participant` instead of the `speaker0` and `speaker1` labels.

To perform transcription comparison, the function employs a technique described [here](https://huggingface.co/sentence-transformers/bert-base-nli-mean-tokens). It systematically compares (semantic comparison) the transcribed text for each expected rater's prompt (currently, we have implemented this check specifically for PANNS prompts only). It then computes probability scores for the top five prompts that are deemed most probable to be present. These scores are subsequently averaged. By comparing the results, the transcribed text with the higher overall probability score is assigned the label of the clinician, whereas the other file is designated as belonging to the participant.


---


### 3 – Inputs


#### 3.1 – `filepath`


<table>
  <tr>
   <td>Type
   </td>
   <td>str
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>URI path to audio file on S3 bucket; include all files format supported by AWS
   </td>
  </tr>
</table>



#### 3.2 – `language`


<table>
  <tr>
   <td>Type
   </td>
   <td>default is ‘<code>en-US</code>’ i.e. US English; 
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Amazon transcribe language codes: <a href="https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html">https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html</a>. 
   </td>
  </tr>
</table>



#### 3.3 – `region`


<table>
  <tr>
   <td>Type
   </td>
   <td>default is ‘<code>us-east-1</code>’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>aws region code
   </td>
  </tr>
</table>



#### 3.4 – `job_name`


<table>
  <tr>
   <td>Type
   </td>
   <td>default is ‘<code>transcribe_job_01</code>’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>name of the transcription job, required by aws
   </td>
  </tr>
</table>



#### 3.5 – `ShowSpeakerLabels`


<table>
  <tr>
   <td>Type
   </td>
   <td>Boolean; optional, default is True
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Identifies and labels different speakers in audio or video transcriptions 
   </td>
  </tr>
</table>



#### 3.6 – `MaxSpeakerLabels`


<table>
  <tr>
   <td>Type
   </td>
   <td>Boolean; optional, default is 2
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>This parameter sets the maximum number of speakers to be identified and labeled in audio or video transcriptions.
   </td>
  </tr>
</table>



#### 3.7 – `c_scale`


<table>
  <tr>
   <td>Type
   </td>
   <td>str; optional, default c_scale = ‘’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>In case the user wants to identify the speaker (clinician vs. participant) in the transcribed <code>json</code>, they can enter the name of the clinical scale that the audio file is capturing as an optional parameter. The function currently only supports <code>'panss</code>’.
   </td>
  </tr>
</table>



#### 3.8 – `access_key`


<table>
  <tr>
   <td>Type
   </td>
   <td>str; optional, default access_key = ‘’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A unique credential used to authenticate and authorize access to AWS (Amazon Web Services) resources and services. In case the user is  running from their AWS account (e.g., from within their EC2 instance), they do not need to enter this. Only enter if running from local machine.
   </td>
  </tr>
</table>



#### 3.9 – `secret_key`


<table>
  <tr>
   <td>Type
   </td>
   <td>str; optional, default secret_key = ‘’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A unique credential used to authenticate and authorize access to AWS (Amazon Web Services) resources and services. In case the user is  running from their AWS account (e.g., from within their EC2 instance), they do not need to enter this. Only enter if running from local machine.
   </td>
  </tr>
</table>



---


### 4 – Outputs


#### 4.1 – `json`


<table>
  <tr>
   <td>Type
   </td>
   <td>json
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td><code>json</code> output that lists each word transcribe, the confidence level associated with that word’s transcription, its utterance start time,end time and labeled speaker for those time point
   </td>
  </tr>
</table>



#### 4.2 – `transcript`


<table>
  <tr>
   <td>Type
   </td>
   <td>str
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>string with entire transcription and no punctuation 
   </td>
  </tr>
</table>



---


### 5 – Dependencies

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

