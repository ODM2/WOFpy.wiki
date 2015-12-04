[pypi](https://pypi.python.org/pypi)
maintainers:valentinedwv

## Upload command:
> python setup.py sdist upload

## Upload Doco:
[python hosted docs](https://pythonhosted.org/an_example_pypi_project/buildanduploadsphinx.html)

> python setup.py build_sphinx

> python setup.py upload_sphinx


# Thoughts: 
Thinking adding a couple packages to enable a distribution that includes the ODM2 api as dependencies.

[pypi Test](https://wiki.python.org/moin/TestPyPI)

Added additional setup files to see if we can upload more than one
> python setup_odm2.py sdist upload -r https://testpypi.python.org/pypi