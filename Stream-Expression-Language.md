The Stream Expression Language (SEL) is a powerful feature in AIOStreams that allows you to write custom logic to filter, select, and evaluate lists of streams. It is used by features like **Groups** and **Stream Selectors**.

This page serves as the complete technical reference for SEL syntax, operators, and functions.

## Syntax & Logic

An expression in SEL is a combination of constants, functions, and operators that resolves to a specific value. The required result depends on the context where you use the expression:
*   **Group Conditions** require the expression to resolve to `true` or `false`.
*   **Stream Selectors** require the expression to resolve to an array (list) of streams.

### Operators
These are used to compare values and combine logic.

*   **Comparison:** `==` (equals), `!=` (not equals), `>` (greater than), `<` (less than), `>=` (greater than or equal), `<=` (less than or equal)
*   **Addition/Subtraction:** `+` (add), `-` (subtract)
*   **Logical:** `and`, `or`, `not`
*   **Conditional:** `x ? y : z` (Ternary conditional - if x is true, then y else z)
*   **Grouping:** `()` (used to control the order of operations, just like in math).


### Working with Stream Lists
Most functions either take a list of streams as input or produce a list of streams as output. You can chain functions together to create powerful, multi-step filters. This is called **nesting**.

**Example of Nesting:**
To get a *count* of only the *4K* streams that are also *cached*, you would nest the functions like this:

`count(resolution(cached(streams), '4k'))`

*   **How it reads:**
    1.  `cached(streams)`: First, get a list of only the cached streams.
    2.  `resolution(..., '4k')`: Then, from that list, get a new list of only the ones that are 4K.
    3.  `count(...)`: Finally, count how many streams are in that final list.

### Context-Specific Constants
The constants available to you depend on which AIOStreams feature you are using SEL with.

**For Group Conditions:**
*   `previousStreams`: A list of streams found by the *last* group that ran.
*   `totalStreams`: A list of *all* streams found by *all* groups that have run so far.
*   `queryType`: What you're searching for (e.g., `"movie"`, `"series"`).
*   `previousGroupTimeTaken`: How long the last group took (in milliseconds).
*   `totalTimeTaken`: Total time spent so far (in milliseconds).

**For Stream Selectors:**
*   `streams`: A list of all available streams that can be filtered.

---

## Complete Function Reference

*   **`count(streams: ParsedStream[])`**
    *   **Purpose:** Returns the total number of stream objects in the provided `streams` array.
    *   **Parameters:**
        *   `streams`: An array of stream objects (e.g., `previousStreams`, `totalStreams`, or the result of another filter function).
    *   **Returns:** A number.
    *   **Example:** `count(previousStreams)`

*   **`regexMatched(streams: ParsedStream[], regexFilterName?: string)`**
    *   **Purpose:** Filters the `streams` array to include only those streams that have matched one of your configured Regex Filters in AIOStreams.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `regexFilterName` (optional string): If provided, only returns streams that matched the *specific* Regex Filter by its name (the name you gave the filter in the AIOStreams UI). If omitted, returns streams that matched *any* of your Regex Filters.
    *   **Returns:** An array of stream objects.
    *   **Example (any regex match):** `count(regexMatched(previousStreams)) > 0`
    *   **Example (specific regex match):** `count(regexMatched(totalStreams, 'MyHighQualityFilter')) > 0`

*   **`indexer(streams: ParsedStream[], indexerName: string)`**
    *   **Purpose:** Filters the `streams` array by the name of the originating addon/indexer (as AIOStreams sees it).
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `indexerName` (string): The exact name of the addon/indexer. This is usually the name you see in your AIOStreams addon list or the name the addon reports. This is case sensitive.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(indexer(previousStreams, '1337x')) == 0`

*   **`resolution(streams: ParsedStream[], resolutionName: string)`**
    *   **Purpose:** Filters the `streams` array by video resolution.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `resolutionName` (string): The desired resolution string
            *   **Accepted Values:** `2160p`, `1440p`, `1080p`, `720p`, `576p`, `480p`, `360p`, `240p`, `144p`, `Unknown`
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(resolution(totalStreams, '1080p')) < 5`

*   **`quality(streams: ParsedStream[], qualityName: string)`**
    *   **Purpose:** Filters the `streams` array by a general quality tag (often derived from resolution or other metadata).
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `qualityName` (string): The desired quality string.
            *   **Accepted Values:** `Bluray REMUX`, `Bluray`, `WEB-DL`, `WEBRip`, `HDRip`, `HC HD-Rip`, `DVDRip`, `HDTV`, `CAM`, `TS`, `TC`, `SCR`, `Unknown`
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(quality(previousStreams, 'HD')) > 2`

*   **`encode(streams: ParsedStream[], encodeName: string)`**
    *   **Purpose:** Filters the `streams` array by video encoding format.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `encodeName` (string): The desired encoding format (e.g., `'H.264'`, `'H.265'`, `'HEVC'`, `'x264'`, `'x265'`).
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(encode(previousStreams, 'H.265')) > 0`

*   **`type(streams: ParsedStream[], streamType: string)`**
    *   **Purpose:** Filters the `streams` array by the type of the stream.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `streamType` (string): The type of stream.
            *   **Accepted Values:** `debrid`, `usenet`, `http`, `live`, `p2p`, `external`, `youtube`
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(type(totalStreams, 'debrid')) > 0`

*   **`visualTag(streams: ParsedStream[], visualTagName: string)`**
    *   **Purpose:** Filters the `streams` array by visual tags (e.g., HDR, DV, etc.).
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `visualTagName` (string): The desired visual tag (e.g., `'HDR'`, `'DV'`, `'HDR10'`).
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(visualTag(previousStreams, 'HDR')) > 0`

*   **`audioTag(streams: ParsedStream[], audioTagName: string)`**
    *   **Purpose:** Filters the `streams` array by audio format tags.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `audioTagName` (string): The desired audio tag (e.g., `'Atmos'`, `'DTS'`, `'AC3'`).
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(audioTag(totalStreams, 'Atmos')) > 0`

*   **`audioChannels(streams: ParsedStream[], audioChannelsName: string)`**
    *   **Purpose:** Filters the `streams` array by audio channel configuration.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `audioChannelsName` (string): The desired audio channel configuration (e.g., `'5.1'`, `'7.1'`, `'2.0'`).
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(audioChannels(previousStreams, '5.1')) > 0`

*   **`language(streams: ParsedStream[], languageName: string)`**
    *   **Purpose:** Filters the `streams` array by language.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `languageName` (string): The desired language (e.g., `'English'`, `'Spanish'`, `'French'`).
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(language(totalStreams, 'English')) > 0`

*   **`seeders(streams: ParsedStream[], minSeeders?: number, maxSeeders?: number)`**
    *   **Purpose:** Filters the `streams` array by torrent seeder count range.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `minSeeders` (optional number): Minimum number of seeders required.
        *   `maxSeeders` (optional number): Maximum number of seeders allowed.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(seeders(previousStreams, 10)) > 0`
    *   **Example (range):** `count(seeders(totalStreams, 5, 100)) > 0`

*   **`size(streams: ParsedStream[], minSize?: string | number, maxSize?: string | number)`**
    *   **Purpose:** Filters the `streams` array by file size range.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `minSize` (optional string or number): Minimum file size. Can be a number (bytes) or string with units (e.g., `'1GB'`, `'500MB'`).
        *   `maxSize` (optional string or number): Maximum file size. Can be a number (bytes) or string with units (e.g., `'5GB'`, `'2TB'`).
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(size(previousStreams, '1GB', '10GB')) > 0`

*   **`service(streams: ParsedStream[], serviceName: string)`**
    *   **Purpose:** Filters the `streams` array by a specific Debrid service.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `serviceName` (string): The identifier for the Debrid service.
            *   **Accepted Values:** `'realdebrid'`, `'debridlink'`, `'alldebrid'`, `'torbox'`, `'pikpak'`, `'seedr'`, `'offcloud'`, `'premiumize'`, `'easynews'`, `'easydebrid'`
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(service(previousStreams, 'realdebrid')) > 0`

*   **`cached(streams: ParsedStream[])`**
    *   **Purpose:** Filters the `streams` array and returns a new array containing only streams that are marked as cached by a Debrid service.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(cached(previousStreams)) > 0`

*   **`uncached(streams: ParsedStream[])`**
    *   **Purpose:** Filters the `streams` array and returns a new array containing only streams that are specifically *not* marked as cached.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(uncached(totalStreams)) == 0`

*   **`releaseGroup(streams: ParsedStream[], releaseGroupName: string)`**
    *   **Purpose:** Filters the `streams` array by the parsed release group from the stream's filename or title.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `releaseGroupName` (string): The release group name (e.g., `'FLUX'`, `'RARBG'`). This is case-sensitive.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(releaseGroup(totalStreams, 'FLUX')) > 0`

*   **`addon(streams: ParsedStream[], addonName: string)`**
    *   **Purpose:** Filters the `streams` array by the specific addon name that provided the stream.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `addonName` (string): The exact name of the addon. This is case-sensitive.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(addon(previousStreams, 'Torrentio')) > 0`

*   **`library(streams: ParsedStream[])`**
    *   **Purpose:** Filters the `streams` array and returns only streams that are marked as being from a personal library.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(library(totalStreams)) > 0`