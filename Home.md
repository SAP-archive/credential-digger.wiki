Welcome to the Credential Digger wiki! Here is an index of the wiki.

## Usage

The project supports several major scanning features accessible through three different user interfaces.

### Setting up
- Installation instructions can be found in the [Readme](https://github.com/SAP/credential-digger)
- [Preparation for the regex scanner's rules](https://github.com/SAP/credential-digger/wiki/Rules)
- [Deploy over HTTPS (Optional)](https://github.com/SAP/credential-digger/wiki/HTTPS-Support)
- [How to update Credential Digger](https://github.com/SAP/credential-digger/wiki/How-to-update-Credential-Digger)
- [How to install on MacOS ARM](https://github.com/SAP/credential-digger/wiki/MacOS-ARM-Installation)

### User interfaces
- The package can be used **programmatically** through the [Python library](https://github.com/SAP/credential-digger#python-library-usage)
- The **CLI** is available through the [pip installation](https://github.com/SAP/credential-digger#how-to-run) or [source installation](https://github.com/SAP/credential-digger#build-from-source)
- The **web UI** can be accessed through the [Docker installation](https://github.com/SAP/credential-digger#docker-container) of Credential Digger
   - [Setup Login System for the UI](https://github.com/SAP/credential-digger/wiki/Setup-UI-Login-System)
- The [**pre-commit hook**](https://github.com/SAP/credential-digger/wiki/pre-commit-hook) based on Credential Digger can be installed to prevent hardcoded secrets in source code

### Features
- [Scan an online repository](https://github.com/SAP/credential-digger/wiki/Scan-a-repository)
- [Scan a local repository](https://github.com/SAP/credential-digger/wiki/Scan-a-repository) (with the `--local` option)
- [Scan the snapshot of a repository](https://github.com/SAP/credential-digger/wiki/Scan-a-repository#scan-the-snapshot-of-a-repository)
- [Scan all repositories belonging to a user](https://github.com/SAP/credential-digger/wiki/Scan-a-repository#scan-users-repositories)
- [Scan GitHub wikis](https://github.com/SAP/credential-digger/wiki/Scan-wiki-pages)
- [Scan local files and directories](https://github.com/SAP/credential-digger/wiki/Scan-local-files-and-directories)

## Architecture
The following pages detail the architecture of the software.
- [General architecture](https://github.com/SAP/credential-digger/wiki/Architecture)
- [Available states](https://github.com/SAP/credential-digger/wiki/States)
- [Available scanners](https://github.com/SAP/credential-digger/wiki/Scanners)
- Machine Learning models:
    - [General architecture](https://github.com/SAP/credential-digger/wiki/Machine-Learning-Models)
    - [Template for the models](https://github.com/SAP/credential-digger/wiki/Template-for-ML-models)
- [Similarity Model](https://github.com/SAP/credential-digger/wiki/Similarity-Model)
- [Testing](https://github.com/SAP/credential-digger/wiki/Testing)


