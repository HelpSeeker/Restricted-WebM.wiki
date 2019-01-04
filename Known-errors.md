## Wrong color matrix

When converting an input video with a color space other than BT.601 to VP8 or SD VP9, the output colors will be slightly off. The reason is that ffmpeg tags the output as BT.601, but ignores any color transformation that might be necessary.
For VP8 that's always the case as it doesn't support any other color space. VP9 supports BT.709, but ffmpeg still drops any information about the correct color profile when scaling it down to SD resolution.

I wanted to include an automatic correction for some time now, but at this point I deem it impossible. While ffprobe is capable of showing the necessary information, most videos I encountered don't have their color space properly tagged, leaving one with nothing but `unknown` to work with.  
Therefore I leave it to the user to address this issue. Use ffmpeg's [colormatrix](https://ffmpeg.org/ffmpeg-filters.html#colormatrix) filter to properly transform the colors. For example: To convert BT.709 to BT.601 use `colormatrix=bt709:bt601`.

If somebody knows how to reliably detect the input color space or tell ffmpeg to automatically do the transformation, please open an issue and let me know.

## Animated GIFs cut short when using --transparency with -p/--passes 2

I assume this is an ffmpeg or libvpx bug (haven't verified it yet). Using `-pix_fmt yuva420p` (needed for transparency support) during 2-pass conversion will cut the input GIF short.  
`-p/--passes 1` will ensure that animated GIFs have the correct length.