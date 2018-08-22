## Overview

By default this script takes a long time to produce webms. The main reason is the usage of -threads 1 in the ffmpeg commands. While very slow, as it only uses a fraction of your CPU's capabilities, it produces a very predictable output filesize (-/+1% when using the same settings for consecutive tries). Some functionality of the script depends on this to skip unnecessary encoding attempts.
Additionally multi-threading for VP8 and VP9 is rather weird (some might even call it stupid). The max. number of threads utilized depends on the video's width. Max. threads = width / 500 (always rounded down). So if you want to encode e.g. a 1920x1080 video you can use 3 threads maximum, even if you specify more via the -threads option.

To provide a way to fully utilize your CPU (therefore avoiding this weird restriction) and still produce a predictable file size, the fast encoding mode uses a different approach. The video gets split into n parts (n being specified by the user). These parts then get encoded at the same time. Given enough parts this will fully utilize your CPU. Afterwards the individual clips will be combined into the final video (without any additional losses, as you can copy those streams into the same container).

## How to choose n?
n <= 1 will be silently ignored while the script reverts to its normal behaviour. n > 1 will result in an overall faster encoding speed. Ideally n should be the number of cores your CPU has. This way you will achieve 100% CPU usage. You can set n even higher, but this will have barely any additional effect on the encoding speed.

## Drawbacks

Right now there are several drawbacks to the fast encoding mode, which is why it's not the default behaviour.

### File size difference compared to normal mode

The resulting file size will differ from one continuous encoding attempt. In my experience this is heavily influenced by the used bitrate mode and whether you use VP8 or VP9.
For VP8 the constrained quality mode seems to produce the most consistent results (differences range between <0.1 to 0.5 MiB). Classic VBR leads to an explosion in file size for very high bitrates (effectively doubling the file size at 10Mbps). While not being used in this script, constant quality mode has the opposite effect and becomes unpredictable for high crf values (i.e. low bitrates), albeit not as bad as with VBR.

I didn't perform many tests with VP9 yet, but it seems even less predictable than VP8.

### Decreased output quality for difficult footage

The fast encoding mode shouldn't be used for difficult encodes. The encoder will likely produce worse results as the bitrate allocation is done separately for each part of the video, with all parts having the same importance.  
For example the encoder might decide to use less bitrate on the last 30 seconds of a video, as the first 30 seconds depict more movement and therefore need a higher bitrate to achieve the same visual quality. When split into individual parts, the encoder doesn't know about the last 30 seconds (which are done in a different part) and can't optimize the bitrate allocation for the entire video.

### Noticeable cuts in the output video

While there is no limit to how many parts you can split the video into, a very high number might ruin your footage. The length of each clip gets calculated by dividing the length of the video (after the trim settings got applied) by the number of parts. If the number is very high (e.g. 16) rounding errors can lead to missed or twice encoded frames. This will result into obvious cuts between the individual clips.