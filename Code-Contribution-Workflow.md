This page describes the contribution workflow for the openFrameworks core.

## History

Contribution to openFrameworks has been historically restricted to the core developers (Zach, Theo and Arturo), using a private Subversion repository (and before that, ZIP files). In late 2009, development was moved to GitHub. In early 2011 the first openFrameworks developers conference was held, hosted by the STUDIO for Creative Inquiry at Carnegie Mellon University. While contributed code had been pulled throughout 2010, this conference represented the first major community-supported development of openFrameworks. In mid 2011 openFrameworks 007 was released, containing contributions from a huge network of people. Throughout 2011 and into 2012 the core received an increased number of contributions via pull requests, but because the expectations and requirements for contributed code were not explicit, a large number of pull requests were ignored. This was primarily because they lacked context, required testing or added features that were not fully discussed or formulated.  As a result, in early 2012, at the second openFrameworks developers conference was held at OmniCorpDetroit, we resolved the essentials of the following workflow, specifically the roles and responsibilities of section leaders with regards to core code. 

## Section leaders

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

### Goals

The goal of the section leader is to try to help gather the right people together to get consensus, and to bounce ideas off of each other, cut down on repetitive development, and build better tools together.  

To that end, some questions they should consider: 

1. what are the common questions / issues around the section?
1. who are the people in the community who are interested in this topic?
1. what addons already exist ?  what kind of addons are needed ?
1. what issues exist?
1. what sample code in this topic exists?
1. what kind of building blocks in OF would help out addons in this topic or cut down on repetition?
1. what longer term structural changes would be useful or beneficial?
1. what other approaches to this topic exist, and what are their strengths and weaknesses?

### Workflow

The section leaders have a number of *responsibilities* and *freedoms*:

* All changes (bug fixes and feature requests) should first be submitted as issues. Pull requests for features developed without discussion or approval may not be considered. If you put "Closes #<issuenr>" in a commit message, the issue will be closed automatically as soon as that commit is merged in. Sadly, this doesn't work in pull request descriptions.
* Simple bug fixes may be merged by anyone.
* Leaders should be active in commenting on, reviewing and analyzing any issues or pull requests that fall under their section.
* Feature proposals will be collected, discussed and approved during a monthly IRC chat.
* Approved features, submitted as pull requests, will be reviewed by the core before being merged.
* All development should be in forks, and submitted as a pull request, except the most minimal bug fix merges.

Section leaders should follow the [[openFrameworks git workflow]] and [[openFrameworks Coding style guidelines]].

### Issue and pull request management details

Incoming issues are labeled according to the existing and pretty complete label collection. Unfortunately, it's not possible to put labels on PRs, that's why it makes sense to have issues first.
Labeling is used to categorize issues, and multiple labels can be used. IS the issue a bug or feature? In the core or an addon? Use OS- and IDE-specific labels, if an issue is restricted to a set of OSes or IDEs. Does the issue describe a small fix? etc. etc. 
Labels are also used to assign issues to certain sections via the section-xxx labels (except for iOS and documentation/examples, which already existed).
A detailed description of the labels' meanings can be found [here](http://forum.openframeworks.cc/index.php/topic,7194.msg38106.html#msg38106).

Where applicable, issues and PRs are also assigned to *Milestones* according to the [[Roadmap]] document and further considerations/common sense.

It is possible to *refine the issue list* on github by clicking on the labels on the left hand side to show only issues having a certain set of labels. This is also reflected in the URL, so it's easy to automate if you want.
Also, you can restrict the view to certain *Milestones*, that's handy if you need to prioritize bug treatment and concentrate on the next release. Milestones also give us an automatic assessment about how far along we are on our way towards a release.

I don't think it's possible to tailor Github notification with regard to labels - all admins of the repo get all notifications. If you need to summon someone to look at something, use the `@<githubusername>` syntax, and they'll get a notification. It will autocomplete for people with push access to the repo you're in, but will work with any GH username.

Initial treatment/labeling/assignment of newly incoming issues and labels is mainly done by the issue tracker leader.
It is most appreciated, though, if new section leaders go through the list of existing issues, make sure they are labeled correctly (probably have to add a section-x label), and give their new bugs some love - make sure they're still relevant, get necessary information from the reporter, and start working on resolving them.
There's a list of [[canned responses]] which may prove useful when dealing with bug reports.