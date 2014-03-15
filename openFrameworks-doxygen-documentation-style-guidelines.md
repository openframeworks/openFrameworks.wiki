## Documenting openFrameworks with Doxygen

PROGRESS:

<https://github.com/openframeworks/openFrameworks/wiki/openFrameworks-doxygen-progress>

## Documentation Tips

### Examples
- [ofColor.h](https://github.com/openframeworks/openFrameworks/blob/feature-documentation/libs/openFrameworks/types/ofColor.h) and [ofColor.cpp](https://github.com/openframeworks/openFrameworks/blob/feature-documentation/libs/openFrameworks/types/ofColor.cpp)

## Doxygen Style Guidelines

- forthcoming

## Setting Up Doxygen for Local Testing

1. Download an executable doxygen binary for your platform.  Downloads for OSX, Windows and Linux can be downloaded [here](http://www.stack.nl/~dimitri/doxygen/download.html#srcbin).
2. After downloading the app, open the openFrameworks local development doxygen config file located at `$OF_ROOT/libs/openFrameworksCompiled/project/doxygen/Doxyfile_dev`.
3. Run the doxygen app to test your changes: 


![](https://www.evernote.com/shard/s94/sh/d39ce2ac-25f8-406b-bfee-fb0412d40ddd/0c3e46d4e558374075dd2af2d8d38d60/deep/0/Doxygen-GUI-frontend-(-Users-bakercp-Programming-c-cpp-of-my-openFrameworks_DOC-libs-openFrameworksCompiled-project-doxygen-Doxyfile).png)



## Submitting Documentation

1.  Clone the openFrameworks repository (you may have done this already).
2.  Check out the `feature-documentation` branch (`git checkout feature-documentation`).
3.  Each file pair (e.g. `ofColor.h` and `ofColor.cpp`) should be documented in their own branch off of the `feature-documentation` branch to allow clean and concise pull requests back to the `feature-documentation` branch.
3.  To create a branch to document `ofColor.h` and `ofColor.cpp`, make sure you followed step 2 and then create a new branch called `documentation-ofColor` (`git checkout -b documentation-ofColor`).
4.  You are now working with the `documentation-ofColor` branch.  Add your documentation and then push your changes to your online fork (e.g. `git push origin documentation-ofColor`).
5.  Then go to <github.com> and issue a pull request against the <https://github.com/openframeworks/openFrameworks/tree/feature-documentation> branch.
