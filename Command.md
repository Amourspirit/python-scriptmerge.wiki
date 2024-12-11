## Command Line Usage

### Flags

#### Common Flags

Optional arguments:

  - `-h`, `--help` show this help message and exit
  - `-a`, `--add-python-module` Add python modules to the output
  - `-e`, `--exclude-python-module` Exclude python modules from the output
  - `-p` , `--add-python-path` Add python paths to the output
  - `-b`, `--python-binary` Include a specific python binary in the output
  - `-o` , `--output-file` Output file
  - `-s`, `--copy-shebang` Copy the shebang from the original script
  - `-c`, `--clean` Remove docstring and comments from the script
  - `-x`, `--make-executable` Make the output file executable. **Not** a option for Windows.

#### compilepy Flags

Common Flags plus the following args.

Optional arguments:

- `-i`, `--init-py` Include `__init__.py` file in the output.

#### compile_original Flags

Common Flags plus the following args.

Optional arguments:

- `-z`, `--pyz-out` Output as a binary pyz file



### Command Line Exmaples

#### Output to PYZ file

You can also point scriptmerge towards a Python binary that it should use
, for instance the Python binary inside a virtualenv:

```sh
scriptmerge compilepyz scripts/blah --python-binary _virtualenv/bin/python --output-file /tmp/blah-standalone.pyz
```

#### Output to Py file

Example of setting the python path for **scriptmerge** to to the current directory and save the file into `/tmp/standalone.py`

```sh
scriptmerge compilepy scripts/blah --add-python-path . > /tmp/standalone.py
```


Example of setting the python path for **scriptmerge** to to the current directory and save the file into `/tmp/myfile.py`

```sh
scriptmerge compilepy scripts/blah --add-python-path . --output-file /tmp/myfile.py
```