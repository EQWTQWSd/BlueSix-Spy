# BlueSix Spy

Standalone Roblox **Remote Spy v3**, **Workspace Explorer v3**, and **Live Scanner** built on top of [BlueSix-Library](https://github.com/EQWTQWSd/BlueSix-Library) (loaded externally via `loadstring`).

![BlueSix Spy Preview](assets/preview.png)

## Loadstring

```lua
local BlueSixSpy = loadstring(game:HttpGet("https://raw.githubusercontent.com/EQWTQWSd/BlueSix-Spy/main/dist/BlueSix_SpyExplorer.lua"))()
```

## Features

- **Remote Spy v3**
  - Collision-free UID keying (safe even under non-memoized `cloneref`) + re-entrancy guard (zero double logs)
  - Stable FIFO order with **in-place stacking** (rows never jump or cut in front while clicking)
  - Outgoing (`__namecall` + direct `FireServer` / `InvokeServer`), Incoming (`OnClientEvent`), and optional Bindables
  - Per-remote & per-argument Ignore / Block rules, return value capture, `Replay`, `Save`, and `hookmetamethod` snippet generator
  - 5 Inspector sub-tabs: `Script` | `Args` (interactive tree with nested table expand & `Instance` jump) | `Hook` | `Caller` (stack, constants, upvalues, `Decompile`) | `Info`
- **Workspace Explorer v4 (Dex-Grade)**
  - Deduplicated root services with `compareinstances` support
  - Virtualized 30-row hierarchy tree with **55 embedded monochrome icons**, child counts, disclosure icons, hover & double-click expand
  - **3D Click-to-Select (`Pick`)**: raycast hover highlight + click any 3D object (`Shift` selects parent `Model`, `Ctrl` multi-picks, `RMB`/`Esc` cancels)
  - **Multi-Selection (`Ctrl+Click` / `Shift+Click`)**: multi-object 3D highlight & batch property editing (shows `—` on conflicting values)
  - **Right-Click Context Menu & Shortcuts**: `Copy (Ctrl+C)`, `Cut (Ctrl+X)`, `Paste Into (Ctrl+V)`, `Duplicate (Ctrl+D)`, `Rename (F2)`, `Group (Ctrl+G)`, `Ungroup (Ctrl+U)`, `Clear Children`, `Delete (Del)`
  - **SaveInstance (`.rbxlx` / `.rbxm`)**: save full place or selected Model/Instance via `saveinstance()`
  - Advanced search (`name`, `is:Class`, `prop:X<1`, `attr:Key`, `tag:Tag`), breadcrumb bar, `Me` / `Char` quick-jumps, and 3D `Highlight` toggle
  - 5 Inspector sub-tabs: `Props` (categorized, expandable `Vector3`/`CFrame`/`UDim2`/`Color3` sub-props, interactive **ColorPicker** popup, searchable **Enum Dropdown**, `API` dump loader, `Hidden` toggle, `Instance` jumps) | `Attrs` (typed attributes + `CollectionService` tags add/remove) | `Events` (`getconnections` + children breakdown) | `Script` (stats + `Require`) | `Actions` (2-column grid)
- **Live Scanner**
  - Scan `Remotes`, `Scripts`, `Nil` instances, and GC `Constants` with one-click jump to Spy / Explorer
- **Dockable, Resizable BlueSix HUDs & Base UI Resizer**
  - Drag any of the **5 Remote Spy** or **4 Explorer** panels out into a floating BlueSix-style HUD (`CanvasGroup`, `Sheen`, 9-slice `Shadow`, spring `UIScale` animations)
  - Freely expand/shrink floating HUDs via the `act_resize` corner handle and drag back into their Base UI slot (tab-scoped)
  - Balanced **Base UI Resizer** (`min 800×520`) syncing workspace height & tree pool live
  - Clean comment-free build (`dist/BlueSix_SpyExplorer.lua`)

## More Screenshots

| Remote Spy | Workspace Explorer |
| :---: | :---: |
| ![Remote Spy](assets/preview_spy.png) | ![Workspace Explorer](assets/preview_explorer.png) |

## Requirements

- Executor supporting `hookmetamethod` / `hookfunction` / `getnamecallmethod` (optional: `decompile`, `getnilinstances`, `getconnections`, `getgc`, `getconstants`, `getupvalues`, `writefile`, `getcustomasset`, `setclipboard`)
- Runtime dependency fetched externally: `EQWTQWSd/BlueSix-Library/main/dist/BlueSix.lua`
