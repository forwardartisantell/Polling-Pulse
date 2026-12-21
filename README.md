<a id="top"></a>

![Polling Pulse — Gamepad timing for Windows](assets/cover.svg)

<h1 align="center">Polling Pulse</h1>

<p align="center">
  <strong>Compare two connections, one stick movement at a time.</strong>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#walkthrough">Walkthrough</a> ·
  <a href="#windows">Windows</a> ·
  <a href="#recipes">Recipes</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="release_note.md">Release notes</a>
</p>

> [!NOTE]
> **Unofficial project · Design preview**  
> v1.2.0 “Signal Trace” describes a proposed release.
> The workflows and sample data below are illustrative. No binaries are published here.

## Why Pulse?

A controller feels fine over USB but uneven from the sofa. The average barely changes. How often do long gaps appear, and do they line up with a pause in your hand movement?

**Polling Pulse** is an independent Windows fork concept based on [cakama3a/Polling](https://github.com/cakama3a/Polling).
The original project records intervals between successive changes in analog stick position through XInput or DirectInput.

The Pulse edition builds its workflow around **Matched runs**, **Tail view** and **Marker notebook**.

| Project detail | Selection |
| --- | --- |
| Target | Windows 10 and 11 · x64 |
| Edition | Pulse |
| Release plan | [v1.2.0 · Signal Trace](release_note.md) |
| Formats | Installer EXE · Portable ZIP |
| Source license | [MIT](https://github.com/cakama3a/Polling/blob/main/LICENSE.txt) |

<a id="highlights"></a>

## What the fork adds

![Matched runs · Tail view · Marker notebook](assets/guide.svg)

### 01 · Matched runs

**Pair a wired capture with a wireless capture.**

Lock the stick, duration and warm-up period after the first run.

> If the input interface changes, label the pair as mixed before comparing it.

### 02 · Tail view

**Compare the median gap with the 95th percentile.**

Select a tall bar to see the time window that contributed those intervals.

> A long gap during a stop needs another pass with continuous motion.

### 03 · Marker notebook

**Mark a pause, reconnect or accidental release on the timeline.**

Keep original intervals beside the filtered view in the CSV export.

> A reviewer can include every marked window again without recording a new run.

---

<a id="walkthrough"></a>

## Walkthrough

### USB vs Bluetooth

The values and names in this example are illustrative.

| Interval | USB | Bluetooth | Review |
| --- | --- | --- | --- |
| Median | 4.0 ms | 4.2 ms | Typical spacing is similar. |
| 95th percentile | 5.1 ms | 8.4 ms | Wireless gaps spread out near the tail. |
| Longest gap | 11.2 ms | 36.0 ms | Inspect the hand-pause marker. |
| Observation time | 30 s | 30 s | Both passes use the same window. |

**What to check first**

Capture a second pair in reverse order to spot warm-up effects.

**Where the example stops**

The same pad can present different interfaces over two transports.

### Try the sample

Open [pair-01.csv](assets/pair-01.csv) in a spreadsheet or text editor.
This UTF-8 file contains two example records.

```csv
transport,window_s,median_ms,p95_ms,max_ms
usb,30,4.0,5.1,11.2
bluetooth,30,4.2,8.4,36.0
```

---

<a id="windows"></a>

## Windows packages

**Planned for Windows x64 only.** These names identify the intended release assets.

| Package | Proposed asset name |
| --- | --- |
| Installer | `Polling-Pulse-1.2.0-win-x64-setup.exe` |
| Portable | `Polling-Pulse-1.2.0-win-x64-portable.zip` |

### Before your first session

- **Required** · A Windows-recognized gamepad with an analog stick.
- **Preparation** · Close other controller testers and keep the same input interface for both passes.
- **First check** · The live trace should follow a slow circle without switching device names.

### Installer edition

Choose this for a regular setup on one PC.

1. Select the setup EXE for the version you intend to use.
2. Check the publisher and release source before opening the installer.
3. Choose the installation folder and follow the setup prompts.
4. Open **Polling Pulse** from the Start menu.
5. Review the first-session checklist above.

### Portable edition

Choose this for a self-contained copy of the application folder.

1. Select the portable ZIP for the same release.
2. Extract the entire archive into a writable folder.
3. Keep the bundled resources alongside `Polling-Pulse.exe`.
4. Open the application from the extracted directory.
5. Keep its local `Data` folder when moving the copy.

> [!TIP]
> Portable mode covers the application and its local preferences.
> External prerequisites and the files you work with remain separate.

### Where preferences belong

| Edition | Planned location |
| --- | --- |
| Installed | `%LOCALAPPDATA%\Polling-Pulse\` |
| Portable | `.\Data\` |
| Exported reports | A folder you choose when saving |

---

<a id="recipes"></a>

## Session recipes

### Cable baseline

1. Choose the left stick and the USB connection label.
2. Rotate steadily through a three-second warm-up, then record 30 seconds.
3. Save the trace as Cable A and check for flat segments.

### Wireless repeat

1. Reconnect the same pad over Bluetooth and verify the device selector.
2. Start a paired pass without changing the stick or duration.
3. Compare the two percentile columns before reading the maximum.

### Review an outlier

1. Select the longest gap and zoom to the surrounding second.
2. Mark any known interruption and toggle the filtered preview.
3. Keep both readings in the report if the cause is uncertain.

### Proposed shortcuts

| Shortcut | In the active workspace |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Start a paired capture |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Drop an interruption marker |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Toggle the raw trace |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Export the current review |
| <kbd>Esc</kbd> | Dismiss the open preview |

These bindings describe the proposed Windows interface.
They apply when the workspace has focus and the cursor is outside a text field.

## Troubleshooting

### Flat trace

The wrong stick may be selected.

**Next step** · Move one axis at a time and reselect the active input.

### Two device entries

A remapper may expose a virtual pad.

**Next step** · Record the device label and use a single source throughout.

### Large first gap

The capture may include idle time.

**Next step** · Repeat with movement already underway when sampling starts.

<a id="faq"></a>

## Frequently asked questions

<details>
<summary><strong>Does 4 ms prove my pad runs at 250 Hz?</strong></summary>

Its reciprocal is 250 changes per second for a uniform sequence. A stick trace alone cannot establish the hardware report rate.

</details>

<details>
<summary><strong>Can this measure click-to-screen delay?</strong></summary>

No. That requires a separate measurement of the physical input and the visible response.

</details>

<details>
<summary><strong>Should I remove every spike?</strong></summary>

Keep unexplained spikes. Only annotate interruptions you actually observed, and retain the unfiltered capture.

</details>

<details>
<summary><strong>Where can I find the original project?</strong></summary>

Visit [cakama3a/Polling](https://github.com/cakama3a/Polling).
The original authors maintain their own project and release schedule.

</details>

---

## Release checklist

The first Windows milestone is **Signal Trace**.
The following checks define the proposed acceptance criteria.

- [ ] The live trace should follow a slow circle without switching device names.
- [ ] Capture a second pair in reverse order to spot warm-up effects.
- [ ] Compare the exported columns with [the example file](assets/pair-01.csv).
- [ ] Check the installer on a clean Windows x64 profile.
- [ ] Verify that the portable copy finds its preferences after a folder move.

### Beyond v1.2.0

Compare the center and edge of the stick travel using two independent pairs of runs.

## Feedback

Use the fork’s own issue tracker for edition-specific feedback.
Keep the report small enough for someone else to reproduce.

**Include these details**

Stick choice, input API, sample duration and both unfiltered interval summaries.

**Add the environment**

- Windows version and architecture
- Polling Pulse version and package type
- Steps leading up to the discrepancy
- Expected result and observed result

Review attachments for account names, personal paths and unrelated data before sharing.

## Credits and licensing

The starting point for this design is [cakama3a/Polling](https://github.com/cakama3a/Polling).
Credit belongs to cakama3a and the upstream contributors for the original work.

**Upstream license** · [MIT](https://github.com/cakama3a/Polling/blob/main/LICENSE.txt)

Retain the original copyright and MIT permission notice in copies and substantial portions of the software.

Polling Pulse is an independent proposal.
Its name, sample data and release plan do not imply endorsement by the upstream team.

---

<p align="center">
  <a href="#top">Back to top ↑</a> ·
  <a href="release_note.md">Release notes</a> ·
  <a href="https://github.com/cakama3a/Polling">Original project ↗</a>
</p>
