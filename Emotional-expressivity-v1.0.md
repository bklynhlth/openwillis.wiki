<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.812 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Wed Jun 14 2023 13:27:06 GMT-0700 (PDT)
* Source doc: Emotional expressivity v1.0 methods
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>April 13, 2023
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>OpenWillis v1.0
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

framewise, summary = ow.emotional_expressivity(filepath = 'video.mov' , baseline_filepath = 'video_baseline.mov')
```



---


### 2 – Methods

Measurement of emotional expressivity in the face

We utilize [deepface](https://github.com/serengil/deepface) to quantify framewise intensity of the following emotions:



* Happiness
* Sadness 
* Anger
* Fear
* Disgust
* Surprise
* Neutral (the absence of any emotion)

We also calculate a composite expressivity score, which averages the expressivity of each of the emotions above (except for neutral).

Framewise values for each variable, ranging from 0-1, are saved in **framewise**.

In case a baseline input is provided, all values are baseline-corrected and normalized using the same method that is used by the **[facial_expressivity](https://docs.google.com/document/d/1aiUvIU5Lxguhz6YeCro3aiCcS1eIxh_8PrrZT4KaJ30/edit#) **function. The resulting normalized values range between -1 and 1, with negative values signifying expressivity for that emotion being lower than baseline and positive values signifying expressivity greater than baseline.

The framewise expressivity values are compiled for the video and saved in the **summary **output, which contains the primary outcome measures of the function, namely the mean expressivity of each emotion over the course of the video.


---


### 3 – Inputs


#### 3.1 – filepath


<table>
  <tr>
   <td>Type
   </td>
   <td><code>str</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td><code>path to main video</code>
   </td>
  </tr>
</table>



#### 3.2 – baseline_filepath


<table>
  <tr>
   <td>Type
   </td>
   <td><code>str, optional</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td><code>path to baseline video</code>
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
   <td><code>data-type</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td><code>dataframe with framewise output of facial emotion expressivity. columns are emotional expressivity  measures, with the last column being composite emotional expressivity i.e. a mean of all individual emotions except neutral. range for these values is -1 to 1 in case of baselining and 0-1 otherwise. rows represent frames in the video.</code>
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td><code>frame</code>
   </td>
   <td><code>angry</code>
   </td>
   <td><code>disgust</code>
   </td>
   <td><code>fear</code>
   </td>
   <td><code>happiness</code>
   </td>
   <td><code>sadness</code>
   </td>
   <td><code>surprise</code>
   </td>
   <td><code>neutral</code>
   </td>
   <td><code>composite</code>
   </td>
  </tr>
  <tr>
   <td><code>0</code>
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
   <td>
   </td>
  </tr>
  <tr>
   <td><code>1</code>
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
   <td><code>data-type</code>
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td><code>dataframe with summary measurements. first column is name of statistic, subsequent columns are facial emotions, last column is composite expressivity i.e. the mean of all emotions except neutral. first row contains mean expressivity and the second row contains standard deviation.</code>
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td><code>stat</code>
   </td>
   <td><code>happiness</code>
   </td>
   <td><code>sadness</code>
   </td>
   <td><code>anger</code>
   </td>
   <td><code>fear</code>
   </td>
   <td><code>disgust</code>
   </td>
   <td><code>surprise</code>
   </td>
   <td><code>neutral</code>
   </td>
   <td><code>composite</code>
   </td>
  </tr>
  <tr>
   <td><code>mean</code>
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
   <td>
   </td>
  </tr>
  <tr>
   <td><code>stdev</code>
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
   <td>
   </td>
  </tr>
</table>



---


### 5 – Example

Here, we use the sample data included as part of the repository to calculate emotional expressivity. 


```
import openwillis as ow

framewise, summary = ow.emotional_expressivity(filepath = 'data/subj01.mp4', baseline_filepath = 'data/subj01_base.mp4')
```



```
framewise.head(2)
```



<table>
  <tr>
   <td><code>frame</code>
   </td>
   <td><code>angry</code>
   </td>
   <td><code>disgust</code>
   </td>
   <td><code>fear</code>
   </td>
   <td><code>happiness</code>
   </td>
   <td><code>sadness</code>
   </td>
   <td><code>surprise</code>
   </td>
   <td><code>neutral</code>
   </td>
   <td><code>composite</code>
   </td>
  </tr>
  <tr>
   <td><code>0</code>
   </td>
   <td><code>0.051450</code>
   </td>
   <td><code>0.000031</code>
   </td>
   <td><code>0.250485</code>
   </td>
   <td><code>-0.113090</code>
   </td>
   <td><code>0638163</code>
   </td>
   <td><code>-0.000234</code>
   </td>
   <td><code>-0.446323</code>
   </td>
   <td><code>0.137801</code>
   </td>
  </tr>
  <tr>
   <td><code>1</code>
   </td>
   <td><code>0.006272</code>
   </td>
   <td><code>-0.000004</code>
   </td>
   <td><code>0.281984</code>
   </td>
   <td><code>-0.113109</code>
   </td>
   <td><code>0.662542</code>
   </td>
   <td><code>-0.000263</code>
   </td>
   <td><code>-0.452409</code>
   </td>
   <td><code>0.139570</code>
   </td>
  </tr>
</table>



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
   <td><a href="https://github.com/serengil/deepface">deepface</a>
   </td>
   <td>MIT
   </td>
   <td>Free, open-source, MIT
<p>
Emotion detection
<p>
No action unit detection
<p>
No facial landmark detection
   </td>
  </tr>
</table>

