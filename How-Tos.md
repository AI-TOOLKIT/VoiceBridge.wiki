# How To's.

This page contains several How To's (more will be added later) which can help you, often automatically, to accomplish complex actions in VoiceBridge.

## Speaker Separation
Simply put speaker separation means that we categorize the audio (wav) and transcription (text) files according to the speaker who is speaking in the audio file.

This may be interesting e.g. in the following circumstances:
- There are different people who are speaking in the audio files.
- There are male and female speakers.
- There could be a specific background sound in some of the audio files but the speaker is the same.
- etc.

By separating the speakers in the above circumstances and using a SAT (speaker adaptive training) based model for the training you may significantly increase (in one case more than in the other) the accuracy of the model.

VoiceBridge can automatically separate/categorize your audio and transcription files the following way:

1. You may create directories per speaker and put the audio and transcription files in these directories per speaker. In this case the `idtype` parameter to the `PrepareData()` function should be set to `0`! VoiceBridge will then automatically separate the speakers in each directory. The directory name will be used as speaker ID.
2. You may specify the speaker ID yourself by setting the first `n` characters of each audio (wav) file name. You must use a fixed length ID, e.g. if you decide to use n=10 then even shorter ID's must be extended to have 10 character length. In this case set the `idtype` parameter to the `PrepareData()` function to `n` (e.g. 10). The first idtype number of characters from the file name will be used as speaker id.
3. In case you do not want to have speaker separation then set the `idtype` parameter to the `PrepareData()` function to `1`. Each audio (wav) file name (without extension) will be used as speaker id.
