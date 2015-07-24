A continuous integration platform for Pyblish.

<br>
<br>
<br>

### Introduction

Pyblish runs on plug-ins, and plug-ins need testing. Pyblish CI is a way of testing plug-ins in a multitude of hosts automatically, whenever a change is made to its repository on GitHub, without requiring any additional work on part of the developer.

If you are familiar with Travis CI, you will feel right at home.

<br>
<br>
<br>

### Usage

1. Create a [[.pyblish]] configuration file and add it to your repository
1. Register a webhook to http://ci.pyblish.com/handler

And that's it. Now whenever a push or pull-request is made or is updated, your [[.pyblish]] configuration file is executed remotely and results published at `http://ci.pyblish.com/jobs/<user>/<repository>/<job>`.

<br>
<br>
<br>

### How it works

For each commit, pull-request or update to a pull-request, your test-suite is run against a number of pre-configured environments, such as one for Maya 2015 SP5, and one for Nuke 9. Along with your GitHub repository, you store a `.pyblish` configuration file. This file determines how the contained test-suite will run within which environments.

**.pyblish**

```yaml
image:
- mottosso/maya2015sp5
- mottosso/maya2016sp1
- mottosso/nuke8
- mottosso/nuke9
script:
- git clone https://github.com/pyblish/pyblish-x.git
- export PYTHONPATH=$(pwd)/pyblish-x/pythonpath
- python run_testsuite.py
```

The above configuration contains two directives - `image` and `script`. `image` determines within which "images" - i.e. pre-configured environments - the `script` directive will run. The `script` directive is a series of commands to be run, exiting with either success or failure. Failure means tests failed, that there is something about your plug-ins that needs fixing.

<br>
<br>
<br>

### Diagnostics

For each script/image combination, collectively known as a "job", a log is provided and accessible online.

`http://ci.pyblish.com/jobs/<username>/<repository>/<build>`

The build-number starts at 1, and increments for each time a particular repository is processed.