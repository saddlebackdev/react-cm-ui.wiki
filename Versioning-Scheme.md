### Overview
We have been using [semver](https://semver.org/) for our versioning scheme, but in the past we have not fully followed the scheme correctly. Sometimes breaking changes we would not increment the major version number, but instead the minor version. I know, terrible!

Starting with version `6+`, we'll be following the _semver_ scheme strictly. This may mean a high major version number and I believe this to be okay for a very good reason. We're an older UI kit package. We started this endeavor with a smaller HC (Healthy Church) team, and since then, HC has grown a little more. We've got a lot of good advice from many amazing developers and of course time alone has as well contributed; the process of learning what works and doesn't on our own.

With all that being said, this means there's going to be breaking changes to bring our package up to standards and get in sync with design. We won't have enough time to do one major sweep and release that work in one major version number. We, HC, have always been an agile team, so let's embrace the definition and get going. Early delivery is key!

Let's go through our scheme guidelines and how we're going to stick to them!

### Quick Description
* **MAJOR:** Changes which break backwards compatibility, increment the first number, e.g. 1.0.0
* **MINOR:** New features which don’t break existing features, increment the middle number, e.g. 0.1.0
* **PATCH:** Bug fixes and other minor changes, increment the last number, e.g. 0.0.1

### Commit Types
Use this table to figure out a release's version number. Our commits should be prefixed with a commit type.

|Prefix Type       |Release  |Description                                                            |Example |
|:-----------------|:--------|:----------------------------------------------------------------------|:-------|
|Breaking Feature: |`major`  |A breaking new feature or breaking feature added to an existing component.      |1.0.0   |
|Feature:          |`minor`  |A non breaking new feature or non breaking feature added to an existing component.  |0.1.0   |
|Enhancement:      |`minor`  |An Enhancement that doesn't introduce new features.                    |0.1.0   |
|Hot Fix:          |`patch`  |A bug fix.                                                             |0.0.1   |
|Doc:              |`patch`  |Updated documentation.                                                 |0.0.1   |