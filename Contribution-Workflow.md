This page describes the contribution workflow for the openFrameworks core.

## History

Contribution to openFrameworks has been historically restricted to the core developers (Zach, Theo and Arturo), using a private Subversion repository (and before that, ZIP files). In late 2009, development was moved to GitHub. In early 2011 the first openFrameworks developers conference was held, hosted by the STUDIO for Creative Inquiry at Carnegie Mellon University. While contributed code had been pulled throughout 2010, this conference represented the first major community-supported development of openFrameworks. In mid 2011 openFrameworks 007 was released, containing contributions from a huge network of people. Throughout 2011 and into 2012 the core received an increased number of contributions via pull requests, but the expectations and requirements for contributed code were unclear and a large number of pull requests were ignored. In early 2012 the second openFrameworks developers conference was held, hosted at OmniCorpDetroit and supported by a number of other groups. During the conference we resolved the essentials of the following workflow.

## Workflow

The administrators of the repository are comprised of the core developers and the section leaders. The current section leaders (January 2012 - July 2012) are:

* 3d leader: [Elliot Woods](https://github.com/elliotwoods/)
* Sound leader: [Damian Stewart](https://github.com/damiannz)
* Typography leader: [Steve Varga](https://github.com/vtron)
* Hardware leader: [Josh Noble](https://github.com/joshuajnoble/)
* Video leader: [James George](https://github.com/obviousjim/)
* iOS leader: [Lukasz Karluk](https://github.com/julapy/)
* Internals/app leader: [Philip Whitfield](https://github.com/underdoeg/)
* GitHub/issue tracking leader: [Christoph Buchner](https://github.com/bilderbuchi)
* Tutorials/documentation co-leaders: [Diederick Huijbers](https://github.com/roxlu/) and [Jeff Crouse](https://github.com/jefftimesten/)

The section leaders have a number of *responsibilities* and *freedoms*:

* All changes (bug fixes and feature requests) should first be submitted as issues. Pull requests for features developed without discussion or approval may not be considered.
* Simple bug fixes may be merged by anyone.
* Leaders should be active in commenting on, reviewing and analyzing any issues or pull requests that fall under their section.
* Feature proposals will be collected, discussed and approved during a monthly IRC chat.
* Approved features, submitted as pull requests, will be reviewed by the core before being merged.
* All development should be in forks, and submitted as a pull request, except the most minimal bug fix merges.

Section leaders should follow the [[openFrameworks git workflow]] and [[openFrameworks Coding style guidelines]].
