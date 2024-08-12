<!-----



Conversion time: 0.557 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β35
* Thu Mar 21 2024 12:34:44 GMT-0700 (PDT)
* Source doc: 3 – Release Notes
----->

### OpenWillis v2.2

**Release date:** Friday August 9th, 2024

Version 2.2 introduces new capabilities to improve speaker labeling during speaker separation. It also introduces new features for preprocessing videos with multiple speakers to better support downstream facial expressivity and emotional expressivity features.     

If you have feedback or questions, please bring it up in the Discussion tab. 

**Contributors**
* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)
* [vjbytes102](https://github.com/vjbytes102)
* [anzarabbas](https://github.com/anzarabbas)
* [Kcmcveigh](https://github.com/kcmcveigh)
* [maworthington](https://github.com/maworthington)


**WillisDiarize v1.0 / WillisDiarize AWS v1.0**

A new function was added for correcting speaker labeling errors during speaker separation. This function takes the JSON file of a transcript as input, passes it through an ensemble LLM model, and outputs the corrected JSON file. 

WillisDiarize AWS performs an identical function as WillisDiarize; however, when running this function for diarization correction, the transcription will be transferred to the AWS server of Brooklyn Health for processing.

This function is outlined in more detail in [Efstathiadis et al., 2024](https://arxiv.org/pdf/2406.04927). 


**Speech Transcription with AWS v1.2 / Speech Transcription with Whisper v1.2**

Updated to add the option of implementing the WillisDiarize function to correct speaker labeling errors prior to creating the JSON output file. 


**Speech characteristics v3.1**

Added functionality to only compute sets of speech coherence variables if desired, to avoid unnecessary computational burden, using the option parameter.


**Vocal acoustics v2.1**

Updated to include the option to calculate framewise summary statistics only for voiced segments longer than 100ms. 


**Video preprocessing v1.0**

This new function adds preprocessing capabilities for video files with more than one speaker. For contexts such as video calls and recordings of clinic visits, this function detects unique faces and outputs data separately for each detected person. 


**General updates**

Updated Pyannote from 3.0.0 to 3.1.1 to match WhisperX dependencies.


### OpenWillis v2.1

**Release date:** Thursday March 21st, 2024

Version 2.1 adds new measures in vocal acoustics and speech characteristics analyses, specifically relating to MDD, Schizophrenia and Parkinson's Disease. It also increases support for speaker identification (in speech transcription functions) for more clinical interview scripts.

If you have feedback or questions, please bring it up in the Discussion tab

**Contributors**



* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)
* [vjbytes102](https://github.com/vjbytes102)
* [anzarabbas](https://github.com/anzarabbas)
* [maworthington](https://github.com/maworthington)

**Speech characteristics v3.0**

New measures based on recent reports in the scientific literature on speech characteristics associated with schizophrenia and depression; now includes variables such as speech coherence, sentence tangentiality, semantic perplexity, and improved measurement of parts of speech.

**Vocal acoustics v2.0**

New measures are added that are grouped in several categories:



* Relative variations and durations of pauses related to Parkinson’s Disease
* Depression related cepstral variables
* Vocal tremor variables (to be run in sustained vowel phonation)
* Advanced variables in Normalized Amplitude Quotient (NAQ), opening quotient (OQ) and Harmonic Richness Factor (HRF)

Added functionality to only compute sets of variables if desired, to avoid unnecessary computational burden, using the `option` parameter.

Removed:



* Min/max features, which we noticed were not useful or interpretable
* Pause characteristics (these were redundant with speech characteristics)

**Speech Transcription with AWS v1.1/ Speech Transcription with Whisper v1.1**

Added more clinical interview support for:



* HAM-A, conducted in accordance with Hamilton Anxiety Rating Scale (SIGH-A)
* CAPS past week conducted in accordance with DSM-5 (CAPS-5) Past Week Version
* CAPS past month conducted in accordance with DSM-5 (CAPS-5) Past Month Version
* CAPS DSM IV conducted in accordance with Clinician-Administered PTSD Scale For DSM-IV.
* MINI conducted in accordance with Version 7.0.2 for DSM-5
* CAINS conducted in accordance with CAINS (v1.0)


### OpenWillis v2.0

**Release date:** Monday February 5th, 2024

Version 2.0 adds support for GPS analysis and addresses potential issues caused by the `min_turn_length` functionality in the speech characteristics function.

If you have feedback or questions, please bring it up in the Discussions tab

**Contributors**



* [vjbytes102](https://github.com/vjbytes102)
* [anzarabbas](https://github.com/anzarabbas)
* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)

**General updates**

Upgraded requirements, by bumping transformers to ​​version 4.36.0 and downgrading Vosk to version 0.3.44 as to avoid installation issues on MacOS.

**Speech characteristics v2.3**

Updated logic for calculating variables that are affected when a minimum turn length is specified

**GPS analysis v1.0**

A new function for GPS analysis was added; it calculates clinically meaningful measures from passively collected GPS data. Specifically we measure things such as:



* Time and speed of travel
* Time spent idle
* home related variables, such as time spent at home and maximum distance from home


---

See [release notes for previous versions of OpenWillis](https://github.com/bklynhlth/openwillis/wiki/Release-notes-V1)
