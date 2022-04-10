Files that are meant to be run from the command line such as `main.py` and `create_metadb.py` have a [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)) as the first line of the file
```
#!/usr/bin/env python2.7
```
In the shebang we specify the use python version 2.7 so that we are sure the correct version of python is used to run the script. Once the file is also made executable with the command
```sh
chmod +x file_name.py
```
the file can be executed on unix systems with
```sh
./file_name.py
```