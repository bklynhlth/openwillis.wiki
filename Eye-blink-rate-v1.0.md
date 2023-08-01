
<table>
  <tr>
   <td>Date completed
   </td>
   <td>Jun 28, 2023
   </td>
  </tr>
  <tr>
   <td>Release where first appeared
   </td>
   <td>OpenWillis v1.3
   </td>
  </tr>
  <tr>
   <td>Researcher / Developer
   </td>
   <td>Georgios Efstathiadis
   </td>
  </tr>
</table>


<p style="text-align: right">
cmd+option+shift+h to view version history</p>



---


## 1 – Syntax


```
import openwillis as ow

ear, blinks, summary = eye_blink_rate(video = 'video.mov')
```



## 2 – Methods

This function is counting eye blinks in a video using [MediaPipe](https://google.github.io/mediapipe/)’s FaceMesh model.

Supported video formats depend on the video codecs installed on the user’s machine. However, most common video formats like MP4, AVI, and MOV should be supported.

In each video frame, [MediaPipe's](https://google.github.io/mediapipe/) FaceMesh model is used to detect 468 3D facial landmarks. Specific landmarks, needed for calculating the eye aspect ratio (EAR), are then selected for both the left and right eyes. This is done as per the guide by [Soukupova & Cech (2016)](https://vision.fe.uni-lj.si/cvww2016/proceedings/papers/05.pdf) and the [MediaPipe documentation](https://github.com/google/mediapipe/blob/a908d668c730da128dfa8d9f6bd25d519d006692/mediapipe/modules/face_geometry/data/canonical_face_model_uv_visualization.png), using landmarks at indices [362, 385, 387, 263, 373, 380] for the left eye and [33, 160, 158, 133, 153, 144] for the right eye.

EAR, a numerical value representing the eye's openness level, is calculated for both the left and right eyes using the following formula.


$$ \text{EAR} = \frac{\left| p2 - p6 \right| + \left| p3 - p5 \right|}{2 \left| p1 - p4 \right|} $$

This function takes an array of eye landmarks and returns the EAR based on the spatial distance of these points. The EAR is normalized using z-score to accommodate varying distances from the camera lens. Then, it is stored in the `ear` variable.

An eye blink is detected when the calculated EAR signal falls in a local minima, identified using the `scipy.signal.find_peaks` function (parameters: _prominence_=2, _width_=0.01). Whenever an eye blink is detected, the starting and ending index of the width of the minima is extracted. This information for each blink is stored in the <code>blinks<strong> </strong></code>dataframe. A total blink count is also maintained throughout the video.

Finally, the function returns three outputs:



* <code>ear<strong> </strong></code>is a vector of the EAR calculated for each frame in the video.
* <code>blinks<strong> </strong></code>is a data frame containing information about each detected blink, including the frame number and the length of each blink (in seconds).
* <code>summary<strong> </strong></code>is a 2-element data frame containing the total number of blinks and the blink rate in blinks per minute.


---


## 3 – Inputs


### 3.1 – `video_directory`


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



## 4 – Outputs


### 4.1 – `ear`


<table>
  <tr>
   <td>Type
   </td>
   <td>pd.DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A data frame containing the frame number and the eye aspect ratio (EAR) of each frame
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td><code>frame</code>
   </td>
   <td><code>ear</code>
   </td>
  </tr>
  <tr>
   <td><code>0</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>1</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>...</code>
   </td>
   <td>
   </td>
  </tr>
</table>



### 4.2 – `blinks`


<table>
  <tr>
   <td>Type
   </td>
   <td>pd.DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A data frame containing for each blink the frame number and the time in the video (in seconds) for the peak, the start and the end of the blink.
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td><code>blink_peak_frame</code>
   </td>
   <td><code>blink_starting_frame</code>
   </td>
   <td><code>blink_ending_frame</code>
   </td>
   <td><code>blink_peak_time	</code>
   </td>
   <td><code>blink_starting_time	</code>
   </td>
   <td><code>blink_ending_time</code>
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
  </tr>
</table>



### 4.2 – `summary`


<table>
  <tr>
   <td>Type
   </td>
   <td>pd.DataFrame
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The number of eye blinks and blink rate (blinks per minute)
   </td>
  </tr>
</table>


What the data frame looks like: 


<table>
  <tr>
   <td><code>measures</code>
   </td>
   <td><code>value</code>
   </td>
  </tr>
  <tr>
   <td><code>blinks</code>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><code>blink_rate</code>
   </td>
   <td>
   </td>
  </tr>
</table>



## 5 – Dependencies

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

