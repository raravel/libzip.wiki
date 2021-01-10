This class like C# [`ZipArchiveEntry`](https://docs.microsoft.com/en-us/dotnet/api/system.io.compression.ziparchiveentry?view=net-5.0)

Represents a compressed file within a zip archive.

## Properties

### CentralDirectory ( get/set )

Type: [CentralDirectory](https://en.wikipedia.org/wiki/ZIP_(file_format)#Central_directory_file_header)<br>
CentralDirectory of this entry. 

### LocalFileHeader ( get/set )

Type: [LocalFileHeader](https://en.wikipedia.org/wiki/ZIP_(file_format)#Local_file_header)<br>
LocalFileHeader of this entry. 

### Archive ( get )

Type: [ZipArchive](https://github.com/raravel/zip-archive/wiki/ZipArchive-Class)<br>
Gets the zip archive that the entry belongs to.

### CompressedLength ( get )

Type: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)<br>
Gets the compressed size of the entry in the zip archive.

### Crc32 ( get )

Type: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)<br>
The 32-bit Cyclic Redundant Check.

### ExternalAttributes ( get/set )

Type: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)<br>
OS and application specific file attributes.

### FullName ( get )

Type: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)<br>
Gets the relative path of the entry in the zip archive.

### LastWriteTime ( get/set )

Type: [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)<br>
Gets or sets the last time the entry in the zip archive was changed.

### Length ( get )

Type: [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)<br>
Gets the uncompressed size of the entry in the zip archive.

### Name ( get )

Type: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)<br>
Gets the file name of the entry in the zip archive.


## Methods

### Init

Read & Initial LocalFileHeader structure of this entry.

Source: [zip-archive.ts:127](https://github.com/raravel/zip-archive/blob/master/src/zip-archive.ts#L127)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|

#### Example

<br>

### Delete

Deletes the entry from the zip archive.

Source: [zip-archive.ts:132](https://github.com/raravel/zip-archive/blob/master/src/zip-archive.ts#L132)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|

#### Example
```javascript
import { ZipFile, ZipArchive, ZIpArchiveEntry } from 'zip-archive';

const archive: ZipArchive = ZipFile.Open('zip file.zip');
const entry: ZipArchiveEntry = archive.GetEntry('entry name');
entry.Delete();
archive.Save();
```

<br>

### Read

Read the entry from the zip archive.

Source: [zip-archive.ts:141](https://github.com/raravel/zip-archive/blob/master/src/zip-archive.ts#L141)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|

#### Example
```javascript
import { ZipFile, ZipArchive, ZIpArchiveEntry } from 'zip-archive';
import fs from 'fs';

const archive: ZipArchive = ZipFile.Open('zip file.zip');
const entry: ZipArchiveEntry = archive.GetEntry('entry name');
const buf: Buffer = entry.Read();
fs.writeFileSync('file name', buf);
```

<br>

### Write

Read the entry from the zip archive.

Source: [zip-archive.ts:148](https://github.com/raravel/zip-archive/blob/master/src/zip-archive.ts#L148)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|

#### Example
```javascript
import { ZipFile, ZipArchive, ZIpArchiveEntry } from 'zip-archive';
import fs from 'fs';

const archive: ZipArchive = ZipFile.Open('zip file.zip');
const entry: ZipArchiveEntry = archive.CreateEntry('new entry name');
const buf: Buffer = fs.readFileSync('file');
entry.Write(buf);
```

<br>

### ExtractEntry

Extract the file in the specified zip archive to a file on the file system.

Source: [zip-archive.ts:168](https://github.com/raravel/zip-archive/blob/master/src/zip-archive.ts#L168)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|
|String|dir|Extract target directory|FALSE|

#### Example
```javascript
import { ZipFile, ZipArchive, ZipArchiveEntry } from 'zip-archive';

const archive: ZipArchive = ZipFile.Open('zip file.zip');
const entry: ZipArchiveEntry = archive.GetEntry('entry name');
entry.ExtractEntry(); // __dirname directory
/* do something */
```
