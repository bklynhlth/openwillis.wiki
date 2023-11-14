<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.739 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Tue Nov 14 2023 15:29:32 GMT-0800 (PST)
* Source doc: 3 – Release Notes
* Tables are currently converted to HTML tables.
----->



### OpenWillis v1.6


### Release date: Wednesday November 15th, 2023

Version 1.6 brings significant changes leading to flexibility in speech transcription, speaker separation, and subsequent quantification of speech characteristics. 

The user is now able to easily choose between different models for speech transcription and separate audio files with multiple speakers regardless of speech transcription model used. The speech characteristics function has been updated to support outputs from any of these routes.

If you have feedback or questions, please [reach out](mailto:openwillis@brooklyn.health).

**Contributors**



* [vjbytes102](https://github.com/vjbytes102)
* [anzarabbas](https://github.com/anzarabbas)

**General updates**

There are now three separate speech transcription functions: one using Vosk, one using WhisperX, and one using Amazon Transcribe, each with its own pros and cons as described below.


<table>
  <tr>
   <td>Speech Transcription with Vosk
   </td>
   <td>Speech transcription conducted locally on a user’s machine; needs fewer computational resources but is less accurate
   </td>
  </tr>
  <tr>
   <td>Speech Transcription with Whisper
   </td>
   <td>Speech transcription conducted locally on a user’s machine; needs greater computational resources but is more accurate
   </td>
  </tr>
  <tr>
   <td>Speech Transcription with AWS
   </td>
   <td>Speech transcription conducted via the Amazon Transcribe API; requires (typically) paid access to the API and AWS resources
   </td>
  </tr>
</table>


The first speech transcription function does not provide speaker labels, whereas the latter two do. Consequently, there are now two different speaker separation functions:


<table>
  <tr>
   <td>Speaker Separation without Labels
   </td>
   <td>Separates a source audio file with multiple speakers into individual audio files, one for each speaker, without needing prior labeling of speakers in the transcript JSON
   </td>
  </tr>
  <tr>
   <td>Speaker Separation with Labels
   </td>
   <td>Separates a source audio file with multiple speakers into individual audio files, one for each speaker, assuming prior labeling of speakers in the transcript JSON
   </td>
  </tr>
</table>


Finally, the Speech Characteristics function has been updated to support JSON transcripts from each of the speech transcription functions. It also contains bug fixes that were leading to certain variables not being calculated in certain contexts.


---


### OpenWillis v1.5

**Release date**: Thursday Oct 5th, 2023

Version 1.5 brings refined methods for speech transcription and speaker separation. OpenWillis is now able to use Whisper for speech transcription. This integration ensures consistent transcription accuracy, whether processed locally or on cloud-based servers, and introduces support for multiple languages.

If you have feedback or questions, please [reach out](mailto:openwillis@brooklyn.health).

**Contributors**



* [vjbytes102](https://github.com/vjbytes102)
* [anzarabbas](https://github.com/anzarabbas)

**General updates**

The speech transcription and speaker separation functions have been updated to allow for a processing workflow similar to that of the cloud-based speech transcription and speaker separation functions through the integration of Whisper as one of the transcription models available. This also prompted a revision to the Speech Characteristics function so that it may support JSON files produced by Whisper.

**Speech transcription v2.0**

The new speech transcription function can now use WhisperX to transcribe speech to text, which can label speakers in the case of multiple speakers and has integrated speaker identification in case of structured clinical interviews.

**Speaker separation v2.0**

The speaker separation function has been updated to support JSON files with labeled speakers that the user can now obtain by leaning on WhisperX during speech transcription. In this scenario, it simply splits the speakers based on the labels in the JSON file. 

**Speech characteristics v2.1**

The speech characteristics function now supports JSON files acquired through WhisperX. All output variables remain the same.


---


### OpenWillis v1.4

**Release date**: September 26th, 2023

Version 1.4 includes support for analysis of MADRS clinical interview recordings and addresses known bugs associated with certain functions in the previous release.

If you have feedback or questions, please [reach out](mailto:openwillis@brooklyn.health).


#### Contributors



* [vjbytes102](https://github.com/vjbytes102)
* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)
* [anzarabbas](https://github.com/anzarabbas)


#### General updates



* Updated `requirements.txt` to address issue with the [eye blink rate v1.0](https://github.com/bklynhlth/openwillis/wiki/Eye-blink-rate-v1.0) function
* The `summary` output in all functions is now one row to maintain consistency across functions; the facial expressivity and emotional expressivity functions were updated to achieve this.


#### Facial expressivity v2.0

The facial expressivity function now allows for more nuance when analyzing facial expressivity in specific areas of the face. Previously, the function would output expressivity either in one of several hundred landmarks or in the face as a whole. The new version now has variables for overall expressivity in the lower face, upper face, lips, and eyebrows. It also has a mouth open vs. closed indicator.

We hope that these updates make the function more useful to researchers studying behaviors such as flattened affect in schizophrenia or facial tremors in motor disorders such as Parkinson’s Disease.


#### Speech transcription cloud v1.1

The speech transcription cloud function was previously able to identify each speaker as a clinician or a participant in addition to simply labeling them as `speaker0` or `speaker1`. This was only supported if the audio file contained a recording of a PANSS interview. The function has now been updated to support MADRS interviews that follow the Structured Interview Guide for the MADRS (SIGMA).


#### Speaker separation v1.1

For researchers using the local workflow for speech transcription and speaker separation rather than the cloud-based functions, we have also updated the speaker separation function to support speaker identification for MADRS recordings.


---


### OpenWillis v1.3

**Release date**: August 17th, 2023

Version 1.3 now supports multi-speaker speech analysis and video-based eye blink detection.

If you have feedback or questions, please [reach out](mailto:openwillis@brooklyn.health)


#### Contributors



* [vjbytes102](https://github.com/vjbytes102)
* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)
* [anzarabbas](https://github.com/anzarabbas)


#### General updates



* Updated versions for dependencies for improved optimization:
    * Tensorflow: 2.9.0 to 2.11.1
    * Protobuf: 3.20.0 to 3.20.2


#### [Speech characteristics v2.0](https://github.com/bklynhlth/openwillis/wiki/Speech-characteristics-v2.0)

Version 2.0 of the speech characteristics function processes multi-speaker JSONs, allowing user-selected speaker analysis. Outputs are now segmented by word, phrase, turn, and overall file. Refer to [speech transcription cloud v1.0](https://github.com/bklynhlth/openwillis/wiki/Speech-transcription-cloud-v1.0) on how to acquire labeled transcripts.


#### [Eye blink rate v1.0](https://github.com/bklynhlth/openwillis/wiki/Eye-blink-rate-v1.0)

The new eye blink rate function allows for precise quantification of both basic blink rates and blink characteristics from videos of an individual.


#### [Speaker separation cloud v1.0](https://github.com/bklynhlth/openwillis/wiki/Speaker-separation-cloud-v1.0)

For improved scalability, we’ve isolated speaker separation based on pre-labeled multi-speaker JSONs into its own function. The existing speaker separation v1.1 function will be meant to work on JSONs without speaker labels.


---


### OpenWillis v1.2

**Release date**: June 14th, 2023

The v1.2 release improves OpenWillis’ speech analysis capabilities and improves processing workflows.

If you have feedback or questions, please do [reach out](mailto:openwillis@brooklyn.health).


#### Contributors



* [vjbytes102](https://github.com/vjbytes102)
* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)
* [anzarabbas](https://github.com/anzarabbas)


#### General updates



1. For better accessibility, all method description documentation has been moved from Google Docs to the repo’s [wiki](https://github.com/bklynhlth/openwillis/wiki)––a much more appropriate place for it. 
2. The example uses from the notebook included in the code have been moved to the same methods description documents in the [wiki](https://github.com/bklynhlth/openwillis/wiki), consolidating this information in one place.


#### Repository updates

We have restructured the folder organization: Functions are now categorized based on the modality of data they process. This will feel more intuitive to independent contributors.


#### Function updates

We've separated speech transcription into two functions:



1. **Speech transcription v1.1**: This uses locally executable models for speech transcription, maintaining the functionality of the previous version of the same method.
2. **Speech transcription cloud v1.0**: This new function uses cloud-based models for speech transcription, specifically incorporating Amazon Transcribe. Users must input their own AWS credentials for this. A notable feature of this version is its ability to label speakers in a dual-speaker audio file. In the case of clinical interview recordings, speakers can also be identified as 'clinician' or 'participant', with these labels included in the outputted JSON.

The speaker separation function has been updated to accommodate both transcription workflows:



1. The locally executable models that separate speakers remain the same, the difference being that they use the JSON output from the **speech transcription v1.1** function for improved efficiency.
2. For when the user employs the **speech transcription cloud v1.0** function to get a JSON with speaker labels included, the speaker separation function can simply use those labels to separate the audio into individual files for each speaker. This is a _much_ faster option.

In response to these function modifications, we are also releasing **speech characteristics v1.1**, which enables users to choose which speaker they wish to calculate speech characteristics from thanks to the labeling included in the output JSON file from the cloud-based speech transcription function.
