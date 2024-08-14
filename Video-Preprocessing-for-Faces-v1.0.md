<table>
  <tr>
   <td>Date completed
   </td>
   <td>August 7, 2024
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
   <td>Kieran McVeigh
   </td>
  </tr>
</table>



---



### 1 – Syntax


```
import openwillis as ow

bb_dict, facedata_df = preprocess_video_for_faces(video_path = ‘’, n_people = 2, capture_n_frames_per_second = 3, model_name = ’Facenet’, detector_backend = ’mtcnn’, face_threshold = .95, n_frames = np.inf)
```


---


### 2 - Methods 

This function preprocesses a video containing multiple faces, outputs separate videos for each face, and outputs additional information about each face.

The function first detects faces using [deepface](https://github.com/serengil/deepface?tab=readme-ov-file)’s detection method. The default face detector used is ‘mtcnn’ with a face confidence threshold of .95 which finds a bounding box for each face.

Researchers can select their preferred detector from the deepface library and the confidence threshold best suited to their needs. For clean, high quality videos where faces are easily distinguishable, such as online meetings, we recommend setting `detector_backend` to ‘mediapipe’ with a threshold of .5 to improve inference speeds. For more information on the various `detector_backend` options refer to deepface’s documentation [here](https://github.com/serengil/deepface?tab=readme-ov-file)

Once the faces are detected, each face detected in the video is represented using a facial embedding model from the deepface library. Facenet is the default model, but this can be set to other facial embedding models available in deepface via the `model_name` parameter. 

**Note:** by default, this function only samples 3 frames per second (set via the `capture_n_per_second`). Researchers can adjust this parameter for greater temporal resolution with longer run times. Depending on one’s video quality, size of the faces present, the degree of motion for each face and one's computing power, different sets of parameters may be desirable. To this effect we have included an `n_frames` parameter which sets a maximum number of frames sampled from a video so when experimenting with parameters researchers need not run through the entire video.  `n_frames` is set to infinity by default such that the entire video is processed. 

The function then clusters faces into `n_people` groups. By default, `n_people` is set to 2, as we assume this function is used in a clinical interview or video call context. For each face, cluster information, the facial embedding, the frame it was observed in, and its bounding box information are all aggregated in a dataframe called `facedata_df`.

After clustering, the function filters each cluster of videos based on the `min_sec_face_present` parameter, excluding all periods of time in the video for which a face belonging to a specific cluster is present for less then `min_sec_face_present`. The default for `min_sec_face_present` is 3 seconds.

Once filtered, the function up-samples facial information from `capture_n_frames_per_sec` to the original frames per second.

Once the videos for each of the `n_people` faces are cropped the function returns the following:

* `bb_dict`: a dictionary where each key is the number (starting with zero) corresponding to the unique faces identified in the video. The number of total faces is determined by the `n_people` parameter. The values for each key is a list of dictionaries, with one dictionary for each frame of the video. If the face corresponding to the key is present in a given frame, the dictionary contains bounding box information (i.e. where the face is on the screen), otherwise the dictionary is empty.

* `facedata_df`: a dataframe with information about faces described above.

Users are then able to create a cropped version of their original video to contain only frames of a specific individual. Openwillis has a helper function to do this called `create_cropped_video` which works in the following manner:

```
video_path = ‘example.mp4’
import openwillis as ow
bb_dict, facedata_df = ow.preprocess_video_for_faces(video_path)

bounding_box_list_1=bb_dict[0]#gets bounding box info for first face
bounding_box_list_2=bb_dict[1]#gets bounding box info for second face

# crop video based on the bounding box info and save
save_path_face_1 = ‘example_face_video_1.mp4’
ow.create_cropped_video(
    video_path,
    bounding_box_list_1,
    save_path_face_1
)

save_path_face_2 = ‘example_face_video_2.mp4’
ow.create_cropped_video(
    video_path,
    bounding_box_list_2,
    save_path_face_2
)
```


---



### 3 - Inputs 

#### 3.1 - `video_path`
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
   <td>Path where the video file is stored
   </td>
  </tr>
</table>

#### 3.2 - `n_people`

<table>
  <tr>
   <td>Type
   </td>
   <td>Integer; optional, default value is 2
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Number of people in the video, used as the number of clusters for grouping face representations.
   </td>
  </tr>
</table>

#### 3.3 - `capture_n_frames_per_second`

<table>
  <tr>
   <td>Type
   </td>
   <td>Integer; optional, default value is 3
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Number of frames to capture per second given the possibility for high autocorrelation over frames. Setting this value to -1 captures all frames. Greater values lead to more precise bounding boxes and better clustering solutions, but slower run times.
   </td>
  </tr>
</table>

#### 3.4 - `model_name`

<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional, default value ‘Facenet’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Model used to represent face identities numerically, takes all models included in deepface.
   </td>
  </tr>
</table>

#### 3.5 - `detector_backend`

<table>
  <tr>
   <td>Type
   </td>
   <td>String; optional, default value is ‘mtcnn’
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>Face detector backend that takes all back ends included in deepface.
   </td>
  </tr>
</table>

#### 3.6 - `face_threshold`

<table>
  <tr>
   <td>Type
   </td>
   <td>Float; optional, default value is 0.95
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>This parameter defines what confidence level the detection algorithm needs in a detected face for the face's representation to be included in clustering. The default value is 0.95, set to work well with the mtcnn - detector_backend parameter; however, other detector_backends return facial confidence with different degrees of confidence.
   </td>
  </tr>
</table>

#### 3.7 - `min_sec_face_present`

<table>
  <tr>
   <td>Type
   </td>
   <td>Integer; optional, default value is 3
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>This parameter defines how long a face should be present to be included in a cropped video. This helps filter outputs of detection and clustering algorithms as it assumes faces of a given identity should be present for over min_sec_face_present (i.e. in the context of a clinical interview). To mitigate this assumption, set this parameter to 0.
   </td>
  </tr>
</table>

#### 3.8 - `min_sec_face_present`

<table>
  <tr>
   <td>Type
   </td>
   <td>Integer; optional, default is 'np.inf'
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>This parameter defines how many frames in the video the detection and representation algorithm should process, where the duration in seconds of the video processed can be calculated by n_frames/capture_n_per_second. By default it is set to np.inf leading to the function processing the entire input video, however for debugging purposes it can be set to a smaller number to process a smaller portion of the video from the beginning.
   </td>
  </tr>
</table>

---



### 4 - Outputs

#### 4.1 - `cropped_video_dict`

<table>
  <tr>
   <td>Type
   </td>
   <td>dict
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A dictionary with keys of ints zero indexed to  n_people -1, values are a list of numpy arrays of length of the video
   </td>
  </tr>
</table>

#### 4.2 - `fps`

<table>
  <tr>
   <td>Type
   </td>
   <td>Integer
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>The frames per second in the video this information is needed to save the output videos
   </td>
  </tr>
</table>

#### 4.3 - `bb_dict`

<table>
  <tr>
   <td>Type
   </td>
   <td>dict
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A dictionary with keys of ints zero indexed to n_people -1, values are a list of dictionaries. If a face of identity corresponding to the key was detected the dict contains bounding boxes, if not the dict is empty.
   </td>
  </tr>
</table>

#### 4.4 - `facedata_df`

<table>
  <tr>
   <td>Type
   </td>
   <td>pd.Dataframe
   </td>
  </tr>
  <tr>
   <td>Description
   </td>
   <td>A dataframe with framewise information about face extraction, bounding boxes and clustering.
   </td>
  </tr>
</table>


<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-208b217f-7fff-6d1f-56eb-231d131b2959"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">What the data frame looks like:&nbsp;</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="center">
face | face_embedding | bb_x | bb_y | bb_w | bb_h | confidence | frame_idx | cluster
-- | -- | -- | -- | -- | -- | -- | -- | --
[] | [.1,.2,..., .7] | 200 | 300 | 300 | 500 | 1 | 0 | 0
[] | [.81,.52,..., .17] | 400 | 600 | 250 | 425 | .98 | 12000 | 1

</div></b>


---



### 5 - Example use 

```
video_path = ‘example.mp4’
import openwillis as ow
bb_dict, facedata_df = ow.preprocess_video_for_faces(video_path)

bounding_box_list_1=bb_dict[0]#gets bounding box info for first face
bounding_box_list_2=bb_dict[1]#gets bounding box info for second face

# crop video based on the bounding box info and save
save_path_face_1 = ‘example_face_video_1.mp4’
ow.create_cropped_video(
    video_path,
    bounding_box_list_1,
    save_path_face_1
)

save_path_face_2 = ‘example_face_video_2.mp4’
ow.create_cropped_video(
    video_path,
    bounding_box_list_2,
    save_path_face_2
)
```


---


### 6 - Dependencies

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
   <td>Library that aggregates many face detection and representation models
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
