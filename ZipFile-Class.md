This class like C# [`ZipFile`](https://docs.microsoft.com/en-us/dotnet/api/system.io.compression.zipfile?view=net-5.0)

Provides static methods for creating, extracting, and opening zip archives.

## Methods

### CreateFromDirectory

Creates a zip archive that contains the files and directories from the specified directory.

Source: [zip-archive.ts:387](https://github.com/raravel/zip-archive/blob/master/src/zip-archive.ts#L387)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|
|String|src|Source directory|TRUE|
|String|dst|Destination zip file name|TRUE|
|String|passwd|Zip file password|FLASE|

#### Example
```javascript
import { ZipFile } from 'zip-archive';

ZipFile.CreateFromDirectory('src path', 'dst path.zip');
```

<br>

### ExtractToDirectory

Extracts all the files in the specified zip archive to a directory on the file system.

Source: [zip-archive.ts:408](https://github.com/raravel/zip-archive/blob/master/src/zip-archive.ts#L408)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|
|String|src|Extract target zip file|TRUE|
|String|dst|Destination directory name|TRUE|
|String|passwd|Zip file password|FLASE|

#### Example
```javascript
import { ZipFile } from 'zip-archive';

ZipFile.ExtractToDirectory('src path.zip', 'dst path');
```

<br>

### Open

Opens a zip archive at the specified path.

Source: [zip-archive.ts:431](https://github.com/raravel/zip-archive/blob/master/src/zip-archive.ts#L431)

#### Arguments
|   Type   |   Name   |   Description   |   Necessary   |
|:------:|:---:|---|:----:|
|String|src|Open target zip file|TRUE|

#### Example
```javascript
import { ZipFile, ZipArchive } from 'zip-archive';

const archive: ZipArchive = ZipFile.Open('zip file path.zip');
/* do something */
```

<br>