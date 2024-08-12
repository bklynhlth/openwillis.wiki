<!-----



Conversion time: 1.419 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β35
* Tue Mar 19 2024 08:24:18 GMT-0700 (PDT)
* Source doc: Vocal acoustics v2.0 methods
* Tables are currently converted to HTML tables.
----->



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
   <td>Vijay Yadav, Georgios Efstathiadis
   </td>
  </tr>
</table>



---


### 1 – Use


```
import openwillis as ow

framewise, summary = ow.vocal_acoustics(audio_path = 'audio.wav', voiced_segments = False, option = 'simple')
```



---


### 2 – Methods

Calculating a list of vocal acoustic features from inputted audio (only .wav and .mp3 files supported)



* First, a set of vocal acoustic properties that have framewise values are calculated through [Parselmouth](https://github.com/YannickJadoul/Parselmouth) and saved in **framewise**. This includes the following variables:
    * [Fundamental frequency](https://en.wikipedia.org/wiki/Fundamental_frequency) (f0), measured in Hertz
    * [Formant frequencies](https://en.wikipedia.org/wiki/Formant) 1 through 4 (f1, f2, f3, and f4), measured in Hertz
    * Loudness, measured in decibels
    * [Harmonics-to-noise ratio](https://www.sciencedirect.com/science/article/pii/S1877050918316739) (hnr)
* In the **summary** output, the mean, standard deviation, and range of each of the variables from the first step are saved. If `voiced_segments = True`, then the summary measures are calculated on voiced segments over 100ms only. Threshold of 100ms is chosen to only measure on meaningful segments of speech that were not detected by accident (Kovac et al., 2023).
* The pause information is compiled into three variables, also saved in **summary**: 
    * Number of pauses per minute (`pause_rate`)
    * Mean duration of pauses (`pause_meandur`), measured in seconds
    * Silence ratio (`silence_ratio`), the percentage of frames with no voice detected
* Parselmouth is used to calculate an additional set of variables that pertain to the entirety of the audio file rather than be framewise measures. These are saved directly in the **summary** output:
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
* Additionally from the previous outputs the following measures are saved in the **summary** output (Kovac et al., 2023):
    * Pitch variation (relF0SD), defined as a standard deviation of F0 contour of voiced segments longer than 100 ms relative to its mean
    * Speech Loudness variation (relSE0SD), defined as a standard deviation of energy of voiced segments longer than 100 ms relative to its mean
    * SPIR, Number of pauses (longer than 50 ms and shorter than 2 s) relative to total speech time.
    * DurMED, Median duration of silences longer than 50 ms and shorter than 2 s
    * DurMAD, Median absolute deviation of silence duration (longer than 50 ms and shorter than 2s)
* The mean and variance of cepstral features are also calculated and saved in the **summary** output (Silva et al., 2021; Jiang et al., 2017; Dumpala et al., 2021; Berardi et al., 2023):
    * First 14 [Mel-Frequency Cepstral Coefficients (MFCCs)](https://ieeexplore.ieee.org/abstract/document/9955539), are a low dimension representation of the short-term power spectrum of a sound, based on a linear cosine transform of a log power spectrum on a nonlinear mel scale of frequency
    * [Cepstral Peak Prominence (CPP)](https://www.sciencedirect.com/science/article/pii/S1746809414000986), measure of breathiness and overall dysphonia
* Vocal tremor related statistics are also saved in the **summary** output calculated from [tremor.praat](https://www.researchgate.net/publication/317579089_tremorpraat_207) (these are meaningful when input is a sustained vowel phonation) and they include the following:
    * frequency contour magnitude (FCoM),
    * (maximum) frequency tremor cyclicality (FTrC),
    * number of frequency modulations above thresholds (FMoN),
    * (strongest) frequency tremor frequency (FTrF),
    * frequency tremor intensity index (FTrI) at FTrF,
    * frequency tremor power index (FTrP) at FTrF,
    * frequency tremor cyclicality intensity product (FTrCIP) at FTrF,
    * frequency tremor product sum (FTrPS),
    * frequency contour harmonicity-to-noise ratio (FCoHNR),
    * amplitude contour magnitude (ACoM)
    * (maximum) amplitude tremor cyclicality (ATrC)
    * number of amplitude modulations above thresholds (AMoN)
    * (strongest) amplitude tremor frequency (ATrF)
    * amplitude tremor intensity index (ATrI)
    * amplitude tremor power index (ATrP)
    * amplitude tremor cyclicality intensity product (ATrCIP)
    * amplitude tremor product sum (ATrPS)
    * amplitude contour harmonicity-to-noise ratio (ACoHNR).
* Glotta features are also calculated and saved in the **summary** output (note they take a long time to compute). These include:
    * Average of [Harmonic Richness Factor (HRF),](https://pubs.aip.org/asa/jasa/article-abstract/90/5/2394/807823/Vocal-quality-factors-Analysis-synthesis-and) ratio of the sum of the harmonics amplitude and the amplitude of the fundamental frequency
    * Variability of [Harmonic Richness Factor (HRF)](https://pubs.aip.org/asa/jasa/article-abstract/90/5/2394/807823/Vocal-quality-factors-Analysis-synthesis-and)
    * Average [Normalized Amplitude Quotient (NAQ)](https://pubmed.ncbi.nlm.nih.gov/12186049/#:~:text=Normalized%20amplitude%20quotient%20(NAQ)%20is,waveforms%20estimated%20by%20inverse%20filtering.) for consecutive glottal cycles-> ratio of the amplitude quotient and the duration of the glottal cycle
    * Variability of [Normalized Amplitude Quotient (NAQ)](https://pubmed.ncbi.nlm.nih.gov/12186049/#:~:text=Normalized%20amplitude%20quotient%20(NAQ)%20is,waveforms%20estimated%20by%20inverse%20filtering.) for consecutive glottal cycles-> ratio of the amplitude quotient and the duration of the glottal cycle
    * Average [opening quotient (OQ)](http://www.glottopedia.org/index.php/Open_quotient) for consecutive glottal cycles-> rate of opening phase duration / duration of glottal cycle
    * Variability of [opening quotient (OQ)](http://www.glottopedia.org/index.php/Open_quotient) for consecutive glottal cycles-> rate of opening phase duration /duration of glottal cycle


---


### 3 – Inputs


#### 3.1 – `audio_path`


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
   <td>Path to audio file; can only support .wav files
   </td>
  </tr>
</table>



#### 3.2 – `voiced_segments`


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
   <td>Default is True. Set to True to only summarize framewise measures on voiced segments over 100ms, while False to summarize framewise measures across all frames.
   </td>
  </tr>
</table>



#### 3.3 – `option`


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
   <td>Default is ‘simple’, string that determines measures calculated; can be ‘simple’, ‘advanced’ or ‘tremor’
   </td>
  </tr>
</table>



<table>
  <tr>
   <td>Option
   </td>
   <td>List of variables calculated
   </td>
  </tr>
  <tr>
   <td>simple
   </td>
   <td>Parselmouth measures, pause measures, cepstral measures
   </td>
  </tr>
  <tr>
   <td>tremor
   </td>
   <td>Simple measures + tremor measures
   </td>
  </tr>
  <tr>
   <td>advanced
   </td>
   <td>Simple measures + tremor measures and glottal measures
   </td>
  </tr>
</table>



---


### 4 – Outputs


#### 4.1 – `framewise`


<table>
  <tr>
   <td>Type
   </td>
   <td>data-type
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>framewise output of acoustic properties that can be calculated for individual frames. columns represent variables, rows represent frames
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td>frame
   </td>
   <td>f0
   </td>
   <td>f1
   </td>
   <td>f2
   </td>
   <td>f3
   </td>
   <td>f4
   </td>
   <td>loudness
   </td>
   <td>hnr
   </td>
  </tr>
  <tr>
   <td>0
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
   <td>
   </td>
  </tr>
  <tr>
   <td>1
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
   <td>
   </td>
  </tr>
  <tr>
   <td>...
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
   <td>
   </td>
  </tr>
</table>



#### 4.2 – summary


<table>
  <tr>
   <td>Type
   </td>
   <td>data-type
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>final output of all vocal acoustic measures calculated from the input audio file.
   </td>
  </tr>
</table>



---


### 5 – Example use

Here, we use this function to process a sample audio file included in the repository.


```
import openwillis as ow

framewise, summary = ow.vocal_acoustics(audio_path = 'data/trim.wav')
```



```
framewise.head(2)
```



<table>
  <tr>
   <td>frame
   </td>
   <td>f0
   </td>
   <td>loudness
   </td>
   <td>hnr
   </td>
   <td>form1freq
   </td>
   <td>form2freq
   </td>
   <td>form3freq
   </td>
   <td>form4freq
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>107.72
   </td>
   <td>49.71
   </td>
   <td>7.88
   </td>
   <td>439.77
   </td>
   <td>1720.29
   </td>
   <td>2662.75
   </td>
   <td>4328.91
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>105.88
   </td>
   <td>48.59
   </td>
   <td>9.10
   </td>
   <td>376.80
   </td>
   <td>2513.84
   </td>
   <td>2667.70
   </td>
   <td>4105.55
   </td>
  </tr>
</table>



---


### 6 – Dependencies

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



### 7 – References

Berardi, M. L., Brosch, K., Pfarr, J., Schneider, K., Sültmann, A., Thomas-Odenthal, F., Wroblewski, A., Usemann, P., Philipsen, A., Dannlowski, U., Nenadić, I., Kircher, T., Krug, A., Stein, F., & Dietrich, M. (2023). Relative importance of speech and voice features in the classification of schizophrenia and depression. Translational Psychiatry, 13(1). [https://doi.org/10.1038/s41398-023-02594-0](https://doi.org/10.1038/s41398-023-02594-0)

Dumpala, S. H., Rempel, S., Dikaios, K., Sajjadian, M., Uher, R., & Oore, S. (2021). Estimating Severity of Depression From Acoustic Features and Embeddings of Natural Speech. IEE. [https://doi.org/10.1109/icassp39728.2021.9414129](https://doi.org/10.1109/icassp39728.2021.9414129)

Jiang, H., Hu, B., Liu, Z., Yan, L., Wang, T., Liu, F., Kang, H., & Li, X. (2017). Investigation of different speech types and emotions for detecting depression using different classifiers. Speech Communication, 90, 39–46. [https://doi.org/10.1016/j.specom.2017.04.001](https://doi.org/10.1016/j.specom.2017.04.001)

Silva, W. J., Lopes, L. W., Galdino, M. K. C., & Almeida, A. A. (2021). Voice Acoustic Parameters as Predictors of Depression. Journal of Voice. [https://doi.org/10.1016/j.jvoice.2021.06.018](https://doi.org/10.1016/j.jvoice.2021.06.018)

Kovac, D., Mekyska, J., Brabenec, L., Košťálová, M., & Rektorová, I. (2023). Research on passive assessment of Parkinson’s Disease utilising speech biomarkers. In Pervasive Computing Technologies for Healthcare (pp. 259–273). [https://doi.org/10.1007/978-3-031-34586-9_18](https://doi.org/10.1007/978-3-031-34586-9_18)
