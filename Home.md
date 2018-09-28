Welcome to the Auto Update Project wiki!

This project exists as a Python 3.* script using a JSON file to control which repositories are downloaded and where code will be stored locally.

This project started off as the necessity for auto updating code became more relevant in my projects. I often need to distribute my code to multiple computers to test my code, and redistributing this code many many times becomes time consuming, tedious, and aggravating. With auto updating code, an initial distribution is all that is required, the code will update itself, and run with the newest updates.

## Python Script

The Python 3.* script is designed to update the `properties.json` file as well as pull updates from the global/online git repository. The script then proceeds to compile any code that was pulled and runs the downloaded project.

## JSON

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
        "main file": "java_class.java",
        "project languages": [
            "Java"
        ]
    }

This interface relies on a JSON file to define key pieces of information, rather than relying on passively finding them, hard coding, or using the system arguments / parameter values. This file must exists in every implementation of this project, and must define all the following fields.

This file contains multiple pieces of key information:
* `global code repository` refers to the online git repository that is to be downloaded and run as the main project.
* `language extensions` refers to the different languages that may be used in the project with the appropriate source code extensions.
* `last update commit` refers to the last commit id from the git repository during the last pull request.
* `local code repository` refers to the location of the local copy of the git repository.
* `main file` refers to the source file containing the main method / initializing code.
* `project languages` refers to the languages used in the project. This sometimes but rarely differs from the list of languages in `language extensions`. 