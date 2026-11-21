## Decide whether the next database migration can run

Returns [can apply next, next available version, pending count, changed fingerprints]. This preflight consumes an exported history and executes no SQL. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `bittern-demo.blyx`.
2. Type `blyx-bittern-demo` and select **Bittern — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
1
5
1
0
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-bittern)
