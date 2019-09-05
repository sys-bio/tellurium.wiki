# Using PyPI

First, sign up for an account at pypi.org and test.pypi.org. Have one of the existing maintainers add you to the tellurium packages. Next, create the following `.pypirc` file in your home directory and substitute your own user name and password.

```
[distutils]
index-servers=
    pypi
    staging

[staging]
repository = https://test.pypi.org/legacy/
username = ...
password = ...

[pypi]
repository = https://upload.pypi.org/legacy/
username = ...
password = ...
```

# NOW USING [THIS SHEET](https://docs.google.com/spreadsheets/d/1Ys8YgSPBoMtkoLDAsRZmJqB0Rq4Wh5qL8VzYKlltHaI/edit?usp=sharing)
