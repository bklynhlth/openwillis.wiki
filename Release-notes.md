## OpenWillis v2.3

**Release date:** Wednesday November 20th, 2024

Version 2.3 introduces new capabilities for preprocessing audio recordings for improved vocal acoustics analysis and speaker separation functionality. It also introduces a new feature to identify, extract, and analyze instances of sustained phonations within free speech for advanced acoustic analysis. 

If you have feedback or questions, please bring it up in the [Discussions](https://github.com/bklynhlth/openwillis/discussions) tab. 

**Contributors**



* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)
* [vjbytes102](https://github.com/vjbytes102)
* [Kcmcveigh](https://github.com/kcmcveigh)
* [maworthington](https://github.com/maworthington)

**Audio Preprocessing v1.0** 

This new function implements preprocessing steps to enhance the quality and consistency of audio files for improved downstream vocal acoustics and speech characteristics analysis. It employs volume standardization, resampling, and DC offset methods to account for factors introducing variance related to devices, participant distance from microphone, faulty equipment, and background noise. 

**Phonation Acoustics v1.0**

This new function isolates instances of sustained phonations from an audio file containing free speech, standardizes them, and processes them for advanced vocal acoustic analysis. This function is currently in an experimental phase – we are excited to see it in action and welcome feedback on its performance. 

**Speech Characteristics v3.2**

This function now has added features to account for speech length for higher-order measures such as lexical diversity, coherence, and semantic perplexity. Users can now examine lexical diversity, word repeat percentage, and phrase repeat percentage using different window sizes. Semantic perplexity is now calculated on a range of smaller window sizes for more precise measurement. Coherence measures now have the option of requiring a minimum turn length. 

**Speaker Separation with Labels v1.1**

In this version, we have added the option to normalize the volume of audio files after speaker separation. We also adjusted speaker separation to occur at the turn level as opposed to the word level, resulting in a more natural sounding output audio file. 

**Speaker Separation without Labels v1.1**

The function now has the option to normalize the volume of audio files after speaker separation. We also adjusted speaker separation to occur at the turn level as opposed to the word level, resulting in a more natural sounding output audio file. 

### OpenWillis v2.2

**Release date:** Wednesday August 14th, 2024

Version 2.2 introduces new capabilities to improve speaker labeling during speaker separation. It also introduces new features for preprocessing videos with multiple speakers to better support downstream facial expressivity and emotional expressivity features.     

If you have feedback or questions, please bring it up in the Discussion tab. 

**Contributors**



* [GeorgeEfstathiadis](https://github.com/GeorgeEfstathiadis)
* [vjbytes102](https://github.com/vjbytes102)
* [Kcmcveigh](https://github.com/kcmcveigh)
* [maworthington](https://github.com/maworthington)

**WillisDiarize v1.0**

A new function was added for correcting speaker labeling errors after speech transcription. This function takes the JSON file of a transcript as input, passes it through an ensemble LLM model, and outputs the corrected JSON file. 

**WillisDiarize AWS v1.0**

WillisDiarize AWS performs the same task as the previous function. However, it is best suited for users that are operating within their own EC2 instance. This function assumes the user has already deployed the WillisDiarize model as a SageMaker endpoint (see [Getting Started](https://github.com/bklynhlth/openwillis/wiki/Getting-started) page for instructions). 

**Speech transcription with AWS v1.2 / Speech transcription with Whisper v1.2**

Updated to add the option of implementing the WillisDiarize functions to correct speaker labeling errors prior to creating the JSON output file. 

**Speech characteristics v3.1**

Added functionality to only compute sets of speech coherence variables if desired, to avoid unnecessary computational burden, using the `option` parameter.

**Vocal acoustics v2.1**

Updated to include the option to calculate framewise summary statistics only for voiced segments longer than 100ms. 

**Video preprocessing for faces v1.0**

This function adds preprocessing capabilities for video files containing the face of more than one individual. For contexts such as video calls and recordings of clinic visits, this function detects unique faces; the output can be used to apply the `facial_expressivity` and `emotional_expressivity` functionings to a unique face in a video

**Video cropping v1.0**

This function, designed to be used in conjunction with `preprocess_face_video` , allows the user to adjust parameters related to cropping and trimming videos to extract frames for each unique face. 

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
