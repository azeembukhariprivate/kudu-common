# Ideas for later

The pending list for the KUDU apps: additions to the apps already built, and possible new apps. Nothing here is agreed
yet. We take them one at a time: Claude says what it understood, asks its questions one at a time, and builds only when
Azeem says "build". When something is built, move it to "Done" at the end with its version.

## Additions to the apps already built

### KUDUPST (Outlook files)
- [x] Open several files at once and search across all of them. (1.3)
- [x] Find duplicate emails, and export without the copies. (1.7)
- [x] Show whole conversations together. (1.8)
- [x] Save the results as a new PST file that Outlook can open. (1.4)

### KUDURESCUE (getting deleted files back)
- [x] Preview more kinds of files (videos, Office documents) before getting them back. (1.5)
- [x] Repair photos and Office files that come back only partly whole. (1.5)
- [x] More kinds of drives (memory cards and USB sticks formatted on a Mac or a camera). (1.7)

### KUDUTREE (what's taking up space)
- [x] A "safe to clean" list: temporary files, old Windows update leftovers, browser caches, with how much space each
      gives back (to the Recycle Bin). *(Done in KUDUTREE 1.2.)*
- [x] Find photos that look alike, not only exact copies. (1.5)
- [x] Watch a folder over time ("Downloads grew 4 GB this month"). (1.7: the "Over time" tab)
- [x] Clean up old setup files and files downloaded twice in the Downloads folder. (1.6)

### KUDUSYNC (keeping folders in step)
- [x] Keep earlier versions of changed files, so a backup can go back in time. *(Done in KUDUSYNC 1.2: "Earlier versions".)*
- [x] Back up to a NAS or network share, reconnecting by itself. (1.7)
- [x] A notification when a scheduled backup fails. (1.4; email left out)
- [x] Restore everything from a backup in one go, for when a PC dies (which backup, from when, where to). (1.6)

### KUDUCOPY (fast copying)
- [x] Check copies byte for byte after copying, with a report. *(Already in KUDUCOPY: "Verify copies", "Save checksums…".)*
- [x] A queue for several copy jobs; pause, and carry on after a restart. *(Already in KUDUCOPY: jobs wait their turn, Pause/Resume, restartable mode.)*
- [x] Limit the speed so the network stays usable. *(Already in KUDUCOPY's advanced options.)*

### KUDUPACK (archives)
- [x] Repair damaged ZIP files. (1.4)
- [x] Open an archive inside an archive in one step. (1.5)
- [x] Find which archive in a folder holds a given file. (1.3)
- [x] Split and join big archives (for email or USB sticks). *(Already in KUDUPACK: "Split into parts"; split archives open and extract.)*
- [x] Open and make files locked with OpenPGP (.gpg) or age (.age), and open more kinds (.zst, .vhdx, .vmdk, .msi and others). (1.8)
- [x] Make ISO disc images from files and folders (window and command line). (1.9)

### KUDUDIFF (comparing files)
- [x] Compare two folders. (1.2)
- [x] Compare Word, Excel and PDF files as text (and PowerPoint, .odt, .ods, .odp). (1.3)
- [x] Ignore spaces, upper/lower case, or lines matching a pattern. *(Already in KUDUDIFF's comparison options.)*
- [x] Three-way merge. (1.5)

### KUDUNMAP (network scans)
- [x] Save scans and compare them ("a new device appeared", "port 3389 opened"). (1.0)
- [x] A drawing of the network. (1.1)
- [x] Scheduled scans with alerts. (1.1)
- [x] A note in plain words on what each open port could risk. (1.1)
- [x] "Is my router safe?": a one-click check of the router with plain advice. (1.4)

### KUDUCK (images and PDFs)
- [x] Copy text from pictures and scanned PDFs (Windows' own text recognition). (1.3)
- [x] Fill in and sign PDF forms. (1.3)
- [x] Make PDFs smaller. *(Already in KUDUCK: Compress PDF.)*
- [x] Resize and watermark many photos at once. (1.5)
- [x] Put PDF pages in order by dragging. (1.7)
- [x] PDF pages as pictures (JPG or PNG), for the screen or for printing. (1.6)

### KUDUBROWSE (web browser)
- [x] Tabs down the side (a list on the left, for many tabs). *(Done in 1.3.)*
- [x] Find any tab (Ctrl+Shift+A): open tabs, recently closed tabs, bookmarks and history by typing a few letters. *(Done in 1.4.)*
- [x] Saved tab sets ("Work", "Trip planning"): put a set of tabs away and open them all again later. *(Done in 1.9.)*
- [x] Mute a tab, with a sound icon on tabs that are playing. *(Done in 1.3.)*
- [x] A video in a small floating window that stays on top. *(Done in 1.5.)*
- [x] Dark pages everywhere: turn any site dark, even ones without a dark look. *(Done in 1.6.)*
- [x] Read later: keep a page to read afterwards, saved so it opens without the internet. *(Done in 1.9.)*
- [x] Two-step sign-in codes (the 6-digit codes that change every 30 seconds) in the password manager, filled in with
      the password. *(Done in 1.7.)*
- [x] Secure connections only: warn before opening a site without https. *(Done in 1.9.)*
- [x] Clear when closing: forget cookies and history when the browser closes, for some sites or all. *(Done in 1.9.)*
- [x] A page of what each site may use (camera, microphone, location, notifications), with a way to take it back. (1.11)
- [x] Chrome extensions (the engine can load them). *(Extensions can read the pages you visit, so this needs care to
      keep the "collects nothing" promise.)* (1.15)
- [x] The same bookmarks and passwords on two PCs without an account: an encrypted copy in a folder you choose
      (OneDrive, Google Drive). (1.14)
- [x] Sites as apps: WhatsApp Web or Gmail in its own window with its own taskbar icon. (1.13)
- [x] Send a page to your phone with a QR code of its address. (1.12)

Suggested first: tabs down the side, find any tab, mute a tab, the floating video and dark pages; then the sign-in codes.

### KUDUTUNES (music into notes; a web app)
- [x] Sheet music (the five-line staff), which needs the beat and bar lines worked out. (1.2)
- [x] A split between two instruments: a dividing line you set, and moving single notes across. (1.2)
- [ ] Tidy the timing so notes line up with the beat; move everything to another key.
- [ ] Live listening; printing.
- [ ] Other languages, like the Windows apps (left for later, Azeem's choice).

### KUDUTEXT (speech to text)
- [x] Say who is speaking (on the PC, with a small model). (1.2)
- [x] A short summary of a long recording (on the PC, with a model downloaded once). (1.4)

### All the apps (through kudu-common)
- [x] Other languages for the apps' text. (November 2026)
- [x] Command-line options, for scripts. (December 2026; see Done)
- [x] A portable mode that keeps settings next to the app instead of in the registry. (December 2026; see Done)

The three suggested first (KUDUTREE's "safe to clean" list, KUDUSYNC's earlier versions of files, KUDUPST's search across files) are done.

### KUDUPIX (photos and videos)
- [x] A map of where photos were taken (pins from the place stored in photos; map pictures from OpenStreetMap, the only
      part that goes online, and only while the map is open, after asking once). (1.4)
- [x] People: find faces, group the same person, name them once (on the PC with a small face model, nothing sent). (1.1)

## New apps

### For everyone (things people usually pay for)
- [ ] **KUDUCLONE**: copy Windows to a new SSD, or make a full disk backup image and restore it. *(Riskiest to build;
      needs the most testing.)*
- [ ] **KUDUSHRINK**: make videos smaller, convert them, cut a clip, take out the sound (built on FFmpeg, with simple
      choices instead of settings).
- [ ] **KUDUHEALTH**: drive and SSD health, battery wear, temperatures, what slows down starting up, in plain words.
- [ ] **KUDUDROP**: send files between your own devices on the same network; no cloud, no account, no size limit.
- [ ] **KUDUSNAP**: screenshots with arrows and blur, whole scrolling pages, short screen recordings, copying text from a
      picture.
- [ ] **KUDUREMOVE**: uninstall apps completely, leftover files and settings included, with an undo.
- [ ] **KUDUMAIL**: back up a Gmail or Outlook.com mailbox to the PC (to read and search with KUDUPST).
- [x] **KUDUVAULT**: an offline password manager with a strongly encrypted file only you hold. *(Very sensitive: only
      with extra care.)* Done as KUDUPASS 1.0 (see "Done").
- [ ] **KUDURENAME**: rename thousands of files at once by pattern, date taken or music details, with a preview.

### Web apps (run in the browser, nothing uploaded, like KUDUTUNES)
- [x] **A PDF editor**: change text, put pages in order, fill in forms and sign, all in the browser. *(Online PDF sites
      either charge or upload your files.)* Done as KUDUPDF 1.0.
- [x] **A background remover and photo enlarger**: paid sites charge per picture; free models now run in a browser.
      Done as KUDUCUT 1.0.
- [x] **A teleprompter with recording**: the script scrolls while the camera records; the video is saved on the device.
      Done as KUDUCUE 1.0.
- [x] **An invoice and receipt maker**: kept on the device, saved as PDF. *(Small traders pay monthly for this.)* Done
      as KUDUBILL 1.0.
- [x] **A resume builder** that doesn't ask for money at the download step. Done as KUDUCV 1.0.

### For technical people
- [ ] **KUDULOG**: Windows event logs (.evtx, our own reader) and text logs on one timeline, with instant search, filters,
      ready-made checks (failed sign-ins, new services, unexpected restarts) and export.
- [ ] **KUDUSTART**: everything that starts with Windows (apps, services, scheduled tasks, drivers, add-ons): who signed
      it, turning things off safely with an undo, and comparing with an earlier snapshot.
- [ ] **KUDUDATA**: open huge CSV, JSON and SQLite files straight away: a table, filters, search, saving a filtered part.

Suggested next, when new apps are wanted again: KUDUSHRINK, KUDUSNAP and KUDUREMOVE (wanted by many, low risk). The
PDF editor web app is done (KUDUPDF). KUDUCLONE only once there are people to test them: mistakes there cost people their data.

**On hold (Azeem, November 2026, said again 9 December 2026): no new apps for a while. Don't start or suggest
new apps until Azeem asks; the apps already made are improved first.**

## Agreed next for the apps already made (November 2026)

In this order, each as its own version:

1. **KUDUCK**: starts in the notification area (by the clock) with no duck on the desktop; the duck is something to
   switch on, and can be made bigger or smaller.
2. **KUDUPST**: save as a new PST file that Outlook can open.
3. ~~Other languages in every app, Malayalam among them.~~ Done (see below).
4. **KUDURESCUE**: preview before getting files back; repair photos that come back only partly whole.
   Done in KUDURESCUE 1.5 (agreed 17 November 2026): the preview also shows a still picture from videos, the first
   page of PDFs, the text of Word, Excel and PowerPoint files, and the name and length of music (all on the PC). Partly
   whole JPEG and PNG photos and Word, Excel and PowerPoint files are repaired: the file as found is kept, plus
   "name (repaired).ext" next to it (photos: the surviving part, the rest grey; Office: whatever text, sheets or slides
   can still be read).
5. **KUDUSYNC**: say so when a scheduled backup fails.
   Done in KUDUSYNC 1.4 (agreed 17 November 2026): a failed scheduled backup, or one that hasn't run for longer
   than its schedule, gets a notice that stays: the notification stays in Windows' notification centre, the tray icon
   turns red, and the main window shows a banner until it's opened. "Done, with problems" gets the same, in orange,
   saying how many files were skipped and why, with a way to run it again.
6. **KUDUCK**: fill in and sign PDF forms; copy text from pictures and scanned PDFs.
   Done in KUDUCK 1.3 (November 2026, choices made by Claude as Azeem asked): the filled form stays fillable; the
   signature is a picture put on the page (drawn, typed or from a file), not a digital certificate; text found in
   scans can be copied, or saved as a searchable PDF.
7. **KUDUDIFF**: compare two folders; compare Word, Excel and PDF files as text.
   Agreed with Azeem (15 November 2026), two versions. 1.2 (done, released) compares two folders: one tree of
   every file and subfolder marked same / different / only left / only right (the same ones can be hidden); files of
   the same name are compared by their contents (different sizes are different at once); double-click a text file for
   the side-by-side view; arrows copy a file or folder across, asking before replacing and keeping name.bak, never
   deleting; a usual list left out by default (.git, .svn, node_modules, bin, obj, Thumbs.db, desktop.ini), changed in
   Settings, with a switch to show everything; saved as a web page report. 1.3 then compares Word, Excel and PDF as text.
   1.3 done (23 November 2026): .docx, .xlsx, .pptx, .pdf, .odt, .ods and .odp compared as text, look only; Excel row by
   row with formulas on a switch; Word text, tables, headers, footers and footnotes; slides with their notes; PDF page by
   page; scans and pre-2007 files said so plainly.
8. **KUDUTEXT**: say who is speaking.
   Done in KUDUTEXT 1.2 (November 2026, choices made by Claude as Azeem asked): Speaker 1, Speaker 2... on each line in
   .srt, .vtt and .txt; the number found by itself or chosen (2 to 6); names given and lines moved in Check text; a
   27 MB voice model downloaded once, everything on the PC.
9. **KUDUTUNES**: sheet music; a split between two instruments.
   Done in KUDUTUNES 1.2 (23 November 2026, choices made by Claude as Azeem asked): a treble and bass staff on the
   piano roll's time line; beat (following tempo changes), bars and key found by themselves and settable; MusicXML out;
   a dividing line dragged in the roll and "Other part" (P); each instrument its own staff, MIDI track, sound and tabs.

Then: listing the apps in winget (agreed 24 November 2026: each new version sent by itself from kudu-common every day; KUDUCOPY first, the other 11 once it is merged; built, but on hold until Azeem finishes testing the apps), and perhaps the Microsoft Store.

## Done

- **A portable mode in every app through kudu-common** (choices made by Claude as Azeem asked): the portable zip now
  carries a `<APP>.portable` file, and a copy run from it (on a USB stick, say) keeps its settings in
  `Data\settings.txt` and everything it saves in `Data\` next to it, instead of the registry and %LocalAppData%
  (`shared/Core/Portable.cs`: `Portable`, `SettingsStore`). Its first start brings along the settings and files the app
  already has on that PC, leaving out what is big or made again (`AppInfo.PortableLeaveOut`). Things that make Windows
  itself do something (Explorer's menu, starting with Windows, scheduled tasks, file types) still go into Windows when
  switched on. Deleting the .portable file goes back to the usual places. KUDUTREE 1.9, KUDUDIFF 1.7, KUDUCOPY 1.7,
  KUDUNMAP 1.6, KUDURESCUE 1.9, KUDUSYNC 1.9 (its pairs and logs were already kept there; now its settings too),
  KUDUPST 1.10, KUDUBROWSE 1.17 (sign-ins to websites stay with the PC; saved passwords are locked to the Windows
  account, so on another PC they're set aside, not lost), KUDUTEXT 1.6 (models and FFmpeg are downloaded again),
  KUDUPIX 1.6, KUDUPASS 1.2 (Windows Hello stays with its PC), and KUDUPACK 1.6 (its own copy of `Portable.cs`, as
  with `Lang.cs`; it keeps only settings). KUDUCK 1.8, which doesn't use kudu-common, has its own `Services/Portable.cs`
  for its settings.json and saved signature, and its first portable zip; a portable copy's Update opens the release
  page instead of running the installer.

- **Commands for scripts in every app through kudu-common** (choices made by Claude as Azeem asked): each app has
  commands that run without a window, print plain English lines a script can read and end with the same exit codes
  (0 done, 1 something found, 2 wrong command line, 3 couldn't). They share `Core/Scripting.cs` and a small console
  helper (`cli/`, built as `<APP>.com` next to the app, so a console waits for it and gets its output); each build tries
  it from PowerShell and a batch file, and the self-tests run the commands too. KUDUDIFF 1.6 `--compare` (files and
  folders, patch and report); KUDUTREE 1.8 `--size` and `--duplicates` (and `--remember` for "Over time"); KUDUSYNC 1.8
  `--sync`/`--all` and `--list`; KUDUCOPY 1.6 `--copy`, `--move`, `--mirror` and `--compare`; KUDUNMAP 1.5
  `--run-scan` and `--check-router`; KUDUPST 1.9 `--folders`, `--search` and `--export`; KUDUTEXT 1.5 `--transcribe`;
  KUDURESCUE 1.8 `--drives`, `--find` and `--recover` (never onto the drive being read); KUDUPIX 1.5 `--list`,
  `--export`, `--albums`, `--tags`, `--people`; KUDUBROWSE 1.16 `--bookmarks` (also as a bookmarks file for other
  browsers), `--history`, `--read-later`, `--tab-sets` (only reading; nothing sent); KUDUPASS 1.1 `--generate` (new
  passwords and passphrases; the command line never opens a password file or takes a password). Things that would
  delete, or that need a password, were left to the windows. KUDUPACK and KUDUCK, which don't use kudu-common, got
  their own copies of `Scripting.cs` and `cli/`: KUDUPACK 1.7 `--list`, `--extract` (files already there kept unless
  asked; never outside the folder), `--test`, `--create`, `--find` and `--repair`; KUDUCK 1.9 `--resize`, `--convert`,
  `--watermark`, `--merge`, `--split`, `--compress-pdf`, `--images-to-pdf` and `--pdf-to-images` (results never over
  the originals). Password-protected archives and PDFs are left to their windows.

- **KUDUTEXT 1.4** (choices made by Claude as Azeem asked): a short summary of a finished file, made on the PC so
  nothing leaves it. A *Summary* button on each finished row opens a window that writes what it's about, the main points
  and anything to do. The summary model (Qwen3, 2.5 GB, Apache-2.0, checked by its checksum) is downloaded once, the
  first time; llama.cpp's server, built from its source by the workflow, reads the text on this PC and closes with the
  app. Long recordings are read part by part and the notes put together. The summary is kept for next time, can be
  changed, copied or saved as a text file, and Settings can remove the model. The self-test makes real summaries with a
  small model.
- **KUDUBROWSE 1.15** (choices made by Claude as Azeem asked): Chrome extensions, from the Chrome Web Store (paste the
  extension's address; the package is downloaded from Google only then) or from an unpacked folder. Before one is
  added, a window says in plain words what it will be able to do, warns that extensions are made by others and can
  send what they see, and says when it comes from a folder nobody has checked. Store packages are checked before
  anything is unpacked: the id must be the one asked for and come from the key that signed it, so a changed or swapped
  package is refused; the extension keeps its store id. They never run in private windows. As the engine has no
  toolbar for them, an extension's pop-up and options open in a tab. Menu › Extensions turns them on and off and
  removes them (with what they kept).
- **KUDUBROWSE 1.14** (choices made by Claude as Azeem asked): Settings › Your other PCs keeps one encrypted copy of the
  bookmarks and passwords in a folder the PCs share (OneDrive, Google Drive, a USB stick, a NAS), locked with a sync
  password chosen once and typed on each PC (at least 12 letters; never kept, only the keys made from it, locked to the
  Windows user). AES-256, with every byte checked before opening. Each PC merges with the copy and with what was there
  at its last sync, so additions, changes and removals reach the other PCs; a change beats a removal, a password
  changed on two PCs takes the later one. Extra copies a cloud drive makes are merged and removed; a copy locked with
  another password is never written over. No account, and the browser itself sends nothing anywhere.
- **KUDUBROWSE 1.13** (choices made by Claude as Azeem asked): "Make this site an app..." in the menu turns the page into
  an app: its own window with no tab strip, its own name (suggested from the page's title), the site's picture (else
  its first letter), its own button on the taskbar, and a shortcut in the Start menu's "KUDUBROWSE apps" folder (and on
  the desktop when ticked). It opens in the room it was made in, remembers where its window was, and sends new tabs and
  links that open a window to the browser. "Site apps" lists them to open or remove; uninstalling removes only the
  shortcuts that still start an app.
- **KUDUBROWSE 1.12** (choices made by Claude as Azeem asked): "Open on your phone" (the menu, a tab's right-click menu,
  and About) shows the page's address as a QR code to point a phone's camera at. The code is made on the PC by the
  browser's own QR maker (checked square for square against another one), so nothing is sent anywhere. Pages on the home
  network get a note that the phone must be on the same Wi-Fi; the address can be copied and the code saved as a picture.
- **KUDUDIFF 1.5** (choices made by Claude as Azeem asked): "Merge" puts together two changed copies of a file using the
  original they came from. Changes made on one side only, or the same way on both, are taken by themselves; each
  conflict shows both copies with Use yours / Use theirs / both / the original / Write it yourself. Save as a new file,
  or over yours (the old one kept as .bak); undecided conflicts are saved with Git's usual marks. It also works as Git's
  merge tool (`--merge original yours theirs --output result`).
- **KUDUPACK 1.4 and 1.5** (choices made by Claude as Azeem asked): "Repair a ZIP…" saves every file that's still whole
  in a damaged ZIP (also one cut short, or with its list of files gone) into "name (repaired).zip" beside it, and says
  which files couldn't be saved and why; the damaged file is never changed. It's also offered when a ZIP won't open or
  its test finds errors. An archive inside an archive opens in the same window with a double-click; "Back to …" goes
  back out, and extracting from it goes next to the archive first opened.
- **KUDUSYNC 1.7** (choices made by Claude as Azeem asked): when a network folder goes away in the middle of a sync,
  KUDUSYNC waits for it (about two minutes for a scheduled backup), connects again and carries on from the file it was
  on. A network drive that's asleep is woken up (its address is noted while it's reachable; only on the home or office
  network). A scheduled backup that couldn't reach its folder runs by itself once the folder is back (checked every 5
  minutes by the icon by the clock). Drive letters for network folders are kept as the folder's network path, so a
  scheduled backup works before the letter is connected.
- **KUDURESCUE 1.7** (choices made by Claude as Azeem asked): Mac OS Extended drives are read directly, deleted files
  coming back with their names and folders from older copies of the drive's list of files (in its journal and parts no
  longer used); APFS drives go to Deep scan. "Drives with no letter…" lists every disk, so a card Windows can't read
  (and gives no letter) can still be chosen; while a whole disk is scanned, none of its drives can take the recovered
  files. Cameras use FAT32 or exFAT, which were already read.
- **KUDUPST 1.8** (choices made by Claude as Azeem asked): "Show the whole conversation" in the list's right-click
  menu lists an email with the ones before and after it, oldest first, from every open file. Emails go together when one
  answers another, when Outlook marked them as one conversation, or when a reply has the same subject as an earlier email
  and someone in common (so newsletters with the same subject stay apart).

- **KUDUPASS 1.0** (new app, its own repository `kudupass`, December 2026, choices made by Claude as Azeem asked): a
  password manager with no account and no server. One `.kudupass` file locked with XChaCha20-Poly1305 and Argon2id
  (libsodium), an emergency sheet for a forgotten master password, an optional key file, spare copies, changes from two
  PCs joined, sign-in codes, cards and notes, a password maker and check (with an optional leak check), Windows Hello,
  typing into the window behind, CSV in from browsers and password apps, a KeePass copy out. It hasn't had an outside
  security review yet; one is worth getting before people rely on it.

- **German and Tamil** in all 12 Windows apps (KUDUNMAP 1.3, KUDUCOPY 1.5, KUDURESCUE 1.6, KUDUSYNC 1.5, KUDUTREE 1.4,
  KUDUDIFF 1.4, KUDUPST 1.6, KUDUBROWSE 1.10, KUDUTEXT 1.3, KUDUPIX 1.3, KUDUCK 1.4, KUDUPACK 1.2), with the clearer
  Malayalam wording. Eight languages in all. The German and Tamil are worth a check by native speakers.

- **KUDUBROWSE 1.9**: tab sets (a window's tabs put away under a name and opened again later), read later (pages kept
  whole on the PC, opened without the internet), secure connections (http opened as https, a warning when a site has
  none), and forgetting sites' cookies and history when the browser closes (some sites or all).

- **KUDUTUNES 1.2**: sheet music (found beat, bars and key; MusicXML) and two instruments (a dividing line, notes moved
  across, a staff, MIDI track and sound each).

- **KUDUDIFF 1.3**: Word, Excel, PowerPoint and PDF files (and the free office suites' kinds) compared as text, look only.

- **KUDUTEXT 1.2**: say who is speaking: each line marked with its speaker in the subtitles and the text, the voices
  told apart on the PC (WeSpeaker's voice model, run by ONNX Runtime), names given in Check text.

- **KUDUCK 1.3**: fill in PDF forms, sign PDFs (drawn, typed or a picture), copy text from pictures and scanned PDFs,
  and make scanned PDFs searchable.

- **KUDUSYNC 1.4**: a scheduled backup that failed, was paused, ran with problems (orange) or hasn't run for twice its
  gap gets a Windows notification that stays in the notification centre, a red or orange dot on the icon by the clock,
  and a banner in the main window (run it again, what happened, put away).

- **KUDURESCUE 1.5**: the preview also shows a still from videos, the first page of PDFs, the words in Word, Excel and
  PowerPoint files and music's name, singer and length (all read in place, nothing written); partly whole JPEG and PNG
  photos and Word, Excel and PowerPoint files get a repaired copy, "name (repaired).ext", next to the file as found.

- **KUDUDIFF 1.2**: compare two folders: one tree of every file and folder marked same / different / only on one side
  (by contents), hide what's the same, open a changed file side by side, copy a file or folder across (asks before
  replacing, keeps .bak, never deletes), the usual names left out (changeable in Settings), a web page report, and
  folders on the right-click menu.

- **Other languages** (November 2026): every Windows app can be used in English, Malayalam, Hindi, Spanish, French and
  Arabic (the windows mirrored for right-to-left), starting in the language Windows uses and changed in Settings:
  KUDUNMAP 1.2, KUDUCOPY 1.4, KUDURESCUE 1.4, KUDUSYNC 1.3, KUDUTREE 1.3, KUDUDIFF 1.1, KUDUPST 1.5, KUDUBROWSE 1.8,
  KUDUTEXT 1.1, KUDUPIX 1.2, KUDUCK 1.2 and KUDUPACK 1.1. The shared code is `shared/Core/Lang.cs`, `LangCommon.cs` and
  `shared/Views/LangUi.cs`; `tools/lang.py` lists and checks each app's texts. KUDUTUNES and the games are left for later.

- **KUDUPIX 1.1**: People: faces found by themselves in the background on the PC (YuNet and SFace from OpenCV, run by
  ONNX Runtime, included in the installer), the same person's faces grouped, named once, new photos joining by
  themselves, "Is this Mum?" for unsure faces, fixing mistakes (not this person, not a face, join, hide), face frames in
  the viewer, names in search. Photos only; faces too small to tell apart are only named by hand.
- **KUDUPIX 1.0** (new app, its own repository `kudupix`): photos and videos organised, in the spirit of the old photo
  managers: everything in the chosen folders (watched for changes) in one fast grid by day or month, stars, tags and
  albums (kept in its own file, photos untouched), search, a viewer with simple fixes that never spoil the original (save
  a copy, or save over it with the original kept to put back), videos played in place, duplicates (exact and resized
  copies) to the Recycle Bin, export without the place, slideshow and printing. Later: a map of where photos were taken,
  and people (faces), done on the PC.
- **KUDUPST 1.3**: several files open at once, like Outlook: each PST/OST has its own entry in the folder list (with its
  contacts, calendar and found deleted items), single emails are listed together, search looks in all open files and
  says which file each result is from, exports work across files, and the open files come back at the next start.
- **KUDUNMAP 1.1**: a note in plain words for every open port (Fine, Worth a look or Risky) and a "Worth a look" tab;
  a map of the devices found around the router, with a guess of what each one is, saved as a picture; and scheduled
  scans that run by themselves (Windows asks for administrator rights once), keep each run in History and say what
  changed. Saving and comparing scans was already in 1.0.
- **KUDUTEXT 1.0** (new app, its own repository `kudutext`): speech to text and subtitles on the user's own PC with
  whisper.cpp: a list of videos and recordings done one after another, Fast/Good/Best speech models downloaded once,
  about 100 languages or English from any of them, .srt/.vtt/.txt saved without replacing other files; a window to
  check and correct the text (play a line, fix words and times, split, join, replace everywhere); and the subtitles
  put into the video as a track or written into the picture (FFmpeg, downloaded once).
- **Inaara 1.0** (new app, its own repository `inaara`): a Kerala platform game for the browser, played at
  https://azeembukhariprivate.github.io/inaara/. Inaara's real face from her sheet (Azeem's choice, as her parent or
  guardian) on a body drawn by code; five levels (Backwaters, Munnar Tea Hills, Rainforest Falls, Monsoon Night, The
  Boat Race) and the Monkey Chief; run, jump, spin, wall jump, ledges, banana-leaf glide; jasmine, golden lotuses,
  lamps; music made by code; PC, game controller and phone; keeps working offline.
- **KUDUBROWSE 1.0** (new app, its own repository `kudubrowse`): a private everyday web browser on Microsoft's WebView2:
  tabs, groups and side by side, built-in blocking of ads, trackers, cookie banners and pop-ups, a password manager
  (filled only when picked, Windows Hello, leak check), rooms with separate logins, private windows, moving from Chrome,
  sleeping tabs, reading mode, whole-page screenshot and PDF, and a "What KUDUBROWSE can do" window.
- **KUDUBROWSE 1.1**: a download manager. Big files (20 MB and more) come faster in up to six pieces at once when the
  site allows it; pause and carry on, even after closing the browser; dropped connections tried again and "Try again"
  for stopped downloads; the list kept for next time (not for private windows); choose the folder, ask each time, or
  sort into folders by type. Files the browser fetches itself get Windows' "from the internet" mark and virus check.
- **Five web apps** (December 2026, Azeem asked for them; choices made by Claude as Azeem asked), each its own
  repository, plain JavaScript with no build step, tested in a real browser, online on GitHub Pages, working offline,
  nothing sent anywhere and nothing loaded from other sites, and listed on the KUDU home page under "In your web
  browser": **KUDUPDF 1.0** (edit PDFs: pages in order, join, forms, sign, words and pictures, cover or highlight),
  **KUDUCUT 1.0** (take a photo's background away, or make it bigger and sharper, with models that run in the browser),
  **KUDUCUE 1.0** (a teleprompter that can record with the camera and microphone, saved on the device), **KUDUBILL 1.0**
  (invoices, receipts and quotes with tax and discounts in any currency, saved as PDF) and **KUDUCV 1.0** (a CV in three
  looks, saved as PDF or plain text).
