## 1 – Requirements

Some dependencies must be installed manually before the installation of OpenWillis. 

First, create and enter a virtual environment for OpenWillis.


```
conda create -n openwillis_env python=3.10
conda activate openwillis_env
```


Then, install `ffmpeg`, `portaudio`, `pysoundfile` and `forest`.


```
conda install -c conda-forge ffmpeg
conda install portaudio
conda install pysoundfile -c conda-forge
conda install git pip
pip install git+https://github.com/onnela-lab/forest@5b9ba664cc09ac49f58e42cce3b271aa03a41967
```


Note: We recommend using Miniforge3 instead of Anaconda on Mac machines due to the dependency on TensorFlow and other requirements. Install miniforge by using the below command.


```
brew install miniforge
```



## 2 – Installation

The latest version of OpenWillis can be installed via pip.


```
pip install openwillis
```


Note: Install the following packages if you encounter an ImportError with `libGL` and `libasound`.


```
sudo yum install mesa-libGL -y
sudo yum install alsa-lib-devel -y
```


If you wish to use the WhisperX model for speech transcription, you must install it. This model has higher accuracy but requires greater computational power and takes longer to run. For installation instructions, see the [WhisperX documentation](https://github.com/m-bain/whisperX#setup-%EF%B8%8F).

If you run into any problems, check the [Issues](https://github.com/bklynhlth/openwillis/issues) tab and create a new issue if you don’t find a solution.

Once you’ve successfully installed OpenWillis, you can use it from your python environment.


### 2.1 - Setting up SageMaker endpoint for WillisDiarize AWS

In case you are planning to use the WillisDiarize AWS function to correct speaker diarization, there are a few additional steps required to set up a SageMaker endpoint/model and access it from that function.

To deploy it, follow these instructions:



1. Create a SageMaker instance/notebook.
2. Inside the notebook, ensure you have the latest versions of the sagemaker and boto3 libraries installed. 
```
[Python]

%pip install -U sagemaker boto3
```

3. Get your HuggingFace access token following this [tutorial](https://huggingface.co/docs/hub/en/security-tokens)
4. Request access for desired model at [https://huggingface.co/bklynhlth](https://huggingface.co/bklynhlth). Options are:
    1. bklynhlth/WillisDiarize-v1
    2. bklynhlth/WillisDiarize-v1-quantized
5. Run the deploy on SageMaker code found on HuggingFace model page (e.g. [here](https://huggingface.co/bklynhlth/WillisDiarize?sagemaker_deploy=true) for quantized model). Make sure to replace the 'HUGGING_FACE_HUB_TOKEN’ with your own access token and you can change the instance type if you want to ‘ml.g5.xlarge’.
6. After the code is run, make sure the model is deployed by going on the AWS dashboard to _Amazon SageMaker > Inference > Endpoints_. There you should see the endpoint created with a ‘Running’ status.
7. You can now use that endpoint name as input to the `diarization_correction_aws` function!
8. After you are done using the model, make sure you delete the endpoint to avoid extra costs incurred. In the same notebook you used to deploy the model run: 
```
[Python]

predictor.delete_model()
predictor.delete_endpoint()
```

Alternatively you can delete it from the AWS dashboard in the _Endpoints_ page.



## 3 – Example use

Below is an example use of the `facial_expressivity` function to calculate expressivity from a video.


```
import openwillis as ow

framewise_loc, framewise_disp, summary = ow.facial_expressivity('data/video.mp4', 'data/baseline.mp4')
```


All OpenWillis functions are listed in the [List of Functions](https://github.com/bklynhlth/openwillis/wiki/List-of-functions).

Each function has a document that details its use, methods utilized, input and output parameters, primary outcome measures, and any additional information relevant for the use of the function.


## 4 – Next steps

We recommend you read over the documentation for each function in the [List of functions](https://github.com/bklynhlth/openwillis/wiki/List-of-functions) to understand what the functions can do and how they can be useful. 

After that, we urge you to read through the [Research Guidelines](https://github.com/bklynhlth/openwillis/wiki/Research-guidelines), which give necessary advice on how to use OpenWillis for scientific and clinical research including details on what input data should look like to ensure high measure quality and signal to noise ratio.

