# Guidelines for video making

All the resources (and a copy of these instructions) can be found here [https://github.com/Getlatestversion/brand-assets](https://github.com/Getlatestversion/brand-assets)

## DevOps pills

### Prerequisites

- Camtasia (licensed)
- PowerPoint
- Raw video recording (with 1s of delay after the end, for fading out)
- Opening clip (you can download it [here](./resources/pills/opening-clip.mp4))
- Closing clip (optional, you can download it [here](./resources/pills/closing-clip.mp4))
- The title page ([pptx](./resources/pills/Title%20page.pptx))

### Authoring the clip

Follow the steps below:

1. open `TitlePage.pptx` (you can find the empty slide here) and fill the textboxes with title and subtitle + Author:
   
   ![session](./resources/images/title-slide-sample.png)
   
1. open _Camtasia_ and create a new project
1. save the project with the name `glv-video-TitleCamelCase-AuthorLastName`
1. import the modified `TitlePage.pptx`, the opening clip and the raw video recording into the "Import Media" box
   
   ![session](./resources/images/media-import.png)
   
1. drag and drop opening clip to the left of the `Track 1`
1. drag and drop `TitlePage.pptx` next to the of the opening clip
  
   ![session](./resources/images/empty-timeline-before-title.png)
  
1. set the duration of the `TitlePage.pptx` to 4s dragging the right side of the object (a toolbox will display the duration)
1. drag and drop the raw video recording in another track after the `TitlePage.pptx`
1. click on the `TitlePage.pptx` and press "transitions" on the tool bar (usually on the left of the shell)
  
   ![session](./resources/images/toolbar-transition.png)
  
1. drag and drop the effect "Fade" to the `TitlePage.pptx` and leave it as is
   
   ![session](./resources/images/fade-to-title.png)
   
1. remove the transition that Camtasia adds to the opening clip (right side) clicking on the green object and pressing CANC
1. drag and drop the effect "Fade" to the beginning of the raw video recording (left)
1. move the raw video recording before the end of the `TitlePage.pptx` object to set an overlap between them
   
   ![session](./resources/images/fade-overlap.png)
   
1. drag and drop the effect "Fade" to the end of the raw video recording
1. drag and drop closing clip to the `Track 1` at the end of raw video recording (if applicable)
   
   ![session](./resources/images/closing-clip.png)
   
1. save the project
1. select Share from the top menu and then select Local File (this will create a local file, but you can publish it also to Youtube; I suggest to check everything locally)
1. choose the right production setting (MP4 up to 1080p) and check the "organize produced files into sub-folders"
   
   ![session](./resources/images/camtasia-config-bitrate.png)
   ![session](./resources/images/camtasia-config-subfolders.png)
   
1. that's it
