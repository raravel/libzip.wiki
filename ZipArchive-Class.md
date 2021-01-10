This class like C# [`ZipArchive`](https://docs.microsoft.com/en-us/dotnet/api/system.io.compression.ziparchive?view=net-5.0)

Represents a package of compressed files in the zip archive format.

## Properties

### Entries ( get )

Type: [ZipArchiveEntry](https://github.com/raravel/libzip/wiki/ZipArchiveEntry-Class) Array<br>
The collection of entries that are currently in the zip archive.

### Password ( get/set )

Type: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)<br>
The password of zip file for en/decryption.

### Filename ( get/set )

Type: [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)<br>
The filename (include directory) of zip file.

### Stream ( get )

Type: [Buffer](https://nodejs.org/api/buffer.html)<br>
Zip file buffer.


## Methods

### GetEntry

Retrieves a wrapper for the specified entry in the zip archive.

Source: [libzip.ts:309](https://github.com/raravel/libzip/blob/master/src/libzip.ts#L309)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|
|String|entryName|Entry name|TRUE|

#### Example
```javascript
import { ZipFile, ZipArchive, ZIpArchiveEntry } from 'libzip';

const archive: ZipArchive = ZipFile.Open('zip file.zip');
const entry: ZipArchiveEntry = archive.GetEntry('entry name');
```

<br>

### CreateEntry

Creates an empty entry in the zip archive.

Source: [libzip.ts:316](https://github.com/raravel/libzip/blob/master/src/libzip.ts#L316)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|
|String|entryName|Name of new entry|TRUE|

#### Example
```javascript
import { ZipFile, ZipArchive, ZIpArchiveEntry } from 'libzip';

const archive: ZipArchive = ZipFile.Open('zip file.zip');
const entry: ZipArchiveEntry = archive.CreateEntry('entry name');
```

<br>

### ExtractAll

Extracts all the files in the specified zip archive to a directory on the file system.

Source: [libzip.ts:339](https://github.com/raravel/libzip/blob/master/src/libzip.ts#L339)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|
|String|dir|Extract target directory|FALSE|

#### Example
```javascript
import { ZipFile, ZipArchive } from 'libzip';

const archive: ZipArchive = ZipFile.Open('zip file path.zip');
archive.ExtractAll('./dst path');
/* do something */
```

<br>

### Save

Just save zip file.

Source: [libzip.ts:360](https://github.com/raravel/libzip/blob/master/src/libzip.ts#L360)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|

#### Example
```javascript
import { ZipFile, ZipArchive } from 'libzip';

const archive: ZipArchive = ZipFile.Open('zip file path.zip');
// save as
archive.Filename = 'change name';
archive.save();
/* do something */
```

<br>