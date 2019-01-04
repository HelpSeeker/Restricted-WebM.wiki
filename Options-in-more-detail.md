## Basic options

### -t, --trim
Allows you to trim each input video individually. The script will prompt the user to input a start and end time.  
Both values must be specified in seconds. The `[HH:]MM:SS[.ms]` syntax is currently not supported.  
If the prompt is left empty start will default to 0 and end to the duration of the video (same goes if 0 / the input duration is used). Please note that in such a case no additional option will be added to the ffmpeg command (in case you want to use a loop filters).  
Invalid input will either lead to a ValueError or the current file to be skipped.

### -a, --audio
Enables audio conversion. By default the script will discard all input audio and only output one video stream. Once this flag is set, all audio streams will be transcoded.  
The audio bitrate gets chosen automatically on a channel basis (the formula can be found in `utils/audio.py`). This means surround sound audio will receive a higher bitrate than stereo or mono audio. The current range is 24-96Kbps per audio channel (so 48-192Kbps for stereo audio). I do plan to include lower bitrates (in combination with downsampling) in the near future as well.
The default codec used is Vorbis, but it's possible to switch to Opus.

### -s, --size <...>
Sets the file size limit. By default the script will attempt to fit the output within 3MiB. The main focus lies on low file size limits, but it works well enough with high limits too.

### -f, --filter <...>
Applies custom [ffmpeg filters](https://ffmpeg.org/ffmpeg-filters.html). Both audio and video filters work. Using the scale filter will disable automatic downscaling and using the fps filter will disable automatic frame rate reduction.  
For several reasons the script will make a few test encodes to analyse the nature of those filters (audio filters?, video filters?, resolution changing filters?). These are short clips (0.1 seconds), but if you apply very resource demanding filters like nlmeans you  will experience a certain delay before the script starts encoding the WebM.

### -p, --passes {1,2}
libvpx offers like many other encoders single pass and 2-pass encoding. 2-pass is usually the preferred method. More so for libvpx, as the bitrate control during single pass encoding is basically broken. It will lead to overall better results as the encoder is able to distribute the bitrate more efficiently and in this particular case it reduces the amount of attempts to fit the WebM within the file size limit. Therefore 2-pass is the default.  
Single pass should only be used when working with very low bitrates (<200-300Kbps in my experience). In these situations single pass encoding provides a more consistent quality, which ultimately looks better.

### -ss, --start <...>
Alternative to `--trim` to get the start time for trimming. The input value must be in seconds and will get applied to all input videos.
If an input video is shorter than the specified start time, the file will be skipped.

### -to, --end <...>
Alternative to `--trim` to get the end time for trimming. The input value must be in seconds and will get applied to all input videos.
If an input video is shorter than the specified end time, the file will be skipped.

### --subtitles
Enables subtitle output. By default the script will discard all soft subtitles. With this flag set text-based subtitles will be converted to WebVTT. Image-based subtitles on the other hand aren't WebM compatible and can't be easily converted to text-based subtitles. If the script encounters such subtitles it will either skip the file or change the output container to MKV (based on the `--mkv-fallback` flag).  
Please note that trimming with the subtitles flag set will increase the overall encoding duration. The reason being that the script will switch from input to output seeking ([explanation what this means](https://trac.ffmpeg.org/wiki/Seeking)) in order to ensure properly trimmed subtitles. Otherwise cutting mid-sentence would results in messed up timestamps.

### --transparency
Enables VP8 transparency. Useful to convert transparent animated GIFs or PNGs.  
Using this option for input without transparency isn't advised as [the alternate reference frame needs to be disabled](https://trac.ffmpeg.org/ticket/5815) for it to properly work. This comes at the cost of a less efficient compression.  

## Advanced options

### -u, --undershoot <...>
In addition to a max. file size limit, a min. file size limit can be set with this option. This undershoot limit is specified as percentage of the file size limit. 0 will disable the limit, 1 will require the output to be exactly the file size limit.  
Values up to 0.95 work well enough. Everything above will lead to many more encoding attempts for minimal gain. Default is 0.75.

### -i, --iterations <...>
The script will make several attempts if the WebM initially doesn't fit in the specified file size range. The amount of attempts depends on this option.  

* i attempts per bitrate mode (VBR with qmax, VBR without qmax and CBR) to fit the WebM within the file size limit
* i*2 attempts to raise the WebM above the undershoot limit  

Default: 3.

### -fs, --force-stereo
Forces stereo output audio. Please consider this option when working with low file size limits (unless you have mono input). It will improve both audio and video quality.

### -bf, --basic-format
Restricts the output to only have one video and one audio stream (which most people think of when talking about videos).  
This option has no effect on the amount of subtitles streams or when audio isn't enabled.

### -mih, --min-height <...>
To ensure a certain minimum quality the script will downscale the output automatically. This option lets you specify a min. output height.  
Can't be used to upscale the input. Default: 240.

### -mah, --max-height <...>
Just like `--min-height` to set a max. output height. Might be useful if you think the script doesn't downscale aggressive enough.

### --bpp <...>
A bits per pixel value is used to ensure a min. quality. It controls how much the script scales down or reduces the frame rate of the output.  
In my experience 0.075 will lead to high, 0.04 to moderate and <0.02 to low quality output. Default: 0.075. Please note that bpp doesn't take the footage itself into account. Videos with a lot of movement will need a higher value to look as good as calm scenes.

### --min-fps <...>
The equivalent of `--min-height` but for the output frame rate. This option can't be used to increase the original frame rate. Default: 24

### --max-fps <...>
The equivalent of `--max-height` but for the output frame rate. This option can't be used to decrease the frame rate below the `--min-fps` threshold.

### --opus
Use Opus as output audio codec. Also allows input Opus streams to be copied.  
There's currently a problem with some surround sound configurations (see this [bugtracker](https://trac.ffmpeg.org/ticket/5718)). If Opus fails to encode the audio, Vorbis will be used as fallback.

### --min-audio <...>
Specify the min. bitrate per audio channel in Kbps. Default: 24.

### --max-audio <...>
Specify the max. bitrate per audio channel in Kbps.  
Currently it can't be used to lower the bitrate below 24Kbps, even if `--opus` is set.  
Using values above 96Kbps has no effect, as the script doesn't assign such high bitrates.

### --mkv-fallback
As mentioned in the --subtitle description, image-based subtitles can't be easily converted to text-based subtitles. If this flag is set, the output container will be changed to MKV to allow copying these problematic subs.
It has no effect without `--subtitles` enabled.

### --no-filter-firstpass
Disable custom filters (via `--filter`) during the first pass when using 2-pass encoding. This can be useful when resource intensive filters get applied (e.g. nlmeans).

### --no-copy
To avoid unnecessary losses, the script copies input audio streams if these prerequisites are met:

* codec is Vorbis (or Opus, if `--opus` is used)
* audio bitrate is less or equal the one chosen by the script
* no audio filters are specified
* output doesn't get trimmed

This flag lets you disable this behaviour entirely.

### --force-copy
Overrides the second prerequisite mentioned above. For example: Even if the script decides to encode stereo audio at 96Kbps, a 128Kbps input audio stream will get copied. It's also useful for input audio streams with very high bitrates (>96Kbps per channel), which this script will never choose.

### --no-qmax
Allows to skip the first bitrate mode (VBR with qmax). `-qmax 50` is used to ensure a certain min. quality for each frame. While this helps to produce higher quality output, it also causes as min. file size that can't be lowered by changing the bitrate.  
If your input videos have a high length/size ratio, it might be a good idea to skip the first bitrate mode entirely.

### --audio-factor <...>
Lets you influence the audio decision process. The script will choose the bitrate for each stream based on the the video's length, file size limit, overall channel count (all audio streams) and this audio factor.  
If x is the factor defined by this option, then size_limit/x is the amount of space reserved for the audio bitrate. At least for audio channel bitrates <= 32Kbps. Everything above said value will be drawn out longer, as [Vorbis starts producing decent results at this point](http://listening-test.coresv.net/results.htm).  
Default: 5.5

### --debug
Prints the ffmpeg commands instead of executing them. The output size will be determined by prompting the user for input.