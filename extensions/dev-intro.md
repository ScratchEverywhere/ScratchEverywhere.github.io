# Developer Intro to Custom Extensions

Custom extensions come in three forms: **Lua extensions**, **JavaScript
extensions**, and **native extensions**. Native extensions are more powerful as
they have direct access to the SE! source code, and are best used for complex
blocks or those with strict performance requirements. Lua extensions are better
for simple blocks, as they are easy to program. JavaScript extensions are
compatible with most Scratch editors, but not all features of JavaScript
extensions work in Scratch Everywhere!.

## Lua Extensions

> [!IMPORTANT]
> Lua extensions are deprecated in favor of JavaScript extensions. They may
> break or stop working in future versions of Scratch Everywhere!.

Lua extensions are broken into two parts: the Lua code itself and a metadata
JSON file. As an example, here's the `meta.json` for the JSON extension:

```json
{
  "$schema": "https://raw.githubusercontent.com/ScratchEverywhere/seec/refs/heads/main/schema.json",
  "core": false,
  "id": "skyhigh173JSON",
  "name": "JSON",
  "description": "Handle JSON strings and arrarys.",
  "permissions": []
}
```

The format of this file can be found in the schema file.

Compiling a Lua extension is done with
[seec](https://github.com/ScratchEverywhere/seec).

## Native Extensions

Native extensions require that you are able to compile SE! itself. In order for
a native extension to work on Scratch Everywhere!, it must be built on the
**same system**, using the **same compiler** and the **same arguments**, with
the **same version of Scratch Everywhere!**.

## JavaScript Extensions

Both sandboxed and unsandboxed JavaScript extensions run out of the box in
Scratch Everywhere!, with one caveat: any extension that touches the **DOM or
renderer** will likely not work. This is a limitation of Scratch Everywhere!,
and it is unlikely to be fixed.
