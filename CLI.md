Credentialdigger offers some base functionalities with a command line interface.
Obviously, you need to install the `credentialdigger` package first. You can refer to the `README.md` for .

## Download
Download and link a machine learning model.
Refer to [[Machine Learning Models|Machine Learning Models]] for the complete explanation of how machine learning models work.

```bash
python -m credentialdigger download model_name
```

## Add rules

## Scan

Launch a scan on-the-fly.
You can either use a Postgres database (in this case you have to export environment variables with its referents) or sqlite (add it as argument).

```bash
python -m credentialdigger scan https://github.com/user/repo --debug
```

