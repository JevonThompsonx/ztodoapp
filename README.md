# zToDoApp for Android

An offline-first, voice-first to-do app. This repository holds the signed APKs only, for Obtainium and
for direct download. The source code and the server are private.

Tasks stay on the phone. The optional AI server is private too, and does nothing without its address
and secret key. Use it only if the person who runs it gave you both.

## Install

You need Android 13 or newer on a 64-bit ARM phone (`arm64-v8a`).

**With [Obtainium](https://github.com/ImranR98/Obtainium)**, which also finds updates: add this address as an app.

```text
https://github.com/JevonThompsonx/ztodoapp
```

**With the APK:** download it from the
[latest release](https://github.com/JevonThompsonx/ztodoapp/releases/latest), open it, and allow your
browser to install apps when Android asks. To update, install the newer APK over the old one.
Uninstalling deletes your tasks, so save a backup first.

If a form already contains a server address, replace it with your own before you type a password.

## Check the APK

`apksigner verify --print-certs <file>.apk` must show this SHA-256 certificate digest:

```text
d8a93609f3455432ab752b1cd85045c7b977435bbdb2b337f508bb86ee930743
```
