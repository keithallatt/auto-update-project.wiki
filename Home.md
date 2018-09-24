Welcome to the Auto Update Project wiki!

This project started off as a Python 3.* script using a JSON file to control which repositories are downloaded and where code will be stored locally.

For example, in the example project, using the repository located at 'https://github.com/keithallatt/repo', there is a JSON file:

`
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
        "last update commit": "",
        "local code repository": "./repo",
        "main file": "Slash.java",
        "project languages": [
            "Java"
        ]
    }
`