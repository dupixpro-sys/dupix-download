# Dupix: Read Me

Dupix is photo culling for Mac and Windows. It groups your bursts and picks the sharpest frame. It flags closed eyes, blur and copies. It runs on your own computer, so your photos never leave it.

This page covers downloading, installing, the security warnings you'll see on first open, your licence, updating, removing Dupix and getting help.

**Website:** https://dupix.in · **Help:** dupixpro@gmail.com · **Instagram:** @dupixpro

---

## Contents

1. [Before you start](#1-before-you-start)
2. [Which file do I download?](#2-which-file-do-i-download)
3. [Install on a Mac](#3-install-on-a-mac)
4. [Mac security warnings and how to get past them](#4-mac-security-warnings-and-how-to-get-past-them)
5. [Install on Windows](#5-install-on-windows)
6. [Windows security warnings and how to get past them](#6-windows-security-warnings-and-how-to-get-past-them)
7. [Why these warnings appear, and is Dupix safe?](#7-why-these-warnings-appear-and-is-dupix-safe)
8. [First start: your licence key](#8-first-start-your-licence-key)
9. [Free trial, beta and buying](#9-free-trial-beta-and-buying)
10. [AI levels](#10-ai-levels)
11. [Moving to a new computer](#11-moving-to-a-new-computer)
12. [Updating Dupix](#12-updating-dupix)
13. [Removing Dupix](#13-removing-dupix)
14. [Privacy: what leaves your computer](#14-privacy-what-leaves-your-computer)
15. [Troubleshooting](#15-troubleshooting)
16. [Getting help](#16-getting-help)

---

## 1. Before you start

| | Mac | Windows |
|---|---|---|
| System | macOS 12 Monterey or later | Windows 10 or 11, 64-bit |
| Processor | Apple silicon (M1, M2, M3, M4 or later) or Intel | Intel or AMD 64-bit (ARM version also available) |
| Memory | 8 GB works, 16 GB recommended for big RAW shoots | 8 GB works, 16 GB recommended |
| Disk space | About 500 MB for the app, plus 1.6 to 5.8 GB if you download an AI level | Same |
| Internet | To download, activate, and once every 30 days to check the licence | Same |

Dupix reads RAW from Canon, Nikon, Sony, Fujifilm, Olympus, Panasonic and Pentax, plus DNG, JPEG, HEIC, TIFF, PNG and WebP.

## 2. Which file do I download?

Always download from **https://dupix.in**. Its buttons link to the right file.

| Your computer | File |
|---|---|
| Mac with Apple silicon (M1 or later) | `Dupix-Mac-Apple-silicon.dmg` |
| Mac with Intel processor | `Dupix-Mac-Intel.dmg` |
| Windows PC (almost every PC) | `Dupix-Windows-Setup.exe` |
| Windows on ARM (for example Snapdragon laptops) | `Dupix-Windows-ARM-Setup.exe` |

**Not sure which Mac you have?** Click the Apple menu (top-left), then **About This Mac**. If it says *Chip: Apple M1/M2/M3/M4*, take Apple silicon. If it says *Processor: Intel*, take Intel. On an Intel Mac everything works except the AI levels.

**Not sure about Windows?** Take `Dupix-Windows-Setup.exe`. Only take the ARM file if Settings, System, About says *ARM-based processor*.

## 3. Install on a Mac

1. Open the downloaded `.dmg` file. A window opens with the Dupix icon and your Applications folder.
2. **Drag Dupix onto the Applications folder.** Don't run it from the disk image window.
3. Eject the disk image: in Finder's sidebar, click the eject button next to *Dupix*.
4. Open **Applications** and double-click **Dupix**.
5. The first time, macOS shows a warning. That's expected: follow section 4 once and you're done.

## 4. Mac security warnings and how to get past them

Dupix isn't registered with Apple yet (see section 7). macOS asks you to confirm the first time you open it. You only do this once per install.

### Warning A: "Dupix Not Opened" / "Apple could not verify Dupix is free of malware" (macOS 15 Sequoia and later)

On macOS 15 and later, right-click > Open no longer skips this warning. Use System Settings:

1. In the warning, click **Done** (not *Move to Bin*).
2. Open the **Apple menu > System Settings**.
3. Click **Privacy & Security** in the sidebar.
4. Scroll down to the **Security** section. You'll see *"Dupix" was blocked to protect your Mac.*
5. Click **Open Anyway**.
6. Enter your Mac password or use Touch ID.
7. A last warning appears. Click **Open Anyway** again.

Dupix now opens. From then on it opens with a normal double-click.

The *Open Anyway* button shows for about an hour after you tried to open Dupix. If it's not there, double-click Dupix in Applications again, click Done, and go straight back to Privacy & Security.

### Warning B: "Dupix can't be opened because it is from an unidentified developer" (macOS 12 to 14)

1. Click **OK**.
2. In **Applications**, **right-click** (or Control-click) **Dupix** and choose **Open**.
3. Click **Open** in the dialog.

If that dialog has no Open button, use the System Settings steps from Warning A. On macOS 12, Privacy & Security is under System Preferences > Security & Privacy > General.

### Warning C: "Dupix is damaged and can't be opened. You should move it to the Bin."

This one is rare. Dupix isn't damaged: macOS marked the download as untrusted. To fix it:

1. Click **Cancel** (don't move it to the Bin).
2. Make sure Dupix is in your **Applications** folder.
3. Open **Terminal** (Applications > Utilities > Terminal).
4. Copy this line, paste it into Terminal and press Return:

   ```
   xattr -dr com.apple.quarantine /Applications/Dupix.app
   ```

5. Close Terminal and open Dupix again.

This command only removes the "downloaded from the internet" flag from Dupix. Nothing else on your Mac changes.

### Warning D: "Dupix would like to access files in your Desktop / Documents / Downloads folder" or on an external drive

Click **Allow**. Dupix needs to read the photos in the folder you chose. If you clicked *Don't Allow* by mistake: System Settings > Privacy & Security > **Files and Folders** > Dupix, and switch the folder on. For external drives, switch on *Removable Volumes*.

### Work Mac or school Mac

If your Mac is managed by an IT department, *Open Anyway* may be missing or switched off. Ask your IT team to allow Dupix, or use a personal computer.

## 5. Install on Windows

1. Download `Dupix-Windows-Setup.exe` from dupix.in.
2. Your browser may warn about the download first. See section 6, Warning A.
3. Double-click the file in your Downloads folder.
4. Windows shows a blue SmartScreen box. See section 6, Warning B.
5. In the installer, choose **Only for me** (recommended), pick the folder or keep the suggested one, and click **Install**.
6. Click **Finish**. Dupix starts, and a desktop shortcut called **Dupix** is created.

## 6. Windows security warnings and how to get past them

Dupix isn't signed with a Microsoft-registered certificate yet (see section 7), so Windows asks you to confirm. You only do this once per install.

### Warning A: the browser blocks the download

- **Microsoft Edge:** *"Dupix-Windows-Setup.exe isn't commonly downloaded"*. In the downloads panel, hover over the file, click **…** (More actions), then **Keep**. In the next box click **Show more**, then **Keep anyway**.
- **Google Chrome:** *"Unverified download blocked"* or *"Dupix-Windows-Setup.exe may be dangerous"*. Open the downloads list (Ctrl+J) and click **Keep** or **Download unverified file**.
- **Firefox:** if it says the file is not commonly downloaded, open the downloads list and click **Allow download**.

### Warning B: "Windows protected your PC" (Microsoft Defender SmartScreen)

1. Click **More info** (the small link under the text).
2. Check that it says *App: Dupix-Windows-Setup.exe*.
3. Click **Run anyway**.

### Warning C: "Do you want to allow this app to make changes to your device?" (User Account Control)

You only see this if you chose *For all users*. It says *Unknown publisher*. Click **Yes**.

### Warning D: "Smart App Control blocked an app that may be unsafe" (Windows 11)

Smart App Control is a stricter Windows 11 feature, mostly on new or freshly reset PCs. Unlike SmartScreen it has **no Run anyway button** and no way to allow one app. To install Dupix you have to turn it off:

1. Click **Start** and type **Smart App Control**, then open **Smart App Control settings**. (Or: Windows Security > App & browser control > Smart App Control settings.)
2. Choose **Off**.
3. Run `Dupix-Windows-Setup.exe` again and follow Warning B.

Microsoft Defender antivirus and SmartScreen stay on. On recent Windows 11 updates you can switch Smart App Control back on later from the same screen. On older versions, turning it off is permanent until Windows is reset. If you'd rather not change this setting, wait for the signed version of Dupix (see section 7) or email us.

### Warning E: your antivirus quarantines Dupix

Some antivirus programs (Norton, McAfee, Quick Heal, Avast and others) are suspicious of any new app that isn't signed. If yours removes Dupix or blocks it:

1. Open your antivirus and find its **Quarantine** or **History**.
2. **Restore** the Dupix file and **add an exception** for the Dupix folder (normally `C:\Users\<you>\AppData\Local\Programs\Dupix`).
3. Please email us the name of your antivirus and its message, so we can report the false alarm to them.

### Work or school PC

If an administrator manages the PC, installation may be blocked entirely. Ask your IT team, or use a personal computer.

## 7. Why these warnings appear, and is Dupix safe?

Apple and Microsoft show these warnings for any app that hasn't joined their paid developer programmes. Signing with Apple costs US$99 a year, and a Windows code-signing certificate costs about as much again. During the beta we chose to keep that cost out of your price. The warnings don't mean anything was found wrong with Dupix. They mean Apple and Microsoft haven't registered who made it.

What we do to keep it safe:

- **Download only from dupix.in.** Its download buttons go straight to our official GitHub release page, `github.com/dupixpro-sys/dupix-download`. Never install Dupix from another site, a shared drive or a message.
- **Your photos never leave your computer.** See section 14.
- **Nothing is deleted.** Dupix moves marked photos into a review folder next to your originals, and *Put them back* undoes it.
- **You can check the file.** Each release lists SHA-256 checksums (`SHA256-macOS.txt`, `SHA256-Windows.txt`). To compare:
  - Mac Terminal: `shasum -a 256 ~/Downloads/Dupix-Mac-Apple-silicon.dmg`
  - Windows PowerShell: `Get-FileHash $env:USERPROFILE\Downloads\Dupix-Windows-Setup.exe`

  The long code must match the one on the release page exactly.

We plan to register with Apple and Microsoft as Dupix grows. When we do, these warnings go away with a normal update.

## 8. First start: your licence key

1. Dupix opens on **Activate Dupix**.
2. If you don't have a key yet, click **Start your free week at dupix.in**. dupix.in opens in your browser.
3. Sign in, or create a free account with your email or Google. Confirm your email if asked.
4. Your key page shows your licence key, like `DUPX-XXXX-XXXX-XXXX-XXXX`. Click **Copy key**.
5. Back in Dupix, paste the key and click **Activate**.

That's it. There's no sign-in inside the app. Keep your key to yourself: it works on one computer at a time.

## 9. Free trial, beta and buying

- **Open beta:** Dupix works and is for sale. We're still improving it with photographers' feedback, and updates are free.
- **Free trial:** 7 days with every feature and no photo limit. No card needed. The trial starts when you create your account.
- **After the trial:** your photos, results and review folders stay exactly as they are. Dupix stops culling new folders until you buy.
- **Price:** ₹1,599 once for a licence on one computer. It never expires and nothing renews. Pay with UPI, card or netbanking through Razorpay. No GST is charged. During the beta all prices are in rupees.
- **To buy:** in Dupix click **Buy licence** (top right), or sign in at dupix.in. After paying, click **Check again** in Dupix, or wait for its next check.
- **Refund:** full refund within 7 days of paying. Email dupixpro@gmail.com from your account's email address. No reason needed.

## 10. AI levels

Dupix works fully without AI. The optional AI levels give doubtful frames a second look: closed eyes against looking down, henna patterns that look like faces, and hard calls between two similar frames. They're free model files that download once and run on your computer.

| Level | Download | Suits |
|---|---|---|
| Basic | none | every computer |
| AI Smart | 1.6 GB | Apple silicon with 8 GB |
| AI Pro | 3.0 GB | 16 GB of memory |
| AI Max | 5.8 GB | 24 GB of memory or more |

Dupix checks your computer and suggests a level the first time you open it. Change it any time in **Cull settings**, under **AI second opinion**. While a level downloads, its progress shows at the top of the window. On Intel Macs only Basic is available.

## 11. Moving to a new computer

1. On the old computer you don't need to do anything, but you can uninstall Dupix (section 13).
2. Sign in at **dupix.in/key.html** and click **Move to a new computer**, then **Yes, free my key**.
3. Install Dupix on the new computer and paste the same key.

You can move your key yourself twice in any 12 months. After that, one more move opens 30 days after the last one. If you're stuck, email us and we'll free it for you.

## 12. Updating Dupix

Dupix doesn't update itself yet. When there's a new version, we post it on dupix.in and @dupixpro.

- **Mac:** download the new `.dmg`, drag Dupix into Applications and choose **Replace**. You may see the warning from section 4 once more.
- **Windows:** download and run the new `Dupix-Windows-Setup.exe`. It installs over the old version.

Your licence, settings, AI level and remembered shoots are kept.

## 13. Removing Dupix

- **Mac:** drag Dupix from Applications to the Bin. To also remove its settings and AI files, open Finder, press Shift+Cmd+G, go to `~/Library/Application Support/Dupix` and delete that folder.
- **Windows:** Settings > Apps > Installed apps > Dupix > **Uninstall**. To also remove its settings and AI files, delete `%APPDATA%\Dupix` (paste that into the File Explorer address bar).

Your photos and review folders are never touched when you remove Dupix.

## 14. Privacy: what leaves your computer

- **Never sent:** your photos, thumbnails, faces, file names, folder names or results. All checks, AI included, run on your computer.
- **Sent to dupix.in:** your licence key, a scrambled code for this computer, the computer's name, the Dupix version and the photo counts used by the trial. That's how one licence works on one computer.
- **Downloaded:** the app and AI model files come from GitHub and Hugging Face. Some analysis files come from Google and jsDelivr. These downloads show your IP address to those services, never your photos.
- **Send feedback** in the app includes the Dupix version, your system, memory, AI level and the counts from your last scan, so we can help faster. Never photos or file names.

Full details: https://dupix.in/privacy.html

## 15. Troubleshooting

| What you see | What to do |
|---|---|
| Mac: no *Open Anyway* button | Open Dupix again, click Done, then go straight to Privacy & Security (section 4, Warning A). |
| Mac: "damaged and can't be opened" | Section 4, Warning C. |
| Windows: no *Run anyway* | Click *More info* first. If it's Smart App Control, see section 6, Warning D. |
| Dupix disappears right after installing (Windows) | Your antivirus removed it. See section 6, Warning E. |
| "This key is already active on another computer" | Free it on your key page (section 11), or email us. |
| "Connect to the internet once" | Dupix checks its licence at least every 30 days. Connect, then click Check again. |
| Bought, but Dupix still says trial | Click **Check again** on the licence screen, or restart Dupix. |
| Photos show sideways | Update to the latest version (fixed in 1.4.1). |
| An AI level won't download | Check free disk space (section 1) and your internet, then try again from Cull settings, AI second opinion. |
| A folder on an external drive can't be read (Mac) | Allow *Removable Volumes* (section 4, Warning D). |
| Scan is slow | Copy the shoot to your internal drive first. USB hard drives and network drives are much slower. |

## 16. Getting help

- **In the app:** account menu > **Send feedback**. It reaches us with your app details, so we can help faster.
- **Email:** dupixpro@gmail.com. Include your Dupix version, Mac or Windows, and a screenshot of any message. For payments, add the Razorpay payment ID from your receipt. We usually reply within 2 working days.

Terms: https://dupix.in/terms.html · Refunds: https://dupix.in/refund.html · Privacy: https://dupix.in/privacy.html

© Dupix
