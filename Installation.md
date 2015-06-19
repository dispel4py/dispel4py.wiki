# How to install Dispel4Py

Dispel4py has been tested with Python 2.6.6, 2.7.2, 2.7.5, 2.7.6 and Python 3.4.3.

## Dependencies

Dependencies are:
* [networkx](https://networkx.github.io/)

## Package installation

The easiest way to install dispel4py is using the setuptools and the Python Package Index (PyPI): 

```
pip install dispel4py
```

The releases are available at https://pypi.python.org/pypi/dispel4py.
We recommend using anaconda or virtualenv for the installation.

Or install the latest source from github (requires a git client):
```
pip install git+git://github.com/dispel4py/dispel4py.git@master
```

Alternatively clone the repository and install it to your local environment:

```
git clone https://github.com/dispel4py/dispel4py.git dispel4py
cd dispel4py
python setup.py install
```

## Testing

To test the installation run the following graph:
```
dispel4py simple dispel4py.examples.graph_testing.pipeline_test -i 5
```
The output should look something like this:
```
Processing 5 iterations.
Inputs: {'TestProducer0': 5}
SimplePE: Processed 1 iteration.
Outputs: {'TestOneInOneOut5': {'output': [1, 2, 3, 4, 5]}}
```