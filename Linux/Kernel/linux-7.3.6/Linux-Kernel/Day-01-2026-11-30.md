# Linux Kernel 7.3.6 — Source Acquisition and Transfer

## 1. Objective

Acquire the Linux Kernel 7.3.6 source archive on a Windows 11 host and transfer it to a Kali Linux virtual machine running under VMware.

## 2. Environment

| Component | Specification |
|---|---|
| Host OS | Windows 11 |
| Guest OS | Kali Linux |
| Virtualization Platform | VMware |
| Transfer Method | Drag and Drop |
| Shared Folder Configuration | Enabled |

## 3. Resource Information

- **Resource:** Linux Kernel Source Code
- **Version:** 7.3.6
- **Archive:** `linux-7.3.6.tar.xz`
- **Format:** XZ-compressed TAR archive
- **Reported Size:** 156 MB
- **Source:** Linux Kernel website

## 4. Procedure

### 4.1 Shared Folder Configuration

1. Powered off the Kali Linux virtual machine.
2. Opened VMware virtual machine settings.
3. Navigated to `Options → Shared Folders`.
4. Enabled `Always enabled`.
5. Added the Windows Downloads directory as a shared folder.
6. Assigned `Kernel` as the shared folder name.
7. Enabled the share.

### 4.2 File Transfer

1. Started the Kali Linux virtual machine.
2. Transferred the archive from Windows 11 to Kali Linux using VMware Drag and Drop.
3. Placed the archive on the guest user's Desktop.

## 5. Verification

Executed:

```bash
ls -lh ~/Desktop/linux-7.3.6.tar.xz
```

Output:

```text
-rwxrw-rw- 1 avathesolo avathesolo 156M Nov 29 23:37 /home/avathesolo/Desktop/linux-7.3.6.tar.xz
```

**Result:** File presence and reported size successfully verified.

## 6. Technical Observations

- The `.tar.xz` extension indicates a TAR archive compressed using XZ.
- VMware supports file transfer between host and guest systems.
- The `ls -lh` command displays file metadata and human-readable file sizes.
- File integrity has not yet been verified cryptographically.

## 7. Current Status

- [x] Downloaded the source archive.
- [x] Configured VMware shared folders.
- [x] Transferred the archive to Kali Linux.
- [x] Verified file presence and size.
- [ ] Verify SHA-256 checksum.
- [ ] Extract the archive.
- [ ] Inspect the kernel source tree.

## 8. References

- https://www.kernel.org/
- https://docs.kernel.org/

---

*Documentation status: Source acquisition and transfer completed.*
