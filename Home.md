# Welcome to the Calibre-Web-Automated *Wiki*! 📚📜

![Calibre-Web Automated](https://raw.githubusercontent.com/crocodilestick/Calibre-Web-Automated/refs/heads/main/README_images/CWA-banner.png "Calibre-Web Automated")

### ⚠️ This Wiki is still a work in progress, if there's anything missing you think should be here, please contribute! ❤️
___

**Hello and welcome to the Calibre-Web Automated Wiki!** We sincerely hope that whatever information or assistance you require you can find here however as the project itself it constantly changing and evolving, so is this wiki. If you see anything that seems wrong, out of date, or missing please let us know either in the [Discord](https://discord.gg/EjgSeek94R), making an issue on the project or even fixing or adding whatever info is wrong or missing yourself!

As **Calibre-Web Automated** is build on top of [**Calibre-Web**](https://github.com/janeczku/calibre-web), many parts of this wiki are borrowed from CW's wiki which covers alot of alot of CWA's core functionality. If you really can't find info on a feature or setting here that you think might be part of the base CW functionality, [check their wiki for info too here](https://github.com/janeczku/calibre-web/wiki). While CWA does chage alot of CW's core functionality, there's still alot that's untouched and you might get lucky.

## � Wiki Contents

### For Users
- [Configuration Guide](Configuration.md)
- [Authentication & Security](Authentication-Security-Guide.md)
- [OAuth Configuration](OAuth-Configuration.md)
- [LDAP Authentication](LDAP-Authentication.md)
- [Kobo Integration & Sync](Kobo-Integration-&-Sync.md)
- [Auto-Metadata Fetch System](Auto-Metadata-Fetch-System.md)
- [Enhanced Ingest System](Enhanced-Ingest-System.md)
- [Resetting Passwords](Reseting-Passwords-(admin-&-user).md)

### For Developers & Contributors
- [**Building Custom Docker Images**](Building-Custom-Docker-Images.md)
- [**Testing Guide for Contributors**](Testing-Guide-for-Contributors.md)
- [Contributing Translations](Contributing-Translations.md)

## �🚨 To users planning to deploy via Network Shares (particularly NFS) 🚨

- Calibre, Calibre-Web and CWA are all SQLite3 based applications and as a result **don't like being run over network shares (especially NFS)**
    - SQLite is designed as a lightweight, file-based database system, and it assumes the underlying file system supports certain guarantees about **file locking, atomic writes, and consistency**
    - **Network file systems (e.g., NFS, SMB/CIFS, etc.) often do not meet these assumptions, which can lead to issues.**
  - Some users are successful in deploying CWA across NFS shares however doing so **can produce a lot of hard to diagnose issues** that take time away from users with actual issues
  - **Therefore as of V3.0.0, deployments over NFS shares are "unsupported"**, meaning **you are free to do so**, but **support will not be provided for users facing issues**