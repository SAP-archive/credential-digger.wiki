# How to scan a wiki page

1. Install the dependencies (possibly using a virtualenv)

2. Instantiate the client
   ```python
   from sccsclient.cli import Client
   c = Client(host='xxx.xxx.xxx.xxx', port=NUM, dbname='mydbname', user='myusername', password='mypassword')
   ```

3. [OPTIONAL] Add the repository
   ```python
   c.add_repo(url='https://github.com/user/repo')
   ```

4. Launch the scan of the wiki pages of a repository
   ```python
   new_discoveries = c.scan_wiki(repo_url=REPO_URL,
                                 category=CATEGORY,
                                 scanner=SCANNER,
                                 models=MODELS,
                                 exclude=NO_RULES,
                                 visualize=VERBOSE)
   ```
   Wiki pages are scanned in the same way that repositories are (refer to [[Scan a repository|Scan a repository]]).