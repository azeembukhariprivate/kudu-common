# kudu-common

Shared code for the KUDU Windows apps (KUDUNMAP, KUDUCOPY, KUDURESCUE, KUDUSYNC, KUDUTREE, KUDUDIFF, KUDUPST, KUDUBROWSE, KUDUTEXT, KUDUPIX, KUDUPASS). It is a code
repository, not a library or package: `sync.py` copies the files in `shared/` into each app, replacing the namespace
`KuduApp` with the app's own, and records the kudu-common commit in the app's `.kudu-common` file.

## Working with Azeem (the owner)

- **Branches:** work on `main` and push to `main`. Ask before creating any other branch.
- **New features:** first say what you understood, and ask your doubts and suggestions, one question at a time.
  Only start building when Azeem says "build".
- **Look:** keep the app's current look. No redesigns unless asked.
- **About window credit:** "Made by Azeem, with Claude and ♥" (the heart in the accent colour). Keep it.
- **Commits:** author `Azeem Bukhari <12558389+azeembukhariprivate@users.noreply.github.com>`. Clear messages that say
  what changed and why. Don't put AI model names or versions in commits, code or docs.
- **Words:** the app's text, README and release notes use plain everyday words, not technical jargon.
- **Before pushing:** build and run the tests locally, and re-read the diff. After pushing, watch the GitHub Actions
  build until it's green; fix failures, never skip or disable a test to get green.

## How to change shared code

1. Edit the file in `shared/` (keep it free of anything app-specific; apps put their details in `Core/AppDetails.cs`).
2. Commit and push here.
3. Run `python sync.py ../kudunmap ../kuducopy ../kudurescue ../kudusync ../kudutree ../kududiff ../kudupst ../kudubrowse ../kudutext ../kudupix ../kudupass`, then build, test,
   commit and push each app. Each app's build fails if its copy differs from the kudu-common commit it names.
4. `.github/workflows/check.yml` builds and tests every app with the current shared code. A new app gets added to its
   matrix (and to the README lists).

KUDUPACK and KUDUCK don't use kudu-common.

## Commands for scripts

`shared/Core/Scripting.cs` (`ScriptArgs`, `ScriptOutput`, `ScriptExit`) and the console helper in `cli/` (built as
`<APP>.com` next to each app) let every app run commands without a window: exit codes 0 done, 1 something found, 2
wrong command line, 3 couldn't be done. Each app's commands are its own (`Core/Commands.cs`), run by `Program.Main`
before anything else; their output stays in English (the file carries "lang.py: only Lang.T texts").

## Portable mode

`shared/Core/Portable.cs`: a `<APP>.portable` file next to the exe (the workflows put it in the portable zip) makes the
app keep its settings in `Data\settings.txt` (`SettingsStore.Get/Set`, which the apps' `Settings` and `LangUi` use
instead of the registry) and its files in `Data\` (`Portable.Folder`, `Portable.Place`). `Portable.Start()` is the
first line of `Main`: a new portable copy brings this PC's settings and files, leaving out
`AppInfo.PortableLeaveOut` (lower-case names; each app's in its `Core/AppDetails.cs`). Each app's tests have
`PortableTests`, and its self-test a "Portable mode" step.

## Other languages

`shared/Core/Lang.cs` puts a text into the chosen language (English, Malayalam, Hindi, Spanish, French, Arabic, German, Tamil) and
`shared/Views/LangUi.cs` does it to every window as it's shown, so the apps' code stays in English. Each app keeps its
texts in `src/<APP>/Lang/<code>.txt` (English, a tab, the translation; `{0}` where something is filled in), made with
`python tools/lang.py list|merge|check ../<app>`. A text built from pieces needs `Lang.T` on each piece. Words every app
uses are in `shared/Core/LangCommon.cs`. The credit "Made by Azeem, with Claude and ♥" stays in English. Azeem checks the
Malayalam.

## Starting a new KUDU app

Follow the "Starting a new KUDU app" checklist in README.md. Azeem creates the GitHub repository; Claude can't.

## Where things stand (9 December 2026)

- **No new apps for a while** (Azeem). Don't start or suggest new apps until he asks; the list waits in `IDEAS.md`.
- Latest work: KUDUPACK 1.8 (open and make OpenPGP/age locked files, more kinds of file) and 1.9 (make ISO disc images),
  both released and green.
- Waiting on Azeem: checking the Malayalam of KUDUPACK's newest texts (76 from 1.8, 13 from 1.9, at the end of
  `src/KUDUPACK/Lang/ml.txt`); trying a .gpg file, "Lock it for sharing" and making an ISO in the real window; finishing
  his testing of the apps, after which winget can go ahead (see "Winget").

## Ideas for later

`IDEAS.md` is the pending list of additions to the apps and possible new apps. Take them one at a time when Azeem asks;
when one is built, move it to "Done" there with its version.

## Winget

The Windows apps are listed in winget as `AzeemBukhari.<APP>` (short names in lower case). `winget/apps.json` holds
their details; `.github/workflows/winget.yml` sends each new version by itself every day (README.md, "Winget"). The
first listings go one at a time: KUDUCOPY first, the other 12 once it's merged. Set an app's `"send"` to true only
after Azeem has seen its entry.

**On hold (Azeem, 25 November 2026):** Azeem is still testing the apps. Don't mark any app `"send"` and don't ask for the
token until he says the testing is done. The daily run only makes the entries to look at; it sends nothing.
