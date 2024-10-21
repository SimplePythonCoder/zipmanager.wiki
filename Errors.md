# Errors
List of all errors

* #### NonBytesInput
    when the file type is empty or is byte type and the data given is not bytes

* #### BytesDecodeError
    could not decode the data in order to create the zip

* #### ZipDecodeError
    could not decode the zip data into a ZipFolder object

* #### FileNameConflict
    this occurs when adding new files that already exist in the ZipFolder

* #### FileNotFound
    when file doesn't exists in the ZipFolder

* #### DuplicateFile
    when a given list has a file name more than once

* #### ExternalClassOperation
    using unsupported operations

* #### UnsupportedDataType
    when creating a ZipFolder object with a type that is not supported

* #### Base64DecodingError
    error when decoding base 64 into a ZipFolder

* #### PathNotFound
    a given path doesn't exist