<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 1.608 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Tue Aug 22 2023 06:15:52 GMT-0700 (PDT)
* Source doc: Vocal acoustics v2.0 methods
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>Aug 1, 2023
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>OpenWillis v1.4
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

framewise, pauses, summary = ow.vocal_acoustics(audio_path = 'audio.wav', advanced = False)
```



---


### 2 – Methods

Calculating a list of vocal acoustic features from inputted audio (only .wav files supported)



* First, a set of vocal acoustic properties that have framewise values are calculated through [Parselmouth](https://github.com/YannickJadoul/Parselmouth) and saved in **framewise**. This includes the following variables:
    * [Fundamental frequency](https://en.wikipedia.org/wiki/Fundamental_frequency) (f0), measured in Hertz
    * [Formant frequencies](https://en.wikipedia.org/wiki/Formant) 1 through 4 (f1, f2, f3, and f4), measured in Hertz
    * Loudness, measured in decibels
    * [Harmonics-to-noise ratio](https://www.sciencedirect.com/science/article/pii/S1877050918316739) (hnr)
* [Pydub](https://github.com/jiaaro/pydub) is used to detect the presence of voice in the audio file. This information is compiled into the **pauses** output, which lists each pause, when it started, when it ended, and its duration.
* In the **summary** output, the mean, standard deviation, minimum, maximum, and range of each of the variables from the first step are saved. 
* The information stored in **pauses** is compiled into three variables, also saved in **summary**:  \
Number of pauses per minute (pause_rate)
    * Mean duration of pauses (pause_meandur), measured in seconds
    * Silence ratio (silence_ratio), the percentage of frames with no voice detected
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
* Additionally from the previous outputs the following measures are saved in the **summary **output:
    * Pitch variation (relF0SD), defined as a standard deviation of F0 contour of voiced segments longer than 100 ms relative to its mean
    * Speech Loudness variation (relSE0SD), defined as a standard deviation of energy of voiced segments longer than 100 ms relative to its mean
    * SPIR, Number of pauses (longer than 50 ms and shorter than 2 s) relative to total speech time.
    * DurMED, Median duration of silences longer than 50 ms and shorter than 2 s
    * DurMAD, Median absolute deviation of silence duration (longer than 50 ms and shorter than 2s)
* Vocal tremor related statistics are also saved in the **summary **output calculated from [tremor.praat](https://www.researchgate.net/publication/317579089_tremorpraat_207) (these are meaningful when input is a sustained vowel phonation) and they include the following:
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
* Glotta features are also calculated and saved in the **summary **output when the `advanced `parameter is true (they take a long time to compute). These include:
    * Average of [Harmonic Richness Factor (HRF),](https://pubs.aip.org/asa/jasa/article-abstract/90/5/2394/807823/Vocal-quality-factors-Analysis-synthesis-and) ratio of the sum of the harmonics amplitude and the amplitude of the fundamental frequency
    * Variability of [Harmonic Richness Factor (HRF)](https://pubs.aip.org/asa/jasa/article-abstract/90/5/2394/807823/Vocal-quality-factors-Analysis-synthesis-and)
    * Average [Normalized Amplitude Quotient (NAQ)](https://pubmed.ncbi.nlm.nih.gov/12186049/#:~:text=Normalized%20amplitude%20quotient%20(NAQ)%20is,waveforms%20estimated%20by%20inverse%20filtering.) for consecutive glottal cycles-> ratio of the amplitude quotient and the duration of the glottal cycle
    * Variability of [Normalized Amplitude Quotient (NAQ)](https://pubmed.ncbi.nlm.nih.gov/12186049/#:~:text=Normalized%20amplitude%20quotient%20(NAQ)%20is,waveforms%20estimated%20by%20inverse%20filtering.) for consecutive glottal cycles-> ratio of the amplitude quotient and the duration of the glottal cycle
    * Average [opening quotient (OQ)](http://www.glottopedia.org/index.php/Open_quotient) for consecutive glottal cycles-> rate of opening phase duration / duration of glottal cycle
    * Variability of [opening quotient (OQ)](http://www.glottopedia.org/index.php/Open_quotient) for consecutive glottal cycles-> rate of opening phase duration /duration of glottal cycle


---


### 3 – Inputs


#### 3.1 – audio_path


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
   <td>path to audio file; can only support .wav files
   </td>
  </tr>
</table>



---


### 4 – Outputs


#### 4.1 – framewise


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



#### 4.2 – pauses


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
   <td>list of all pauses detected in the audio file, with start times, end times, and durations. precursor for pause variables in summary output. all values are in seconds.
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td>pause_start
   </td>
   <td>pause_end
   </td>
   <td>pause_duration
   </td>
  </tr>
  <tr>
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
  </tr>
</table>



#### 4.3 – summary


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


The data frame is the transpose of the table below: 


<table>
  <tr>
   <td>f0_mean
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f0_stdev
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f0_min
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f0_max
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f0_range
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f1_mean
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f1_stdev
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f1_min
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f1_max
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>f1_range
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>...
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>loudness_mean
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>loudness_stdev
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>loudness_min
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>loudness_max
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>loudness_range
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>hnr
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>jitter
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>jitter_abs
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>jitter_rap
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>jitter_ppq5
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>jitter_ddp
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>shimmer
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>shimmer_db
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>shimmer_apq3
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>shimmer_apq5
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>shimmer_apq11
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>shimmer_dda
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>gne_ratio
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>pause_meandur
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>pause_rate
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>spir
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>dur_med
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>dur_mad
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>silence_ratio
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>rel_f0_sd
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>rel_se0_sd
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_hrf
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>std_hrf
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_naq
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>std_naq
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>mean_qoq
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>std_qoq
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>fcom
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>ftrc
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>fmon
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>ftrf
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>ftri
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>ftrp
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>ftrcip
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>ftrps
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>fcohnr
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>acom
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>atrc
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>amon
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>atrf
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>atri
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>atrp
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>atrcip
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>atrps
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>acohnr
   </td>
   <td>
   </td>
  </tr>
</table>



---


### 5 – Example use

Here, we use this function to process a sample audio file included in the repository.


```
import openwillis as ow

framewise, pauses, summary = ow.vocal_acoustics(audio_path = 'data/trim.wav')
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
   <td><a href="https://github.com/jiaaro/pydub">Pdyub</a>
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
</table>

