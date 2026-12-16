# Introduction to Custom Extensions

> [!WARNING]
> Custom extensions are a **work-in-progress**.

**Custom extensions** are a way to add new blocks and functionality to the
Scratch Everywhere! runtime that can be used in your projects.

Not all platforms support custom extensions. See the
[limitations page](/limitations.md#platform-specific) for a list of platforms
that do.

Custom extensions come in three forms: **Lua extensions**, **JavaScript
extensions**, and **native extensions**. Native extensions are more powerful,
while Lua extensions are simpler to use. JavaScript extensions are also
supported in most Scratch editors, making testing them easy.

## Installation

### Lua Extensions

> [!IMPORTANT]
> Lua extensions are deprecated in favor of JavaScript extensions. They may
> break or stop working in future versions of Scratch Everywhere!.

Lua extensions must be compiled before they are installed. Use
[seec](https://github.com/ScratchEverywhere/seec) to compile them:

```sh
seec -i /path/to/extension/main.lua -m /path/to/extension/meta.json -o /path/to/output/extension.see
```

Alternatively, to compile all of the available Lua extensions, use
`bun build.ts` in the root directory of the Lua extension repository:

```sh
git clone https://github.com/ScratchEverywhere/lua-extensions
cd lua-extensions/
bun build.ts
```

The resulting `.see` files can be found in the `bin` folder.

Place the `.see` files in your Scratch Everywhere! folder
(`scratch-everywhere/extensions`) and they will be automatically loaded when a
project uses them!

### JavaScript Extensions

JavaScript extensions can be installed by dragging the `.js` file into your
Scratch Everywhere! folder (`scratch-everywhere/extensions`). They will be
automatically loaded when a project uses them.

> [!IMPORTANT]
> Not all JavaScript extensions are compatible with Scratch Everywhere!. In
> particular, any extension that touches the **DOM or renderer** will not work.

#### Permissions

JavaScript extensions are sandboxed, and Scratch Everywhere! will ask for your
permission before a project can do any of the following:

- Download and run JavaScript extensions from the Internet (the addresses are
  shown in the prompt).
- Use the network (send and receive data over the Internet).
- Open a URL in your browser (only available on platforms with a desktop
  windowing system, such as PC).

You can choose to deny the request, allow it, or always allow it for that
project. On builds without the menu, requests to use the network and to download
extensions are allowed automatically.

#### Downloading JavaScript Extensions from TurboWarp

Scratch Everywhere! automatically downloads extensions from
[TurboWarp's extension gallery](https://extensions.turbowarp.org/) when needed.
However, if you are offline or on a platform that does not support downloading
files from the Internet, you can manually install them:

1. Find the extension you would like to use
2. Click "Copy URL"

![Copy URL button in the extension gallery](/pictures/copy-url.png)

3. Paste the URL into your browser
4. On the resulting page, right click -> Save Page As...

> [!NOTE]
> The option to save the current page may differ between browsers.

![Save Page As... button in Firefox](/pictures/savepageas.png)

5. Navigate to your Scratch Everywhere! folder (`scratch-everywhere/extensions`)
6. Save the file

You can now load this extension in Scratch Everywhere!.
