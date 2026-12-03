# Windows 11 imaging and restore lab

```mermaid
flowchart TD
    subgraph host["VirtualBox host PC"]
        source["Source VM · Windows 11 Pro"]
        target["RestorePC · blank virtual disk"]
        copy["Second copy on host drive"]
    end
    usb["USB drive · Rescuezilla disk image"]
    source -->|"Generalize with Sysprep, then capture"| usb
    usb -->|"Restore all four partitions"| target
    usb -->|"Copy before checking USB"| copy
```

I wanted to see if I could take a Windows 11 installation from one VM, put it on a second blank VM, and keep a file I created before Sysprep. All four partitions were restored. Windows booted on the second VM, and my proof file was still there.

[Read my full lab notes with screenshots (62-page PDF)](Windows-11-Imaging-Original-Walkthrough-Redacted.pdf)

**Setup:** VirtualBox, Windows 11 Pro, Sysprep, Rescuezilla, and a USB drive. I used two VMs: one to prepare the image and a blank one to test the restore.

## 1. Prepare the first VM

I installed Windows 11 Pro in VirtualBox with 8192 MB of memory, 3 CPUs, and EFI enabled. At Windows setup, I pressed Ctrl + Shift + F3 to enter Audit Mode. I created a folder on Local Disk C named ImageTest, wrote something in Notepad, and saved it as `C:\ImageTest\proof.txt`. Then I took a snapshot in case anything went wrong.

![ImageTest folder on the original C drive](images/source-folder.png)

## 2. Capture the image

I ran Sysprep as administrator, chose OOBE, checked Generalize, and selected Shut down. After the VM powered off, I booted directly into the Rescuezilla ISO. I gave the VM access to my USB drive, selected the Windows virtual disk as the source, and left all four partitions checked. The USB drive was the destination for the backup.

## 3. Check the backup

Rescuezilla verified the filesystem images for three partitions. It reported that verification of the raw image for the 16 MB partition (sda2) was unsupported. I still needed to see if the image would actually restore and boot.

Windows also prompted me to check the USB drive. I copied the backup folder to another drive first so I had a second copy. The drive check reported no errors.

## 4. Restore onto a blank VM

I created the second VM with a blank virtual disk. The setup summary showed unattended installation even though I had unchecked it, so I removed the ISO, finished creating the VM, and mounted the Rescuezilla ISO afterward.

I started Rescuezilla, selected the backup on the USB, and chose the second VM’s blank disk as the destination. All four partitions were restored.

![Rescuezilla reports the partition table and four partitions restored](images/restore-summary.png)

## 5. Check the result

I booted the second VM from its restored disk. Windows started, and I named the device RestorePC. I pressed Ctrl + Shift + F3, opened File Explorer, and went back to `C:\ImageTest`.

![The original proof.txt open in Notepad on the restored Windows VM](images/restored-proof.png)

**Proof.txt is still here. Everything worked!**

## Lessons learned

- I mounted the Rescuezilla ISO and restarted the first VM. It went right back into Windows. I had to open Boot Manager and select the virtual DVD drive myself. I checked that I could get back to that menu before I ran Sysprep.
- Rescuezilla could verify three partition images. For the 16 MB raw partition it said verification was unsupported. Restoring onto a separate blank VM gave me a way to test the part I actually cared about: could I boot Windows and open my original file?

## What I would improve

Next time I’d record a SHA-256 hash of `proof.txt` before running Sysprep and compare it with the hash of the restored file. In this run I opened the file and read the original message. Comparing the hashes would also let me check that its contents matched byte for byte.
