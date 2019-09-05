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

## Uploading to test.pypi.org

Before releasing the final version of your software, you can upload it to the PyPI testing site to verify that it works on different computers. To do this, first install `twine`:

```bash
/path/to/python -m pip install twine
```

Then, run the following command for each of your `.whl` files:

```bash
/path/to/python -m twine upload --repository staging /path/to/.whl
```

If this command is successful, your package should show up when you browse test.pypi.org. Finally, to install your test.pypi.org package:

```bash
/path/to/python  -m pip install --index-url https://test.pypi.org/simple --extra-index-url https://pypi.org/simple package==<version>
```

# NOW USING [THIS SHEET](https://docs.google.com/spreadsheets/d/1Ys8YgSPBoMtkoLDAsRZmJqB0Rq4Wh5qL8VzYKlltHaI/edit?usp=sharing)
