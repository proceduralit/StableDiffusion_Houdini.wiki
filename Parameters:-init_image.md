## Generate (PDG)
![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/parms_topSection.jpg)

Cancel & Generate are self-explanatory. Just run and stop the stable diffusion process.
### Update init_image
If you keep this enabled, the PDG process will rerender the init_image every time you run the process. So, to save time, disable it when not needed.

## Output Viewer
![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/parms_resultViewer.jpg)

### Open Output Viewer
Opens an output viewer(COP) that shows you the init_image and the stable diffusion result.

![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/parms_resultViewerWindow.jpg)

### Refresh Output Viewer
After tweaking the SD parameters, the result won't change if the viewer is open. You can force the viewer to refresh by clicking the refresh.

## init_image
![](https://github.com/proceduralit/StableDiffusion_Houdini_WIP/blob/main/doc_files/parms_initImage.jpg)

### Renderer Mode (Viewport - Mantra)
The init_image could be rendered by either Mantra or OpenGL. OpenGL is close to the viewport and is faster.

### General Parameters 
The others are the general rendering parameters and you can read the Mantra documentation if you need to know more.