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