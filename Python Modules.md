# Python Modules
[Python - Modules](https://www.tutorialspoint.com/python/python_modules.htm):ttutorialspoint
>When the interpreter encounters an import statement, it imports the module if the module is present in the search path. A search path is a list of directories that the interpreter searches before importing a module.

The search paths are checked in the following order:
1. current directory
1. If the module isn't found, Python then searches each directory in the shell variable PYTHONPATH.
1. If all else fails, Python checks the default path. On UNIX, this default path is normally /usr/local/lib/python/.

[6. Modules](https://docs.python.org/3.6/tutorial/modules.html): official documentation

The search path can be manipulated from within a Python program as the variable sys.path. sys.path initialized from PYTHONPATH, i.e. it doesn't do anything to the PYTHONPATH variable.
```python
sys.path.append("????")
```

To speed up loading modules, Python caches the compiled version of each module in the __pycache__ directory under the name module.version.pyc, where the version encodes the format of the compiled file; it generally contains the Python version number.
## Packages
Suppose there are *Module1.py*, *Module2.py* in directory *Package1*. Create *__init__.py* in the same directory, with something like the following:
```python
from Module1 import func1
from Module2 import func2
```
Now, when you do `import Package1`, Package1.func1() and Package1.func2() become available.
