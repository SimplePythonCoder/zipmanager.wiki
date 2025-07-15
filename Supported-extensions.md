# List of supported extensions for ZipFolder files
Here will be listed all the file extensions that are currently supported and how they are represented in the ZipFolder object

## txt, py, html, java
supported as plain str type:
```python
z = ZipFolder({"name.txt": "some text here"})
print(type(z['name.txt']))
# prints <class 'str'>
```

## json
supported as a dict:
```python
z = ZipFolder({"name.json": '{"some data: "other data"}'})
print(type(z['name.json']))
# prints <class 'dict'>
```

## zip
supported as a nested ZipFolder object:
```python
z = ZipFolder({"name.zip": b"zip_data"})
print(type(z['name.zip']))
# prints <class 'zipmanager.main.ZipFolder'>
```
can be used like any other ZipFolder object.\
note that any changes to the file are not saved unless you assign the changed object back into the file location.

## csv
supported as a custom CSV class:
```python
z = ZipFolder({"name.csv": "1,2,3\na,b,c"})
print(type(z['name.csv']))
# prints <class 'zipmanager.files.CSV'>
```
more about the CSV class and it's function can be found [here]().

## md
supported as a custom Markdown class:
```python
z = ZipFolder({"name.md": "#List\n- first\n- second"})
print(type(z['name.md']))
# prints <class 'zipmanager.files.Markdown'>
```
more about the Markdown class and it's function can be found [here]().