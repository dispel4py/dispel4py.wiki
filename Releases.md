Releases of dispel4py are available from the Python Package Index at https://pypi.python.org/pypi/dispel4py/.

## Release history

### 1.2
Release: https://pypi.python.org/pypi/dispel4py/1.2

* Compatible with Python 3
* Dockerfile for automated build repository on Docker Hub

### 1.1

* Core package
  - added producer PE base class
* Mappings:
  - prototype of Spark mapping
* Test suite:
  - more tests for simple mapping
* Python syntax and style checking in continuous integration

### 1.0

Initial release. https://pypi.python.org/pypi/dispel4py/1.0 (3 March 2015)
* Core package
  - workflow graph definition `dispel4py.workflow_graph`
  - super class for processing elements `dispel4py.core`
  - utilities `dispel4py.base`
  - mappings `dispel4py.new.processor`
  - example graphs
* Mappings:
  - sequential (simple) `dispel4py.new.simple_process`
  - multiprocessing `dispel4py.new.multi_process`
  - MPI `dispel4py.new.mpi_process`
  - Storm
* Test suite
  - sequential mapping `dispel4py.test.simple_process_test`
* Release packaging `setup.py`
* Continuous integration `.travis.yml`
