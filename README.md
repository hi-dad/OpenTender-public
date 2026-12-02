<p align="center">
  <img src="images/icon.png" width="88" alt="OpenTender icon">
</p>

<h1 align="center">OpenTender</h1>
<p align="center"><b>Free Excel export tool for Find a Tender</b><br>
Every UK public procurement notice for your organisation's PPONs, in a spreadsheet.</p>

<p align="center">
  <a href="https://github.com/hi-dad/OpenTender-public/releases/latest/download/OpenTender-Windows.zip"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/hi-dad/OpenTender-public/releases/latest/download/OpenTender-Mac.zip"><b>⬇ Download for Mac</b></a>
</p>

<p align="center"><img src="images/opentender.png" width="760" alt="OpenTender window"></p>

## What it does

UK public bodies have to publish their procurement notices on
[Find a Tender](https://www.find-tender.service.gov.uk), from pipeline and tender notices
through to contract awards and contract details. Each organisation is identified by a
**PPON**, for example `PABC-1234-DEFG`.

OpenTender finds **every notice published against your PPONs** and exports them to
**Excel or CSV**. You get notice types, publication dates, forecast contract start and end
dates, values, suppliers, deadlines and up to 73 columns in total, and you pick the ones
you want.

* **Free.** No account, no subscription, no API key.
* **Private.** Your PPONs and settings are saved only on your own computer and are never
  sent anywhere. The app downloads public notices by date and does the filtering on your
  computer.
* **Flexible dates.** Export everything since PPONs began (24 Feb 2025), a date range,
  or only what's new since your last export.
* **Filter by notice type:** planning, tenders, awards, contracts or other.

## Install

**Windows**
1. Download [OpenTender-Windows.zip](https://github.com/hi-dad/OpenTender-public/releases/latest/download/OpenTender-Windows.zip) and unzip it.
2. Double-click **OpenTender.exe**.
3. If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**.
   This appears because the app isn't from a big publisher.

**Mac**
1. Download [OpenTender-Mac.zip](https://github.com/hi-dad/OpenTender-public/releases/latest/download/OpenTender-Mac.zip) and unzip it.
2. Drag **OpenTender.app** into Applications (optional).
3. The first time, **right-click** the app and choose **Open**, then **Open** again. If
   that doesn't work, go to System Settings, then Privacy & Security, and click
   **Open Anyway**.

## Using it

1. Type your PPON(s) and press Enter.
2. Choose which notices you want: all, a date range or new since your last export.
3. Choose Excel, CSV or both. Files go to your **Downloads** folder unless you change it.
4. Click **Export notices**.

<p align="center"><img src="images/export-done.png" width="760" alt="Export finished"></p>

The **first export** checks every notice published since Feb 2025 to find yours, which
takes about 20–40 minutes. After that, exports only fetch new notices and take seconds.
A short date range is a quick way to try it out.

## Updates

When a new version comes out, OpenTender shows a small **"new version available"** banner
with a **Download** button. Download it, unzip it and replace the old app. Your PPONs and
settings are kept. The app never updates itself.

## Privacy

Everything stays on your computer. Your PPONs, settings and downloaded data are kept in
your user profile (`%LOCALAPPDATA%\OpenTender` on Windows,
`~/Library/Application Support/OpenTender` on Mac). The only internet traffic is to the
public Find a Tender API, asking for the notices published between two dates, and a
check of this page for the latest version number.

---

<sub>Independent tool, not an official government service. Notice data comes from Find a
Tender under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).</sub>
