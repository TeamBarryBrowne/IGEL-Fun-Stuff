# IGEL Log Parser changelog

## 1.0.4 (2026-11-30)

- **Check a symptom.** The Overview has a new **Check a symptom** panel with buttons such as **Licensing**, **Login / authentication**, **Network** and **Time sync**. Each button shows how many findings, timeline events and log records match in the current scope. Click one to see those items, each with its source file, on the **Search** tab; **See all** keeps the symptom filter in the Findings, Timeline and Parsed records views.
- A symptom matches an item when any of its keywords matches. Words inside one keyword must all appear, in any order, and word endings are ignored. Matching is by keyword, so review results before drawing conclusions.
- **Make the symptoms your own.** Choose **Edit symptoms** to rename a symptom, change its keywords, remove it or add your own, such as **Printing**. Changes are saved in your browser, and you can restore the starter symptoms at any time.

## 1.0.3 (2026-11-30)

- **Search the whole report.** Use the search box in the report header, or open the new **Search** tab, to find matches across findings, timeline events and parsed log records at once. Words match in any order and word endings are ignored, so "licensing" also finds "license" and "licence". Common words such as "issue" are skipped, and quoted text matches an exact phrase. The search boxes in each view use the same matching.
- **Ignore item types you don't need.** Choose **Ignore this type** on a finding, timeline event or log record to hide every item of that type across the report. An **Undo** notice appears right away, and the ignored-types link lets you show any type again. The list is saved in your browser and applies to later analyses; exports still include everything.
- **See the exact source file for every event.** Findings, timeline events, parsed records, event details and management activity now show the full source as archive › path · line, instead of only the file name.

## [1.0.2](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.2) (2026-11-26)

- **Compare devices now groups settings in UMS, too.** Select two devices from one combined support ZIP and expand setting paths such as **CWA → Module → VirtualDriver** or **Devices → Hotplug**. Search covers all retained observations, and large groups page independently.
- Device-specific values and evidence stay side by side. Empty captured strings remain distinct from settings that were not observed.

## [1.0.1](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.1) (2026-11-26)

- **Compare two devices from one support ZIP.** Open **Compare devices** after loading a combined UMS support bundle with two devices. There’s no need to split the ZIP. **Compare captures** still compares logs from the same device over time.
- **Find settings without paging through one long list.** Settings are grouped by their key paths, so you can expand branches such as **CWA → Module → VirtualDriver** or **Devices → Hotplug**. Search opens the matching groups. Each side keeps its own source link, and an empty captured value is shown separately from a setting that wasn’t observed.

## [1.0.0](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.0) (2026-11-26)

- Reset the public version numbering from 3.50.x to 1.0.0. This release keeps the parser behavior, report schema and rule set from 3.50.696, including its Full JSON export fix.
- Future releases will track meaningful user-facing changes in this changelog rather than internal iteration counts.

## [3.50.696](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v3.50.696) (2026-11-25)

- Fixed standalone Full JSON export after a reported analysis worker failure. The parser now asks you to rerun the analysis instead of silently downloading an incomplete report. Normal full export and the complete main-thread fallback are unchanged.

## [3.50.695](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v3.50.695) (2026-11-25)

- Batched eligible arrays during full JSON export while preserving the existing output and fallback behavior.
