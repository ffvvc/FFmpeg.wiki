# Welcome to the ffvvc wiki!
We are targeting to submit vvc native decoder to FFmpeg upstream.

## How to contribute?
1. Check https://github.com/orgs/ffvvc/projects/1 Todo column to see anything you are interested.
1. If no, check https://github.com/ffvvc/FFmpeg for issues or fill some issue found by yourself.
1. make your changes
1. Make sure all conformances [tests](https://github.com/ffvvc/FFmpeg/blob/main/.github/workflows/makefile.yml#L37) passed in the local
1. Create a new [PR](https://github.com/ffvvc/FFmpeg/pulls)

## How to read the code?
You can start with ff_vvc_task_run, see [introductions](https://github.com/ffvvc/FFmpeg/wiki/Introduction-to-the-code-structures#vvc_threadc).

## Performance data
Command: [perf.py](https://github.com/ffvvc/tests/blob/main/tools/perf.py) -f ./ffmpeg performance/


[d912ba17238eb7efb1892ad2b97e4443afe40cab](https://github.com/ffvvc/FFmpeg/commit/d912ba17238eb7efb1892ad2b97e4443afe40cab) (2023/12/17) on i7-12700K:
Clip|FPS (16 Threads)|
--|--|
BQTerrace_1920x1080_60_10_420_22_RA.vvc	    |141.3	|
Chimera_8bit_1080P_1000_frames.vvc	    |290.3	|
NovosobornayaSquare_1920x1080.bin	    |267.3	|
RitualDance_1920x1080_60_10_420_32_LD.266   |268.3	|
RitualDance_1920x1080_60_10_420_37_RA.266   |263.3	|
Tango2_3840x2160_60_10_420_27_LD.266        |60.3	|


[577acdea](https://github.com/ffvvc/FFmpeg/commit/577acdea625e4d1ac4a0b1a6d16fc94f1fab02ab) on M1 Mac Pro:
Clip | FPS
-- | --
BQTerrace_1920x1080_60_10_420_22_RA.vvc | 58.7
Chimera_8bit_1080P_1000_frames.vvc | 153.3
NovosobornayaSquare_1920x1080.bin | 150.3
RitualDance_1920x1080_60_10_420_32_LD.266 | 105.0
RitualDance_1920x1080_60_10_420_37_RA.266 | 133.0
Tango2_3840x2160_60_10_420_27_LD.266 | 21.7


[580a67f](https://github.com/ffvvc/FFmpeg/commit/580a67f9f1da46b8c2a359bc9b0b10404f0b8d42) on i7-11700k:
Clip | FPS
-- | -- 
RitualDance_1920x1080_60_10_420_32_LD.266 | 138
RitualDance_1920x1080_60_10_420_37_RA.266 | 150
Tango2_3840x2160_60_10_420_27_LD.266 | 33 

## Contributors(based on patch merge time):

Nuo Mi \<nuomi2021@gmail.com\>

Xu Mu \<toxumu@outlook.com\>

frankplow \<post@frankplowman.com\>

Shaun Loo \<shaunloo10@gmail.com\>