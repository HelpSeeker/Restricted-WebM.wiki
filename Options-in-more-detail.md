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
Alternative to [--trim](https://github.com/HelpSeeker/Restricted-WebM/wiki/Options-in-more-detail/#-t---trim) to get the start time for trimming. The input value must be in seconds and will get applied to all input videos.
If an input video is shorter than the specified start time, the file will be skipped.

### -to, --end <...>
Alternative to [--trim](https://github.com/HelpSeeker/Restricted-WebM/wiki/Options-in-more-detail/#-t---trim) to get the end time for trimming. The input value must be in seconds and will get applied to all input videos.
If an input video is shorter than the specified end time, the file will be skipped.

### --subtitles
Enables subtitle output. By default the script will discard all soft subtitles. With this flag set text-based subtitles will be converted to WebVTT. Image-based subtitles on the other hand aren't WebM compatible and can't be easily converted to text-based subtitles. If the script encounters such subtitles it will either skip the file or change the output container to MKV (based on the --mkv-fallback flag).  
Please note that trimming input with the subtitles flag set will increase the overall encoding duration. The reason is that the script needs to switch from input to output seeking in order to properly trim subtitles. I plan on addressing this unwanted behaviour asap.

## Advanced options

Option | Description
------ | -----------
`-u, --undershoot <...>` | Specify a minimum file size. It's specified as percentage of the upper file size limit. 0 -> no lower limit. 1 -> exactly the upper file size limit. Values up to 0.95 are usually no problem. Anything above will lead to a lot more encoding attempts for minimal gain. Default: 0.75
`-i, --iterations <...>` | Limit the maximum amount of encoding attempts. The script will make max. ix3 attempts to get the WebM below the file size limit. Additionally it will max. ix2 attempts to raise it above the undershoot limit. Default: 3
`-fs, --force-stereo` | Force 2 channel output audio
`-bf, --basic-format` | Ensure that the output only contains one video and max. one audio stream. This option has no influence on the number of subtitles
`-mih, --min-height <...>` | Specify min. output height. This option can't be used to upscale a video. Default: 240
`-mah, --max-height <...>` | Specify max. output height. Might be useful if you think the script doesn't apply enough downscaling (e.g. very difficult footage)
`--bpp <...>` | Define target bits per pixel value. Higher numbers mean a higher output quality at the cost of further of downscaling / frame rate reduction. Recommended values (based on my experience): 0.075 for high, 0.04 for moderate, <0.02 for low quality WebMs. Difficult footage will need higher values while easy footage can stand lower ones. Default: 0.075
`--min-fps <...>` | Specify min. output frame rate. This option can't be used to raise the original frame rate. Default: 24
`--max-fps <...>` | Specify max. output frame rate. To force a custom frame rate, either use `--max-fps x -min-fps x` or ffmpeg's fps filter
`--opus` | Use Opus as audio codec. This option is required to allow stream copying for Opus audio. Please note, ffmpeg currently has problems with certain surround sound configurations (see this [bugtracker](https://trac.ffmpeg.org/ticket/5718)). In such a case Vorbis will be used as fallback
`--min-audio <...>` | Specify a min. audio channel (!) bitrate. Can be used to raise the output audio bitrate. Default: 24
`--max-audio <...>` | Specify a max. audio channel (!) bitrate. Currently it can't be lowered below 24Kbps. Default: 96
`--mkv-fallback` | Use MKV as fallback container, when the input has image-based subtitles. Image-based subtitles can't be easily converted to text-based subtitles (which is necessary for WebM support) and will throw an error without this option set. Has no effect without the `--subtitles` flag
`--no-filter-firstpass` | Disable custom filters (via `-f <...>`) during the first pass when using 2-pass encoding. This can be useful when resource intensive filters get applied (e.g. nlmeans)
`--no-copy` | Disable audio stream copying
`--force-copy` | Force audio stream copying even if the bitrate is likely too high to achieve good enough video results. This option has no influence on audio streams that aren't WebM compatible, when audio filters are used or when the input gets trimmed
`--debug` | Prints the ffmpeg commands instead of executing them. Produces no output files. User gets prompted for the output size in MiB