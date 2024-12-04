<table>
  <tr>
   <td>Date completed
   </td>
   <td>Sep 23, 2024
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>OpenWillis v2.3
   </td>
  </tr>
  <tr>
   <td>Researcher / Developer
   </td>
   <td>Georgios Efstathiadis
   </td>
  </tr>
</table>



---


## 1 – Syntax


```
import openwillis as ow

phonations_df, summ_df = ow.phonation_acoustics(audio_path = '', transcript_json = '', speaker_label = '')
```



---


## 2 – Methods

This function extracts instances of sustained phonations from an audio file, standardizes them, and processes them for advanced vocal acoustics measures. This function currently supports English speech samples only. 

Phonation samples are extracted from the audio file for a given speaker. The transcribed JSON file is used to extract samples of audio phonation from a free-speech audio file. The types of phonations that are currently supported and identified are the following: 'ah', 'uh', 'huh’, ‘eh’, ‘oh’, 'mm', 'hmm', 'hm', 'um'. The process for identifying and saving phonation segments is the following:



* Using the `transcript_json`, the timings of each phonation found for each speaker are extracted
* The identified phonations are then filtered to only include phonation segments that have a duration of more than 0.7 seconds
* For the remaining phonation segments, any silences more than 0.1 seconds in the beginning or the end of the segment are removed

The identified phonations are categorized using the types of sound they produce. Currently the types of phonations are grouped into the 'a', 'e', ‘o’ and ‘m’ sounds. The phonations produced are also volume standardized at -20dbfs average loudness to ensure downstream vocal measures are comparable and at the same scale.

After the phonations are extracted, `vocal_acoustics(option = 'advanced')` is applied on each audio signal separately to extract meaningful vocal acoustics measurements. In the output dataframe `phonations_df, `each row represents a single phonation’s summary statistics from the output of the vocal acoustics advanced function. In the output dataframe `summ_df,` the measures are grouped by type of phonation and averaged across phonations extracted.


### 2.1 - Vocal Acoustics Advanced measures

The existing `vocal_acoustics(option = 'advanced')` function computes measures relevant to phonations as detailed below. 



* First, a set of vocal acoustic properties that have framewise values are calculated through [Parselmouth](https://github.com/YannickJadoul/Parselmouth). This includes the following variables which are summarized using their mean, standard deviation, and range.These are calculated on voiced segments over 100ms only. Threshold of 100ms is chosen to only measure on meaningful segments of speech that were not detected by accident (Kovac et al., 2023):
    * [Fundamental frequency](https://en.wikipedia.org/wiki/Fundamental_frequency) (f0), measured in Hertz
    * [Formant frequencies](https://en.wikipedia.org/wiki/Formant) 1 through 4 (f1, f2, f3, and f4), measured in Hertz
    * Loudness, measured in decibels
    * [Harmonics-to-noise ratio](https://www.sciencedirect.com/science/article/pii/S1877050918316739) (hnr)
* Parselmouth is used to calculate an additional set of variables that pertain to the entirety of the audio file:
    * [Jitter (absolute)](https://en.wikipedia.org/wiki/Jitter)
    * [Jitter (rap)](https://www.fon.hum.uva.nl/praat/manual/PointProcess__Get_jitter__rap____.html)
    * [Jitter (ppq5)](https://www.fon.hum.uva.nl/praat/manual/PointProcess__Get_jitter__ppq5____.html)
    * [Jitter (ddp)](https://www.fon.hum.uva.nl/praat/manual/PointProcess__Get_jitter__ddp____.html)
    * [Shimmer (absolute)](https://www.sciencedirect.com/science/article/pii/S2212017313002788)
    * Shimmer (db)
    * Shimmer (apq3)
    * Shimmer (apq5)
    * Shimmer (apq11)
    * Shimmer (dda)
    * [Glottal-to-noise excitation ratio](https://doi.org/10.1016/j.jvoice.2008.04.006)
* Additionally from the previous outputs the following measures are measured (Kovac et al., 2023):
    * Pitch variation (relF0SD), defined as a standard deviation of F0 contour of voiced segments longer than 100 ms relative to its mean
    * Speech Loudness variation (relSE0SD), defined as a standard deviation of energy of voiced segments longer than 100 ms relative to its mean
* The mean and variance of cepstral features are also calculated (Silva et al., 2021; Jiang et al., 2017; Dumpala et al., 2021; Berardi et al., 2023):
    * First 14 [Mel-Frequency Cepstral Coefficients (MFCCs)](https://ieeexplore.ieee.org/abstract/document/9955539), are a low dimension representation of the short-term power spectrum of a sound, based on a linear cosine transform of a log power spectrum on a nonlinear mel scale of frequency
    * [Cepstral Peak Prominence (CPP)](https://www.sciencedirect.com/science/article/pii/S1746809414000986), measure of breathiness and overall dysphonia
* Vocal tremor related statistics are also calculated from [tremor.praat](https://www.researchgate.net/publication/353261267_tremorpraat_305) (only if sustained phonation extracted is longer than 3 seconds; Brückl et al. 2018) and they include the following:
    * frequency contour magnitude (FCoM)
    * (maximum) frequency tremor cyclicality (FTrC)
    * number of frequency modulations above thresholds (FMoN)
    * (strongest) frequency tremor frequency (FTrF)
    * frequency tremor intensity index (FTrI) at FTrF
    * frequency tremor power index (FTrP) at FTrF
    * frequency tremor cyclicality intensity product (FTrCIP) at FTrF
    * frequency tremor product sum (FTrPS)
    * frequency contour harmonicity-to-noise ratio (FCoHNR)
    * amplitude contour magnitude (ACoM)
    * (maximum) amplitude tremor cyclicality (ATrC)
    * number of amplitude modulations above thresholds (AMoN)
    * (strongest) amplitude tremor frequency (ATrF)
    * amplitude tremor intensity index (ATrI)
    * amplitude tremor power index (ATrP)
    * amplitude tremor cyclicality intensity product (ATrCIP)
    * amplitude tremor product sum (ATrPS)
    * amplitude contour harmonicity-to-noise ratio (ACoHNR)
* Glottal features are also calculated. These include:
    * Average of [Harmonic Richness Factor (HRF),](https://pubs.aip.org/asa/jasa/article-abstract/90/5/2394/807823/Vocal-quality-factors-Analysis-synthesis-and) ratio of the sum of the harmonics amplitude and the amplitude of the fundamental frequency
    * Variability of [Harmonic Richness Factor (HRF)](https://pubs.aip.org/asa/jasa/article-abstract/90/5/2394/807823/Vocal-quality-factors-Analysis-synthesis-and)
    * Average [Normalized Amplitude Quotient (NAQ)](https://pubmed.ncbi.nlm.nih.gov/12186049/#:~:text=Normalized%20amplitude%20quotient%20(NAQ)%20is,waveforms%20estimated%20by%20inverse%20filtering.) for consecutive glottal cycles-> ratio of the amplitude quotient and the duration of the glottal cycle
    * Variability of [Normalized Amplitude Quotient (NAQ)](https://pubmed.ncbi.nlm.nih.gov/12186049/#:~:text=Normalized%20amplitude%20quotient%20(NAQ)%20is,waveforms%20estimated%20by%20inverse%20filtering.) for consecutive glottal cycles-> ratio of the amplitude quotient and the duration of the glottal cycle
    * Average [opening quotient (OQ)](http://www.glottopedia.org/index.php/Open_quotient) for consecutive glottal cycles-> rate of opening phase duration / duration of glottal cycle
    * Variability of [opening quotient (OQ)](http://www.glottopedia.org/index.php/Open_quotient) for consecutive glottal cycles-> rate of opening phase duration /duration of glottal cycle


---


## 3 – Inputs


### 3.1 – `audio_path`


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
   <td>path to audio file; can support .wav or .mp3 files
   </td>
  </tr>
</table>



### 3.2 – transcript_json


<table>
  <tr>
   <td>Type
   </td>
   <td>Dictionary
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Dictionary of the JSON file extracted from speech transcription for the audio file
   </td>
  </tr>
</table>



### 3.3 – speaker_label


<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional, default is ‘’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>If multiple speakers in the audio file select the speaker for which to calculate the phonation acoustics, if the audio file only includes a single speaker’s speech leave empty. 
   </td>
  </tr>
</table>



---


## 4 – Outputs


### 4.1 – phonations_df


<table>
  <tr>
   <td>Type
   </td>
   <td>Pandas DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Phonation-level output of advanced vocal acoustics measures; one row per phonation detected
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td>phonation_id
   </td>
   <td>phonation_type
   </td>
   <td>f0_mean
   </td>
   <td>f0_stddev
   </td>
   <td>f0_range
   </td>
   <td>f1_mean
   </td>
   <td>…
   </td>
   <td>duration
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>a
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>a
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>m
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



### 4.2 – summ_df


<table>
  <tr>
   <td>Type
   </td>
   <td>Pandas DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Summary-level output of advanced vocal acoustics measures; one row per phonation type
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td>phonation_type
   </td>
   <td>f0_mean
   </td>
   <td>f0_stddev
   </td>
   <td>f0_range
   </td>
   <td>f1_mean
   </td>
   <td>…
   </td>
   <td>duration
   </td>
  </tr>
  <tr>
   <td>a
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>e
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>o
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>m
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



---


## 5 – Example use

Here, we use this function to process a sample audio file included in the repository.


```
import openwillis as ow

phonations_df, summ_df = ow.phonation_acoustics(audio_path = 'data/trim.wav', transcript_json = trim_json, speaker_label = 'SPEAKER01')
```



```
summ_df
```



<table>
  <tr>
   <td>Phonation type
   </td>
   <td>f0_mean
   </td>
   <td>f0_stddev
   </td>
   <td>f0_range
   </td>
   <td>f1_mean
   </td>
   <td>…
   </td>
   <td>duration
   </td>
  </tr>
  <tr>
   <td>/a/
   </td>
   <td>184.307265
   </td>
   <td>99.769020
   </td>
   <td>361.974268
   </td>
   <td>694.731835
   </td>
   <td>
   </td>
   <td>0.773
   </td>
  </tr>
  <tr>
   <td>/e/
   </td>
   <td>124.682322
   </td>
   <td>61.287364
   </td>
   <td>178.717143
   </td>
   <td>748.395154
   </td>
   <td>
   </td>
   <td>0.567
   </td>
  </tr>
  <tr>
   <td>/o/
   </td>
   <td>146.090979
   </td>
   <td>67.892219
   </td>
   <td>207.582216
   </td>
   <td>729.961482
   </td>
   <td>
   </td>
   <td>0.643333
   </td>
  </tr>
  <tr>
   <td>/m/
   </td>
   <td>119.491327
   </td>
   <td>73.641742
   </td>
   <td>169.160225
   </td>
   <td>197.604945
   </td>
   <td>
   </td>
   <td>0.510
   </td>
  </tr>
</table>



---


## 6 – Dependencies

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
   <td><a href="https://github.com/YannickJadoul/Parselmouth">Parselmouth</a>
   </td>
   <td>GPL 3.0 License
   </td>
   <td>Python implementation of the Praat software library, a long trusted source for measurement methods in vocal acoustics
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/jiaaro/pydub">Pydub</a>
   </td>
   <td>MIT License
   </td>
   <td>Open source and accurate methods for analysis of audio files; using it to parse speech versus silence in audio files
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/jcvasquezc/DisVoice/tree/master">DisVoice</a>
   </td>
   <td>MIT License
   </td>
   <td>Only using the glottal module for calculation of advanced glottal features (HRF, NAQ, QOQ), which is a python implementation of the widely used MatLab <a href="https://covarep.github.io/covarep/">COVAREP</a> project.
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/r9y9/pysptk">pysptk</a>
   </td>
   <td>MIT License
   </td>
   <td>A python wrapper for Speech Signal Processing Toolkit (SPTK), used in DisVoice feature calculations
   </td>
  </tr>
  <tr>
   <td><a href="https://librosa.org/doc/main/index.html">librosa</a>
   </td>
   <td>ISC License
   </td>
   <td>Packaged for music and audio analysis, used in cepstral variable calculation and specifically extraction of MFCCs.
   </td>
  </tr>
</table>



## 7 – References

Berardi, M. L., Brosch, K., Pfarr, J., Schneider, K., Sültmann, A., Thomas-Odenthal, F., Wroblewski, A., Usemann, P., Philipsen, A., Dannlowski, U., Nenadić, I., Kircher, T., Krug, A., Stein, F., & Dietrich, M. (2023). Relative importance of speech and voice features in the classification of schizophrenia and depression. Translational Psychiatry, 13(1). [https://doi.org/10.1038/s41398-023-02594-0](https://doi.org/10.1038/s41398-023-02594-0)

Dumpala, S. H., Rempel, S., Dikaios, K., Sajjadian, M., Uher, R., & Oore, S. (2021). Estimating Severity of Depression From Acoustic Features and Embeddings of Natural Speech. IEE. [https://doi.org/10.1109/icassp39728.2021.9414129](https://doi.org/10.1109/icassp39728.2021.9414129)

Jiang, H., Hu, B., Liu, Z., Yan, L., Wang, T., Liu, F., Kang, H., & Li, X. (2017). Investigation of different speech types and emotions for detecting depression using different classifiers. Speech Communication, 90, 39–46. [https://doi.org/10.1016/j.specom.2017.04.001](https://doi.org/10.1016/j.specom.2017.04.001)

Silva, W. J., Lopes, L. W., Galdino, M. K. C., & Almeida, A. A. (2021). Voice Acoustic Parameters as Predictors of Depression. Journal of Voice. [https://doi.org/10.1016/j.jvoice.2021.06.018](https://doi.org/10.1016/j.jvoice.2021.06.018)

Kovac, D., Mekyska, J., Brabenec, L., Košťálová, M., & Rektorová, I. (2023). Research on passive assessment of Parkinson’s Disease utilising speech biomarkers. In Pervasive Computing Technologies for Healthcare (pp. 259–273). [https://doi.org/10.1007/978-3-031-34586-9_18](https://doi.org/10.1007/978-3-031-34586-9_18)

Brückl, M., Ghio, A., & Viallet, F. (2018). Measurement of Tremor in the Voices of Speakers with Parkinson’s Disease. Procedia Computer Science, 128, 47–54. https://doi.org/10.1016/j.procs.2018.03.007