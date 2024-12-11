## API

scriptmerge can be used on the command line or as a Library.

### Command Line Exmaples

#### Output to PYZ file


#### Output to Py file

Example of setting the python path for **scriptmerge** to to the current directory and save the file into `/tmp/standalone.py`

```sh
scriptmerge compilepy scripts/blah --add-python-path . > /tmp/standalone.py
```


Example of setting the python path for **scriptmerge** to to the current directory and save the file into `/tmp/myfile.py`

```sh
scriptmerge compilepy scripts/blah --add-python-path . --output-file /tmp/myfile.py
```