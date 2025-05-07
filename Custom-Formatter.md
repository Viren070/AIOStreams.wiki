Here is a complete reference to the custom formatter system

A custom format allows you to fully control the output of the streams. You can test your formats live at the configuration page using the `Preview`. 

When writing your format, you have access to specific objects, known as variables, each with their own properties. The format to access a variable is as follows:

`{variableName.propertyName}`.

You may also apply specific "modifiers". The available modifiers depend on the type of properties. i.e. strings, numbers, lists, each have their own modifiers. 

## Variables


### Config 

|        Access           |                Type               |                  Description                 |
|:-----------------------:|:---------------------------------:|:--------------------------------------------:|
| `{config.addonName}`    |   [`string`](#string-modifiers)   | The name of the AIOStreams instance (the value of the `ADDON_NAME` environment variable) |
| `{config.showDie}`      |   [`boolean`](#boolean-modifiers)  | The value of the `SHOW_DIE` environment variable, which controls whether to show a 🎲 emoji |


### Stream
|        Access           |                Type               |                  Description                 |
|:-----------------------:|:---------------------------------:|:--------------------------------------------:|
| `{stream.proxied}`      |   [`boolean`](#boolean-modifiers) | Whether the stream is proxied using MediaFlow proxy  |
|   `{stream.filename}`<br/>  or  `{stream.name}` (deprecated)       | [`string`](#string-modifiers)     | Filename of the stream or media file            |
|   `{stream.folderName}` | [`string`](#string-modifiers)     | The folder name of the stream, usually only available to specific addons.
|   `{stream.size}`       | [`number`](#number-modifiers)     | Size of the stream/file in bytes            |
| `{stream.personal}`     | [`boolean`](#conditional-modifiers)   | Whether the stream is from personal library |
| `{stream.quality}`      | [`string`](#string-modifiers)     | Quality indicator of the stream             |
| `{stream.resolution}`   | [`string`](#string-modifiers)     | Video resolution (e.g., "1080p", "4K")      |
| `{stream.languages}`    | [`string[]`](#conditional-modifiers)    | Available audio/subtitle languages          |
| `{stream.languageEmojis}`    | [`string[]`](#conditional-modifiers)    | Available audio/subtitle languages in emoji form        |
| `{stream.visualTags}`   | [`string[]`](#conditional-modifiers)    | Tags related to video characteristics       |
| `{stream.audioTags}`    | [`string[]`](#conditional-modifiers)    | Tags related to audio characteristics       |
| `{stream.releaseGroup}` | [`string`](#string-modifiers)     | Name of the group that released the content |
| `{stream.regexMatched}` | [`string`](#string-modifiers)     | The name of the highest sort regex that was matched |
| `{stream.encode}`       | [`string`](#string-modifiers)     | Encoding format (e.g., "x264", "HEVC")      |
| `{stream.indexer}`      | [`string`](#string-modifiers)     | Source indexer that provided the stream     |
| `{stream.title}`        | [`string`](#string-modifers)      | The title of the movie or show, extracted from the filename |
| `{stream.year}`         | [`string`](#string-modifiers)     | Any year contained in the filename         | 
| `{stream.season}`       | [`number`](#number-modifiers)     | The season number                          | 
| `{stream.seasons}`      | [`number[]`](#array-modifier)      | A list of seasons detected for multi-season packs |
| `{stream.episode}`      | [`number`](#number-modifiers)     | The episode number                         |
| `{stream.seeders}`      | [`number`](#number-modifiers)     | Number of seeders (for torrents)            |
| `{stream.age}`          | [`string`](#string-modifiers)     | Age of the stream since release             |
| `{stream.duration}`     | [`number`](#number-modifiers)     | Duration of the media in seconds            |
| `{stream.infoHash}`     | [`string`](#string-modifiers)     | Info hash for torrent streams        |
| `{stream.message}`      | [`string`](#string-modifiers)     | Additional information or status message    |

### Provider

|         Access         |               Type              |                Description               |
|:----------------------:|:-------------------------------:|:----------------------------------------:|
|   `{provider.id}`      | [`string`](#string-modifiers)   | Unique identifier of the provider        |
| `{provider.shortName}` | [`string`](#string-modifiers)   | Abbreviated name of the provider         |
|   `{provider.name}`    | [`string`](#string-modifiers)   | Full name of the provider               |
|  `{provider.cached}`   | [`boolean`](#conditional-modifiers) | Whether the stream is cached            |

### Addon

|     Access     |             Type            |              Description             |
|:--------------:|:---------------------------:|:------------------------------------:|
|  `{addon.id}`  | [`string`](#string-modifiers) | Unique identifier of the addon      |
| `{addon.name}` | [`string`](#string-modifiers) | Display name of the addon          |

### Debug

|      Access     |             Type            |                   Description                  |
|:---------------:|:---------------------------:|:----------------------------------------------:|
| `{debug.json}`  | [`string`](#string-modifiers) | Raw JSON string representation of data         |
| `{debug.jsonf}` | [`string`](#string-modifiers) | Formatted JSON string representation of data  |

## Modifiers

### String Modifiers
- `::upper` - Convert string to uppercase
- `::lower` - Convert string to lowercase
- `::title` - Title case the string (capitalise the first letters)
- `::length` - Return the length of the string
- `::reverse` - Reverses the string

### Number Modifiers
- `::bytes` - Format number as bytes with appropriate unit (KB, MB, GB)
- `::time` - Format number of seconds as human-readable time
- `::hex` - Encode the number to hex
- `::octal` - Encode the number to octal
- `::binary` - Encode the number to binary

### Array Modifiers
- `::join('separator')` - Join array elements with specified separator
- `::length` - Return the number of elements in the array
- `::first` - Return the first element of the array
- `::last` - Return the last element of the array

### Conditional Modifiers

To use conditional modifiers, you need to add them after the variable with a double colon ::, like normal modifiers but with a different format: `{variableName.property::conditionalModifier["trueString"||"falseString"]}`.

For example, to show the seeders if greater than 1, you would do the following:
- `{stream.seeders::>1["{stream.seeders}"||""]}`

| Modifier | Description | Types | Variables |
|---------|-------------|-------|-----------|
| istrue | If the boolean is true | boolean | None |
| isfalse | If the boolean is false | boolean | None |
| exists | Whether the element exists | string, array | None |
| $X | If the string starts with X | string | X = string |
| ^X | If the string ends with X | string | X = string |
| ~X | If the string includes X | string | X = string |
| =X | If the value equals to X | string, number | X = string or number |
| >=X | If the number is greater or equal to X | number | X = number |
| >X | If the number is greater than X | number | X = number |
| <=X | If the number is lesser or equal to X | number | X = number |
| <X | If the number is lesser than X | number | X = number |

>[!NOTE]
> The istrue and isfalse modifiers returns false when the property is null. 
> Therefore, you must use two conditional modifiers when wanting to show an output depending on whether a value is true or false but not null.

## Tools

You also have a few formatting tools available through the following syntax: 

`{tools.toolName}`


|        Access           |                   Description                 |
|:-----------------------:|:--------------------------------------------:|
| `{tools.newLine}`       |   Will add a newline wherever placed. Use this when you want an empty line.     |
| `{tools.removeLine}`    |   Will remove the entire line wherever found | 

## Examples

Find formats created by the community and share your own at the [Discord Server](https://discord.viren070.me)

### GDrive 

**Author**: Viren070

This is the default 'gdrive' format written as a custom formatter:

Name: 

```
{stream.proxied::istrue["🕵️ "||""]}{stream.infoHash::exists["[P2P]"||""]}{provider.shortName::exists["[{provider.shortName}"||""]}{provider.cached::istrue["⚡] "||""]}{provider.cached::isfalse["⏳]"||""]}{addon.name}{stream.personal::istrue[" (Your Media)"||""]} {stream.resolution::exists["{stream.resolution}"||""]}
```

Description:

```
{stream.quality::exists["🎥 {stream.quality} "||""]}{stream.encode::exists["🎞️ {stream.encode} "||""]}{stream.releaseGroup::exists["🏷️ {stream.releaseGroup}"||""]}
{stream.visualTags::exists["📺 {stream.visualTags::join(' | ')} "||""]}{stream.audioTags::exists["🎧 {stream.audioTags::join(' | ')}"||""]}
{stream.size::>0["📦 {stream.size::bytes} "||""]}{stream.duration::>0["⏱️ {stream.duration::time} "||""]}{stream.seeders::>0["👥 {stream.seeders} "||""]}{stream.age::exists["📅 {stream.age} "||""]}{stream.indexer::exists["🔍 {stream.indexer}"||""]}
{stream.languages::exists["🌎 {stream.languages::join(' | ')}"||""]}
{stream.folderName::exists["📁 {stream.folderName}"||""]}
{stream.filename::exists["📄 {stream.filename}"||""]}
```


### GDrive (Addon Name in Description)


Name: 


```
{config.addonName} 
```

Description:

```
🎲 {stream.proxied::istrue["🕵️ "||""]}{stream.infoHash::exists["[P2P] "||""]}{provider.shortName::exists["[{provider.shortName}"||""]}{provider.cached::istrue["⚡] "||""]}{provider.cached::isfalse["⏳] "||""]}{addon.name} {stream.resolution::exists["{stream.resolution}"||""]}{stream.personal::istrue[" (Your Media)"||""]} 
{stream.quality::exists["🎥 {stream.quality} "||""]}{stream.encode::exists["🎞️ {stream.encode} "||""]}{stream.releaseGroup::exists["🏷️ {stream.releaseGroup}"||""]}
{stream.visualTags::exists["📺 {stream.visualTags::join(' | ')} "||""]}{stream.audioTags::exists["🎧 {stream.audioTags::join(' | ')}"||""]}
{stream.size::>0["📦 {stream.size::bytes} "||""]}{stream.duration::>0["⏱️ {stream.duration::time} "||""]}{stream.seeders::>0["👥 {stream.seeders} "||""]}{stream.age::exists["📅 {stream.age} "||""]}{stream.indexer::exists["🔍 {stream.indexer}"||""]}
{stream.languages::exists["🌎 {stream.languages::join(' | ')}"||""]}
{stream.folderName::exists["📁 {stream.folderName}"||""]}
{stream.filename::exists["📄 {stream.filename}"||""]}
```