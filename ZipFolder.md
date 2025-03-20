# ZipFolder class useage
There are many ways to use this class, here are all of them:

### 1. Dictionary  
You can use a dict type of name, data pairs in the object creation: 
```python
ZipFolder({'file_name': b'file_data'})
```
file_data should be bytes, but zipmanager has a list of [supported extensions]() for simpler use.\
You can also put a file path instead the `file_data` to load the file automatically.
### 2. Zip path
Entering a string of an existing zip file path will load a zip and all files inside it.
```python
z = ZipFolder('C:/file_data')
# or
z = ZipFolder('./file_data')
```
### 3. Zip bytes  
Loading the raw zip file bytes will load the bytes into a zip.
```python
z = ZipFolder(b'zip_bytes')
```
this will also work with the [get_bytes](https://github.com/SimplePythonCoder/zipmanager/wiki/Functions#8-get_bytesself) function.
```python
z = ZipFolder(b'zip_bytes')
```
### 4. Base64 string  
Useful for passing the bytes around in API calls as text.\
This way will allow you to convert a zip into a base 64 with the [get_b64](https://github.com/SimplePythonCoder/zipmanager/wiki/Functions#7-get_b64self) function, and then load it in another place or save it to a file.
```python
z = ZipFolder('b64_text')
```
### 5. Empty dictionary
you can use an empty dictionary to create an empty zip and then add files with the [add_files](https://github.com/SimplePythonCoder/zipmanager/wiki/Functions#3-add_filesself-data) function:
```python
z = ZipFolder({})
z.add_files({'file_name': b'file_data'})
```