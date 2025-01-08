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
conda install -c conda-forge pysoundfile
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


If you plan to use the speech characteristics function on English transcripts, it is also necessary to download Spacy’s English pipeline for lemmatization.


```
python -m spacy download en_core_web_sm
```


Note: Install the following packages if you encounter an ImportError with `libGL` and `libasound.`


```
sudo yum install mesa-libGL -y
sudo yum install alsa-lib-devel -y
```


If you wish to use the WhisperX model for speech transcription, you must install it. This model requires considerable computational power and takes longer to run. For installation instructions, see [WhisperX documentation](https://github.com/m-bain/whisperX#setup-%EF%B8%8F).

If you run into any problems, check the [Issues](https://github.com/bklynhlth/openwillis/issues) tab and create a new issue if you don’t find a solution.

Once you’ve successfully installed OpenWillis, you can use it from your python environment.


### 2.1 – Setting up SageMaker endpoint for WillisDiarize AWS

If you are using WillisDiarize AWS, you will need to set up a SageMaker endpoint.

To do this, follow these instructions:



1. Create a SageMaker instance/notebook.
2. Inside the notebook, ensure you have the latest versions of the SageMaker and boto3 libraries installed. \

3. Get your HuggingFace access token following this [tutorial](https://huggingface.co/docs/hub/en/security-tokens)
4. Request access for desired model at [https://huggingface.co/bklynhlth](https://huggingface.co/bklynhlth). Options are:
    1. bklynhlth/WillisDiarize-v1
    2. bklynhlth/WillisDiarize-v1-quantized
5. Deploy the model as an endpoint on AWS SageMaker using the 'Deploy on Amazon SageMaker' code available on the model’s page  (e.g. [here](https://huggingface.co/bklynhlth/WillisDiarize-v1-quantized?sagemaker_deploy=true) for quantized model). Make sure to replace the 'HUGGING_FACE_HUB_TOKEN’ with your own access token. It is recommended you change the instance type to ‘ml.g5.xlarge’.
6. To check if the model was deployed, go to Amazon Sagemaker > Inference > Endpoints. If the model was successfully deployed, you should see the endpoint you just created with status, ‘Running’.
7. You can now use the endpoint’s name as the required input to the `WillisDiarize AWS` function.
8. Once you are done using the model, we recommend you delete the endpoint to avoid extra costs incurred. In the same notebook you used to deploy the model, run:

```python
predictor.delete_model()
predictor.delete_endpoint()
```

Alternatively you can delete it from the AWS dashboard in the *Endpoints *page.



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

