You can easily change the default behaviour of this script to cater to your needs.  
If you open the script with a text editor, you'll see the following section at the beginning.

```
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Default settings
#~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Don't touch these, unless you want to mess with / break the script's main functionality
trim_mode=false
audio_mode=false
hq_mode=false
showcase=false
new_codecs=false
audio_bitrate=0
audio_settings="-an"
start_time=0
user_scale=false
user_bpp=false

# These values change the default limits of the script
file_size=3
undershoot_limit=0.9
adjust_iterations=3
height_threshold=180
bpp_threshold=0.04
# hq_bpp_threshold is used for both HQ and audio showcase mode
hq_bpp_threshold=0.075
# 96kbps produces decent results for Vorbis, comparable to mp3 at 128kbps
# http://listening-test.coresv.net/results.htm
hq_min_audio=96
```

### Modes

To use a special mode (e.g. HQ mode) or VP9/Opus by default, set the corresponding variable from this list to true.
```
trim_mode=false
audio_mode=false
hq_mode=false
new_codecs=false
```
Note that showcase isn't on this list. If you want to use the audio showcase mode by default, you also need to add a default showcase_mode (auto, manual or video).  
For example:
```
showcase=true
showcase_mode="auto"
```
If you want to stop using the audio showcase mode by default, be sure to also remove the default showcase_mode. Otherwise it will break the script.

### Limits/thresholds

The following list holds all limits or thresholds used throughout the script. If you haven't done so, take a look at the [Options in more detail](https://github.com/HelpSeeker/Restricted-Webm/wiki/Options-in-more-detail) page. Afterwards all these variables should be self explanatory.
```
file_size=3
undershoot_limit=0.9
adjust_iterations=3
height_threshold=180
bpp_threshold=0.04
# hq_bpp_threshold is used for both HQ and audio showcase mode
hq_bpp_threshold=0.075
# 96kbps produces decent results for Vorbis, comparable to mp3 at 128kbps
# http://listening-test.coresv.net/results.htm
hq_min_audio=96
```