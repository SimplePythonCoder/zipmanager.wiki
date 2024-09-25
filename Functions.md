# Functions
List of all functions and how to use them

#### 1. get_size(self, file_name=None, compressed=False)
Returns the size of the zip or a specific file.
If he 'compressed' variable is true, the function will return the compressed size instead.

#### 2. get(file_name)
This will  do the same as using '[]' but will return None if the file isn't found.

#### 3. add_files(self, data)
Used to add new files with a dict of file names and data, similar to the object creation.
if a file with that name already exists in the zip this will raise an error.

#### 4. delete_file(self, file_name)
Deletes a file in the zip and returns True if the deletion was successful.
Returns False if file is not found.

#### 5. delete_files(self, file_names)
same as delete_file, it gets a list of file names instead and returns a list of True/False for every file name given.

#### 6. raw_files(self)
Returns the raw files as dict of file names and, depending on the file extension, bytes or other python types.

#### 7. get_b64(self)
Converts the bytes of the zip to base64 string.
Useful for storage and API calls.

#### 8. get_bytes(self)
Returns the raw bytes of the zip.

#### 9. save(self, path_with_name='./temp.zip')
Saves the zip as a file with given path.

