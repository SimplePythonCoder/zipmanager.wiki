# Welcome to the zipmanager wiki!

zip creation and management shouldn't be that hard and that's why this package exists.

# Installation
```
pip install zipmanager
```

# Getting started
Create your first ZipFolder object:
```python
from zipmanager import ZipFolder

z = ZipFolder({})
```
there are a few ways to create a ZipFolder object but here we will look at the simplest one:
```python
from zipmanager import ZipFolder

z = ZipFolder({'file_name.file_extension': b'file_data'})
```
file_data should be bytes, but zipmanager has a list of [supported extensions](https://github.com/SimplePythonCoder/zipmanager/wiki/Supported-extensions) for simpler use.\
for example:
```python
z = ZipFolder({'file_name.txt': 'file_data'})
```
this will always return an str type of the data.

# Get to know the syntax

- In zipmanager some function have a singular and a plural form, like [delete_file](https://github.com/SimplePythonCoder/zipmanager/wiki/Functions#4-delete_fileself-file_name) and [delete_files](https://github.com/SimplePythonCoder/zipmanager/wiki/Functions#5-delete_filesself-file_names) so you can target a specific data point.

- ZipFolder creation supports both full and relative path:
    ```python
    z = ZipFolder({'file_name.txt': 'C:/file_data'})
    # or
    z = ZipFolder({'file_name.txt': './file_data'})
    ```
    as well as 
    ```python 
    z = ZipFolder('zip_path') 
    ```
- format is supported for size, file number and more (more about formats [here](https://github.com/SimplePythonCoder/zipmanager/wiki/Format))

# Support in the future
zipmanager will continue to add support for more extensions, fixes and improvements for simpler and easier usage.\
We hope you continue to enjoy zipmanager and all of it's features!