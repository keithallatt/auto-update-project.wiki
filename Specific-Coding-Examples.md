This page will contain specific examples from the source code, with explanations as to their function.

    if main_file().endswith("java"):
        Popen(["java", main_file().replace(".java", "")], stdout=PIPE).wait()

This section handles running a project who's main file is a Java class. This process being created, for a Java class called `JavaClass.java` is equivalent to inputting `java JavaClass` in the terminal, and waiting for the process to be completed. 