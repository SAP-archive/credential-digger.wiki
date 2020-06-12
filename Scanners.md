Scanners must be inserted in the `credentialdigger/scanners` folder. Every scanner must extend the `BaseScanner` class, i.e., it has to be initialized with the rules to be used, and it has to override the `scan` method.

The project comes with a [git scanner](https://github.com/SAP/credential-digger/blob/master/credentialdigger/scanners/git_scanner.py) based on [Intel's Hyperscan](https://www.hyperscan.io/).


## Git Scanner

The git scanner clones a repository and analyzes it commit by commit. All the branches are considered.
In particular, the `GitScanner` browses the history of the commits, and calculates the diff for each of them.
In order to improve performance, it only considers newly added lines of modified files, i.e., it ignores lines of code deleted, and it ignores files if they have just been renamed or deleted. Moreover, it ignores binary files.

The scanner considers each commit only once. Indeed, commits can be replicated among the branches (e.g., in case of merge), and scanning them multiple times would be a waste of computational power and time.

Each diff is scanned with a set of regexes (defined by the user) using Hyperscan.