<!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.379 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β34
* Thu Oct 05 2023 09:27:36 GMT-0700 (PDT)
* Source doc: Untitled document
* Tables are currently converted to HTML tables.
----->



### 1 – Requirements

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


We have only installed and tested OpenWillis on Mac/Linux machines and not PCs.

An unfortunate note: Because of the dependency on tensorflow and some other requirements, OpenWillis does not work on Macs with Apple silicon. There is a way around this, but it’s not straightforward. 


### 2 – Installation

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


### 3 – Example use

Below is an example use of the `facial_expressivity` function to calculate expressivity from a video.


```
import openwillis as ow
framewise_loc, framewise_disp, summary = ow.facial_expressivity('sample_data/expressive.mp4', 'sample_data/baseline.mp4')
```


All OpenWillis functions are listed in the [List of Functions](https://github.com/bklynhlth/openwillis/wiki/List-of-functions).

Each function has a document that details its use, methods utilized, input and output parameters, primary outcome measures, and any additional information relevant for the use of the function.


### 4 – Next steps

We recommend you read over the documentation for each function in the [List of functions](https://github.com/bklynhlth/openwillis/wiki/2.-List-of-functions) to understand what the functions can do and how they can be useful. 

After that, we urge you to read through the [Research Guidelines](https://github.com/bklynhlth/openwillis/wiki/Research-guidelines), which give necessary advice on how to use OpenWillis for scientific and clinical research including details on what input data should look like to ensure high measure quality and signal to noise ratio.
