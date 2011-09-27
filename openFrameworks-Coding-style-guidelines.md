_This is a preliminary page for formulating coding style guidelines for openFrameworks, to give a homogeneous look to our source files, and make reading/understanding/developing code for oF easier. It will be improved in the coming weeks, and its final form will define the code style all oF contributors should abide by._

The main entry point for the discussion is this thread on the forums: http://forum.openframeworks.cc/index.php/topic,6891.0.html, please discuss there.

## Codestyle formulation roadmap

A loose roadmap of how this will go down:

1. [As good as done] I think we wait a bit to give people not on the forum everyday opportunity to pitch in. If not much further input comes, I think we can agree on two or so candidates.

2. Identify ways to automate compliance checks (e.g. Eclipse code formatter, codeblocks plugin, git commit options for trailing whitespace), see if there are premade configs suiting our style candidates.

3. Based on 2), decide on one code style. Open a github wiki page, document code style information, oF-specific tweaks, ways to check one's code, etc.

4. Present to community. Take it from there (enforcement discussion, etc)

# Code style base templates

There are a few sources for how the oF code style will look like: 

The [K&R Java style](http://en.wikipedia.org/wiki/Indent_style#K.26R_style), but this seems to cover mostly indentation, so it's not really complete.

The [Qt Coding Style](http://developer.qt.nokia.com/wiki/Qt_Coding_Style) is a comprehensive document detailing the coding style for Qt. Barring objections, this will be the base template which will be modified to suit the needs of the oF community.

A [Pirate Pad document](http://piratepad.net/RejmoE8mhQ) made during ofdev-con in early 2011.

# Proposed oF code style
[[oF-code-style]] contains a transcribed version of the Qt style, with any modifications detailed in a separate section on the bottom. If you change stuff (after discussion with others), log the change in the bottom! (we could git diff this in a gist maybe, but isn't that a bit over the top? [bb])

# How to follow the guidelines

This will be fleshed out in more detail, but there are several automatic tools available in the mainly used IDEs which can make it easier for developers to keep their code in compliance.
However, keep in mind that automatic tools only go so far, and cannot check all the requirements.

A detailed policy on how and when code compliance checks should happen will be outlined here.

# Tools

Feedback regarding the performance/suitability of these tools is welcome!

[AStyle](http://astyle.sourceforge.net/) is an automatic tool for code formatting. It supports a wide variety of style ootb, and I (bb) think it's quite easy to assemble a config file for AStyle usage.
## XCode
It seems XCode is worst off, only thing I could find is rudimentary AStyle support: http://eatmyrandom.blogspot.com/2011/03/xcode-astyle-part-2-for-xcode-4x.html
## Code::Blocks
There's an AStyle [http://wiki.codeblocks.org/index.php?title=Source_Code_Formatter_plugin](plugin) for code::blocks. 
## Eclipse
Eclipse has an automatic source formatter which can be configured in detail. A K&R template is included ootb, and bilderbuchi will produce an importable settings file detailing the chosen oF code style.
## Visual Studio
?







