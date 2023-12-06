# PyArmor

Obfuscating a project.
There are two types of projects :
1. entrypoint is through a python file
    - Here the imports can be relative
    - sample directory structure
    ```txt
    outside_project
    - project_name(root)
      - __init__.py
      - __main__.py
      - a.py
      - b.py
    ```
    ```shell
    (venv).../outside_project/$ python3 -m project_name
    ```
        
2. entrypoint id __main__.py which is run as module.
    - Here the import needs to be absolute
    - sample directory structure
    ```txt
    outside_project
    - project_name(root)
      - __init__.py
      - server.py
      - a.py
      - b.py
    ```
    ```shell
    (venv).../outside_project/project_name/$ python3 -m project_name
    ```

[Method](https://pyarmor.readthedocs.io/en/stable/tutorial/obfuscation.html#copying-package-data-files)

[Method](https://pyarmor.readthedocs.io/en/latest/tutorial/getting-started.html#content)