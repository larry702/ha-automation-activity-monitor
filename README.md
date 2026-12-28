# 🤖 Home Assistant Automation Activity Monitor

> **Observe automatically, investigate selectively, approve deliberately.**

See which Home Assistant automations have changed their behaviour, which are consistently busy, and which run most often.

Every automation run is written to a log file. A sensor counts the runs in rolling 24-hour periods over the last 7 days, and a dashboard shows what deserves attention.

![What Changed card with the Evidence dropdown open](docs/images/what-changed.png)

*Automation names in the pictures are examples.*

## 💡 Why use it?

A list of the busiest automations always shows the same names. This monitor compares each automation **with its own recent past**, so it can answer:

- 🔎 Has something changed?
- 🔬 Is the change real, or just one unusual day?
- ⛔ Has a normally busy automation gone quiet?

## 🔄 How it works

```mermaid
flowchart LR
    A[Any automation runs] --> B[Logger automation]
    B --> C[(Audit log)]
    C -->|every 5 minutes| D[Activity sensor]
    E[Settings sensor] --> F[Dashboard]
    D --> F
```

Everything runs inside Home Assistant. The monitor sends nothing to outside services.

## 📊 The dashboard

| Card | Question it answers |
| :--- | :--- |
| 🔎 What Changed | Which automations differ from their own preceding 6 days? |
| ⚙️ Consistently Busy | Which run at a high rate day after day? |
| 🤖 Automation Runs | Which run most often overall? |

The **Help & Definitions** shortcut explains the columns, flags and verdicts, and shows the thresholds in use.

![Overview page](docs/images/overview.png)

<details>
<summary>❔ See the full Help &amp; Definitions text</summary>

![Help and Definitions notification](docs/images/help.png)

</details>

The **Detailed Activity** page ranks the automations with the most runs:

![Automation Runs card](docs/images/automation-runs.png)

### 🚩 Flags

| Flag | Meaning |
| :---: | :--- |
| 🔺 | At least doubled |
| 🔻 | Halved or lower |
| 🆕 | Runs in the last 24 hours, but none in the preceding 6 days |
| ⛔ | No runs in the last 24 hours |

A flag also needs a difference of at least 50 runs per 24 hours.

### 🔬 Evidence

The **Evidence** dropdown under What Changed shows what lies behind each flag: the runs in each of the seven 24-hour periods and a verdict. Click a name to open its traces. A note appears if the automation is switched off or missing.

| Verdict | Meaning |
| :--- | :--- |
| ✅ Strong | Clearly different from all six preceding days, or a clean start or change part-way through them |
| 🟡 Mixed | Some of the six days were similar, or the automation normally varies too much for today to stand out |
| ⚠️ Weak | An unusual day moved the average; today is near typical |

A typical day is the median of the six preceding days. The verdict never adds or removes a flag.

## 🗺️ Project phases

| Phase | Purpose | Status |
| :--- | :--- | :--- |
| 1 | Compare the last 24 hours with the preceding 6 days; identify consistently busy automations | Current |
| 2 | Keep daily history and compare over 30 days | Planned |
| 3 | User-approved baselines with tolerances for selected automations | Planned |

## 📁 Files

| File | Purpose |
| :--- | :--- |
| `packages/automation_activity_monitor.yaml` | Logger, sensor, settings and Help |
| `packages/automation_activity_monitor_log_cleanup.yaml` | Nightly deletion of log entries over 60 days old |
| `dashboard/automation_activity_dashboard.yaml` | Complete dashboard, for the raw configuration editor |
| `CHANGELOG.md` | What changed in each version |

## ✅ Requirements

- Home Assistant with [packages](https://www.home-assistant.io/docs/configuration/packages/) enabled. Tested with 2026.12.3.
- The built-in **File** integration.
- **Stack In Card** and **Expander Card** from [HACS](https://hacs.xyz/), for the Evidence dropdown.

## 📦 Installation

Back up your Home Assistant configuration first.

1. Create the folder `/config/z_file_notifications`, and allow Home Assistant to write to it in `configuration.yaml`:

   ```yaml
   homeassistant:
     packages: !include_dir_named packages
     allowlist_external_dirs:
       - /config/z_file_notifications
   ```

   Merge this into any `homeassistant:` section you already have, then restart.

2. Go to **Settings > Devices & services**, add the **File** integration, and set up a notification file at `/config/z_file_notifications/automation_activity_audit.log`.

3. Copy the files from `packages` into `/config/packages`. Change `notify.file_7` to the notify entity created in step 2, and change the log path in both files if yours is different.

   > ⚠️ The cleanup file **permanently deletes** log entries over 60 days old, every night at 02:30. Leave it out if you want to keep everything.

4. Check the configuration, then restart Home Assistant.

5. Install **Stack In Card** and **Expander Card** from HACS.

6. Create a new dashboard, open its **Raw configuration editor**, and paste in `automation_activity_dashboard.yaml`. The **Summaries** shortcut opens `/home/overview`; change or remove it if you do not use that page.

The comparison cards start working once the log holds 7 days of history.

## 🔧 Settings

Edit the five values in the CONFIGURATION block of `automation_activity_monitor.yaml`. The cards and Help read them from there.

| Setting | Default | Meaning |
| :--- | ---: | :--- |
| `busy_interval_minutes` | 5 | Average interval that counts as busy (5 minutes = 288 runs a day) |
| `min_busy_days` | 6 | Busy days needed out of the last 7 |
| `surge_ratio` | 2.0 | Flag an increase at this multiple |
| `drop_ratio` | 0.5 | Flag a decrease at this multiple |
| `min_difference` | 50 | Smallest difference in runs worth flagging |

## 📏 How much history to keep

The audit log is the monitor's only memory. Every scan counts the runs again from the log, so a restart loses nothing, but anything deleted from the log can no longer be counted.

| Days kept | What it means |
| :--- | :--- |
| Under 7 | ❌ Too short. The comparison cards show "Insufficient historical data". |
| 8 to 10 | ✅ Enough for accurate results today, with a small safety margin. Best for small systems. |
| 60 | ✅ The default. Leaves room for the planned 30-day comparison. |

**Keeping more than 7 days does not make today's figures more accurate.** The cards only use the last 7 days. The extra history is for looking back, and for phase 2.

### 🐢 On a small system

Each scan reads the whole log, so a longer log takes longer. Home Assistant stops a scan after **30 seconds** (`command_timeout`), and the cards then show "No scan result yet". If that happens:

1. 🧹 Keep fewer days: change `5184000` in the cleanup file, for example to `864000` for 10 days. This **permanently deletes** the older entries the next time the cleanup runs.
2. ⏱️ Scan less often: raise `scan_interval` from `300` to `900` seconds (15 minutes).
3. ⏳ Allow more time: raise `command_timeout`, but keep it well below `scan_interval`.

### ⚡ How the scan was made faster

Most of a long log is older than 7 days, and those entries only need to be recognised as old. Earlier versions checked every line in full before finding that out. The current version:

- 📅 **Checks the age first.** Older entries are counted as history and skipped at once.
- ✂️ **Reads by position.** The date and time are always in the same place, so it goes straight to them instead of searching the line.
- 🧠 **Remembers what it has checked.** Each date and automation name is validated once, not on every line.

Both versions gave identical counts. Time for one scan at about 11,000 runs a day:

| History | Log size | Before | Now |
| :--- | ---: | ---: | ---: |
| 10 days | 11 MB | 1.4 s | **0.5 s** |
| 30 days | 34 MB | 3.9 s | **1.0 s** |
| 60 days | 68 MB | 7.4 s | **1.5 s** |

*Measured on a cloud computer with made-up data. A small system such as a Raspberry Pi will be slower.*

## 🩺 Troubleshooting

| What you see | What to check |
| :--- | :--- |
| ⏳ Insufficient historical data | Wait until the log holds 7 days of runs. |
| 🚨 The audit log file was not found | The log path in the package, and the notify entity. |
| 🚨 Too many damaged lines | Open the log and look for lines in a different format. |
| ⏳ No scan result yet | Home Assistant may be starting. If it stays, the scan may be timing out: see [On a small system](#-on-a-small-system). |
| ⚠️ Configuration missing or invalid | The five settings, and whether the package is loaded. |
| "Custom element doesn't exist" | Install the two HACS cards, then refresh the browser. |
| Counts out by whole hours | The time zones of Home Assistant and its container. |

## ⚠️ Limits

- ⏱️ The sensor updates every 5 minutes. Nothing resets at midnight.
- ⏳ The average adapts, so a flag can clear within days even if the change remains.
- 💊 An automation that normally runs fewer than 50 times a day is not flagged when it stops. Do not rely on this monitor for important reminders.
- 🩹 A few damaged log lines are skipped and reported. If too many are damaged, the cards show why the scan failed.
- 🚨 The sensor shows `-1` when a scan fails.
- 🧹 The log grows by roughly 1 MB for every 10,000 runs. The cleanup keeps 60 days. See [How much history to keep](#-how-much-history-to-keep).
- 🔺 A recently added automation can slow down while still showing 🔺. Check its daily counts in Evidence.
- 🌍 Home Assistant and its container must use the same time zone. On Home Assistant Container, set the `TZ` environment variable.
- 🔢 Run counts show how often an automation ran, not whether it worked or how much processor time it used.

## 🗑️ Removing it

Delete the dashboard and the two package files, then restart Home Assistant. The audit log stays until you delete it.

## 🔒 Before you share your log

The audit log lists the names of your automations and when they run, which can reveal when people are home. Remove private details before posting it in an issue.

## 📄 License

[MIT](LICENSE)
