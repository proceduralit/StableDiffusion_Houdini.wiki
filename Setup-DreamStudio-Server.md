![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/dreamstudio_logo.jpg)

DreamStudio is the first stable diffusion public server that the HDA is supporting.

***

1. ### The first step is to Sign up for an account at the following link.

    [dreamstudio.ai](https://beta.dreamstudio.ai/membership)

2. ### And the second step is to make a python virtualenv and install the necessary packages.
    (You can skip to the next step if you already have the virtualenv.)

    There is a section on the HDA that provides you with a batch file that will help you to make the virtualenv if you are not familiar with the process.
    ![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/ds_venvSetupBatchFile.jpg)

    The needed information:
    * The path to the python.exe (Python 3.x)
    * A location for the virtualenv
    * A name for the virtualenv

    After clicking on the Generate Batch File button, it will create a batch file in the virtualenv directory. You just need to run it to make the virtualenv.
    
    ![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/ds_batchFile.jpg)

    ### **_IMPORTANT_**

    It will delete the current folder if already a folder with the same name as the virtualenv.

3. ### You need to give the virtualenv path to the HDA. (It will be automatically set after you click on the Generate Batch File button)

    ![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/ds_venvLocation.jpg)

4. ### The last step is to set the Host and Key parameters.

    ![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/ds_hostAndKey.jpg)

    * The default address should be fine for the Host parameter.
     (You can find it in the [stability.ai document](https://platform.stability.ai/docs/features/image-to-image) if it was changed.)
    * The Key is a unique string for each account and you can find it in your [DreamStudio Account](https://beta.dreamstudio.ai/membership?tab=apiKeys)

    ![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/ds_accountKey.jpg)