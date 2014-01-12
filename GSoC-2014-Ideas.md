**This page to collects ideas for suggested openFrameworks student projects for participation in [Google Summer of Code 2014](http://www.google-melange.com/gsoc/homepage/google/gsoc2014)**

From the [GSoC FAQ](http://www.google-melange.com/gsoc/document/show/gsoc_program/google/gsoc2014/help_page#3._What_is_an_Ideas_list): 
This list is meant to introduce contributors to our project's needs and to provide inspiration to would-be student applicants. It is useful to classify each idea as specifically as possible, e.g. "must know Python" or "easier project; good for a student with more limited experience with C++." 

Keep in mind that this ideas list should be a starting point for student proposals - some of the best student projects are those that greatly expanded on a proposed idea or were blue-sky proposals not mentioned on the ideas list at all.

If openFrameworks plans to provide a proposal template for the students, it would be good to include/link to it here.

***

If you're interested in being a mentor, add your name here. If there is a specific project you'd like to mentor, add the project in the ideas section. Otherwise, list any general areas of projects you'd be interested in mentoring.

# Mentors:

* add your name here (with topic ares you could mentor)!

* Christopher Baker @bakercp ofSketch, Typography, Networking, Raspberry Pi, Internationalization, etc.

***

If you're active in the openFrameworks community and have an idea that you would feel comfortable mentoring, feel free to add it. If you have an idea but need to find a suitable mentor, please bring it up on the [oF mailing list](http://dev.openframeworks.cc/listinfo.cgi/of-dev-openframeworks.cc); others can help you develop the idea and may volunteer to mentor.

If you're a prospective GSoC student, read through the ideas and see if any interest you. But note that these are ideas, not project proposals; they may need details filled in or expanded to make a good project. Find an area that interests you and start a discussion on the [oF mailing list](http://dev.openframeworks.cc/listinfo.cgi/of-dev-openframeworks.cc), even if it's just by asking more about the topic. A good proposal will be clear about the problem to be solved, the history of work in that area, and the specifics of the approach that the GSoC project will take. You can find some of those answers by reading the code and the issue tracker and searching the list archives, but discussing the idea with interested developers is a great way for both the student and mentor to reach an understanding of exactly what is to be accomplished.
*(Content adapted from [git's excellent GSoC 2013 list](https://github.com/trast/git/wiki/SoC-2013-Ideas))*

# Ideas:

## (DRAFT) Testing framework for openFrameworks

_TODO_: check if this is eligible if someone has already started some work on this.

**Brief Description:** Come up with and implement a good and comprehensive automated testing system for oF.
This is an effort which would greatly help OF development (as we could continually check PRs for breakage), but is of sufficient size and complexity to not be done in a week or so.  

The challenge lies in both that OF, running on 5+ OSes, is heavily cross-platform (so it's tricky to get good coverage), and that much of the output of OF (sound, images, videos, network communication) is not easily testable with traditional (unit) tests.
See #1068 for some discussion and some preliminary work with `cpptest` on the topic.

**Expected results:**

* An automated testing script/program (preferable using an established testing framework) which can be run either manually on multiple platforms or during a run of [the build server](http://videosynthesis.net/oftesting/), and is easily extensible.
* Written tests for a significant/meaningful portion of the OF codebase.

**Prerequisites:** Knowledge of software testings will certainly be useful. Language will probably be C++, or maybe Python?

**Skill level:** medium/high?

**Proposed by:** Christoph Buchner (bilderbuchi)

**Mentor:** N.N.


## Sample idea

**Brief Description:** Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras magna mi, accumsan non dignissim et, congue et orci. Integer nibh lorem, pulvinar ut aliquam in, congue vitae nulla. Aenean suscipit est in ligula tincidunt iaculis. Sed augue sem, eleifend id aliquam ut, ultricies ac ante.

*Google points to [this huge list](http://community.kde.org/GSoC/2011/Ideas) as an example collection.*
 
**Expected results:**

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Cras magna mi, accumsan non dignissim et, congue et orci. Integer nibh lorem, pulvinar ut aliquam in, congue vitae nulla. Aenean suscipit est in ligula tincidunt iaculis. Sed augue sem, eleifend id aliquam ut, ultricies ac ante. 

**Prerequisites:** Languages, toolkit knowledge, etc.

**Skill level:** low/medium/high

**Proposed by:** *(optional, if != mentor)*

**Mentor:** N.N. or John S. Doe
