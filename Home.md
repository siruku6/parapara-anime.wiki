# Wiki

## Release Procedures

### 1. add tag

```bash
git tag -a vx.x.x -m 'your comment for the tag'
```

### 2. Release on GitHub UI

### 3. Push to PyPi

[This document](https://github.com/siruku6/pip_sample/blob/master/docs/MAKE_MODULE_STEPS.md) will help you do it!


#### 3-1. build packages from your source

```bash
$ pip install setuptools twine wheel

$ python3 setup.py sdist
$ python3 setup.py bdist_wheel
```

#### 3-2. setup config file of twine for PyPI

```bash
$ touch ~/.pypirc
```

```ini
# ~/.pypirc
[distutils]
index-servers =
  pypi
  testpypi

[pypi]
repository: https://upload.pypi.org/legacy/
username: username for account of PyPI
password: password for account of PyPI

[testpypi]
repository: https://test.pypi.org/legacy/
username: username for test account of PyPI
password: password for test account of PyPI
```

You can use API-token substituting username and password by the following [link](https://pypi.org/help/#apitoken).


#### 3-3. test on testpypi

```bash
$ twine upload --repository testpypi dist/*
```

```bash
$ pip install --index-url https://test.pypi.org/simple/parapara-anime
$ python3
>>> import parapara
>>> ... (use your package)
>>> exit()

# after your test is finished
$ pip uninstall parapara-anime
```

#### 3-4. upload to PyPI (PRODUCTION)

```bash
$ twine upload --repository pypi dist/*

# You may install your module.
$ pip install parapara-anime
```
