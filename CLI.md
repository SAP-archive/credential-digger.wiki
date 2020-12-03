Credentialdigger offers some base functionalities with a command line interface.
Obviously, you need to install the `credentialdigger` package first. You can refer to the `README.md` for this.

## Download
Download and link a machine learning model.
Refer to [[Machine Learning Models|Machine Learning Models]] for the complete explanation of how machine learning models work.

```bash
python -m credentialdigger download model_name
```


## Scan

Launch a scan on-the-fly.
You can either use a Postgres database (in this case you have to export environment variables with its referents) or sqlite (add it as argument).

### Requirements

- The package has to be already installed (refer to the `README.md` for the instructions)
- The environment variables have to be exported in order to use the Postgres client (Reference : `.env.sample`)
- You can export the variables, if not done already, with the following bash commands:

```bash
set -a
. ./.env
set +a
```

### Usage

#### Arguments

The scan command enables us to scan a git repo directly via the command line. It also is customizable, and takes multiple arguments:

```
  repo_url              <Required> The URL of the git repository to be
                        scanned.
  -h, --help            show this help message and exit
  --category CATEGORY   <Optional> If specified, scan the repo using all the
                        rules of this category, otherwise use all the rules in
                        the db
  --models MODELS [MODELS ...]
                        <Optional> A list of models for the ML false positives
                        detection. Cannot accept empty lists.
  --exclude EXCLUDE [EXCLUDE ...]
                        <Optional> A list of rules to exclude
  --force               <Optional> Force a complete re-scan of the repository.
                        Without it, in case the repository has already been 
                        scanned, we would consider only the new commits
  --debug               <Optional> Flag used to decide whether to visualize
                        the progressbars during the scan (e.g., during the
                        insertion of the detections in the db)
  --generate_snippet_extractor
                        <Optional> Generate the extractor model to be used in
                        the SnippetModel. The extractor is generated using the
                        ExtractorGenerator. If `False`, use the pre-trained
                        extractor model
  --sqlite DB_PATH      <Optional> If specified, use the sqlite client and
                        the db passed as argument
```

### Examples

#### sqlite database

```bash
python -m credentialdigger scan https://github.com/user/repo --sqlite /path/to/data.db
```

#### debug mode

```bash
python -m credentialdigger scan https://github.com/user/repo --debug
```

#### Specifying models

```bash
python -m credentialdigger scan https://github.com/user/repo/ --models SnippetModel PathModel --debug
```

### Extras

The scan command also returns an exit status that is equal to the number of discoveries it has made during the scan.
Here are two samples on how we can make use of the exit status.

#### Bash script

```bash
python -m credentialdigger scan https://github.com/user/repo
# $? = exit status
if [ $? -gt 0 ]; then
    echo "This repo contains leaks"
else
    echo "This repo contains no leaks"
fi
```

#### Java program

```java
public class credentialdigger{
    public static void main(String[] args) {
        String command = "python -m credentialdigger scan https://github.com/user/repo";
        try {
            Process p = Runtime.getRuntime().exec(command);
            p.waitFor();
            int numberOfDiscoveries = p.exitValue();
            if(numberOfDiscoveries>0){
                System.out.println("This repo contains leaks.");
            }
            else{
                System.out.println("This repo contains no leaks.");
            }
        } catch (Exception e) {
            //IGNORE
        }
    }
}
```


## Add rules

Add scanning rules on-the-fly. You can either use a Postgres database (in this case you have to export environment variables with its referents) or sqlite (add it as argument), same as for the `scan` operation.

### Usage

The `add_rules` module adds scanning rules from a file to the database.
This module supports both Sqlite & Postgres databases.

#### Arguments

```bash
  path_to_rules       <Required> The path of the file that contains the rules.
  
  --sqlite DB_PATH    <Optional> If specified, use the sqlite client and
                      the db passed as argument (otherwise use postgres)
```

### Examples 

#### base

```bash
python -m add_rules /path/to/rules.yml
```

#### sqlite database

```bash
python -m add_rules /path/to/rules.yml --sqlite /path/to/data.db
```