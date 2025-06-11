# AIOStreams: Smart Stream Grouping

The Grouping feature in AIOStreams v2 lets you control *when* different sets of your addons are asked for streams. This is great for making AIOStreams faster and smarter about finding what you want.

**Why use Grouping?**
*   Make your favorite/fastest addons search first.
*   Only use backup addons if your main ones don't find enough (or the right type of) streams.
*   Speed up results by not always asking *all* your addons for streams.

## How It Works: The Basics

1.  **Group 1 Always Runs:** Addons in your first group ("Group 1") will always search for streams.
2.  **Other Groups Need a "Go Ahead":** For Group 2, Group 3, and so on, you set a **Condition**.
3.  **Condition Check:** Before searching a group (like Group 2), AIOStreams checks its Condition.
    *   If the Condition is `true`: The addons in that group will search.
    *   If the Condition is `false`: That group **and all subsequent groups are skipped.** Processing stops here for stream grouping.
4.  **Step-by-Step:** This happens for each group in order. If a group's condition is true, its addons are queried. If a group's condition is false, no further groups are processed.

**Example:** You can tell Group 2, "Only search if Group 1 found less than 5 streams." If this is false, Group 2 (and any Group 3, 4, etc.) will not run.

## Building Conditions: Your "Rules"

You write conditions using a simple expression. **Crucially, your entire condition must result in a `true` or `false` value for AIOStreams to understand it.**

### Key Ingredients for Your Conditions:

**1. Constants (Information available to you):**
*   `previousStreams`: List of streams found by the *last* group that ran.
*   `totalStreams`: List of *all* streams found by *all* groups that have run so far.
*   `queryType`: What you're searching for (e.g., `"movie"`, `"series"`).
*   `previousGroupTimeTaken`: How long the last group took (in milliseconds).
*   `totalTimeTaken`: Total time spent so far (in milliseconds).

**2. Functions (Tools to check streams):**
Most functions take a list of streams (usually `previousStreams` or `totalStreams`) and help you filter or count them.

*   **`count(streams)`:** Tells you how many streams are in the list. This function is very important because it gives you a number, which you can then compare to make your condition `true` or `false`.
    *   *Example:* `count(previousStreams) < 3` (This is `true` if the count is less than 3, `false` otherwise).
*   **Filter Functions (like `cached()`, `resolution()`, `service()`, etc.):**
    *   These functions (`cached(streams)`, `resolution(streams, '4k')`, `service(streams, 'realdebrid')`, etc.) **return a new list of streams** that match your filter.
    *   **By themselves, they don't give a `true` or `false` value.** You usually need to use `count()` on their result to make a useful condition.
    *   For example, `cached(previousStreams)` just gives you a list. To check if there *are* any cached streams, you'd use `count(cached(previousStreams)) > 0`.

**Nesting Functions (Applying Multiple Filters):**
You can combine these functions. The output of one filter function (a list of streams) becomes the input for the next. Remember to usually wrap the final result in `count()` for your condition.
*   **Example:** To check if there are *any cached 4K streams* found by the previous group:
    `count(resolution(cached(previousStreams), '4k')) > 0`
    *   *How it reads:*
        1.  `cached(previousStreams)`: First, get a *list* of only the cached streams.
        2.  `resolution(..., '4k')`: Then, from that list, get a new *list* of only the ones that are 4K.
        3.  `count(...)`: Finally, count how many streams are in that final list.
        4.  `> 0`: Compare the count to 0. This makes the whole expression `true` or `false`.

**3. Operators (Logic and Comparison):**
These are used with your counts and constants to make the final `true` or `false` decision.
*   **Compare things:** `==` (equals), `!=` (not equals), `>` (greater than), `<` (less than), `>=`, `<=`
*   **Combine checks:** `and`, `or`, `not`
*   **Group expressions:** `()` (just like in math, to control what happens first).

## Quick Examples:

1.  **Group 2: Run if Group 1 found less than 3 streams.**
    *   Condition: `count(previousStreams) < 3`

2.  **Group 2: Run if Group 1 found NO cached Real-Debrid streams.**
    *   Condition: `count(cached(service(previousStreams, 'realdebrid'))) == 0`

3.  **Group 3: Run if searching for a "series" AND all previous groups combined found fewer than 2 1080p streams.**
    *   Condition: `queryType == "series" and count(resolution(totalStreams, '1080p')) < 2`

4.  **Group 2: Run if Group 1 found no 4K streams OR if it took Group 1 longer than 5 seconds (5000ms).**
    *   Condition: `count(resolution(previousStreams, '4k')) == 0 or previousGroupTimeTaken > 5000`

## Detailed Function Reference

Here's a breakdown of each available function and its parameters. Remember that `streams` in these definitions typically refers to `previousStreams` or `totalStreams`.

*   **`count(streams: ParsedStream[])`**
    *   **Purpose:** Returns the total number of stream objects in the provided `streams` array.
    *   **Parameters:**
        *   `streams`: An array of stream objects (e.g., `previousStreams`, `totalStreams`, or the result of another filter function).
    *   **Returns:** A number.
    *   **Example:** `count(previousStreams)`

*   **`cached(streams: ParsedStream[])`**
    *   **Purpose:** Filters the `streams` array and returns a new array containing only streams that are marked as cached by a Debrid service.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(cached(previousStreams)) > 0`

*   **`uncached(streams: ParsedStream[])`**
    *   **Purpose:** Filters the `streams` array and returns a new array containing only streams that are specifically *not* marked as cached. This does not include services who did not have a service detected.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(uncached(totalStreams)) == 0`

*   **`service(streams: ParsedStream[], serviceName: string)`**
    *   **Purpose:** Filters the `streams` array by a specific Debrid service.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `serviceName` (string): The identifier for the Debrid service.
            *   **Accepted Values:** `'realdebrid'`, `'debridlink'`, `'alldebrid'`, `'torbox'`, `'pikpak'`, `'seedr'`, `'offcloud'`, `'premiumize'`, `'easynews'`, `'easydebrid'`.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(service(previousStreams, 'realdebrid')) > 0`

*   **`resolution(streams: ParsedStream[], resolutionName: string)`**
    *   **Purpose:** Filters the `streams` array by video resolution.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `resolutionName` (string): The desired resolution string
            *   **Accepted Values:** `2160p`, `1440p`,  `1080p`,  `720p`,  `576p`,  `480p`,  `360p`,  `240p`,  `144p`,  `Unknown`
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(resolution(totalStreams, '1080p')) < 5`

*   **`quality(streams: ParsedStream[], qualityName: string)`**
    *   **Purpose:** Filters the `streams` array by a general quality tag (often derived from resolution or other metadata).
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `qualityName` (string): The desired quality string (e.g., `'4K'`, `'HD'`, `'SD'`).
            *   **Accepted Values:** `Bluray REMUX`,  `Bluray`, `WEB-DL`, `WEBRip`, `HDRip`, `HC HD-Rip`, `DVDRip`, `HDTV`, `CAM`, `TS`, `TC`, `SCR`, `Unknown`,
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(quality(previousStreams, 'HD')) > 2`

*   **`type(streams: ParsedStream[], streamType: string)`**
    *   **Purpose:** Filters the `streams` array by the type of the stream.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `streamType` (string): The type of stream.
            *   **Accepted Values:** `debrid`, `usenet`, `http`, `live`, `p2p`, `external`, `youtube`
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(type(totalStreams, 'torrent')) > 0`

*   **`indexer(streams: ParsedStream[], indexerName: string)`**
    *   **Purpose:** Filters the `streams` array by the name of the originating addon/indexer (as AIOStreams sees it).
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `indexerName` (string): The exact name of the addon/indexer. This is usually the name you see in your AIOStreams addon list or the name the addon reports. This is case sensitive.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(indexer(previousStreams, '1337x')) == 0`

*   **`releaseGroup(streams: ParsedStream[], releaseGroupName: string)`**
    *   **Purpose:** Filters the `streams` array by the parsed release group from the stream's filename or title.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `releaseGroupName` (string): The release group name (e.g., `'FLUX'`, `'RARBG'`). This is case-sensitive.
    *   **Returns:** An array of stream objects.
    *   **Example:** `count(releaseGroup(totalStreams, 'FLUX')) > 0`

*   **`regexMatched(streams: ParsedStream[], regexFilterName?: string)`**
    *   **Purpose:** Filters the `streams` array to include only those streams that have matched one of your configured Regex Filters in AIOStreams.
    *   **Parameters:**
        *   `streams`: An array of stream objects.
        *   `regexFilterName` (optional string): If provided, only returns streams that matched the *specific* Regex Filter by its name (the name you gave the filter in the AIOStreams UI). If omitted, returns streams that matched *any* of your Regex Filters.
    *   **Returns:** An array of stream objects.
    *   **Example (any regex match):** `count(regexMatched(previousStreams)) > 0`
    *   **Example (specific regex match):** `count(regexMatched(totalStreams, 'MyHighQualityFilter')) > 0`

## Tips for Success:

*   **Aim for True/False:** Always double-check that your condition will end up as `true` or `false`. This usually means using `count()` with filter functions and then a comparison operator (`<`, `>`, `==`, etc.).
*   **Keep it Simple at First:** Start with basic conditions and test.
*   **Test Your Setup:** Check with different movies/shows to see if it works as you expect.
*   **`previousStreams` vs. `totalStreams`:** Use `previousStreams` for logic based on the *immediately preceding* group. Use `totalStreams` for logic based on *everything found so far*.
*   **Readability is Key:** Make conditions easy for *you* to understand later.
*   **Errors?** If a condition is written incorrectly or doesn't result in true/false, the group (and subsequent groups) will be skipped. Check the AIOStreams UI for any error messages.

Experiment with these tools to fine-tune how AIOStreams fetches streams, making it faster and more personalized to your needs!