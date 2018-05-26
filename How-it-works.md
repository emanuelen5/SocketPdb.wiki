# Under the hood
## [bdb](https://github.com/python/cpython/blob/3.3/Lib/bdb.py)
Contains the actual debugging functionality

## [pdb](https://github.com/python/cpython/blob/3.6/Lib/pdb.py)
Contains a combination of bdb and a command line utility. By redirecting the input/output to the socket, we can get all the same functionality as if using the local command line.

## `sys.settrace(...)`
Is used for registering callbacks that should be run on any function return/call