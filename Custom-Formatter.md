Here is a complete reference to the custom formatter system

A custom format allows you to fully control the output of the streams. You can test your formats live at the configuration page using the `Preview`. 

When writing your format, you have access to specific objects, known as variables, each with their own properties. The format to access a variable is as follows:

`{variableName.propertyName}`.

You may also apply specific "modifiers". The available modifiers depend on the type of properties. i.e. strings, numbers, lists, each have their own modifiers. 

## Variables

### Stream
|        Access           |                Type               |                  Description                 |
|:-----------------------:|:---------------------------------:|:--------------------------------------------:|
|   `{stream.name}`       | [`string`](#string-modifiers)     | Name of the stream or media file            |
|   `{stream.size}`       | [`number`](#number-modifiers)     | Size of the stream/file in bytes            |
| `{stream.personal}`     | [`boolean`](#boolean-modifiers)   | Whether the stream is from personal library |
| `{stream.quality}`      | [`string`](#string-modifiers)     | Quality indicator of the stream             |
| `{stream.resolution}`   | [`string`](#string-modifiers)     | Video resolution (e.g., "1080p", "4K")      |
| `{stream.languages}`    | [`string[]`](#array-modifiers)    | Available audio/subtitle languages          |
| `{stream.visualTags}`   | [`string[]`](#array-modifiers)    | Tags related to video characteristics       |
| `{stream.audioTags}`    | [`string[]`](#array-modifiers)    | Tags related to audio characteristics       |
| `{stream.releaseGroup}` | [`string`](#string-modifiers)     | Name of the group that released the content |
| `{stream.encode}`       | [`string`](#string-modifiers)     | Encoding format (e.g., "x264", "HEVC")      |
| `{stream.indexer}`      | [`string`](#string-modifiers)     | Source indexer that provided the stream     |
| `{stream.seeders}`      | [`number`](#number-modifiers)     | Number of seeders (for torrents)            |
| `{stream.age}`          | [`string`](#string-modifiers)     | Age of the stream since release             |
| `{stream.duration}`     | [`number`](#number-modifiers)     | Duration of the media in seconds            |
| `{stream.infoHash}`     | [`string`](#string-modifiers)     | Info hash for torrent identification        |
| `{stream.message}`      | [`string`](#string-modifiers)     | Additional information or status message    |

### Provider

|         Access         |               Type              |                Description               |
|:----------------------:|:-------------------------------:|:----------------------------------------:|
|   `{provider.id}`      | [`string`](#string-modifiers)   | Unique identifier of the provider        |
| `{provider.shortName}` | [`string`](#string-modifiers)   | Abbreviated name of the provider         |
|   `{provider.name}`    | [`string`](#string-modifiers)   | Full name of the provider               |
|  `{provider.cached}`   | [`boolean`](#boolean-modifiers) | Whether the stream is cached            |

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
- `::uppercase` - Convert string to uppercase
- `::lowercase` - Convert string to lowercase
- `::exists[trueValue||falseValue]` - Return trueValue if string exists, otherwise falseValue
- `::length` - Return the length of the string
- `::contains(substring)[trueValue||falseValue]` - Check if string contains substring
- `::trim` - Remove whitespace from both ends of the string

### Number Modifiers
- `::>value[trueValue||falseValue]` - Greater than comparison
- `::<value[trueValue||falseValue]` - Less than comparison
- `::bytes` - Format number as bytes with appropriate unit (KB, MB, GB)
- `::time` - Format number of seconds as human-readable time
- `::format(decimals)` - Format number with specified decimal places

### Boolean Modifiers
- `::istrue[trueValue||falseValue]` - Return trueValue if true, falseValue if false
- `::isfalse[trueValue||falseValue]` - Return trueValue if false, falseValue if true

### Array Modifiers
- `::join(separator)` - Join array elements with specified separator
- `::length` - Return the number of elements in the array
- `::exists[trueValue||falseValue]` - Return trueValue if array exists and has elements, otherwise falseValue
- `::first` - Return the first element of the array
- `::last` - Return the last element of the array


## Examples

If you would like a format featured here, please DM me on Discord/Reddit at Viren_7.

### GDrive 

**Author**: Viren070

This is the default 'gdrive' format written as a custom formatter:

Name: 

```
{stream.infoHash::exists["[P2P]"||""]}{provider.shortName::exists["[{provider.shortName}"||""]}{provider.cached::istrue["⚡] "||""]}{provider.cached::isfalse["⏳]"||""]}{addon.name}{stream.personal::istrue[" (Your Media)"||""]} {stream.resolution::exists["{stream.resolution}"||""]}
```

Description:

```
{stream.quality::exists["🎥 {stream.quality} "||""]}{stream.quality::exists["🎞️ {stream.encode} "||""]}{stream.quality::exists["🏷️ {stream.releaseGroup}"||""]}
{stream.visualTags::exists["📺 {stream.visualTags::join(' | ')} "||""]}{stream.audioTags::exists["🎧 {stream.audioTags::join(' | ')}"||""]}
{stream.size::>0["📦 {stream.size::bytes} "||""]}{stream.duration::>0["⏱️ {stream.duration::time} "||""]}{stream.seeders::>0["👥 {stream.seeders} "||""]}{stream.age::exists["📅 {stream.age} "||""]}{stream.indexer::exists["🔍 {stream.indexer}"||""]}
{stream.languages::exists["🌎 {stream.languages::join(' | ')}"||""]}
{stream.name::exists["📄 {stream.name}"||""]}
```