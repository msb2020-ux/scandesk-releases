# ScanDesk Desktop - beta test program

ScanDesk Desktop replaces PaperPort in a small medical office: scan, print-to-ScanDesk, file, find, clean up, annotate and send documents. Everything stays on your PC; nothing is uploaded. Source code is private; this page holds the installers.

**Current version: 0.14.18** (released 2026-12-24)

## Install (Windows 10/11, 64-bit)

1. **Trust the publisher (once per PC):** download [ScanDesk-Trust-Publisher.zip](https://github.com/msb2020-ux/scandesk-releases/releases/latest/download/ScanDesk-Trust-Publisher.zip), extract it, double-click `1-Trust-ScanDesk-Publisher.cmd` and approve the administrator prompt. This tells Windows that installers signed by "Mark Brown, MD" are trusted; without it SmartScreen shows a warning you can click through.
2. **Install:** download [ScanDesk-Setup.msi](https://github.com/msb2020-ux/scandesk-releases/releases/latest/download/ScanDesk-Setup.msi) and run it (one administrator prompt). Tick "Start ScanDesk Desktop now" at the end.
3. **Updates come by themselves:** ScanDesk checks this page at every start and offers new versions (Help > Check for updates does it on demand). Each package is verified against its checksum and signature before it installs.

## Sending feedback

Help > Copy logs for support writes the logs (file names and actions only, never document contents) to the diagnostics folder set in Options; send that folder, or describe what you saw and the version from Help > About.

## Release notes

## 0.14.18 - The viewer opens at 100% on ScanDesk's monitor; search finds words in folders nobody has opened; faster and lighter (2026-12-24)
One update; 0.14.14 to 0.14.17 were trial builds and were never released on their own. This is everything since
0.14.13.

Viewer
- **A document opens at 100%** (its real size) instead of stretched to the width of the window. The size stays while
  you turn pages; the zoom buttons, Fit width and Fit page work as before. *File > Options > Viewer > Open
  documents at* has the choice: 100%, fit the width, or fit the whole page.
- **The viewer opens on the monitor ScanDesk is on.** Until now Windows chose, which on a PC with two monitors was
  usually the main one, wherever ScanDesk was.
- **Once you move, resize or maximize the viewer, it opens where you put it,** also after ScanDesk is closed and
  opened again. If that monitor is no longer connected, it opens on ScanDesk's monitor again. *Options > Viewer >
  Remember where I put the viewer window* turns this off.
- **Until you place it yourself, the viewer is wide enough to show a letter page at 100% from edge to edge.**
  Beside a small ScanDesk window it used to open so narrow that the right edge of the page was cut off.
- A second document opens as a second tab of the same viewer window, as before; **the tabs now have an outline**,
  so the tab that is not selected looks like a tab (in the Modern look it was plain text beside the blue one).
  Ctrl+Tab changes tabs, Ctrl+W closes one.
- Fixed: opening a document while the viewer was minimized left the viewer minimized. It comes back now.
- Fixed: after the viewer window changed its size, most visibly after Maximize and then Restore, the page could sit
  far to the right with part of it cut off, and with Fit width the page kept the size that fitted the window
  before. The page is now placed, and fitted, for the window as it is.

Search finds words everywhere
- **While the PC is not in use, ScanDesk reads the documents in the folders you have not opened,** linked folders
  included, so that a search for a word finds them too. Until now a document was read only after its folder had
  been opened once on that PC; everything else was invisible to search, by word and by name.
- It starts after three minutes without keyboard or mouse (and never on battery) and stops at the next page when
  somebody comes back. Documents in folders you do open are still read at once and always come first.
- **Nothing is changed by this reading.** No file is rewritten, renamed or moved, no name is suggested for those
  documents, and no invisible text layer is added to them; the words go into ScanDesk's index on this PC and
  nowhere else. Online-only OneDrive files are not downloaded. Private folders are not read.
- It takes time: a large library of scans is read over many idle hours. **The newest documents are read first**,
  so last month's letters become searchable long before the archive of ten years ago. *File > Options* shows how
  many documents have been read, how many are still to read, how many could not be read and how many are
  online-only; the numbers come from one count and add up.
- **Documents of a folder that no longer exists leave the search results.** When a folder was deleted, moved or
  renamed in Explorer instead of in ScanDesk, search kept showing its documents. ScanDesk now notices this the
  next time it lists the library while the PC is not in use, and forgets them (in its index only; no file is
  touched, and the audit trail records each folder). It does not do so for a linked folder that cannot be reached
  at that moment, for a private folder, or when a great many folders seem to have vanished at once.
- Switch: *File > Options > While this PC is not in use, also read the documents in folders I have not opened*
  (on by default; Quiet mode turns it off with the rest).
- Fixed: a OneDrive file that was online-only when its turn came was marked as read with nothing in it, and
  stayed unsearchable after it had been downloaded. It is now read the next time its folder is opened or listed.

Faster and lighter
- **ScanDesk no longer grows with every document that is opened.** Every viewer window that was closed stayed in
  memory, with the pages it had shown, until ScanDesk was ended; this has been so since the viewer got its tabs. On
  a PC where ScanDesk is kept ready all day it added up with every document looked at. A closed viewer is now let
  go, and the memory of its pages is handed back a moment later. Measured with one very large page opened and
  closed three times: 459, 716 and 890 MB before, 288, 298 and 303 MB now.
- **ScanDesk starts faster after Windows has started.** At every start ScanDesk tidied its index before it showed
  its window. On a PC that had been running that took a tenth of a second; right after signing in to Windows it took
  5 to 29 seconds (measured at seven sign-ins), and it would have grown with every document the library reading
  adds. The tidying now follows in the background, a little at a time, and the window does not wait for it.
- **Reading scanned pages for search is much faster, and the words found are the same.** A full-page scan took 3.2
  to 4.2 seconds to read and now takes about 2.2 (same pages, same PC). The page used to be packed into a picture
  file and unpacked again four times on its way to the text reader; it now goes there directly. The memory this
  takes fell to less than half.
- **One oversized page no longer takes gigabytes of memory.** A PDF page that claims to be several feet wide (a
  phone photo saved as a PDF often is) was drawn in full to be read, previewed or printed, which takes more
  than a gigabyte for one page. Such a page is now drawn with at most 20 million pixels to be read and 40 million
  to be printed. Pages up to ledger size (11 x 17 inches) are drawn exactly as before.
- Search in plain words: with a large library the list of documents still waiting for it was asked for again after
  every single document, which held the index back from everything else; it is now fetched in batches. What it
  keeps in memory for answering is a third of what it was and is let go ten minutes after the last question.
- A search never shows a document of a private folder, whatever an older version may have left in the index.
- A very long page at a high zoom is drawn for the screen with at most 40 million pixels (it could ask for
  hundreds of millions); what is shown at ordinary sizes is unchanged.
- The log now notes how much memory ScanDesk holds, one line whenever that changes much.

Smaller things
- A double-click on a document opens it also when the second click is not reported to ScanDesk as part of a
  double-click: two clicks at the same place within the double-click time are enough.
- *File > Options*: long lines beside a check box are shown in full, on two lines where needed. Several were cut off
  at the right edge of the window.
- Screen readers are told the name of each document in the document list and in the search results.
- **The welcome box with the first tips no longer comes back after every update.** It is shown once, the first
  time ScanDesk is opened on a Windows account; whoever has seen it will not see it again. What it says about
  order, renaming and Quiet mode is in *Help > User guide*; *Help > Pin ScanDesk to the taskbar* explains pinning.
- *File > Options > Watched folders*: the *into folder* box is shown whole. It ran out of the window at the right;
  *Move files* and *into folder* now have a row of their own above the two buttons.

518 automated tests pass.