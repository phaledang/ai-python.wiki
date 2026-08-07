## Init virtual environment

## Create the virtual environment

1. `cd api`
2. `python3 -m venv .venv`

## Activate the virtual environment

1. `cd api`
2. `source .venv/bin/activate`

## Install dependencies

1. `cd api`
2. `source .venv/bin/activate`
3. `python -m pip install --upgrade pip`
4. `pip install -r requirements.dev.txt`

## Run the API locally

1. `cd api`
2. `source .venv/bin/activate`
3. `uvicorn main:app --host 0.0.0.0 --port 8000 --reload`

## To activate this environment, use

```bash
source api/.venv/bin/activate
```

## To deactivate an active environment, use

```bash
deactivate
```

## Issues

### Command `python` not found

Use `python3` when creating the environment:

```bash
python3 -m venv .venv
```

If you want `python` to point to Python 3 on Ubuntu:

```bash
sudo apt-get install python-is-python3
```

### Missing module errors when running tests

Run tests from the `api` folder and keep `PYTHONPATH=$(pwd)` on the same line:

```bash
cd api
source .venv/bin/activate
PYTHONPATH=$(pwd) pytest ./tests
```

### Debug python app using the environment

* Select a Python file, then select the interpreter
* Select the `api/.venv` environment
* Click Run and Debug on the left
* Click Start Debug

![debug python app](debugpython.png)