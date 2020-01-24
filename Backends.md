Historically, LabSound had bespoke backends for Windows and MacOS. Linux, and other platforms were not supported. Maintaining these backends proved to be a can of worms as the OS and hardware ecosystem continuously evolve. The focus of LabSound is the DSP graph, not portability, yet there was a need to get LabSound useful on platforms such as Linux. This prompted the creation and evolution of an RtAudio backend, and validation of LabSound on Linux. RtAudio does not provide coverage of mobile platforms, so miniaudio was added to provide support on iOS, Android.

The backend architecture of LabSound was streamlined to make it easy to swap in new backends, and to make LabSound interoperable with other sound libraries that might be responsible for managing the audio hardware and playback.

Other backends might be useful, such as NFDriver (https://github.com/spotify/NFDriver) which offers cross-platform low latency performance.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

|           | Windows | MacOS | Linux | iOS | Android |
+-----------+---------+-------+-------+-----+---------+
| RtAudio   |   X     |   X   |   X   |     |         |
| Miniaudio |   X     |   X   |   X   |  X  |   X     |
