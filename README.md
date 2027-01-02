# Neo Commander

**English** · [Español](ES.md)  |  [Roadmap](#roadmap) · [Feedback](#feedback)

A portable, dual-pane file manager for Windows x64. Keep the source and destination side by side, protect originals by default and review interrupted copies before resuming.

![Neo Commander dev164 modern view: two panels, each with folders, PDF, image, ZIP, audio and text files. Original protection is enabled.](modern164-en.png)

[![Download for Windows x64 · Neo Commander 1.2 (ZIP)](download-en.svg)](https://raw.githubusercontent.com/alcaide215-source/NeoCommander-Preview/main/1.2/NeoCommander-1.2-Windows-x64.zip)

[Stable release notes](1.2/README.md) · [Direct ZIP download](https://raw.githubusercontent.com/alcaide215-source/NeoCommander-Preview/main/1.2/NeoCommander-1.2-Windows-x64.zip)

Extract the entire ZIP and open `NeoCommander.exe`. Requires .NET Framework 4.8. This portable release is unsigned. SmartScreen may show a reputation warning. Keep Windows protections enabled, scan the file and verify its checksum. If Windows blocks it or the checksum differs, do not run it. Test with disposable copies. The source code stays private. Press Ctrl+Alt+L to choose English.

**What's new in Neo Commander 1.2**

- **Ctrl+V** saves a screenshot as PNG or text as TXT on local NTFS. Enter a name and confirm. Copied files still take precedence.
- Click a column and **Shift+click** another to break ties. Try extension followed by date. Repeat on the second column to reverse it.
- **Space → Gallery** displays 24 photos per page at their original proportions. Choose a thumbnail to preview it in the other pane.
- Open **More → Tools → Space usage** to explore the folder map. In **Large files**, select a file and choose **Show in pane**. Each scan covers up to 10,000 local NTFS entries.
- **Ctrl+Z** and **Ctrl+Y** undo and redo the last transfer of up to 500 regular local NTFS files during the current session. Folders and mixed batches are excluded. Clear **Protect originals** for these actions and review paths before confirming. Undoing a copy moves it to a “Neo Recuperacion” folder at the destination, where it still takes up space. You can restore it manually after your session ends.

Press **Space** on a photo and choose **Mark photos**. Tick boxes to select files and click thumbnails to preview other images. **F5** copies the marked files. Click **Done** to finish.

- The action bar adapts to your selection. Right-click a file to find **Open with…** just below **Open**.
- In **Selection**, paste a list of names, assign color labels or browse selected folders together. Labels work on local NTFS drives. In portable mode they last for one session.
- Use **More → Files and folders** in the original folder to undo the last batch rename in the same session.
- Right-click a tab to switch folders or review duplicate tabs in that pane.
- **Alt+F10** shows a folder tree that follows the active folder. **Esc** restores the second file list.
- **Delete**, **F8** or the context menu can send a single local item to the Recycle Bin. Clear “Protect originals” and confirm the path. Cancel if Windows offers permanent deletion.

Windows integration is optional. Open **Ctrl+, → General → Windows integration** to configure Win+E while Neo Commander is running. Choose a stable location for the executable first. Tests simulated the final Recycle Bin operation. Real deletion and a clean Windows installation remain untested.

Open an archive in the current pane and press **F3** to read a text file. **F4** edits text and **F5** extracts the selection. Supported ZIP, 7z and RAR archives prompt for a password when needed. The download contains a single executable with the archive engine built in.

Press **F1** for the stable 1.2 (442) guide.

Press **F12** or click the button beside F11 to open Tools and add-ons. Hover over the down arrow icon to identify Downloads.

**Queued copies.** If another app is writing to a file, Neo stops the copy. Save your changes, close the editor and review Transfers. The reservation protects the current file. For folders, Neo also checks nested files and stops if it detects a replacement. If Neo cannot confirm the recorded destination folder while resuming or cancelling a transfer, it stops the batch and may keep a partial file. Choose **Check temporary file** in History to compare its ID and creation time. This does not verify contents or restart the copy.

**Compare byte by byte.** Select two files in a panel or one in each panel. Choose **Compare byte by byte** from the actions menu. Neo identifies the first difference, counting from 1. Press Esc to cancel reading. If one file ends early, Neo reports the first missing byte. Both files stay unchanged.

<details>
<summary>Verify the download with SHA-256</summary>

SHA-256 (NeoCommander.exe) · `a8a42f601ed96a7af37d2077fd001fd53eac5fed397d6b2f80da37bd4bcf3e40`

SHA-256 (ZIP) · `8cfe95fb8f1586b5f3e2200cbd659381c7d571c499b1baf9bf2a0b057dd9845a`

</details>

**Current download · 1.2.0.442.** [Previous beta](beta-11/README.md).

**Profile and selection**

The ZIP edition retains portable settings. MSIX preparation is tested separately. This download contains only the ZIP edition.

Neo checks the folder and item IDs, type, time and size before reusing a selection. If identity cannot be verified it shows the folder without selecting a file. Press Ctrl+R to refresh a stale list. This does not read file contents or prevent later changes.

## Modern view: two panes to work with

**Missing files in a backup?** Choose More → Check copies by content. Find renamed files and save an inventory for checks when the original drive is disconnected.

- Start in Downloads and Documents. Use tabs to keep other folders open.
- Press **F3** to view, **F4** to edit or **F5** to copy. Same-drive moves with **F6** require turning off **Protect originals**.
- Switch between English and Spanish without restarting. The last copy counts stay visible in the selected language. Some messages still appear in Spanish.

## Two panes and ten keys

Remember managing files in DOS? Press **F11** or choose **Classic** for a blue background, cyan selection and a clickable **F1 to F10** bar. Press **Tab** to switch panes. **F9** opens the menu and **F10** asks before closing.

![Classic view with two temporary folders and the function key bar](classic164-en.png)

Press **F11** again to return to the modern view with your selection intact. Your profile remembers the view. Natural sorting puts Track 2 before Track 10.

## What happens if a copy stops halfway?

Recovered batches stay paused. In **Transfers**, choose **Verify queue without copying** to check the saved order, destinations and available source details.

![Transfers shows two paused batches. One item lacks a recorded identity, so Resume queue is disabled.](transfers-en.png)

Here, both destinations passed the check, but only one of two items had a recorded identity. A replacement with the same size and timestamp could go unnoticed. You can defer the second batch or review its originals and confirm. Resuming runs the check again.

Enable **Needs review only** and press Enter or **Show batch** to jump to a batch in its original position. Resume checks the entire queue, including hidden batches.

This check does not compare file contents or inspect nested items. Check any files already copied separately.

*Modern and classic views show dev164 with temporary files. Transfers shows an earlier version.*

## Roadmap

The final local Windows x64 run passed all 20 phases, with 162 screenshots and 17 window closure checks. In an earlier beta, two copy tests timed out, one during simulated device removal. The reruns passed. The cause remains open. Test with disposable copies and keep your originals.

- **Next** · Test external navigation and shutdown on desktop Windows, and improve large-folder performance.
- **Recovery** · Check removable drives, network outages and power interruptions.
- **Usability** · Review keyboard navigation, accessibility and remaining translations.
- **Distribution** · The portable edition remains unsigned. A clean Windows installation test is pending.

## Feedback

What would you want to check before resuming a copy? Suggestions are welcome in English or Spanish.

[Suggest a feature](https://github.com/alcaide215-source/NeoCommander-Preview/issues/new?title=Feature%20%C2%B7%20&body=%3C%21--%20Public%20issue.%20Omit%20private%20data%2C%20paths%20and%20logs.%20--%3E%0A%0A%23%23%23%20What%20are%20you%20trying%20to%20do%3F%0A%0A%0A%23%23%23%20What%20gets%20in%20the%20way%3F%0A%0A%0A%23%23%23%20What%20change%20would%20help%3F%0A) · [Report a problem](https://github.com/alcaide215-source/NeoCommander-Preview/issues/new?title=Problem%20%C2%B7%20&body=%3C%21--%20Public%20issue.%20Omit%20private%20data%2C%20paths%20and%20logs.%20--%3E%0A%0A%23%23%23%20Neo%20Commander%20and%20Windows%20versions%2C%20if%20applicable%0A%0A%0A%23%23%23%20Steps%20using%20test%20files%0A%0A%0A%23%23%23%20Expected%20result%0A%0A%0A%23%23%23%20Actual%20result%0A) · [Browse suggestions and reports](https://github.com/alcaide215-source/NeoCommander-Preview/issues)

**Issues are public.** Use invented filenames. Leave out personal information, real paths, logs and private screenshots.
