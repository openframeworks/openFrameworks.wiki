## audioOut

* audioOut's `float* output` comes pre-cleared: audioOut does not need to set to 0 if it doesn't render anything
* For now, audioOut should always assert that the input bufferSize and nChannels are what it expects