# startout-paths

```
 Usage: paths.py [OPTIONS] TEMPLATE NEW_REPO_NAME [NEW_REPO_OWNER]              
                                                                                
 Initialize a new Path instance from a template repository and perform all      
 automatic set up steps defined inits Starterfile                               
                                                                                
╭─ Arguments ──────────────────────────────────────────────────────────────────╮
│ *    template            TEXT              Path Template to use. This may be │
│                                            a fully-formed GitHub repo (e.g.  │
│                                            User/Repo) or part of name which  │
│                                            will be completed interactively   │
│                                            [default: None]                   │
│                                            [required]                        │
│ *    new_repo_name       TEXT              Name of new repo created from     │
│                                            Path                              │
│                                            [default: None]                   │
│                                            [required]                        │
│      new_repo_owner      [NEW_REPO_OWNER]  User or Organization that will    │
│                                            own the new repo (leave blank to  │
│                                            assign interactively)             │
╰──────────────────────────────────────────────────────────────────────────────╯
╭─ Options ────────────────────────────────────────────────────────────────────╮
│ --public                --private      Set visibility of the new repo        │
│                                        [default: public]                     │
│ --install-completion                   Install completion for the current    │
│                                        shell.                                │
│ --show-completion                      Show completion for the current       │
│                                        shell, to copy it or customize the    │
│                                        installation.                         │
│ --help                                 Show this message and exit.           │
╰──────────────────────────────────────────────────────────────────────────────╯

```