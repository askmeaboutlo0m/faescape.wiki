This document tries to give a step-by-step description on how to mirror your gallery from FurAffinity to some other website. If you just want to archive your gallery and not re-upload it anywhere, this guide explains that too I guess.

The process is semi-automated, it's not exactly a push-button solution. It's much faster than manually re-uploading everything though.

You need a computer running Windows, macOS or Linux. Windows 8, 8.1, 10 and 11 should all work. Windows 7 and below are not supported. Mobile devices running Android and iOS aren't supported either.


## 1. Archiving Your Gallery

1. Make sure your FurAffinity account is in the correct mode. On [the account settings page](https://www.furaffinity.net/controls/settings/), under "Account Personalization", the "Template" must be set to "Modern", *not* "Classic". Otherwise the downloader gets confused and will tell you that you're not logged in.

2. Grab the `fa_archive` archiving program from [the releases section](https://github.com/askmeaboutlo0m/faescape/releases). Just pick the latest release. If you're on Windows, there's an executable to download. On Linux and macOS, you do it the "normal" way as described [in the README](https://github.com/askmeaboutlo0m/faescape/blob/main/README.md).

3. Run it. You should see an ugly, little window that looks something like this:

![fa_archive window](https://github.com/askmeaboutlo0m/faescape/assets/13625824/cf16acf9-87ab-4442-bbbb-be633c580386)

4. Fill in the information required for the download.

**Output directory** is where you want to save the files to. Make a new, empty directory for this.

**Artist** is the username for the gallery you want to download. Probably your own username, but you can also archive other people's galleries, if they can't figure out how to use this program or something.

**Cookie a** and **Cookie b** are the login information for FurAffinity. You need to grab this out of your browser that's logged into FurAffinity. It works pretty much the same in Firefox, Chrome and any derivative: open the developer console (easiest way is to hit F12), go to the Network tab. Visit any FurAffinity page or refresh if you're already on one. Click on the top entry (marked in pink), look on the right and scroll down until you find the "Cookie" entry. The `a` cookie is marked in red, the `b` cookie in green. Don't include the `=` or the `;`.

**DO NOT share your cookies with anyone else.** Treat them like a password.

![cookie extraction](https://github.com/askmeaboutlo0m/faescape/assets/13625824/97901625-e56b-40ab-92fd-7756a3163627)

**Chunk size** isn't needed yet, that's for later.

5. Click on "Download Archive". It should start downloading stuff. This will take a while, the downloads are spaced out a bit so that FA doesn't ban you for blasting their site too hard. You can interrupt it and resume it later, it will pick up where it left off.

6. After it's run to completion, you have an archive of your data in the directory you specified.


## 2. Splitting the Archive


## 3. Reposting to Other Sites