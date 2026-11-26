# Installing Tensyr

## Requirements

- **Windows 10 or Windows 11, 64-bit**
- About **300 MB** of disk space
- Network access from your PC to the servers you want to watch (the model servers' ports and, for GPU stats, port 9400 of dcgm-exporter)

Nothing needs to be installed on your PC besides Tensyr. On the servers, see [Connecting servers](Connecting-Servers).

## Download and install

1. Go to the **[latest release](https://github.com/hpmnt/Tensyr/releases/latest)** and, under **Assets**, download `Tensyr-Setup-<version>.exe`.
   (You don't need the `.blockmap` or `latest.yml` files — they are used by Tensyr's automatic updates.)
2. Run it. Tensyr installs in a few seconds for your Windows user (no administrator rights needed, no pages to click through), adds a desktop and Start-menu shortcut, and opens. The installation folder also holds the license agreement (`EULA.txt`) and the open-source licenses (`THIRD-PARTY-NOTICES.txt`).

   ![Installing Tensyr](images/installing.png)

3. The first time, Tensyr shows its start-up screen and then a short **welcome wizard**: welcome, the license agreement, and whether to look around with demo data or connect your servers. See [Getting started](Getting-Started).

![Tensyr's start-up screen](images/splash.png)

> **Windows SmartScreen:** if Windows shows *"Windows protected your PC"*, the installer is simply new and not yet widely downloaded. Click **More info → Run anyway** to continue — but only for an installer you downloaded from the official [Releases page](https://github.com/hpmnt/Tensyr/releases).


## Updates

Tensyr updates itself:

- It checks for a new version **when it starts**, then **every hour while it's open** and when your PC **wakes from sleep**.
- A new version downloads in the background, in a window you can **Hide**. When it's ready, the window counts down **10 seconds**, then Tensyr closes, installs the update without any installer screens, and **opens again by itself**. Monitoring and alerts pick up where they were. **Restart now** does it straight away.

  ![The update window counting down](images/update-window.png)
- Choose **Later** to keep watching — the update then installs the next time you close Tensyr. The footer says so, with a **Restart to install** button.
- **Check now** in **Settings › About & updates** checks immediately.
- After an update, **What's new** shows what changed since the version you had. Click the version number at the bottom left to see it again.

![What's new after an update](images/whatsnew.png)

## Where Tensyr keeps its data

Your settings — machines, models, URLs, alert thresholds and your dashboard layout — are kept in:

```
%APPDATA%\Tensyr\settings.json
```

API keys are stored in the same file, **encrypted with Windows DPAPI**: only your Windows user on that PC can read them. If you copy `settings.json` to another PC or Windows user, everything comes across except the keys, which you enter again there.

Readings are kept in memory for 5 minutes (for the charts and averages) and are not written to disk.

**Upgrading from 0.3:** your machines, models, API keys and thresholds carry over. Each model gets the server type **Auto-detect**, which recognises vLLM by itself.

## Uninstalling

Open Windows **Settings › Apps › Installed apps**, find **Tensyr**, and choose **Uninstall**.

Uninstalling removes the program but **keeps your settings** in `%APPDATA%\Tensyr`, so a reinstall picks up where you left off. To remove everything, delete that folder after uninstalling. Nothing is ever installed or changed on your servers.
