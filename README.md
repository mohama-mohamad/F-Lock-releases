<p align="center"><img src="images/icon.png" width="128" alt="F-Lock"></p>

# F-Lock — Folders and Files Lock

**Lock folders, files and USB drives with a password. They stay locked on any Windows PC.**

[![Latest release](https://img.shields.io/github/v/release/mohama-mohamad/F-Lock-releases?label=latest%20release&color=E3B04B)](https://github.com/mohama-mohamad/F-Lock-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0C223E)](#requirements)
[![Developer](https://img.shields.io/badge/developer-Mohamad%20Mohamad-00C8E6)](https://www.mmouhamad.com/)

### [⬇ Download F-Lock for Windows](https://github.com/mohama-mohamad/F-Lock-releases/releases/latest/download/F-Lock-Setup.exe)

This repository hosts only the **ready-to-run application** for download. It is not the source
code repository — the project itself is developed privately and does not live here.

---

## Screenshots

![F-Lock](images/home.png)

<p align="center"><img src="images/opener.png" width="55%" alt="Opening a locked drive on another PC"></p>
<p align="center"><em>The window that opens a protected drive on a PC without F-Lock. Screenshots use sample entries.</em></p>

## Three ways to lock

| | Best for | How it works |
|---|---|---|
| **Vault** | A folder or a few files | Everything goes into one encrypted `.flk` file |
| **Protect drive** | A USB stick or external disk | Each file is encrypted on its own; *Save space* avoids needing a second copy |
| **Instant drive** | Large drives used often | Files open from a drive letter and are decrypted only as they are read |

## Features

- **Strong encryption** — XChaCha20-Poly1305, with keys derived by Argon2id.
- **Works on other PCs** — a protected drive carries its own opener; nothing to install for unlocking.
- **Recovery key** — save it, or email it to yourself, in case the password is forgotten.
- **Little free space needed** — when a drive is nearly full, files are moved piece by piece.
- **Drag and drop**, password change, automatic re-lock, system tray and start with Windows.
- **Signed automatic updates**, installed silently.
- **No account, no ads, no telemetry.**

## Download and install

Download **[F-Lock-Setup.exe](https://github.com/mohama-mohamad/F-Lock-releases/releases/latest/download/F-Lock-Setup.exe)** and run it.
It installs for the current user only, so no administrator rights are needed.

The **Instant drive** uses the [Dokany](https://github.com/dokan-dev/dokany) driver (LGPL), which does need an
administrator. If it is missing, the opener installs it when you press Unlock, after Windows asks for
approval. If you refuse, the files are unlocked onto the drive instead.

## Requirements

Windows 10 or 11, 64-bit.

## Good to know

- **Keep the recovery key.** Without the password or the key, nobody can open your files.
- **Keep a backup.** Encryption stops others reading your files, not deleting or formatting them.
- Original files are deleted after locking, but not securely wiped; recovery tools may find them.
- Unlocking with *Save space* or on a slow USB stick can take many minutes for large files.
- F-Lock has not had an independent security audit.
- The application is not code-signed with a commercial certificate, so Windows SmartScreen may warn on first run.

---

<div dir="rtl">

## العربية

**اقفل المجلدات والملفات وذواكر USB بكلمة مرور، وتبقى مقفلة على أي جهاز ويندوز. (واجهة البرنامج بالإنجليزية.)**

- ثلاث طرق: خزنة لمجلد أو ملفات، وحماية ذاكرة أو قرص خارجي، وقرص فوري للأقراص الكبيرة.
- تشفير XChaCha20-Poly1305 مع Argon2id.
- يفتح على جهاز آخر دون تثبيت البرنامج.
- مفتاح استرداد تحفظه أو ترسله إلى بريدك.
- لا يحتاج نسخة ثانية من الملفات عند ضيق المساحة.
- تحديثات موقّعة تُثبَّت تلقائياً وبصمت.
- بلا حساب ولا إعلانات ولا جمع بيانات.

**انتبه:** احتفظ بمفتاح الاسترداد وبنسخة احتياطية من ملفاتك. الملفات الأصلية تُحذف بعد القفل دون مسح آمن، ولم يخضع البرنامج لمراجعة أمنية مستقلة.

**[تنزيل البرنامج لويندوز](https://github.com/mohama-mohamad/F-Lock-releases/releases/latest/download/F-Lock-Setup.exe)**

</div>

## Developer

[Mohamad Mohamad](https://www.mmouhamad.com/)
