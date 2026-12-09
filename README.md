# kudu-common

Shared code for the KUDU Windows apps: [KUDUNMAP](https://github.com/azeembukhariprivate/kudunmap),
[KUDUCOPY](https://github.com/azeembukhariprivate/kuducopy), [KUDURESCUE](https://github.com/azeembukhariprivate/kudurescue),
[KUDUSYNC](https://github.com/azeembukhariprivate/kudusync), [KUDUTREE](https://github.com/azeembukhariprivate/kudutree),
[KUDUDIFF](https://github.com/azeembukhariprivate/kududiff),
[KUDUPST](https://github.com/azeembukhariprivate/kudupst), [KUDUBROWSE](https://github.com/azeembukhariprivate/kudubrowse),
[KUDUTEXT](https://github.com/azeembukhariprivate/kudutext), [KUDUPIX](https://github.com/azeembukhariprivate/kudupix)
and [KUDUPASS](https://github.com/azeembukhariprivate/kudupass).

The same building blocks used to be copied into each app by hand, so a fix made in one app didn't always reach the
others. Now they live here, and a script copies them into every app.

**You don't need this repository to build an app.** Each app's repository holds its own copy of the shared files,
so downloading or cloning an app is all you need.

## What's shared

| File | What it does |
|---|---|
| `Controls/Ui.cs` | Builds the look in code: buttons (with names for screen readers), cards, chips, text styles |
| `Controls/Glyph.cs` | The line icons |
| `Core/ThemeManager.cs` | Loads the light and dark themes and follows Windows' setting |
| `Core/AppInfo.cs` | Version, links, opening files, folders and web pages (with normal rights when the app runs as administrator) |
| `Core/Admin.cs` | Checks for, and restarts with, administrator rights |
| `Core/Unelevated.cs` | Opens things through File Explorer's desktop with normal rights |
| `Core/UpdateChecker.cs` | Asks GitHub for the latest release |
| `Core/Args.cs` | Quotes and splits command-line arguments |
| `Core/Portable.cs` | Portable mode: a `<APP>.portable` file next to the app keeps settings (`SettingsStore`) and files (`Portable.Place`) in a `Data` folder beside it; each app lists what a new portable copy leaves behind in `AppInfo.PortableLeaveOut` |
| `Core/Scripting.cs` | Commands for scripts: reading the command line (`ScriptArgs`), writing results (`ScriptOutput`), the exit codes (`ScriptExit`) |
| `Views/Dialogs.cs` | Message boxes, file and folder pickers |
| `Views/Screenshots.cs` | The self-test's pictures of every window |
| `Views/SafetyNet.cs` | A plain message when the app has to close after an error behind the window |

`cli/` is the console helper: each app's workflow builds it and puts it next to the app as `<APP>.com`. Typed in a
console or a script, `kududiff` finds `KUDUDIFF.com` before `KUDUDIFF.exe`; the helper runs the .exe with the same
command line, waits for it, passes its output on and ends with its exit code (with nothing after the name, it just
opens the app). `sync.py` copies it into each app's own `cli/` folder.

The apps' script commands use the same exit codes: 0 done (for a comparison: the same), 1 done and something was
found (differences, problems), 2 the command line was wrong, 3 it couldn't be done. What they print stays in English,
so scripts can read it, and `--help` lists them.

Each app keeps for itself:
- `Core/AppDetails.cs`: its name and repository (plus anything only it needs, such as KUDUNMAP's Nmap links).
- Its themes (`Themes/*.xaml`), which hold its own colours.
- Its logo.

The shared files use the namespace `KuduApp`; the copy in each app gets the app's own (for example `Kudutree.Core`).

## Changing shared code

1. Change the file in `shared/` here, commit and push. The **Check** workflow copies the change into every app, then
   builds each one and runs its tests, so a change that breaks an app shows up here first.
2. Copy it into the apps (with the apps cloned next to this folder):

   ```
   python sync.py ../kudunmap ../kuducopy ../kudurescue ../kudusync ../kudutree ../kududiff ../kudupst ../kudubrowse ../kudutext ../kudupix ../kudupass
   ```

3. Commit and push each app. Its build tests it again on Windows and, if the version number went up, releases it.

`sync.py` also writes a `.kudu-common` file in each app with the commit it copied and the list of shared files;
files that stop being shared are removed from the apps on the next sync.

## Starting a new KUDU app

New KUDU apps (C# screens, .NET Framework 4.8, like KUDUTREE) use this shared code from the start:

1. **Copy the shared code in.** With the new app cloned next to this folder:

   ```
   python sync.py ../kudunew
   ```

   This copies every file in `shared/` into `src/KUDUNEW/` with the app's namespace, and writes `.kudu-common`.
   Commit both.
2. **Give the app its own details.** Add `src/KUDUNEW/Core/AppDetails.cs`:

   ```csharp
   namespace Kudunew.Core
   {
       /// <summary>This app's own details, next to the shared AppInfo from kudu-common.</summary>
       public static partial class AppInfo
       {
           public const string Name = "KUDUNEW";
           public const string RepoName = "kudunew";
       }
   }
   ```

   Anything only this app needs goes here too (or in its own `partial` file next to a shared class, like
   KUDUNMAP's `Controls/UiNmap.cs`). Its themes (`Themes/*.xaml`, with its own colours) and logo stay its own.
3. **Check the shared code in its build.** Copy the "Shared code matches kudu-common" step from any app's
   `.github/workflows/build.yml` (for example
   [KUDUTREE's](https://github.com/azeembukhariprivate/kudutree/blob/main/.github/workflows/build.yml)) into the new
   app's workflow, after "Is this a new version?", and the "Build the console helper" step after its Build step.
   Add the "Shared code" note to its README too.
4. **Test future changes against it.** Add the app to the `app:` list in this repository's
   `.github/workflows/check.yml`, so every change here is built and tested with the new app as well. (The app needs
   a test project at `tests/KUDUNEW.Tests`, as the others have.)
5. **Add the name rule.** Copy `TRADEMARKS.md` from any app with the new app's name in it, and the line about it at the
   end of the README's licence part: the code is free to copy, the KUDU names and logos are not.

Copying an existing app's layout (project file, `App.cs`, `Themes/`, installer, workflow) and renaming it is the
quickest start; the shared files then come from step 1 instead of being copied.

## Winget

The Windows apps are listed in winget (Windows' own package manager) as `AzeemBukhari.<APP>`, with lower-case short
names, so `winget install kuducopy` works.

- `winget/apps.json` holds each app's winget details: its name, the installer's file name in its releases, Inno
  Setup's product code, the licence, a short description, a longer one and tags. `"send": true` lets it be sent.
- `tools/winget.py check` checks those details and the entries made from them; `check --apps <folder>` also checks
  them against the apps' own installers (the `winget` job in `check.yml` does this on every push).
  `tools/winget.py plan <folder>` makes each app's entry from its latest release (its SHA-256 is the one GitHub keeps)
  and lists what to send.
- `.github/workflows/winget.yml` runs every day and when started by hand. It keeps the entries as a build download
  ("winget-entries") and sends each app marked "send" whose version isn't in winget yet, as a pull request to
  Microsoft's winget-pkgs, with Microsoft's wingetcreate (pinned by its SHA-256, its reporting switched off). It
  needs the `WINGET_TOKEN` secret here: a classic GitHub token with only the "public_repo" scope. Without it nothing
  is sent. A version already waiting at Microsoft, or turned down there, isn't sent again.
- A new app: add it to `winget/apps.json` (and to the `winget` job's list in `check.yml`) with `"send": false`,
  look at its entry in the build download, then set `"send": true`.

## The rule

Don't edit a shared file inside an app: each copy starts with a comment saying it comes from here. Every app's build
runs `python sync.py --check .` against the commit in its `.kudu-common` file and **fails if its copy differs**, and
warns when kudu-common has newer changes that haven't been copied into it yet.

## License

[MIT](LICENSE)

The names and logos aren't part of the licence: a changed copy needs a name and logo of its own. See [TRADEMARKS.md](TRADEMARKS.md).
