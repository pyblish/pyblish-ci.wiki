Every job is run in a virtual environment with it's own file-system where you are root.

<br>
<br>
<br>

### Current working directory

Inside of a virtual environment, your current working directory is `/root`, your user is also `root`.

```bash
$ pwd
/root
$ whoami
root
```

<br>
<br>
<br>

### Virtual file-system

The file-system you gain access to is the one provided by [mayabase-centos](https://registry.hub.docker.com/u/mottosso/mayabase-centos/) which boils down the the following utilities useful to you and your tests.

- git
- pip

<br>
<br>
<br>

### Host Python

Within a virtual environment, `hpython` refers to the host's Python interpreter, such as `/maya/bin/mayapy` for Maya and `/nuke/python` for Nuke. This makes it so that your tests can run in any arbitrary environment, regardless of what a host refers to as it's Python interpreter.

**All executables**

- `hpython`
- `hpip`