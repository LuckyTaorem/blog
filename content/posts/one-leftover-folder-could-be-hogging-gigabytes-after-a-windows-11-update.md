---
title: "Reclaim Disk Space: Delete Windows.old After Windows 11"
date: 2026-12-15T01:27:55.240366+05:30
draft: false
images: ["https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/one-leftover-folder-could-be-hogging-gigabytes-after-a-windows-11-update.webp"]
thumbnail: "https://pub-22d6125ed05d43f7a54350bee1bae4b3.r2.dev/posts/one-leftover-folder-could-be-hogging-gigabytes-after-a-windows-11-update.webp"
description: "A Windows 11 major update can leave a Windows.old folder that eats gigabytes. Learn why it appears, how to retrieve files, and safely delete it."
categories: ["Software"]
tags: ["Windows", "Windows.old", "Disk Cleanup"]
---

## What Is the Windows.old Folder?

When Microsoft rolls out a **major Windows 11 update**—for example, moving from version 22H2 to 23H2—the operating system creates a temporary backup of the previous installation. This backup lives in a hidden directory called **`C:\Windows.old`**. The folder contains:

- A complete copy of the prior system files (`Windows` directory).
- The previous user profile (`Users\<username>`), which holds Documents, Pictures, Desktop, and other personal data if the upgrade option “Nothing” was selected.
- Registry hives and boot configuration data needed for a rollback.

The purpose is straightforward: give users a 10‑day safety net to revert to the older build if the new version proves unstable or incompatible with critical software.

## Why It Persists After an Update

### Automatic Cleanup Timeline

Microsoft’s design assumes that most users will be satisfied with the new build within a short window. Consequently:

1. **Day 0–10** – The folder remains intact, and the “Previous Windows installation(s)” checkbox appears in the Storage cleanup UI.
2. **After Day 10** – Windows automatically deletes the folder during routine maintenance, unless a later upgrade, refresh, or reset intervenes.

If a user initiates another major upgrade **before** the 10‑day window expires, the new installer will purge any existing `Windows.old` folder to free space for the fresh copy.

### When the Folder Grows Unexpectedly Large

The size of `Windows.old` can exceed the footprint of a fresh Windows installation for two reasons:

- **Full System Backup** – By default, the folder mirrors the entire previous OS, which can be 15–30 GB depending on the edition and installed updates.
- **User Data Inclusion** – Selecting “Nothing” in the “Choose what to keep” screen tells the installer to move **all** user files into `Windows.old\Users\<username>`. A media‑rich profile (photos, videos, large documents) can push the folder well beyond 30 GB.

Because the folder is hidden and system‑protected, many users never notice it until disk‑space warnings appear.

## Assessing the Storage Impact

Before deciding to delete, it’s wise to quantify the exact space consumption:

- **Settings → System → Storage → Cleanup recommendations** (Windows 11) shows a line labeled **“Previous Windows installation(s)”** with the exact size.
- In Windows 10, the same information appears under **Storage sense → Change how we free up space automatically → Free up space now**.

A quick screenshot of the UI can help you decide whether the reclaimed gigabytes justify the loss of rollback capability.

### Real‑World Example

A user with a 256 GB SSD reported the following after a feature update:

| Component | Approx. Size |
|-----------|--------------|
| Windows.old (system files) | 18 GB |
| Windows.old (user profile) | 12 GB |
| Total | **30 GB** |

On a modest SSD, that represents more than **10 %** of total capacity—enough to trigger “Low disk space” alerts and degrade performance.

## Retrieving Files Safely

If you discover that essential documents ended up in `Windows.old`, you can manually extract them without rolling back the OS

If you discover that essential documents ended up in `Windows.old`, you can manually extract them without rolling back the OS.

### Step‑by‑step: Pulling your files out

1. **Show hidden items** – Open **File Explorer**, click the **View** menu (or the three‑dot button in newer builds), and enable **Hidden items**. This makes the `Windows.old` folder visible.
2. **Navigate to the user data** – Go to `C:\Windows.old\Users\<your‑account‑name>`. Inside you’ll find the familiar folders such as **Documents**, **Pictures**, **Desktop**, **Downloads**, etc.
3. **Copy what you need** – Select the files or folders you want to keep, right‑click and choose **Copy**, then paste them into a location on your current drive (e.g., `C:\Users\<your‑account‑name>\Documents`).
4. **Verify integrity** – Open a few of the copied files to make sure they opened correctly before you consider deleting anything.
5. **Optional clean‑up** – Once you’ve confirmed that everything you need is safely stored elsewhere, you can delete the now‑empty `Users\<your‑account‑name>` subfolder inside `Windows.old` to shrink the folder before the final removal.

> **Tip:** If you have many large media files, copy them to an external drive first. This reduces the risk of running out of space during the move.

---

## How to Safely Remove Windows.old

### Windows 11 – Using the built‑in Storage cleanup

1. Open **Settings** → **System** → **Storage**.
2. Under **Storage management**, click **Cleanup recommendations**.
3. Locate the entry that mentions **Previous Windows installation(s)**; the size displayed tells you exactly how much space will be reclaimed.
4. Tick the checkbox next to that entry and press **Clean up**. Windows will now delete the folder in the background.

### Windows 10 – Via Storage Sense

1. Launch **Settings** → **System** → **Storage**.
2. Click **Configure Storage Sense or run it now**.
3. In the **Free up space now** section, enable the option that reads **Delete previous version of Windows**.
4. Hit **Clean now** to start the purge.

Both methods achieve the same result; they simply route the operation through the OS‑provided UI, which automatically handles permissions and ensures that no critical system files are removed prematurely.

### Command‑line alternative (for power users)

If you prefer a terminal approach, open **PowerShell** with administrator rights and run:

```powershell
Takeown /F C:\Windows.old /R /D Y
icacls C:\Windows.old /grant administrators:F /T
Remove-Item -Path C:\Windows.old -Recurse -Force
```

This sequence takes ownership, grants full control to the Administrators group, and then recursively deletes the folder. Use it only if the graphical cleanup fails or if you’re scripting the process for multiple machines.

---

## Precautions Before You Hit Delete

- **Confirm you’ve backed up everything** you might need from the old profile. Once the folder is gone, Windows cannot restore those files.
- **Make sure the 10‑day rollback window has passed** (or you’re comfortable losing the ability to revert). After deletion, the only way to go back is a clean reinstall.
- **Check for pending updates** – Occasionally, a future cumulative update may still reference files inside `Windows.old`. Deleting it early is generally safe, but if you see a warning during a later upgrade, you may need to let Windows handle the cleanup automatically.

---

## When It Might Be Worth Keeping Windows.old

- **Testing new drivers or software** that could cause instability. Having the fallback option can save you from a time‑consuming reinstall.
- **Enterprise environments** where IT policies require a rollback period for major releases.
- **Limited bandwidth scenarios** where downloading the entire OS again would be costly.

If none of the above apply, freeing up the space is usually the best course of action.

---

## Conclusion

`Windows.old` is a helpful safety net that appears after a major Windows 11 (or Windows 10) upgrade. It can balloon to tens of gigabytes, especially when user data is also stored inside it. By inspecting the folder, copying any needed files, and then using the built‑in cleanup tools—or a simple PowerShell command—you can safely reclaim that storage without jeopardizing your current installation.

Keeping your system lean not only frees up valuable SSD space but also helps Windows maintain optimal performance and reduces the likelihood of “low‑disk‑space” warnings.

---

## Frequently Asked Questions

**Q: Can I delete Windows.old before the 10‑day period ends?**
A: Yes, you can manually remove it at any time, but doing so eliminates the built‑in rollback option. If you’re confident the new build works for you, feel free to delete it early.

**Q: Will deleting Windows.old affect my installed apps?**
A: No. The folder only contains the previous system files and a copy of the user profile. Your current apps and settings remain untouched.

**Q: My PC says “Not enough space to delete Windows.old.” What should I do?**
A: Try freeing a small amount of space elsewhere (e.g., delete temporary files) and then run the cleanup again. Alternatively, use the PowerShell method described above, which can sometimes bypass the UI’s space check.

**Q: Does Windows automatically delete Windows.old after the 10‑day window?**
A: In most cases, yes. Windows will clean it up during routine maintenance unless another major upgrade or a manual reset intervenes.

**Q: I’m using a secondary drive for Windows. Will Windows.old appear on that drive?**
A: The folder is always created on the drive that hosts the active Windows installation (usually the system drive). If your OS resides on a different partition, you’ll find `Windows.old` there.

---
**Source:** [*Original Article*](https://www.engadget.com/2339178/one-leftover-folder-hogging-gigabytes-windows-11-update/)


{{< comments >}}
