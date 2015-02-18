# How to install Dispel4Py

Dispel4py has been tested with Python versions 2.6.6, 2.7.2, 2.7.5.

## Dependencies

Dependencies are:
* [networkx](https://networkx.github.io/)

## Package installation

The easiest way to install dispel4py is via pip (https://pypi.python.org/pypi/pip):

```
sudo pip install git+git://github.com/dispel4py/dispel4py.git@master
```

Alternatively clone the repository and add it to your python path:

```
git clone https://github.com/dispel4py/dispel4py.git dispel4py
sys.path.append('/path/to/dispel4py')
```

## Testing

To test the installation run the following graph:
```
python -m dispel4py.new.processor -t simple dispel4py.examples.graph_testing.pipeline_test -i 5
```
The output should look something like this:
```
Processing 5 iteration(s)
Starting simple processing.
Inputs: {'TestProducer0': [{}, {}, {}, {}, {}]}
Results: {('TestOneInOneOut5', 'output'): [1, 2, 3, 4, 5]}
```