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
    *   If the Condition is `false`: That group and the rest of the groups are skipped.
4.  **Step-by-Step:** This happens for each group in order, until either all group conditions are checked and they return true, or a group condition returns false.

**Example:** You can tell Group 2, "Only search if Group 1 found less than 5 streams."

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

## Tips for Success:

*   **Aim for True/False:** Always double-check that your condition will end up as `true` or `false`. This usually means using `count()` with filter functions and then a comparison operator (`<`, `>`, `==`, etc.).
*   **Keep it Simple at First:** Start with basic conditions and test.
*   **Test Your Setup:** Check with different movies/shows to see if it works as you expect.
*   **`previousStreams` vs. `totalStreams`:** Use `previousStreams` for logic based on the *immediately preceding* group. Use `totalStreams` for logic based on *everything found so far*.
*   **Readability is Key:** Make conditions easy for *you* to understand later.
*   **Errors?** If a condition is written incorrectly or doesn't result in true/false, the group will usually just be skipped. Check the AIOStreams UI for any error messages.
