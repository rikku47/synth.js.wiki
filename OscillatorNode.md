An oscillator is a basic analog or digital signal which produces through a sine wave a tone. In this case, it's a digital signal.

A few basics about this node:

* Number of inputs	0
* Number of outputs	1
* [Channel count mode	max](https://webaudio.github.io/web-audio-api/#enumdef-channelcountmode)
* [Channel count	2 (not used in the default count mode)](https://webaudio.github.io/web-audio-api/#dom-audionode-channelcount)
* [Channel interpretation	speakers](https://webaudio.github.io/web-audio-api/#dom-audionode-channelinterpretation)

The number of inputs means, whether nodes can connect to this node. In this case, no nodes, because an oscillator is a source.
The number of outputs means, whether This node can connect to other nodes. In this case to any, which accepts input.

The channel count means the output type, like a 2.0 or 5.1 System. You can set it manually.