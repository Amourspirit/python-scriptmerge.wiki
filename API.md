## API

### Introduction

scriptmerge can be used on the command line or as a Library.

When using scriptmerge as a library, you can use the `scriptmerge` module to access the `merge_pyz` and `merge_py` modules.

The entrypoint for both is the `script` function.

### script function

<details>
<summary><a id="merge-pyz-script-fn"><strong>merge_pyz.script function</strong></a></summary>

[![permalink]](#user-content-merge-pyz-script-fn)

**Arguments:**

- **path** (str): Path to entry point py file
- **add_python_modules** (List[str], optional): Extra Python modules to include.
- **add_python_paths** (List[str], optional): Extra Python paths used to search for modules.
- **python_binary** (str, optional): Path to any binary to include.
- **copy_shebang** (bool, optional): Copy Shebang. Defaults to `False`.
- **exclude_python_modules** (List[str], optional): One or more regular expressions - that match Module names to exclude as. Such as `["__init__", "greetings"]`
- **clean** (bool, optional): Specifies if the source code should be cleaned. Defaults to `False`.
- **callback** (Callable[[Any, EventArgs], None], optional): Callback function.

**Returns:** `bytes` - The output as bytes (contents to be written into `.pyz` file).

</details>

<details>
<summary><a id="merge-py-script-fn"><strong>merge_py.script function</strong></a></summary>

[![permalink]](#user-content-merge-py-script-fn)

**Arguments:**

- **path** (str): Path to entry point py file
- **add_python_modules** (List[str], optional): Extra Python modules to include.
- **add_python_paths** (List[str], optional): Extra Python paths used to search for modules.
- **python_binary** (str, optional): Path to any binary to include.
- **copy_shebang** (bool, optional): Copy Shebang. Defaults to `False`.
- **exclude_python_modules** (List[str], optional): One or more regular expressions - that match Module names to exclude as. Such as `["__init__", "greetings"]`
- **clean** (bool, optional): Specifies if the source code should be cleaned. Defaults to `False`.
- **callback** (Callable[[Any, EventArgs], None], optional): Callback function.
- **include_init_py** (bool, optional): Include ``__init__.py`` file. Defaults to False.

**Returns:** `str` - The output as a string. (contents to be written into `.py` file).

</details>

### Calback function

The callback function has the following signature:

```python
def callback(source: Any, event: EventArgs):
    pass
```

or

```python
def callback(source: Any, event: CancelEventArgs):
    pass
```
`CancelEventArgs` is a subclass of `EventArgs` and has a `cancel` attribute that can be set to `True` to cancel the operation.

#### EventArgs

```python
class EventArgs:
    def __init__(self, name: str, source: Any = None) -> None:
        self.name = name
        self.source = source
        self.event_data = None
```

#### CancelEventArgs

```python
class CancelEventArgs(EventArgs):
    def __init__(self, name=str, source: Any = None) -> None:
        super().__init__(name, source)
        self.cancel = False
        self.handled = False
```

#### Event Data for callback

The `name` attribute of `EventArgs` can be used to identify the event.
The `event_data` attribute of `EventArgs` can be used to communicate data betweeb the event and the callback function.

Example:

This example cancels the shebang from being included in the output.
Normally the shebang is included in the output but you may have a specific reason to exclude it.
In this example we could have set the shebang to a specific value but instead we cancel it.

```python
from typing import Any
import scriptmerge

def generate_my_script():
    script_path: str = "/home/user/Documents/mycode/hello"

    def cb(source: Any, args: scriptmerge.CancelEventArgs):
        if args.name == scriptmerge.CALLBACK_GENERATED_SHEBANG:
            # ev_args = cast(Dict[str, Any], args.event_data)
            # shebang: str = ev_args["shebang"]
            # assert len(shebang) > 0
            # ev_args["shebang"] = "#!/usr/bin/env python3" # or "/usr/bin/env python3
            ev_args.cancel = True # Omit the shebang

    output = scriptmerge.merge_pyz.script(
        path=script_path,
        callback=cb,
    )
    file_path = "/tmp/mymodule.pyz"
    with open(file_path, "wb") as file:
        file.write(output)
```

##### Callback Event Names

<details>
<summary><a id="generated-shebang"><code>CALLBACK_GENERATED_SHEBANG</code></a></summary>

[![permalink]](#user-content-generated-shebang)

- `scriptmerge.CALLBACK_GENERATED_SHEBANG`
  - Applies to `merge_pyz` and `merge_py`
  - Event is `CancelEventArgs`.
  - Event that is called when the shebang is generated.
  - Event `event_data` is a dictionary with the following keys:
    - `shebang` (str): The shebang string. Can be modified.
    - `path` (str): The path passed into the script function.
    - `copy` (bool): If the shebang was copied from the original script if it existed.
    - `clean` (bool): The clean value passed into the script function.

</details>

<details>
<summary><a id="generating-for-module"><code>CALLBACK_GENERATING_FOR_MODULE</code></a></summary>

[![permalink]](#user-content-generating-for-module)

- `scriptmerge.CALLBACK_GENERATING_FOR_MODULE`
  - Applies to `merge_pyz` and `merge_py`
  - Event is `CancelEventArgs`.
  - Event that is called when a module is being generated
  - Event `event_data` is a dictionary with the following keys:
    - `module` (ImportTarget): The import target of the module being generated. Can be replaced.
    - `exclude_python_modules` (Set[str]): The modules that are excluded. A new set can be applied.

</details>

<details>
<summary><a id="generating-for-file"><code>CALLBACK_GENERATING_FOR_FILE</code></a></summary>

[![permalink]](#user-content-generating-for-file)

- `scriptmerge.CALLBACK_GENERATING_FOR_FILE`
  - Applies to `merge_pyz` and `merge_py`
  - Event is `CancelEventArgs`.
  - Event that is called when a file is being generated
  - Event `event_data` is a dictionary with the following keys:
    - `path` (str): The path of the file being generated. Can be modified.
    - `add_python_modules` (Set[str]): The modules included in the generation. A new set can be applied.
    - `exclude_python_modules` (Set[str]): The modules that are excluded. A new set can be applied.

</details>

<details>
<summary><a id="generated-python-paths"><code>CALLBACK_GENERATED_PYTHON_PATHS</code></a></summary>

[![permalink]](#user-content-generated-python-paths)

- `scriptmerge.CALLBACK_GENERATED_PYTHON_PATHS`
  - Applies to `merge_pyz` and `merge_py`
  - Event is `EventArgs`.
  - Event that is called when getting the python paths for the script.
  - Event `event_data` is a dictionary with the following keys:
    - `python_paths` (List[str]): These paths are used to search for modules during the build. Paths that are passed into the script function **add_python_paths** arg are included in this event. Can be modified.
    - `path` (str): The path passed into the script function.
    - `copy` (bool): If the shebang was copied from the original script if it existed.
    - `clean` (bool): The clean value passed into the script function.

</details>

<details>
<summary><a id="generating-init-py-file"><code>CALLBACK_GENERATING_INIT_PY_FILE</code></a></summary>

[![permalink]](#user-content-generating-init-py-file)

- `scriptmerge.CALLBACK_GENERATING_INIT_PY_FILE`
  - Applies to `merge_py` and `merge_pyz`.
  - Event is `EventArgs`.
  - Event that is called when generating the `__init__.py` file.
  - Event `event_data` is a dictionary with the following keys:
    - `contents` (str): The contents of the `__init__.py` file. Can be modified.
    - `clean` (bool): The clean value passed into the script function.

</details>

<details>
<summary><a id="generating-prelude"><code>CALLBACK_GENERATING_PRELUDE</code></a></summary>

[![permalink]](#user-content-generating-prelude)

- `scriptmerge.CALLBACK_GENERATING_PRELUDE`
  - Applies to `merge_py`.
  - Event is `CancelEventArgs`.
  - Event that is called when generating the prelude file.
  - Event `event_data` is a dictionary with the following keys:
    - `prelude` (str): The contents of the prelude file. Can be modified. See [Prelude file](prelude)
    - `path` (str): The path passed into the script function.
    - `copy` (bool): If the shebang was copied from the original script if it existed.
    - `clean` (bool): The clean value passed into the script function.

</details>

<details>
<summary><a id="generating-main-py-file"><code>CALLBACK_GENERATING_MAIN_PY_FILE</code></a></summary>

[![permalink]](#user-content-generating-main-py-file)

- `scriptmerge.CALLBACK_GENERATING_MAIN_PY_FILE`
  - Applies to `merge_pyz`.
  - Event is `EventArgs`.
  - Event that is called when generating the `__main__.py` file.
  - Event `event_data` is a dictionary with the following keys:
    - `dir` (str): The directory the `__main__.py` file is created in. This is a temp dir.
    - `path` (str): The path of the file being generated.
    - `clean` (bool): The clean value passed into the script function.

</details>

<details>
<summary><a id="generating-main-py-file-content"><code>CALLBACK_GENERATED_MAIN_PY_FILE_CONTENT</code></a></summary>

[![permalink]](#user-content-generating-main-py-file-content)

- `scriptmerge.CALLBACK_GENERATED_MAIN_PY_FILE_CONTENT`
  - Applies to `merge_pyz`.
  - Event is `EventArgs`.
  - Event that is called after the `__main__.py` file has been created.
  - Event `event_data` is a dictionary with the following keys:
    - `contents` (str): The contents of the `__main__.py` file. Can be modified.
    - `path` (str): The path of the file being generated.
    - `clean` (bool): The clean value passed into the script function.

</details>


### Command Line Examples

See [Command](Command)

[permalink]: https://user-images.githubusercontent.com/4193389/271795513-7155e6fa-e5aa-46c5-8023-77fbf80a3e4b.svg