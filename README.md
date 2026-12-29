# ScanDesk Desktop - beta test program

ScanDesk Desktop replaces PaperPort in a small medical office: scan, print-to-ScanDesk, file, find, clean up, annotate and send documents. Everything stays on your PC; nothing is uploaded. Source code is private; this page holds the installers.

**Current version: 0.14.23** (released 2026-12-29)

## Install (Windows 10/11, 64-bit)

1. **Trust the publisher (once per PC):** download [ScanDesk-Trust-Publisher.zip](https://github.com/msb2020-ux/scandesk-releases/releases/latest/download/ScanDesk-Trust-Publisher.zip), extract it, double-click `1-Trust-ScanDesk-Publisher.cmd` and approve the administrator prompt. This tells Windows that installers signed by "Mark Brown, MD" are trusted; without it SmartScreen shows a warning you can click through.
2. **Install:** download [ScanDesk-Setup.msi](https://github.com/msb2020-ux/scandesk-releases/releases/latest/download/ScanDesk-Setup.msi) and run it (one administrator prompt). Tick "Start ScanDesk Desktop now" at the end.
3. **Updates come by themselves:** ScanDesk checks this page at every start and offers new versions (Help > Check for updates does it on demand). Each package is verified against its checksum and signature before it installs.

## Sending feedback

Help > Copy logs for support writes the logs (file names and actions only, never document contents) to the diagnostics folder set in Options; send that folder, or describe what you saw and the version from Help > About.

## Release notes

## 0.14.23 - Faster on a large library; a paper size for visual field paper; receipts (2026-12-29)
Everything since 0.14.19 is listed here; 0.14.20 to 0.14.22 were trial builds and were never released.

- **Selecting a document no longer makes the window wait.** With the Smart Assistant open, every click on a
  document looked its text up by reading through the text of the whole library: almost half a second at each
  click on a library of 128,000 read pages. The text of a document is now found at once. Rename, move and delete
  are faster for the same reason.
- **No more waits of a second now and then.** Every 20 seconds the natural-language search checked whether any
  document still needed preparing, and on a large library that check kept the index busy for about a second. A
  click that fell into that second waited for it (about one click in twenty). The check is now made only when
  text was actually read or documents were moved, and it is three times as fast.
- **Searching for a common word is fast.** One common word could take 12 seconds on that library, during which the
  window did not answer; it now takes well under a second, with the same results in the same order.
- **Show in its folder is quick.** It read the whole folder tree from the disk each time (3 to 4 seconds in all on
  that library). The tree is now only read again when the folder is not in it yet.
- The first start after this update prepares the faster lookups in the background, about 20 seconds after the
  start; on a large library that takes a few seconds, once. Until it is done ScanDesk works at the old speed.
- A shop named in a file name you typed is taken as the sender: "Order Confirmation - Home Depot.pdf" is from
  The Home Depot, also when the page itself only carries the shop's legal name.
- While search results are shown the status bar counts them ("200 results, 1 selected"), not the folder behind.
- The log notes anything that keeps the window waiting for a fifth of a second or more, with numbers only, and
  for the Smart Assistant it says where the time went.

Also new since 0.14.19 (these came with 0.14.20 and 0.14.21, which were never released)
- **A paper size for visual field paper (8.5 x 12 inches)** in the Scan window, under Letter and above Legal.
- **The Smart Assistant knows a receipt**: an order page from a shop is named after what was bought, for example
  "Brother Receipt from eBay 12-29-2026", with the tags Receipt, the shop and the make.
- **Senders of web pages and mails**: a heading such as "Order Confirmation" or a mail address is no longer taken
  for the sender; the site of a page printed from a browser is read from the name the browser gave the file.
- **A search result shows in the Smart Assistant**, and **Show in its folder** (button, right-click or Ctrl+Enter)
  closes the search with the document selected in its folder.
- Scan window: "Show scanner's own dialog" is whole, and the five drop-down boxes have one height.
- The details are in the sections below.