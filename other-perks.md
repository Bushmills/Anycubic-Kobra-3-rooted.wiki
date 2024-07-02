## remotely saving screenshots of printer controller display ##

The screenshots shown on these pages were made using the same remote access, by running a small shell script remotely:

`#!/bin/bash`  
`# version:     0.0.1`  
`# description: grab kobra 3 framebuffer, convert to png`  
`# examples:`    

`dim="480x272"`  
`name="screenshot"`  
`in="$name.raw"`  
`out="$name.png"`  

`ssh root@kobra3   cp /dev/fb0 "/userdata/$in"`  
`scp "root@kobra3:/userdata/$in" .`  
`ffmpeg -y -display_rotation 90 -pix_fmt rgb32 -s $dim -i "$in" "$out" && rm "$in"`  

If already mounted, the frame buffer contents file can processed directly by the conversion, rather than copied first.
Produced output files look like this example screenshot:

![screenshot](https://github.com/Bushmills/Anycubic-Kobra-3-rooted/assets/1392204/982be999-46b6-4eca-ae72-9f7663ad8895)

I just noticed that ffmpeg is also installed on Kobra 3. Therefore it should be capable to convert the raw bitmap to an image of some format too. The path to the binary is /ac_lib/lib/third_bin/ffmpeg.

## getting rid of the installed test models ##  
well, they can just be deleted from command line, or even through the local file manager.  

## organize the models stored on printer in directories ##  
no more single long list of models not related to each other.  

