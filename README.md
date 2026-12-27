# Dual Explorer

**English** · [Español](ES.md)  |  [Roadmap](#roadmap) · [Feedback](#feedback)

A portable, dual-pane file manager for Windows x64. Keep the source and destination side by side, protect originals by default and review interrupted copies before resuming.

**Development preview · 0.7.40-dev130**  
This is the public home for screenshots, plans and feedback. The source stays private. There is no public download yet.

## What happens if a copy stops halfway?

Recovered batches stay paused. In **Transfers**, choose **Verify queue without copying** to check the saved order, destinations and available source details.

![Transfers shows two paused batches. One item lacks a recorded identity, so Resume queue is disabled.](transfers-en.png)

Here, both destinations passed the check, but only one of two items had a recorded identity. A replacement with the same size and timestamp could go unnoticed. You can defer the second batch or review its originals and confirm. Resuming runs the check again.

This check does not compare file contents or inspect nested items. Check any files already copied separately.

## Working in two panes

![Downloads on the left and Documents on the right, with Protect originals enabled.](panes-en.png)

- Start in Downloads and Documents. Use tabs to keep other folders open.
- Press **F3** to view, **F4** to edit or **F5** to copy. Same-drive moves with **F6** require turning off **Protect originals**.
- Switch between English and Spanish without restarting. The last copy counts stay visible in the selected language. Some messages still appear in Spanish.

*Both screenshots show the running app with temporary test files. The Transfers image is cropped to omit test paths.*

## Roadmap

The dev130 Windows Server 2022 x64 test run passed 14 of 14 phases with 80 checkpoints. This was an isolated test. Real hardware and interrupted transfers still need more coverage.

- **Next** · Test conflicting filenames across batches and queues with several warnings.
- **Recovery** · Check removable drives, network outages and power interruptions.
- **Usability** · Review keyboard navigation, accessibility and remaining translations.
- **Before release** · Publish reproducible comparisons when available, review dependencies and licenses, and finish the user guide.

## Feedback

What would you want to check before resuming a copy? Suggestions are welcome in English or Spanish.

[Suggest a feature](https://github.com/alcaide215-source/DualExplorer-Preview/issues/new?title=Feature%20%C2%B7%20&body=%3C%21--%20Public%20issue.%20Omit%20private%20data%2C%20paths%20and%20logs.%20--%3E%0A%0A%23%23%23%20What%20are%20you%20trying%20to%20do%3F%0A%0A%0A%23%23%23%20What%20gets%20in%20the%20way%3F%0A%0A%0A%23%23%23%20What%20change%20would%20help%3F%0A) · [Report a problem](https://github.com/alcaide215-source/DualExplorer-Preview/issues/new?title=Problem%20%C2%B7%20&body=%3C%21--%20Public%20issue.%20Omit%20private%20data%2C%20paths%20and%20logs.%20--%3E%0A%0A%23%23%23%20Dual%20Explorer%20and%20Windows%20versions%2C%20if%20applicable%0A%0A%0A%23%23%23%20Steps%20using%20test%20files%0A%0A%0A%23%23%23%20Expected%20result%0A%0A%0A%23%23%23%20Actual%20result%0A) · [Browse suggestions and reports](https://github.com/alcaide215-source/DualExplorer-Preview/issues)

**Issues are public.** Use invented filenames. Leave out personal information, real paths, logs and private screenshots.
