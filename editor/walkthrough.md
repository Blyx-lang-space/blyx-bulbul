## Validate required and extra object fields

Returns [accepted, missing count, extra count, first missing ID]. Use an explicit field-name-to-ID map. Closed mode rejects extra fields; required IDs must be in the declared allowed set. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `bulbul-demo.blyx`.
2. Type `blyx-bulbul-demo` and select **Bulbul — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
0
1
1
2
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-bulbul)
