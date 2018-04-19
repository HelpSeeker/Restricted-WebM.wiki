### Trim mode:
Lets you define which part of the input video to use. Input is required for each individual file, so if you want to convert a folder full of videos in one go, trim them beforehand. The start and end time must be specified in seconds (also works with fractions of a second). Start defaults to 0 seconds and end to the length of the input video, if the input line is left empty.

### Audio mode:
Adds an audio stream to the output webm. Audio bitrate gets chosen automatically based on video length and file size limit.
* Standard mode: 48 - 192 kbps
* HQ mode: 96 - 192 kbps
* Audio showcase mode: 96 - 192 kbps (also higher bitrates get chosen sooner)  

The script will also attempt to copy the input audio stream, if a) it has the same codec (Vorbis or Opus, based on the -n flag), b) the audio bitrate of the input is less or equal the one chosen by the script and c) the trim mode isn't being used.

Audio mode is off by default, but gets used automatically while using the audio showcase mode, so there's no need for the -a flag, if you already have to -c flag set.

### HQ (high quality) mode:
The goal of this mode is to raise the bits per pixel value high enough to utilize 2-pass encoding. Therefore it allows further downscaling and is more likely to result in a frame rate reduction. It's however no guarantee for 2-pass encoding. The min. audio bitrate is 96kbps.  

However it should be mentioned, that HQ mode (despite its name) doesn't always produce superior results compared to the standard mode. The reason for that is VP8's 2-pass encoding (not sure if VP9 suffers the same problems). 

VP8's 2-pass encoding delivers better results at high(er) bitrates, but at the lower end of the spectrum it becomes a wildcard. In my experience it tends to prioritize the wrong details (e.g. stuff in the background becomes more detailed, while facial features suffer a loss in quality) and has problems when there are both calm and hectic scenes in the same video, as it assigns too much bitrate to the hectic scenes (you might not even notice, when we're talking about fast movements) and leaves the calmer scenes with a lot of compression artifacts. Therefore, if you're not satisfied with the produced webm in HQ mode, try again with the standard mode, as it might lead to a better result.

### Audio showcase mode:
Produces webm files with a frame rate of 1fps and with a static image as video stream. This leads to an incredible small video stream size, so that we can put more emphasis on the audio bitrate (ranges from 96kbps to 192kbps in this mode). The three flavours of this mode define how to locate the necessary input images.
* auto: The script assumes that there is a picture, with matching filename, for every input file in to_convert, located in showcase_pictures. The extension doesn't matter, so you can use any image that your version of ffmpeg is able to handle. This is the best option if you want to convert many files in one go.
* manual: The script asks you for the location of each input picture individually. Doesn't require attention when it comes to additional folder structure, but prevents continuous encoding.
* video: Instead of looping an input picture, the script applies the usual showcase settings to input videos in to_convert. Use this if you already have a video with a static image as video stream (e.g. from YouTube). Any other video content will become a slide show and is likely to exceed the specified file size limit.

### Newer Codecs:
VP9/Opus are the successors of VP8/Vorbis and produce much better results, especially at low bitrates. If a website allows webms with those codecs and you don't mind (much) longer encoding times, then go for them.

### File size limit:
Not much to say here. While I had 4chan's limits in mind while writing this script, it works with any file size limit.

### Undershoot limit:
The initial video bitrate calculation is no exact science and the final output size heavily depends on what footage the video is showing. The undershoot limit prevents the script from stopping / going to the next video, when it doesn't utilize a certain percentage of the given file size limit (default 75%). Can range from 0 (completely disabled) to 1 (has to be exactly the file size limit). Personally I often use 0.9, which works fine. I wouldn't go higher than 0.95 though, as it only leads to a lot more encoding attempts for a minimal gain.

### Iterations:
The script cycles through 3 bitrate modes and during each bitrate mode it adjusts the bitrate several times. With the -i flag you can specify how many encoding attempts there will be for each bitrate mode (default: 3). Additionally the script will make i*2 attempts (so by default 6) once it got a webm within the file size limit, but not above the undershoot limit.

### Filters:
Here you can enter your usual ffmpeg filters. This string will be used directly in the ffmpeg command, so it'll throw an error if you make any mistakes in it. Note that using the scale filter will disable automatic downscaling, so if you want to force the input resolution or have a min. resolution higher than 180p, use the scale filter manually.

Normally it doesn't matter in which sequence the individual filters are lined up, but that changes if:

- audio and video filters will be applied at the same time  

AND
  
- automatic downscaling shall be used  

In such a case **audio filters must come before video filters**. For example:

``` -f "[0:a]afade=t=out:st=60:d=5;[0:v]fade=t=out:st=60:d=5" ```

These filters will fade out the video and audio after 60 seconds, over the course of 5 seconds. It's also important to use quotes, as audio and video filters need to be seperated by ; . 