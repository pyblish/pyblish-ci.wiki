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

### Virtual file-system

The file-system you gain access to is the one provided by [mayabase-centos](https://registry.hub.docker.com/u/mottosso/mayabase-centos/) which boils down the the following utilities useful to you and your tests.

- git
- pip

### Python

Where relevant, `python` is an alias for the native Python interpreter of a host. For example, Maya distributes a binary called `python-bin`, a.k.a. `mayapy`, within the virtual environment this executable is accessible by calling `python`. This makes it so that your tests can run in any arbitrary environment, regardless of what a host refers to as it's Python interpreter.