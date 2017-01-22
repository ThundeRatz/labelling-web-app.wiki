To install the dependencies to run programs in the scripts directory:

1. We will use a Python virtual environment, installing packages to a local directory instead of system-wide. This allows greater control of the used versions and avoids polluting the system packages.
2. At the root directory of the repository: `python3 -m venv venv` will create a folder named `venv` and a virtual environment in it.
3. `source venv/bin/activate` will set python environment variables pointing to the virtual environment.
4. `pip install -U .` will install the package at the current directory (the `labelling_web_app` package) and all of its dependencies.
5. `cd labelling_web_app/scripts` and run whichever scripts you want.

Quick snippet:
```bash
python3 -m venv venv
source venv/bin/activate
pip install -U .
```

Next usages: Just enter the virtual environment (`source venv/bin/activate`) and you're good to go!