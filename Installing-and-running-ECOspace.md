## Installing

You will need Python 3.7 or later to install the package and its dependencies.

It is recommended that you install everything in a virtual environment, using:

### Linux

```shell
$ python -m venv venv
$ . venv/bin/activate
(venv) $ pip install --editable .
```

```shell
(venv) $ export FLASK_APP=ecospace
(venv) $ export FLASK_ENV=development
```

```shell
(venv) $ flask db upgrade
```

### Windows

```shell
python -m venv venv
.\venv\Scripts\activate.bat
(venv) pip install --editable .
```

```shell
(venv) set FLASK_APP=ecospace
(venv) set FLASK_ENV=development
```

```shell
(venv) flask db upgrade
```

If all goes well, you can move on to [the next section](#Running).

## Running

### Linux

```shell
(venv) $ export FLASK_APP=ecospace
(venv) $ export FLASK_ENV=development
(venv) $ flask run
```

### Windows

```shell
(venv) set FLASK_APP=ecospace
(venv) set FLASK_ENV=development
(venv) flask run
```
