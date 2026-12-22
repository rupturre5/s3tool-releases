# S3 Tool

S3, FTP, FTPS, SFTP, SCP and NFS in one dual-pane window, for Windows and Linux.

- **Storage**: NetApp ONTAP S3, StorageGRID, AWS S3 and other S3-compatible storage; FTP, FTPS (explicit /
  implicit), SFTP, SCP and NFS (v3 / v4.1 / v4.2, built-in client).
- **Sessions**: saved connections with encrypted secrets, several sessions at once in tabs.
- **Files**: dual pane (local / remote), upload / download of files and folders, drag & drop, Copy to... between
  any two sessions; large files over several connections at once.
- **Transfer queue** with pause / resume / retry, and a **Scheduler** for Copy, Upload, Download, Move and Delete jobs.
- File dates and permissions are kept (a Windows Read-only file travels as mode 444).

This repository holds only the program files of the latest version; the source code is not public.

## Download S3 Tool 4.6.4

Click a file name to download it.

| File | For | Size | SHA-256 |
|---|---|---|---|
| [S3Tool-Setup-4.6.4.exe](https://github.com/rupturre5/s3tool-releases/raw/main/S3Tool-Setup-4.6.4.exe) | Windows 10 / 11: install or update | 14.7 MB | `c3006fc7176c3363feecb837d5067648d6c3cb9a2e898f9447678cae2d7a5650` |
| [S3Tool-4.6.4-portable.zip](https://github.com/rupturre5/s3tool-releases/raw/main/S3Tool-4.6.4-portable.zip) | Windows: run without installing | 17.7 MB | `3b0ecab3e581707a604d4654e9e8928255e3d896737ddf5b5e73b882101bf9c0` |
| [s3tool_4.6.4_amd64.deb](https://github.com/rupturre5/s3tool-releases/raw/main/s3tool_4.6.4_amd64.deb) | Debian 10+, Ubuntu 18.10+ | 17.2 MB | `21c7535d37379356973bc479e1393f026a38023176ae3c6c4ce16fa9aad804a6` |
| [s3tool-4.6.4-1.x86_64.rpm](https://github.com/rupturre5/s3tool-releases/raw/main/s3tool-4.6.4-1.x86_64.rpm) | Rocky / RHEL / Alma 8+ | 15.9 MB | `99f9753d3c7735460212146e2ecc33bfd1077543342229807dc5b03cdc42fe3a` |
| [S3Tool-4.6.4-linux-x64.tar.gz](https://github.com/rupturre5/s3tool-releases/raw/main/S3Tool-4.6.4-linux-x64.tar.gz) | other Linux x64 (glibc 2.28+) | 22.3 MB | `01a7cafcc4b92b2380fb86d716be68531e6d210ac65b7a7f2be76e418b1644dc` |

### What's new in 4.6.4

- **Read-only files stay read-only.** A Windows Read-only file is uploaded with mode 444 (S3 metadata, SFTP, SCP, NFS) and comes back read-only on download. A download now replaces a read-only local file instead of failing.
- **Empty folders come back from S3.** Downloading a folder from S3 recreates its empty subfolders (folder markers).
- **SCP delete count.** Deleting a folder over SCP reports the real number of items removed, not 1.

#### Tested

- Full regression: Windows 437 passed, Linux 415 passed, 0 failed.
- Real servers: ONTAP S3, NFS, SFTP and SCP with 208 files / 50 folders: content, dates, read-only and NTFS rights checked after upload, download and re-download; deletion verified.
- Installer smoke test.

## License

S3 Tool is licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Alexandru Gabriel Vasile; see
[NOTICE](NOTICE). Third-party components and their licenses are listed in [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
