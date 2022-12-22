# LOGO

DreamStudio is the first stable diffusion public server that the HDA is supporting.

***

1. ### The first step is to Sign up for an account at the following link.

    [dreamstudio.ai](https://beta.dreamstudio.ai/membership)

2. ### And the second step is to make a python virtualenv and install the necessary packages.
    (You can skip to the next step if you already have the virtualenv.)

    There is a section on the HDA that provides you with a batch file that will help you to make the virtualenv if you are not familiar with the process.
    # IMG

    The needed information:
    * The path to the python.exe (Python 3.x)
    * The location of the python virtualenv
    * The name of the virtualenv

    After clicking on the Generate Batch File button, it will create a batch file in the virtualenv directory. You just need to run it to make the virtualenv.
    
    # IMG_BATCHFILE

    ### **_IMPORTANT_**

    It will delete the current folder if already a folder with the same name as the virtualenv.

3. ### You need to give the virtualenv path to the HDA. (It will be automatically set after you click on the Generate Batch File button.)

    # IMG_VENVLOCATION