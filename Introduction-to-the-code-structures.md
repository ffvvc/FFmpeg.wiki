
# vvcdec.c

Plugin for ffmpeg. It accepts input packet, output yuv frame. We put each input packet (bitstream for frame) into a frame [queue](https://github.com/ffvvc/FFmpeg/blob/b4e85c10055500f8553d36f24b69399469387234/libavcodec/vvcdec.h#L373) tail. The queue is a circular buffer.  When it is full, it will wait until a free slot becomes available.

# vvc_thread.c

Decoder split frame to multiple CTUs. Each CTU has 8 phases, each phase has different task type. ff_vvc_task_ready will handle the dependencies between task types.
1. **VVC_TASK_TYPE_PARSE**: This phase parses the bitstream at CTU level. A frame may have several parser points. Each point is independent.  We can parse them simultaneously. We use EntryPoint to represent parse points. Each slice has at least one Entrypoint. Depending on the tile structure and entropy_coding_sync_enabled_flag, we may have multiple EntryPoints in a slice. This phase may be blocked in temporal_luma_motion_vector when we select the temporal candidates.
1. **VVC_TASK_TYPE_INTER**: This phase predicts CTU from inter. We have no intra dependency for this phase. Once the interdependency is met, any CTU in this phase will be decoded at the same time. This phase may be blocked if inter pixels are not ready
1. **VVC_TASK_TYPE_RECON**: This phase predicts CTU from Intra and does the transformation for the CTU. This phase also performs the CIIP prediction as it needs the result of the intra prediction.
1. **VVC_TASK_TYPE_LMCS**: LMCS(Luma Mapping with Chroma Scaling) phase
1. **VVC_TASK_TYPE_DEBLOCK_V**: Vertical deblock phase
1. **VVC_TASK_TYPE_DEBLOCK_H**: Horizontal deblock phase
1. **VVC_TASK_TYPE_SAO**: Sample Adaptive Offset(SAO) phase
1. **VVC_TASK_TYPE_ALF**: Adaptive Loop Filter(ALF) phase

# vvc_ctu.c

TBA

# vvc_filter.c

TBA

# executor.c

TBA