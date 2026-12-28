# Precise Godot
A GitHub Actions build pipeline that compiles double-precision, C#-enabled [Godot Engine](https://github.com/godotengine/godot) 4.4+ versions from source.

I made this to offload Godot's lengthy compilation process from my own PC and let GitHub Actions handle the heavy lifting.

## Features
- Double precision (`f64`)
- C# support out of the box
- Jolt Physics (already built-in on Godot 4.4+)
- Windows and Linux (x86_64)
- Production builds without debug symbols
- Includes Release export template; Debug export templates are optional
- Build caching between runs
- On-demand upstream sync

## Usage
**First-time setup:** add a `SYNC_TOKEN` repository secret containing a fine-grained personal access token with read/write access to **Contents** and **Workflows**. Only the sync workflow needs it.

1. Run **Sync with Official Godot Repo** → pick upstream and target branch (leave the fields blank for the latest version).
2. Run **Build Custom Godot (Windows)** or **Build Custom Godot (Linux)** → pick version branch.
3. Download `godot-<branch>-<os>` from the run's artifacts (kept for 15 days).

The download includes the editor, export templates, `GodotSharp/` and `.nupkg` files. For C# projects, use these packages because the official ones are single precision. Addons built for single precision might not load.

The first builds (cold builds) take significantly longer. Cached repeats are much faster.
