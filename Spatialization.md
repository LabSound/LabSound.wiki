# Spatialization

LabSound has the WebAudio **PannerNode**, extended to operate equivalently to OpenAL. This node will do HRTF localization, if an HRTF database is available. The HRTF database supplied with LabSound is the generic one built into the WebKit sources. Custom databases can be substituted by replacing the existing sample files, following the same naming.

The StereoPannerNode is much simpler, and implements equal-power stereo panning.

There is a work-in-progress SpatializationNode unique to LabSound. It's not ready for use.

## SpatializationNode References

* [Siggraph Asia 2018, Ambient Sound Propagation](http://www.cs.cornell.edu/projects/ambientsound/)
* [Ambisonic to binaural renderer](https://github.com/facebookincubator/Audio360)
* [Sound Field Visualizer](https://github.com/sfstoolbox/sfs-visualizer)
* [Sound Field Synthesis](http://sfstoolbox.org/en/2.9.1/)
* [Spatial Audio Framework](https://github.com/leomccormack/Spatial_Audio_Framework)

