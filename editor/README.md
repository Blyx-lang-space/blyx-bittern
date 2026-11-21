# Blyx Bittern

Plan the next migration only after history, fingerprints and dirty state agree.

This extension includes the Blyx Bittern 0.1.0 source, a runnable example and completions for its public functions. It uses the Blyx Language extension for syntax highlighting and execution.

## Run in the editor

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

## Use Bittern in a project

Extract the starter into a new folder. It contains `main.blyx`, the licensed framework source in `vendor/bittern`, and a VS Code task. With the Blyx 0.2.1 compiler and host toolchain installed, run `blyxc native-run main.blyx` from that folder. Type `blyx-bittern-` in a Blyx file to see the framework completions. [Download the starter ZIP](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-bittern-starter-0.1.0.zip)

[API and input requirements](https://www.blyx-lang.space/packages/bittern) · [Framework source](https://github.com/Rahulchaube1/blyx-bittern/tree/8e77374a87f41d5e27f68e7461d453989b9394d7) · [Report an issue](https://github.com/Rahulchaube1/blyx-bittern/issues)

[GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
