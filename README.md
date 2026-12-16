# HuBox downloads and issue reports

**HuBox** is a free preset editor for the Donner HUSH-X Pro guitar, for Windows. This repository
holds the downloads and the issue tracker; the source code is not published.

- **Download:** [latest release](https://github.com/tevekanna/hubox-releases/releases/latest) (under *Assets*)
- **Report a problem or suggest an idea:** [Issues](https://github.com/tevekanna/hubox-releases/issues)

---

Thank you for testing HuBox, a preset editor for the Donner HUSH-X Pro guitar. HuBox lets you
read, edit, save and send the guitar's 18 presets from a Windows PC, without Donner's application.

**Beta software, use at your own risk.** HuBox is independent software made by tevekanna. It is not
made, endorsed or supported by Donner, and is not affiliated with Donner in any way. It writes to
your guitar's preset memory. It checks every preset before sending it, reads every write back, and
backs up the guitar before it changes anything, but it comes with no warranty of any kind. HuBox
never touches the guitar's firmware.

## Getting HuBox

Download from https://github.com/tevekanna/hubox-releases/releases/latest (under *Assets*). New
versions appear there too.

## What you need

- Windows 11, or Windows 10 (64-bit) with current updates.
- The HUSH-X Pro and a USB cable that carries data (some charging cables do not).
- Microsoft Edge WebView2. It is part of Windows 11 and is on almost every updated Windows 10 PC.
  The installer adds it if it is missing; the portable version tells you if it is missing and
  offers Microsoft's download.

## Install: pick one

**Installer (recommended):** `HuBox_<version>_beta_setup.exe`. Installs HuBox for your user only (no
administrator rights needed), adds it to the Start menu, installs WebView2 if needed, and can be
removed under *Settings → Apps*.

**Portable:** `HuBox_<version>_beta_portable.exe`. One file, nothing installed. Put it in a folder
of your choice and double-click it. Delete the file to remove HuBox.

Both versions keep your files in the same place (see *Where your files are*), so you can switch
between them.

## "Windows protected your PC"

The beta is not code-signed yet, so Windows SmartScreen warns about it the first time. This is
expected for new, unsigned software and does not mean a virus was found.

1. Click **More info** in the blue window.
2. Check that it says *Unknown publisher* and the file name is the HuBox file you downloaded.
3. Click **Run anyway**.

If your browser blocks the download, choose *Keep* (Edge: the **…** menu next to the download →
*Keep* → *Show more* → *Keep anyway*). To be sure the file is the one we sent, compare its checksum
with `SHA256SUMS.txt`: open PowerShell in the download folder and run
`Get-FileHash .\HuBox_<version>_beta_setup.exe`.

If **Run anyway** is missing, your PC (often a work PC) only allows approved software. Use another PC.

## First start

1. Read and accept the *Before you start* notice.
2. Close Donner's application if it is running; two programs cannot use the guitar at once.
3. Connect the guitar by USB and switch it on.
4. Click **Connect** and choose the guitar's port (HuBox suggests it).
5. **The first time, HuBox backs up all 18 presets before anything else.** If you have not changed
   your presets, that backup is the factory set. Let it finish (about half a minute).

The guitar switches off its USB connection after about ten minutes without signal. If HuBox says
the guitar is gone, play a note or switch it on again, then click Connect.

## Everyday use

- Click a slot (A1 to F3) to read and edit it. The signal chain runs left to right; click a module
  to see its controls. Double-click a value to put it back.
- **Rename** a preset by typing in the name field at the top (up to 15 characters). Donner's
  factory presets all carry the same stored name, so HuBox shows them as *Factory* until you give
  them a name of your own.
- **Styles** has 44 ready-made starting sounds in seven groups, from acoustic and jazz clean to
  high gain, each in the style of a well-known guitarist (search for a player or a sound). The name
  stored on the guitar describes the sound; the players named have nothing to do with HuBox. Open
  one, play it with the pickup HuBox suggests, tune it by ear (Live helps), then send it or save it.
  The values are a starting point and have not been checked by ear yet.
- **Describe** lets you change the sound with words (warmer, more gain, and so on).
- **Send to guitar** writes the preset to a slot of your choice. HuBox backs up that slot first,
  then sends, waits for the guitar to confirm, and reads it back. Writes sometimes need more than
  one attempt on Windows; HuBox repeats them on its own.
- **Live** plays your edits on the guitar as you make them. Click *Live*, pick a slot, and select
  the same slot on the guitar: every change is heard about half a second after you let go of a
  control. The slot is backed up first, and when you switch Live off HuBox asks whether to put its
  old preset back or keep what you hear. Each change rewrites the guitar's preset memory, which can
  only be rewritten a limited number of times, so use Live in focused sessions rather than leaving
  it on; HuBox counts the writes and reminds you every 2,000.
- **Library** keeps presets on your PC as `.hhx` files.

## Getting your presets back

Under **Whole-guitar backups** in the left column:

- **Back up all** saves all 18 slots now.
- **Restore…** puts a backup of all 18 slots back on the guitar. Choose **First connection** to
  return to how the guitar was when HuBox first met it (the factory presets, if you had not changed
  any). HuBox backs up the guitar as it is before restoring, and only writes the slots that differ.

## Where your files are

In your Documents folder, under `HuBox`:

| Folder | What |
|---|---|
| `Library` | Presets you saved in HuBox |
| `Backups` | A copy of each slot before HuBox overwrote it |
| `Backups\Snapshots` | Whole-guitar backups (First connection, manual, before restore) |
| `Logs` | One log file per day, the latest 14 kept |

## Reporting a problem

Click **Report a problem** at the bottom right. Then send:

1. What you did, what you expected and what happened instead (screenshots help).
2. The newest log file from `Documents\HuBox\Logs` (the button opens the folder). The log records
   what HuBox did with the guitar (ports, reads, writes, retries, errors) and your Windows version.
   It does not contain your presets.

Click **Open the issue page** in the same dialog (or go to
https://github.com/tevekanna/hubox-releases/issues and choose *New issue*), sign in with a free
GitHub account, fill in the form and drag the log file into it.

## Things we would especially like to hear about

- Whether installing and starting went smoothly, and on which Windows version.
- Any write that failed or needed many attempts.
- How Live feels: is the delay acceptable, and did any change not reach the guitar?
- Styles that sound far off, and what you changed to get them right.
- Controls whose effect on the guitar does not match what HuBox shows.
- Anything that was hard to understand.

---

© 2026 tevekanna. HuBox is free to use; all rights reserved. "Donner" and "HUSH-X Pro" are names of
their respective owners and are used only to say which guitar HuBox works with.
