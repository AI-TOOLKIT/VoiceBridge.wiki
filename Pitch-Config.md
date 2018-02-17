# Pitch Calculation Configuration Options (pitch.conf)
This configuration file is passed e.g. to the MakeMfccPitch() function in VoiceBridge. All possible parameters in this configuration file together with their default values are documented hereunder. In most of the cases the default values will be ok and you will not need to use and change these parameters.

**sample-frequency** : Waveform data sample frequency (must match the waveform file, if specified there).

	type: BaseFloat, default: 16000, usage example: --sample-frequency=16000

**frame-length** : Frame length in milliseconds.

	type: BaseFloat, default: 25.0, usage example: --frame-length=25.0

**frame-shift** : Frame shift in milliseconds.

	type: BaseFloat, default: 10.0, usage example: --frame-shift=10.0

**preemphasis-coefficient** : Coefficient for use in signal preemphasis (deprecated).

	type: BaseFloat, default: 0.0, usage example: --preemphasis-coefficient=0.0

**min-f0** : min. F0 to search for (Hz).

	type: BaseFloat, default: 50.0, usage example: --min-f0=50.0

**max-f0** : max. F0 to search for (Hz).

	type: BaseFloat, default: 400.0, usage example: --max-f0=400.0

**soft-min-f0** : Minimum f0, applied in soft way, must not exceed min-f0.

	type: BaseFloat, default: 10.0, usage example: --soft-min-f0=10.0

**penalty-factor** : cost factor for FO change.

	type: BaseFloat, default: 0.1, usage example: --penalty-factor=0.1

**lowpass-cutoff** : cutoff frequency for LowPass filter (Hz).

	type: BaseFloat, default: 1000.0, usage example: --lowpass-cutoff=1000.0

**resample-frequency** : Frequency that we down-sample the signal to. Must be more than twice lowpass-cutoff.

	type: BaseFloat, default: 4000.0, usage example: --resample-frequency=4000.0

**delta-pitch** : Smallest relative change in pitch that our algorithm measures.

	type: BaseFloat, default: 0.005, usage example: --delta-pitch=0.005

**nccf-ballast** : Increasing this factor reduces NCCF for quiet frames.

	type: BaseFloat, default: 7000.0, usage example: --nccf-ballast=7000.0

**nccf-ballast-online** : This is useful mainly for debug; it affects how the NCCF ballast is computed.

	type: bool, default: false, usage example: --nccf-ballast-online=false

**lowpass-filter-width** : Integer that determines filter width of lowpass filter, more gives sharper filter.

	type: int, default: 1, usage example: --lowpass-filter-width=1

**upsample-filter-width** : Integer that determines filter width when upsampling NCCF.

	type: int, default: 5, usage example: --upsample-filter-width=5

**frames-per-chunk** : Only relevant for offline pitch extraction (e.g. compute-kaldi-pitch-feats), you can set it to a small nonzero value, such as 10, for better feature compatibility with online decoding (affects energy normalization in the algorithm).

	type: int, default: 0, usage example: --frames-per-chunk=0

**simulate-first-pass-online** : If true, compute-kaldi-pitch-feats will output features that correspond to what an online decoder would see in the first pass of decoding-- not the final version of the features, which is the default.  Relevant if --frames-per-chunk > 0.

	type: bool, default: false, usage example: --simulate-first-pass-online=false

**recompute-frame** : Only relevant for online pitch extraction, or for compatibility with online pitch extraction.  A non-critical parameter; the frame at which we recompute some of the forward pointers, after revising our estimate of the signal energy.  Relevant if --frames-per-chunk > 0.

	type: int, default: 500, usage example: --recompute-frame=500

**max-frames-latency** : Maximum number of frames of latency that we allow pitch tracking to introduce into the feature processing (affects output only if --frames-per-chunk > 0 and --simulate-first-pass-online=true).

	type: int, default: 0, usage example: --max-frames-latency=0

**snip-edges** : If this is set to false, the incomplete frames near the ending edge won't be snipped, so that the number of frames is the file size divided by the frame-shift. This makes different types of features give the same number of frames.

	type: bool, default: true, usage example: --snip-edges=true


> NOTE: this information is based on Kaldi (http://kaldi-asr.org).


You may also visit the VoiceBridge official website for more info: [VoiceBridge website.](https://ai-toolkit.blogspot.com/p/voicebridge.html)
