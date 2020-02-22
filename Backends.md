Historically, LabSound had bespoke backends for Windows and MacOS. Linux, and other platforms were not supported. Maintaining these backends proved to be a can of worms as the OS and hardware ecosystem continuously evolve. The focus of LabSound is the DSP graph, not portability, yet there was a need to get LabSound useful on platforms such as Linux. This prompted the creation and evolution of an RtAudio backend, and validation of LabSound on Linux. RtAudio does not provide coverage of mobile platforms, so miniaudio was added to provide support on iOS, Android.

**Note!** Currently the miniaudio backend is only available on the mac_on_rtaudio branch.

The backend architecture of LabSound was streamlined to make it easy to swap in new backends, and to make LabSound interoperable with other sound libraries that might be responsible for managing the audio hardware and playback.

Other backends might be useful, such as NFDriver (https://github.com/spotify/NFDriver) which offers cross-platform low latency performance. Pull Requests for new backends are welcome.

|           | Windows | MacOS | Linux | iOS | Android |
| --------- |:-------:|:-----:|:-----:|:---:|:-------:|
| RtAudio   | :musical_note: | :musical_note: | :musical_note: | :crying_cat_face:  | :crying_cat_face: |
| Miniaudio |  :musical_note:  |  :musical_note: |  :musical_note: | :musical_note:| :musical_note:  |
| Offline   |  :musical_note:  |  :musical_note: |  :musical_note: | :musical_note:| :musical_note:  |

The Offline context renders to memory, and can compute any requested number of frames.
