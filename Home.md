A continuous integration platform for Pyblish.

<br>
<br>
<br>

### Introduction

Pyblish fosters test-driven content creation. But for your content to be tested for correctness, your plug-ins must be tested too. Pyblish CI provides the means to run a test-suite for Pyblish plug-ins against a series of supported hosts, such as various versions of Maya and Houdini in an automated fashion.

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