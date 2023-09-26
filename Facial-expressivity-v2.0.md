<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 1.479 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Tue Sep 26 2023 08:47:32 GMT-0700 (PDT)
* Source doc: Facial expressivity v2.0 methods
* Tables are currently converted to HTML tables.
----->



<table>
  <tr>
   <td>Date completed
   </td>
   <td>September 26, 2023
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

framewise_loc, framewise_disp, summary = ow.facial_expressivity(filepath = 'video.mov', baseline_filepath = 'baseline_video.mov')
```



---


### 2 – Methods

Using framewise displacement in facial landmark coordinates to quantify facial expressivity


#### Methods without a `baseline` input: 



1. For every frame of the video, coordinates of 468 unique facial landmarks are calculated using the facemesh model within [mediapipe](https://google.github.io/mediapipe/). The framewise _x_, _y_, and _z_ coordinates for all landmarks (i.e., their locations), whose values range from 0 to 1, are saved in the `framewise_loc` output. 
2. For each facial landmark, the framewise euclidean distance is calculated. These values range from 0 to 1, with values for the first frame always being 0. The data is saved in the `framewise_disp` output. 
3. For specific groups of facial landmarks, the average euclidean distance for all landmarks within that group is calculated. These composite values also range from 0 to 1, with values for the first frame always being 0, and are saved in the** `framewise_disp`** output. The groups are:
    * Overall facial expressivity, saved as: `overall`
    * Upper facial expressivity, saved as: `upper_face`
    * Lower facial expressivity, saved as: `lower_face`
    * Lip expressivity, saved as: `lips`
    * Eyebrow expressivity, saved as: `eyebrows`
    * Mouth openness, saved as: `mouth_openness`
4. Summary statistics for `framewise_disp` are saved in the `summary` output. This includes the mean displacement over the course of the video in all composite variables i.e. the list above.


#### Methods with a `baseline` input:

For more information on using a `baseline` input, see the [Research Guidelines](https://github.com/bklynhlth/openwillis/wiki/3.-Research-guidelines) on the [Github Wiki](https://github.com/bklynhlth/openwillis/wiki).



1. All steps above are performed on the baseline video to acquire the mean displacement over the video for each facial landmark and all facial landmarks cumulatively (these are not outputted).
2. Using the main video, `framewise_loc` is calculated as described above. 
3. For <code>framewise_disp<strong> </strong></code>on the main video, framewise displacement for each facial landmark is normalized against the overall value of its displacement in the baseline video. The normalized values range from -1 to 1, with negative values signifying displacement lower than baseline and positive values signifying displacement greater than baseline. The method used for normalization is further explained in the appendix of this document.
4. Summary statistics are saved in the <code>summary</code> output in the same manner as described above.

Additional measures calculated in <code>framewise_disp<strong> </strong></code>include:



1. Framewise displacement of the lower face and upper face separately.
2. Framewise displacement of the mouth.
3. Framewise displacement of the eyebrows.
4. Mouth openness metric calculated as the ratio of the mouth height divided by the minimum of the lower lip height and the upper lip height.

These additional measures are also summarized in the <code>summary<strong> </strong></code>output.

**Note:** The user can combine the mean displacement of any combination of facial landmarks they wish and derive their own custom measure of overall facial expressivity (e.g. focusing on other specific areas of the face). See mediapipe documentation to figure out which landmarks refer to which parts of the face.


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
   <td>path to main video
   </td>
  </tr>
</table>



#### 3.2 – `baseline_filepath`


<table>
  <tr>
   <td>Type
   </td>
   <td>str, optional
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>path to baseline video
   </td>
  </tr>
</table>



---


### 4 – Outputs 


#### 4.1 – `framewise_loc`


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
   <td>framewise coordinates of 468 facial landmarks. columns refer to landmarks, with every landmark having a value each for its x, y, and z coordinate (ranging between 0 and 1). rows refer to frames in the video.
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td>frame
   </td>
   <td>lmk001_x
   </td>
   <td>lmk002_x
   </td>
   <td>...
   </td>
   <td>lmk001_y
   </td>
   <td>...
   </td>
   <td>lmk001_z
   </td>
   <td>...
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



#### 4.2 – `framewise_disp`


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
   <td>framewise euclidean distance for each facial landmark. columns refer to individual landmarks, with the last few columns representing mean displacement across landmark composites for the entire face, the upper face, the lower face, lips, eyebrows, and a framewise measure of mouth openness. range for these values is -1 to 1 in case of baselining and 0-1 otherwise. rows refer to frames in the video.
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td>frame
   </td>
   <td>lmk001
   </td>
   <td>lmk002
   </td>
   <td>…
   </td>
   <td>overall
   </td>
   <td>lower_face
   </td>
   <td>upper_face
   </td>
   <td>lips
   </td>
   <td>eyebrows
   </td>
   <td>mouth_openness
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>0
   </td>
   <td>0
   </td>
   <td>0
   </td>
   <td>0
   </td>
   <td>0
   </td>
   <td>0
   </td>
   <td>0
   </td>
   <td>0
   </td>
   <td>0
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
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



#### 4.3 – `summary`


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
   <td>summary statistics calculated from the framewise_disp output, namely the mean and standard deviation value of overall, upper face, lower face, lips, and eyebrow expressivity as well as mouth openness.
   </td>
  </tr>
</table>


What the dataframe output looks like:


<table>
  <tr>
   <td>overall_mean
   </td>
   <td>lower_face_mean
   </td>
   <td>upper_face_mean
   </td>
   <td>lips_mean
   </td>
   <td>eyebrows_mean
   </td>
   <td>mouth_openness_mean
   </td>
   <td>overall_std
   </td>
   <td>lower_face_std
   </td>
   <td>upper_face_std
   </td>
   <td>lips_std
   </td>
   <td>eyebrows_std
   </td>
   <td>mouth_openness_std
   </td>
  </tr>
  <tr>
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


### 5 – Example use

Here, we use the facial expressivity function to process sample data included in the repository.


```
import openwillis as ow

framewise_loc, framewise_disp, summary = ow.facial_expressivity(filepath = 'data/subj01.mp4', baseline_filepath = 'data/subj01_base.mp4')
```



```
framewise_loc.head(2)
```



<table>
  <tr>
   <td>frame
   </td>
   <td>lmk000_x
   </td>
   <td>lmk001_x
   </td>
   <td>lmk002_x
   </td>
   <td>lmk003_x
   </td>
   <td>lmk004_x
   </td>
   <td>lmk005_x
   </td>
   <td>...
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>0.533611
   </td>
   <td>0.534253
   </td>
   <td>0.533953
   </td>
   <td>0.524268
   </td>
   <td>0.534301
   </td>
   <td>0.534436
   </td>
   <td>...
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>0.533908
   </td>
   <td>0.534034
   </td>
   <td>0.534066
   </td>
   <td>0.524676
   </td>
   <td>0.533993
   </td>
   <td>0.534129
   </td>
   <td>...
   </td>
  </tr>
</table>


2 rows x 1405 columns


---


### 6 – Dependencies

Below are dependencies specific to calculation of this measure.


<table>
  <tr>
   <td><strong>Dependency</strong>
   </td>
   <td><strong>License</strong>
   </td>
   <td><strong>Justification</strong>
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/google/mediapipe">mediapipe</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>Continually maintained, 468 3D facial landmarks, plenty of validation data, good documentation. Doesn’t do AU or emotion detection but that’s not needed for this method anyway. 
   </td>
  </tr>
  <tr>
   <td><a href="https://github.com/opencv/opencv">opencv</a>
   </td>
   <td>Apache 2.0
   </td>
   <td>Open-source computer vision library for basic CV operations.
   </td>
  </tr>
</table>



---


## Appendix – Normalization

To see the justification for baseline normalization, see the [Research Guidelines](https://github.com/bklynhlth/openwillis/wiki/3.-Research-guidelines) on the Github Wiki.

Let’s say that:

**A** is the framewise displacement for a given landmark in the main video; this value ranges from 0 to 1

**B** is the overall displacement for that landmark calculated from the baseline video, also ranging from 0 to 1

To normalize, we want to divide **A** by **B** to get **C**, the normalized or baseline-corrected value.

When we do this, three scenarios ensue: 



1. If **A** > **B**, **C** can range from 1 to infinity. 
2. If **A** &lt; **B**, **C** will range between 0 and 1. 
3. If **A** = **B**, **C** will be equal to 1. 

To avoid the large possible range of values (0 to infinity), we add 1 to both **A** and** B** before division. So:



1. When **A** > **B**, **C** can range between 1 and 2.
2. When **A** &lt; **B**, **C** will range between 0 and 1. 
3. When **A** = **B**, **C** will be equal to 1.

When we do this, we get a range of values between 0 and 2. If we subtract 1 from this value, we get a range between -1 and 1, with negative values signifying scenarios where **A** > **B**, positive values signifying when **A** &lt; **B**, and a 0 signifying **A** = **B** or no difference from baseline.
