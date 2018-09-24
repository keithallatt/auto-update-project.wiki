Welcome to the Auto Update Project wiki!

This project started off as a Python 3.* script using a JSON file to control which repositories are downloaded and where code will be stored locally.

For example, in the example project, using the repository located at 'https://github.com/keithallatt/repo', there is a JSON file:


    {
        "global code repository": "https://github.com/keithallatt/repo.git",
        "language extensions": {
            "Java": [
                ".java"
            ],
            "Python": [
                ".py"
            ]
        },
        "last update commit": "bbdadc6e9a9d7c8823d883a106782c117d585658\n",
        "local code repository": "./repo",
        "main file": "Slash.java",
        "project languages": [
            "Java"
        ]
    }

This file contains multiple pieces of key information:
* `global code repository` refers to the online git repository that is to be downloaded and run as the main project.
* `language extensions` refers to the different languages that may be used in the project with the appropriate source code extensions.
* `last update commit` refers to the last commit id from the git repository during the last pull request.
* `local code repository` refers to the location of the local copy of the git repository.
* `main file` refers to the source file containing the main method / initializing code.
* `project languages` refers to the languages used in the project. This sometimes but rarely differs from the list of languages in `language extensions`. 
