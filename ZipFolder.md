# The ZipFolder class
All about simplicity.  
This class creates a convenient zip object.

## How to use
There are many ways to use this class, here are all of them:

#### 1. Dictionary  
You can use a dict type of name, data pairs in the object creation: `ZipFolder({file_name: file_data})`  
You can also put a file path instead the `file_data` to load the file automatically.
#### 2. Zip path  
Entering a string of an existing zip file path will load the zip and all files inside it.
#### 3. Zip bytes  
Loading the raw zip file bytes will load the bytes into a zip.
#### 4. Base64 string  
Useful for passing the bytes around in API calls as text.  
This way will allow you to convert a zip into a base 64 with the [get_b64](https://github.com/SimplePythonCoder/zipmanager/wiki/Functions#7-get_b64self) function, and then load it in another place or save it to a file.
#### 5. Empty dictionary
you can use an empty dictionary to create an empty zip and then add files with the [add_files](https://github.com/SimplePythonCoder/zipmanager/wiki/Functions#3-add_filesself-data) function