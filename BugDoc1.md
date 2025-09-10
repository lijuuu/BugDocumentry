
---

# **“The Day Fedora Disappeared: How a Live OS Almost Broke My Boot”**

### **Incident**

* Dual-boot setup: Fedora + Windows.
* Used **Tails OS** from USB for temporary tasks.
* While Tails was running, the USB was **forcefully removed**.
* Upon reboot, **Fedora vanished from BIOS**, though Windows still booted.
* Initial assumption: GRUB was broken.

---

### **Investigation**

1. Booted Tails and **checked the Fedora partitions** using:

   ```bash
   lsblk -f
   ```

   * Verified Fedora root and EFI partitions were present.
2. Mounted Fedora partitions into Tails’ filesystem:

   ```bash
   sudo mkdir -p /mnt/fedora /mnt/efi
   sudo mount /dev/nvme0n1pX /mnt/fedora
   sudo mount /dev/nvme0n1pY /mnt/efi
   ```
3. Attempted to fix GRUB from outside:

   ```bash
   sudo chroot /mnt/fedora /bin/bash
   ```

   * Failed: `/bin/bash` missing or partition partially corrupted.
4. Checked for GRUB and EFI files:

   ```bash
   ls -l /mnt/fedora/boot/grub2
   ls -l /mnt/efi/EFI/fedora
   ```

   * Result: **Directories missing.**
5. System-wide search for boot-related files:

   ```bash
   sudo find / -type f 2>/dev/null | grep -Ei "grub|efi|vmlinuz|initramfs|shimx64|grubx64"
   ```

   * Confirmed **no usable bootloader or EFI files** existed.

---

### **Initial Thoughts**

* Considered doing a **fresh Fedora installation** while keeping old partitions.
* Before committing to reinstalling, remembered **Timeshift** was running, which automatically takes scheduled snapshots of the system, including `/boot` and EFI files.

---

### **The Lifesaver: Timeshift**

![Fedora EFI Backup](assets/timeshift.png)

* Found a **Timeshift snapshot containing the EFI folder**.
* Timeshift:

  * Automatically schedules system snapshots.
  * Backs up `/boot`, `/etc`, and other critical system files.
  * In this case, captured the missing EFI folder, including `shimx64.efi` and `grubx64.efi`.
* Using Timeshift allowed **restoring Fedora bootloader without reinstalling**.

---

### **Recovery Process**

1. **Move backup to persistence for safety:**

   ```bash
   sudo cp -r /mnt/timeshift/snapshots/<snapshot>/boot/efi/EFI/fedora /mnt/persist/fedora_efi_backup
   ```
2. **Restore EFI to system EFI partition:**

   ```bash
   sudo cp -r /mnt/persist/fedora_efi_backup /mnt/efi/EFI/fedora
   ```
3. **Re-register Fedora in UEFI:**

   ```bash
   sudo efibootmgr -c -d /dev/nvme0n1 -p Y -L "Fedora" -l "\EFI\fedora\shimx64.efi"
   ```
4. **Reboot & verify:**

   * BIOS now lists Fedora.
   * GRUB loads, allowing dual boot with Windows.

---

### **Key Lessons**

* **GRUB isn’t magic:** Missing boot files cannot be fixed by GRUB alone.
* **Live OS caution:** Forcefully removing a live OS while partitions are mounted can **delete or corrupt boot folders**.
* **Backups save lives:** Timeshift EFI snapshot prevented a full reinstall.
* **Prevention checklist:**

  1. Always unmount partitions before removing live OS USB.
  2. Keep regular EFI/boot backups.
  3. Verify live OS actions won’t touch system partitions unnecessarily.
  4. Automate **Timeshift snapshots**, especially for `/boot` and EFI partitions.
  5. Before reinstalling an OS, **always check for snapshot backups first**—they may save your system.

---

### **Outcome**
![Fedora Boot restore successfull](assets/actualfolder.png)

* Fedora fully restored without reinstall.
* Dual-boot with Windows intact.
* Bootloader and EFI recovered safely from Timeshift backup.
* Highlighted the **importance of scheduled system snapshots in real-world recovery**.

---
