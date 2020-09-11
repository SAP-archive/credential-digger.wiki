Credential Digger finds credentials hardcoded in a repository.
The tool is composed of:
- Database
- Python client
- User interface

### Database

The database is structured in the following way (arrows point to foreign keys).
Both Postgres and Sqlite are supported.

<img src="https://raw.githubusercontent.com/SAP/credential-digger/master/github_assets/database.png" width="500" />


### Project structure

The project includes 3 components: a db (`sql` folder), a client (`credentialdigger` folder), and a user interface (`ui` folder).

##### `sql`
`create_table.sql` defines the db schema.
In case of Postgres, this script is launched to initialise the db. In case of sqlite, the tables are set when the client is instantiated.

Note that, given the `file_name` and `commit_hash` of a discovery, both the commit and the file can be accessible at addresses:
```bash
REPO_URL/commit/COMMIT_HASH
REPO_URL/blob/COMMIT_HASH/file_name
```
##### `credentialdigger`
This client can be used to easily interact with the db. It offers a scanner for git repositories, based on [Hyperscan](https://www.hyperscan.io/) (others can be implemented). 
Please note that the database must be up and running when using Postgres, while it is created on-the-fly when using Sqlite (if not already created).

##### `ui`
The user interface can be used to easily perform scans and flag the discoveries.
