Please note that this page doesn't apply in the case that you use **PyFunceble** inside another Python script.

# Table of content

- [Requirements](#requirements)

  - [Python 3.x](#python-3x)
  - [`argparse`](#argparse)
  - [`colorama`](#colorama)
  - [`json`](#json)
  - [`os`](#os)
  - [`re`](#re)
  - [`requests`](#requests)
  - [`socket`](#socket)
  - [`subprocess`](#subprocess)
  - [`sys`](#sys)
  - [`time`](#time)

- [Get the script](#get-the-script)

  - [From GitHub](#from-github)

- [First steps](#first-steps)

  - [Test `PyFunceble` execution](#test-pyfunceble-execution)
  - [Setup `PyFunceble`](#setup-pyfunceble)

--------------------------------------------------------------------------------

# Requirements

Here is the list of requirements:

- Python 3.x
- `argparse`
- `colorama`
- `json`
- `os`
- `re`
- `requests`
- `socket`
- `subprocess`
- `sys`
- `time`

## Python 3.x

As we use for example `print('hello',end=' ')` which does not exist in Python 2.x and as I wanted to give a priority to Python 3, Python 3 is required.

## `argparse`

As we need to get arguments from the command line, I choose to use `argparse` to [get them](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L2147).

## `colorama`

As I wanted to add some coloration, I choose `colorama` for the job as it offer a portable solution.

## `json`

As we return data into a [JSON format](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L1974), `json` is required.

## `os`

Well this one should be there by default but as we explicitly import it, it's in this list.

## `re`

As regex is used to [extract](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L1842) and or [format](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L1737) the expiration date, `re` is required.

## `requests`

As we use `requests` when calling all [`Lookup()`](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L1078) methods, `requests` is required.

## `socket`

As we use `socket` when calling [`Lookup()`](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L1078) methods, `socket` is required.

## `subprocess`

As we have can [call system command line tool](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L1921) like `git` if needed, `subprocess` is required.

## `sys`

Well this one should be there by default but as we explicitly import it, it's in this list.

## `time`

Well this one should be there by default but as we explicitly import it, it's in this list.

--------------------------------------------------------------------------------

# Get the script

## From GitHub

Execute the following and go the next part

```shell
$ git clone https://github.com/funilrys/PyFunceble.git && cd PyFunceble && git checkout dev
```

--------------------------------------------------------------------------------

# First steps

For this part, we admit that you are under the PyFunceble directory and have _at least_ the following `tree` output.

```
.
├── dir_structure.json
├── iana-domains-db.json
├── LICENSE
├── output
│   ├── domains
│   │   ├── ACTIVE
│   │   ├── INACTIVE
│   │   └── INVALID
│   ├── hosts
│   │   ├── ACTIVE
│   │   ├── INACTIVE
│   │   └── INVALID
│   ├── HTTP_Analytic
│   │   ├── ACTIVE
│   │   ├── POTENTIALLY_ACTIVE
│   │   └── POTENTIALLY_INACTIVE
│   ├── logs
│   │   ├── date_format
│   │   ├── no_referer
│   │   ├── percentage
│   │   └── whois
│   └── splited
├── PyFunceble.py
└── tool.py

19 directories, 5 files
```

## Test `PyFunceble` execution

A simple way to test if everything is working correctly is to try to start our new tool.

Let's test `PyFunceble`!

```shell
$ ./PyFunceble.py
Please run the installation script first.
You can run it with: /home/funilrys/Repository/PyFunceble/tool.py -i
```

If you get a similar output, congratulation :tada::tada: **PyFunceble** is working perfectly you can continue to the [next part](#setup-pyfunceble)!! :clap::clap:

If not, please fill an issue [here](https://github.com/funilrys/PyFunceble/issues/new?title=`PyFunceble`%20not%20working%20correctly) or try to continue in order to try to locate where the problem is.

## Setup `PyFunceble`

In order to simplify operations, `PyFunceble.py` comes with `tool.py` an awesome script that helps a lot!!

To start the setup of `PyFunceble.py` execute the following.

```shell
$ ./tool.py -i
Script exist ✔
Script readable ✔
Script executable ✔


argparse installed  ✔
colorama installed  ✔
os installed  ✔
re installed  ✔
requests installed  ✔
socket installed  ✔
sys installed  ✔
time installed  ✔


Installation of working directory ✔
Creation of non existant files and directories ✔


The installation was successfully completed!
You can now use the script with './PyFunceble.py [-OPTIONS]' or learn how to use it with './PyFunceble.py --help'
```

If you get the same output, congratulation :tada::tada: **PyFunceble** is now ready to be used!! :clap::clap:

If not, please fill an issue [here](https://github.com/funilrys/PyFunceble/issues/new?title=`tool.py`%20not%20working%20correctly).
