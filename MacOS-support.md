# How to install Credential Digger on MacOS
> tested on macOS Big Sur 11.2 with python3.9

For MacOS systems, `credentialdigger` cannot be installed directly from pypi because that module is not compatible. Nevertheless, it still can be installed following this procedure.

Install hyperscan from brew:

```
brew install hyperscan
```

At the time of writing, current hyperscan stable version for MacOS is different from Ubuntu's one, so we need to introduce some changes into the code.

Clone credential-digger project from GitHub. Change the version of hyperscan dependency in `requirements.txt` to v0.2.0 (i.e., the one that works with this setting):

```
hyperscan==0.2.0
```

Update [the function call responsible for the scan in the GitScanner](https://github.com/SAP/credential-digger/blob/main/credentialdigger/scanners/git_scanner.py#L316) in order to work with bytes instead of strings, from

```
self.stream.scan(row,
```

to

```
self.stream.scan(row.encode('utf-8'),
```

and do the same with the [corresponding function in the FileScanner](https://github.com/SAP/credential-digger/blob/main/credentialdigger/scanners/file_scanner.py#L143).

Indeed, this hyperscan version is not retro-compatible.

Install `credentialdigger` from source

```
pip3 install -r requirements.txt
python3 setup.py install
```

