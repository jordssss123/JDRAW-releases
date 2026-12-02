# JDRAW

Automatic 2D drawings for **Autodesk Inventor 2025 and later**: views, sheet size and scale, view breaks,
dimensions, notes, parts lists and balloons, from one click.

This page only hosts the installers. The source code is not public.

## Download

Get the latest **JDRAW-Setup-x.y.z.exe** from [Releases](../../releases/latest).

## Install

1. Close Inventor.
2. Run `JDRAW-Setup-x.y.z.exe`. It installs for your Windows user only and needs no administrator rights.
3. Start Inventor. A **JDRAW** tab appears on the part, assembly and drawing ribbons.

The installer is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Click
**More info → Run anyway**.

Command line: `/quiet` installs with no window, `/uninstall` removes JDRAW, and `/uninstall /quiet /removesettings`
also deletes your settings. `/?` lists the switches.

## Requirements

- Windows 10/11, 64-bit
- Autodesk Inventor 2025 or later (JDRAW uses the .NET 8 runtime that Inventor installs)

## Commands

| Button | Where | What it does |
|---|---|---|
| Create | Part, Assembly | Makes drawings. For assemblies, asks for the scope first. |
| Settings | Part, Assembly, Drawing | All options, with per-project profiles. |
| Update | Drawing | Refreshes parts lists, titles and missing balloons on existing drawings. |
| Breaks | Drawing | Re-plans the view breaks after the model changed, and breaks main views that are now long enough. Only the breaks change. |

## Update / uninstall

- To update, run the newer installer with Inventor closed. It replaces the installed version.
- To uninstall, open **Settings → Apps → Installed apps → JDRAW**. Your settings (`%APPDATA%\JDRAW`) are kept
  unless you tick "Also remove my JDRAW settings".
