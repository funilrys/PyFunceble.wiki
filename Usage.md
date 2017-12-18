# Table of Content

- [From a Python script or module](#from-a-python-script-or-module)

  - [Version requirement](#version-requirement)
  - [`import` recommendation](#import-recommendation)
  - [Basic example](#basic-example)
  - [Loop example](#loop-example)

# From a Python script or module

Before continuing reading this part, You should know that I consider that you can speak in Python. If it's not the case, well, it's the time to [learn Python](http://www.learnpython.org/) :wink:

As **PyFunceble** is written in Python, it can be easily imported and used inside a script.

This part will represent a basic example of usage.

## Version requirement

I'm sorry for all Python 2.x fan but PyFunceble works **exclusively under Python 3**.

## `import` recommendation

I recommend that you simply copy `PyFunceble.py` and `tool.py` (only if you want/need to update) into your current script or project location.

## Basic example

```python
"""
This is a basic example which print one of the official output of PyFunceble.

Note:
- Official output: ACTIVE, INACTIVE, INVALID
- You should always use PyFunceble().test() as it's the method which is specially
    suited for `__name__ != '__main__'` usage.
"""
from PyFunceble import PyFunceble

print(PyFunceble(domain='google.com').test())
```

## Loop example

This part is unnecessary but I wanted to document it :smile:

```python
"""
This is a loop example which test a list of domain and process some action
    according to one of the official output of PyFunceble.

Note:
- Official output: ACTIVE, INACTIVE, INVALID
- You should always use PyFunceble().test() as it's the method which is specially
    suited for `__name__ != '__main__'` usage.
"""
from PyFunceble import PyFunceble

DOMAINS = [
    'twitter.com',
    'google.com',
    'github.com',
    'github.comcomcom',
    'funilrys.co']


def domain_status(domain_or_ip):
    """
    Check the status of the given domain name or IP.

    :param domain_or_ip: A string, the domain or IPv4 address to test.
    """
    return PyFunceble(domain_or_ip).test()


for domain in DOMAINS:
    print('%s is %s' % (domain, domain_status(domain)))
```
