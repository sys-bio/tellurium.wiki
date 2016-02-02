
## code style
* every class is a subclass of object i.e. `class MyClass(object)`
* code has to be **python 3** conform
* Use camelCase for all variables and classes
* Classes should start with a large letter

## documentation
* use doc strings for documenting (see ... for information)

## deprecated methods
To mark things as deprecated raise a DeprecationWarning and mention when it will be removed.
```
def sedml_to_python(inputstring):
    import warnings
    warnings.warn('Use sedmlToPython instead, will be removed in v1.4',
                  DeprecationWarning, stacklevel=2)
    return sedmlToPython(inputstring)
```