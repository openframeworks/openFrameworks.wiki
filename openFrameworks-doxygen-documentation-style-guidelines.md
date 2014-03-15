## Documenting openFrameworks with Doxygen

## Documentation Tips

### Examples
-
-
-

## Doxygen Style Guidelines

## Setting Up Doxygen for Local Testing

1. Download an executable doxygen binary for your platform.  Downloads for OSX, Windows and Linux can be downloaded [here](http://www.stack.nl/~dimitri/doxygen/download.html#srcbin).
2. In the downloaded 

## Submitting Documentation

1.  Clone the openFrameworks repository (you may have done this already).
2.  Check out the `feature-documentation` branch (`git checkout feature-documentation`).
3.  Each file pair (e.g. `ofColor.h` and `ofColor.cpp`) should be documented in their own branch off of the `feature-documentation` branch to allow clean and concise pull requests back to the `feature-documentation` branch.
3.  To create a branch to document `ofColor.h` and `ofColor.cpp`, make sure you followed step 2 and then create a new branch called `documentation-ofColor` (`git checkout -b documentation-ofColor`).
4.  You are now working with the `documentation-ofColor` branch.  Add your documentation and then push your changes to your online fork (e.g. `git push origin documentation-ofColor`).
5.  Then go to <github.com> and issue a pull request against the <https://github.com/openframeworks/openFrameworks/tree/feature-documentation> branch.
