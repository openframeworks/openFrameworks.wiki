Return to [Example Process Flow](https://github.com/openframeworks/openFrameworks/wiki/Examples-Contribution-Process-Flow)

This document provides information for creating consistent overlay text in openFrameworks example code. 

* Template: [Text Overlay Gist Template](https://gist.github.com/crecord/84bc8440173348c5b22b)
* Examples: [easyCamExample](https://github.com/openframeworks/openFrameworks/blob/master/examples/3d/easyCamExample/src/ofApp.cpp)

## Considerations
Things to consider when implementing Text Overlays:
* The overlay should be visible upon example start, and toggled off with the key h.
* Applications that take specific keyboard and/or mouse input should say so when you open up the application. 
* The FPS (frames per second) should be listed at the top of this info as well. 
* All other info should follow this format:
  * (input) : result 
  * (RIGHT MOUSE BUTTON DRAG): move over z axis. 
  * (h): Toggle help.

### From the 3DPrimitivesExample
![Overlay Text 1](http://i.imgur.com/fW4SGbg.png)

### From the easyCamExample
![Overlay Text 2](http://i.imgur.com/UqOdZl2.png)
