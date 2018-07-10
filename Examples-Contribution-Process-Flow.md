**Quick Links - [Inline Commenting Guide](https://github.com/openframeworks/openFrameworks/wiki/Examples-In-line-Commenting-Guide) | [README Guide](https://github.com/openframeworks/openFrameworks/wiki/Examples-README.md-Guide) | [Overlay Text Guide](https://github.com/openframeworks/openFrameworks/wiki/Examples-Text-Overlay-Guide) | [HOT LIST](https://docs.google.com/spreadsheets/d/1iU8w5FMV7fKB65xpSRg4Bv91ZNd3gk16kWp6_bVAc0s/edit#gid=0)**

If you're reading this, hopefully you're interested in helping make openFrameworks' examples even more useful, informative and self-describing, so they can be used most effectively with new and returning users. This document is a result of the oF Doc Sprint that took place at EDP in Denver, CO, February 17-20, 2016.

**_TL;DR - We're adding more context. To help out, skip down to How to Help to see recommended flow for adding to the documentation and staying consistent with the templates we've built._**

Here's the [active list of examples](https://docs.google.com/spreadsheets/d/1iU8w5FMV7fKB65xpSRg4Bv91ZNd3gk16kWp6_bVAc0s/edit#gid=0) that have been claimed, completed, and are yet to be cleaned up.

## What's Changing
To expand the usefulness of the examples, we're focusing on three main areas where Examples can be expanded. Below these are outlined, with a bit of our thinking behind each of the three.

### In-line Code Commenting
The most direct, and least change-heavy of the three, we're combing through the Examples, expanding the existing in-line comments, primarily in the implementation file(s) of the example (.cpp, .mm) except for where specific actions taken in the .h files are of importance to the example in question.

* Best Practices Guide: [Inline Commenting Guide](https://github.com/openframeworks/openFrameworks/wiki/Examples-In-line-Commenting-Guide)
* Examples: [customEventExample](https://github.com/openframeworks/openFrameworks/blob/master/examples/events/customEventExample/src/ofApp.cpp)

### README readme readme, Everywhere
Fully embracing the power of Github, where the project is hosted, we're creating README.md files in the root directory of each Example. We're also organizing the examples more contextually and providing category README.md files. This provides "landing pages" when browsing through the code on Github that can give you additional notes about the example without bloating the source files directly, and is also quite human readable when viewing locally on your computer. Additionally, we are dropping a screenshot .gif, .jpg, or .png alongside each README to provide a quick view of the application, making it easier to find that example you've used in the past and need again.

* Best Practices Guide: [README Guide](https://github.com/openframeworks/openFrameworks/wiki/Examples-README.md-Guide)
* Template: [Gist Template](https://gist.github.com/j3ffgray/174e0764ebbb6dbea480) 
* Examples: [GraphicsExample](https://github.com/openframeworks/openFrameworks/tree/master/examples/graphics/graphicsExample)

### Overlay Runtime Text
Finally, we're attempting to make overlay text consistent across examples where it can be useful. This text will appear on top of the sketch at runtime, and will universally be toggleable by the h (for help) key. This gives additional contextual information to the user, in a consistent fashion, and is the go-to location (along with the README.md) for listing the function of keys, clicks, and events in the example. To note, this is not being implemented in iOS/Android examples given the differences in keyboard functionality in mobile. 

* Best practices Guide: [Overlay Text Guide](https://github.com/openframeworks/openFrameworks/wiki/Examples-Text-Overlay-Guide)
* Template: [Gist Template](https://gist.github.com/crecord/84bc8440173348c5b22b)
* Example: [easyCamExample](https://github.com/openframeworks/openFrameworks/blob/master/examples/3d/easyCamExample/src/ofApp.cpp)

## How to Help
Instructions are aimed to make these changes as frictionless as possible for the project maintainers in Github.  

### 1. Fork the openFrameworks Repository
![Step 1](http://i.imgur.com/D0tjmZv.png)


### 2. From Your Forked Repository, Make a Branch 
![Step 2](http://i.imgur.com/MSmxWoR.png)
Create a branch for a specific example, so that it can be easily reviewed and accepted into the openFrameworks' project without changing something outside of that example's folder. (exceptions would be if you're editing the categories themselves or using git mv to rearrange where an example exists.

### 3. Commit Your Changes, Push/Sync with your Forked Repo
Commit early, commit often, you're working in a branch specifically for this task. Go crazy. When you're feeling good about your work, and have pushed it up to your repo (or synced, if you're using the Github app), continue to final step...

### 4. Sync Upstream Changes from the openFrameworks Repository
To make a PR as easy as possible to accept by maintainers, make sure to merge the most recent master branch of the openFrameworks repo to your branch. [Instructions and best practices for this are location here](https://help.github.com/articles/syncing-a-fork/).

### 5. Create a Pull Request for Submission to the openFrameworks Repository
![Step 5-1](http://i.imgur.com/YdtuPct.png)
Click on "Pull requests" tab... 

![Step 5-2](http://i.imgur.com/w5Gwnxm.png)
Click on the "New pull request" button...

![Step 5-3](http://i.imgur.com/hj1kztq.png)
Confirm the base fork belongs to openFrameworks and is pointing to the master branch, and the head fork is pointed at your fork with the branch you just did work in selected. Then click on the "Create pull request" button.
 
![Step 5-4](http://i.imgur.com/PAaAokk.png)
Provide as detailed information as you can for your changes, so that its as easy as possible for the maintainers to understand your additions.

Upon clicking on "Create pull request", you'll be alerted if there are any comments/questions on your PR, and/or if its accepted into the code-base.


***
To note, please check out these docs for more information on the [[openFrameworks git workflow]], the [[openFrameworks Coding style guidelines]] and the [[Issue and pull request management details]] document.
***

**That's it! Thanks in advance for helping keep openFrameworks great!**