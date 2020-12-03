# How to scan a wiki page

1. Install the dependencies (possibly using a virtualenv)

2. Instantiate the client (either Postgres or sqlite)
   ```python
   from credentialdigger import PgClient

   c = PgClient(dbhost='xxx.xxx.xxx.xxx', dbport=NUM, dbname='mydbname', dbuser='myusername', dbpassword='mypassword')
   ```
   or 
   ```python
   from credentialdigger import SqliteClient

   c = SqliteClient(path='/path/to/data.db')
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
                                 exclude=EXCLUDE_RULES,
                                 debug=DEBUG)
   ```
   Wiki pages are scanned in the same way that repositories are (refer to [[Scan a repository|Scan a repository]]).