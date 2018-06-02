<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Requirements](#requirements)
	- [Python 3.x](#python-3x)
	- [`colorama`](#colorama)
	- [`requests`](#requests)
	- [`PyYAML`](#pyyaml)
- [Get PyFunceble](#get-pyfunceble)
	- [Stable version](#stable-version)
		- [After `0.60.84-beta`](#after-06084-beta)
			- [Pure Python method](#pure-python-method)
			- [Using `pip`](#using-pip)
		- [Before `0.60.84-beta`](#before-06084-beta)
	- [Developement version](#developement-version)
		- [For developpement](#for-developpement)
		- [For usage](#for-usage)
			- [Pure Python method](#pure-python-method)
			- [Using `pip`](#using-pip)
- [First steps](#first-steps)
	- [Stable version](#stable-version)
		- [After `0.60.84-beta`](#after-06084-beta)
		- [Before `0.60.84-beta`](#before-06084-beta)
			- [Setup configuration](#setup-configuration)
			- [Note](#note)
			- [Test `PyFunceble` execution](#test-pyfunceble-execution)

<!-- /code_chunk_output -->


* * *

# Requirements

Here is the list of requirements:

-   Python 3.x
-   `colorama`
-   `requests`
-   `PyYAML`

## Python 3.x

As we use for example `print('hello', end=' ')` which does not exist in Python 2.x and as I wanted to give a priority to Python 3, Python 3 is required.

## `colorama`

As I wanted to add some coloration, I choose `colorama` for the job as it offers a portable solution.

## `requests`

As we use `requests` when calling all [`Lookup()`](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L1078) methods, `requests` is required.

## `PyYAML`

As our configuration file is written in `.yaml`, `PyYAML` is required.

* * *

# Get PyFunceble

## Stable version

### After `0.60.84-beta`

#### Pure Python method

Execute the following and enjoy PyFunceble!

```shell
$ git clone https://github.com/funilrys/PyFunceble.git
$ cd PyFunceble
$ python3 setup.py test && python3 setup.py install
```

#### Using `pip`

Execute the following and enjoy PyFunceble!

```shell
$ pip3 install git+https://github.com/funilrys/PyFunceble.git@master#egg=PyFunceble
```


### Before `0.60.84-beta`

```shell
$ git clone https://github.com/funilrys/PyFunceble.git && cd PyFunceble && git checkout dev
```

## Developement version

The dev version of PyFunceble represents the `dev` branch.
It's intended for the developement of next features but is always usable. Indeed, I do not push to the dev branch until I'm sure that the new commit does not break or introduce critical issue under PyFunceble.

### For developpement

Execute the following and let's hack PyFunceble!

Please note that we recommend that you develop PyFunceble under a virtualenv this way we ensure that it should work correctly.

```shell
$ git clone https://github.com/funilrys/PyFunceble.git
$ cd PyFunceble && git checkout dev && virtualenv venv
$ source venv/bin/activate && pip3 install -e .
```

### For usage

#### Pure Python method

Execute the following and enjoy PyFunceble!

```shell
$ git clone https://github.com/funilrys/PyFunceble.git
$ cd PyFunceble && git checkout dev
$ python3 setup.py test && python3 setup.py install
```

#### Using `pip`

Execute the following and enjoy PyFunceble!

```shell
$ pip3 install git+https://github.com/funilrys/PyFunceble.git@dev#egg=PyFunceble
```

* * *

# First steps

## Stable version

### After `0.60.84-beta`

After `0.60.84-beta` we do not require any directory structure. Indeed, the system build the directory structure for you!

Simply use PyFunceble and happy cleaning!

### Before `0.60.84-beta`

For this part, we admit that you are under the PyFunceble directory and have _at least_ the following `tree` output.

    .
    ├── CODE_OF_CONDUCT.md
    ├── CONTRIBUTING.md
    ├── LICENSE
    ├── PyFunceble.py
    ├── README.md
    ├── config_production.yaml
    ├── dir_structure_production.json
    ├── iana-domains-db.json
    ├── requirements.txt
    └── tool.py

    0 directories, 10 files

#### Setup configuration

First we have to copy `config_production.yaml` into `config.yaml`

```shell
$ cp config_production.yaml config.yaml
```

Then edit config.yaml for your need then let's go to the next part!

#### Note

If you do not create `config.yaml` you may get the following exception:

```python
Traceback (most recent call last):
  File "./PyFunceble.py", line 3268, in <module>
    'config.yaml').read())
  File "./PyFunceble.py", line 3095, in read
    with open(self.file, 'r', encoding="utf-8") as file:
FileNotFoundError: [Errno 2] No such file or directory: '/home/PyFunceble/config.yaml'
```

#### Test `PyFunceble` execution

A simple way to test if everything is working correctly is to try to start our new tool.

Let's test `PyFunceble`!

```shell
$ ./PyFunceble.py
```

If you do not get any output and any Exception congratulation :tada::tada: **PyFunceble** is working perfectly you can [start to use PyFunceble](https://github.com/funilrys/PyFunceble/wiki/Usage) !! :clap::clap:

If not, please fill an issue [here](https://github.com/funilrys/PyFunceble/issues/new?title=`PyFunceble`%20not%20working%20correctly).
