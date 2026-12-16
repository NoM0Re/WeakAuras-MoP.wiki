# Setting up the environment

## Clone the repository

Keep your working copy outside the game folder. Clone [WeakAuras MoP](https://github.com/NoM0Re/WeakAuras-MoP) and check out the branch you want to test.

```sh
git clone https://github.com/NoM0Re/WeakAuras-MoP.git
cd WeakAuras-MoP
```

## Libraries

The 5.22.1 backport includes its dependencies in `WeakAuras/Libs` and `WeakAurasOptions/Libs`. Use the versions from your checkout. The addon loads them in the order specified by its `.toc` and XML files.

## Create symlinks

Exit the game. If you have a packaged copy installed, back up those addon folders and move them outside `Interface\AddOns` before creating links with the same names.

In the original MoP client, create one directory link per addon under `Interface\AddOns`. Each link points to the matching folder in the repository.

| Folder | Purpose |
| --- | --- |
| `WeakAuras` | Core addon |
| `WeakAurasOptions` | Configuration window |
| `WeakAurasArchive` | Aura history |
| `WeakAurasTemplates` | Creation templates |
| `WeakAurasModelPaths` | Model browser data |
| `WeakAurasStopMotion` | Stop motion support |
| `APIDocumentation` | Optional 5.4.8 API reference |

On Windows, open **Command Prompt** as administrator. Adjust the two paths, then run the loop directly in the prompt.

```cmd
set "REPO=C:\Projects\WeakAuras-MoP"
set "ADDONS=D:\Games\WoW 5.4.8\Interface\AddOns"
for %A in (WeakAuras WeakAurasOptions WeakAurasArchive WeakAurasTemplates WeakAurasModelPaths WeakAurasStopMotion APIDocumentation) do mklink /D "%ADDONS%\%A" "%REPO%\%A"
```

Verify that `Interface\AddOns\WeakAuras\WeakAuras.toc` opens the file from your checkout. Start the client, enable the addons and open `/wa`. Use `/reload` to pick up edits to existing Lua files. Restart the client after adding new addon folders.

## Editor and validation

Use an editor set to Lua 5.1 and UTF-8. The target client is the original MoP 5.4.8 build 18414 with interface number `50400`. Check API calls against that client’s FrameXML. MoP Classic uses a different API.

Install [Luacheck](https://github.com/luarocks/luacheck) with LuaRocks if needed. Run the checks from the repository root.

```sh
luarocks install luacheck
luacheck . -q
git diff --check
```

Luacheck reads `.luacheckrc`. The Lua language server uses `.luarc.json` for editor diagnostics. Test changes in the client before submitting them. See the [contributing guidelines](https://github.com/NoM0Re/WeakAuras-MoP/blob/main/CONTRIBUTING.md) for the project’s scope.
