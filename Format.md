# Formats

the ZipFolder objects supports some formats using f-strings and format().\
all formats are returned as str.

## How to use

```python
from zipmanager import ZipFolder

z = ZipFolder({'file': b'file_data'})

print(format(z, 'format_name'))
# or
print(f'{z:format_name}')
```

## List of formats

- `id`\
returns the object ID, is specific to the run of the code.

- `size`\
returns the full size of the zip.

- `csize` or `c_size`\
returns the compressed size of the zip.

- `nfiles` or `n_files`\
returns the number of files & folders inside the zip.

- `files`\
returns a string of file names separated by commas.

- `tree`\
returns the string of the file tree of the zip.