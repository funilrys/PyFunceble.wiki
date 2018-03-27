Please note that this page doesn't apply in the case that you use **PyFunceble** inside another Python script.

# Table of content

- [Requirements](#requirements)

  - [Python 3.x](#python-3x)
  - [`colorama`](#colorama)
  - [`requests`](#requests)
  - [`PyYAML`](#pyyaml)

- [Get the script](#get-the-script)

  - [From GitHub](#from-github)

- [First steps](#first-steps)

  - [Test `PyFunceble` execution](#test-pyfunceble-execution)
  - [Setup `PyFunceble`](#setup-pyfunceble)

--------------------------------------------------------------------------------

# Requirements

Here is the list of requirements:

- Python 3.x
- `colorama`
- `requests`
- `yaml`

## Python 3.x

As we use for example `print('hello',end=' ')` which does not exist in Python 2.x and as I wanted to give a priority to Python 3, Python 3 is required.

## `colorama`

As I wanted to add some coloration, I choose `colorama` for the job as it offer a portable solution.

## `requests`

As we use `requests` when calling all [`Lookup()`](https://github.com/funilrys/PyFunceble/blob/ea9e85e04279fee761f292d85bdeca1928f22ce1/PyFunceble.py#L1078) methods, `requests` is required.

## `PyYAML`

As our configuration file is written in `.yaml`, `PyYAML` is required.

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
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── PyFunceble.py
├── README.md
├── dir_structure.json
├── iana-domains-db.json
├── output
│   ├── HTTP_Analytic
│   │   ├── ACTIVE
│   │   ├── POTENTIALLY_ACTIVE
│   │   └── POTENTIALLY_INACTIVE
│   ├── domains
│   │   ├── ACTIVE
│   │   ├── INACTIVE
│   │   └── INVALID
│   ├── hosts
│   │   ├── ACTIVE
│   │   ├── INACTIVE
│   │   └── INVALID
│   ├── logs
│   │   ├── date_format
│   │   ├── no_referer
│   │   ├── percentage
│   │   └── whois
│   └── splited
├── requirements.txt
└── tool.py

19 directories, 9 files
```

## Test `PyFunceble` execution

A simple way to test if everything is working correctly is to try to start our new tool.

Let's test `PyFunceble`!

```shell
$ ./PyFunceble.py
```

If you do not get any output and any Exception congratulation :tada::tada: **PyFunceble** is working perfectly you can [start to use PyFunceble](https://github.com/funilrys/PyFunceble/wiki/Usage) !! :clap::clap:

If not, please fill an issue [here](https://github.com/funilrys/PyFunceble/issues/new?title=`PyFunceble`%20not%20working%20correctly).
