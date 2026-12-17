<p align="center">
  <img src="assets/logo.svg" alt="RCDF Reader logo" width="128">
</p>

<h1 align="center">RCDF Reader</h1>

<p align="center">
  Open, explore and export encrypted RCDF data files. No R or coding needed.<br>
  For Mac, Windows and Linux.
</p>

<p align="center">
  <a href="https://github.com/yng-me/rcdf-reader/releases/latest"><b>Download the latest version</b></a>
</p>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshot-main-dark.png">
  <img src="assets/screenshot-main.png" alt="The persons table with value labels, and a summary of the relationship variable">
</picture>
</p>

RCDF Reader is a desktop app for opening encrypted RCDF data files (`.rcdf`), the files written by the [`rcdf`](https://github.com/yng-me/rcdf) R package. With it you can look through the data, find what you need, and save it in the format you work with.

## What you can do

- **Open RCDF files** with the key you were given, including files sealed with post-quantum (ML-KEM) keys, and also Parquet files.
- **Browse the data** in a table: sort, filter and search any column.
- **See what each variable means**, with its labels and value labels. Show value labels alone, or with their codes.
- **Ask questions with SQL, R or Python** in the Playground, and keep your scripts.
- **Save the data** as CSV, TSV, Excel, Stata, SPSS, Parquet, JSON or SQLite. Long exports show their progress, and you can cancel them.
- **View Tabulations and Dashboards** that others made and shared with you. Click a chart to filter the rest of the Dashboard, and save it as a PDF.
- **Run Plugins:** install a Plugin someone shared with you and run its scripts, tables and Dashboards on your data.
- **Open files by double-clicking** them: RCDF files, Tabulations, Dashboards and Plugins.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/demo-filter-sort-dark.gif">
  <img src="assets/demo-filter-sort.gif" alt="Filtering the table to one region, then sorting it by monthly income">
</picture>
</p>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshot-playground-dark.png">
  <img src="assets/screenshot-playground.png" alt="An R script in the Playground turning codes into value labels and counting adults' schooling by sex">
</picture>
</p>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshot-plugins-dark.png">
  <img src="assets/screenshot-plugins.png" alt="A Plugin's Command run on the Dataset, showing the table it made of poverty by region, with its Tabulation and Dashboard">
</picture>
</p>

## Download and install

Download the latest version, **v0.5.0**:

| Your computer | Download | How to install |
|---|---|---|
| Mac | [RCDF Reader for Mac (.dmg)](https://github.com/yng-me/rcdf-reader/releases/latest/download/RCDF.Reader_0.5.0_universal.dmg) | Open it and drag RCDF Reader into Applications. |
| Windows | [RCDF Reader for Windows (.exe)](https://github.com/yng-me/rcdf-reader/releases/latest/download/RCDF.Reader_0.5.0_x64-setup.exe) | Run it and follow the steps. |
| Linux | [.deb](https://github.com/yng-me/rcdf-reader/releases/latest/download/RCDF.Reader_0.5.0_amd64.deb) or [.AppImage](https://github.com/yng-me/rcdf-reader/releases/latest/download/RCDF.Reader_0.5.0_amd64.AppImage) | Install the `.deb`, or make the `.AppImage` executable and run it. |

The installers aren't signed yet, so your computer warns you the first time you open RCDF Reader. On a Mac, open the app, choose **Done**, then go to **System Settings ▸ Privacy & Security** and click **Open Anyway**. On Windows, choose **More info ▸ Run anyway**.

Older versions are on the [Releases](https://github.com/yng-me/rcdf-reader/releases) page.

## Updates

RCDF Reader checks for new versions on its own and asks before installing one. You can also check any time with **Check for Updates…**.

## Opening a file

An RCDF file is locked. To open it, you need its key from the person or office that shared the file with you. RCDF Reader can't open a file without it, and nobody else can open it for you.

## RCDF Reader Pro

RCDF Reader Pro has everything in RCDF Reader, plus:

- **Tabulate:** build frequency tables and cross-tabulations, and export them.
- **Dashboards:** make charts, maps, KPIs, tables and filters into a page you can share, and format charts as you would in Excel.
- **More files:** open CSV and TSV files, and several RCDF files side by side.
- **Derived tables from other files:** use files outside your dataset, such as a list of region names.
- **Lakes:** open and query a whole collection of datasets at once.
- **Seal:** make a new RCDF file from your data, with a post-quantum (ML-KEM) or RSA key.
- **Reseal:** lock an RCDF file again with new keys, or make a copy with only the rows you choose.
- **Make Plugins:** bundle your scripts, Tabulations and Dashboards into one file others can install and run.
- **Convert to GeoParquet:** turn a Shapefile or GeoPackage into a file for maps.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshot-tabulate-dark.png">
  <img src="assets/screenshot-tabulate.png" alt="A cross-tabulation in Tabulate of having a job or business by relationship to the head and sex, with counts and percents, a footnote and a source note set in the Style panel">
</picture>
</p>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screenshot-dashboard-dark.png">
  <img src="assets/screenshot-dashboard.png" alt="A Dashboard with KPI cards, a Filter group, a map, bar, area, heatmap, treemap and box charts">
</picture>
</p>

Pro is a thank-you to Sponsors of the app:

<a href="https://buymeacoffee.com/bhasabdulsamad"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="40"></a>

To get it:

1. Download the **Pro** version for your computer:
   [Mac](https://github.com/yng-me/rcdf-reader/releases/latest/download/RCDF.Reader.Pro_0.5.0_universal.dmg) ·
   [Windows](https://github.com/yng-me/rcdf-reader/releases/latest/download/RCDF.Reader.Pro_0.5.0_x64-setup.exe) ·
   [Linux .deb](https://github.com/yng-me/rcdf-reader/releases/latest/download/RCDF.Reader.Pro_0.5.0_amd64.deb) ·
   [Linux .AppImage](https://github.com/yng-me/rcdf-reader/releases/latest/download/RCDF.Reader.Pro_0.5.0_amd64.AppImage)
2. In the app, open **Help ▸ Activate…** and save an Activation request.
3. Send the request as the dialog explains. You'll get an Activation reply back.
4. Open the reply with **Help ▸ Activate… ▸ Open Activation reply…**.

An Activation is for one computer and user account, and it lasts until the date it shows. Until you activate it, or after the Activation ends, the Pro download works just like RCDF Reader, and your files and settings are kept.

## Your privacy

Your data stays on your computer. The app doesn't collect or upload what you open. Read more in the [Privacy Policy](PRIVACY.md) and the [Terms of Use](TERMS.md).

## Help

The app has a User Guide under the **Help** menu, and you can save it as a PDF.
