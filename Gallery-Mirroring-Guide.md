This document tries to give a step-by-step description on how to mirror your gallery from FurAffinity to some other website. If you just want to archive your gallery and not re-upload it anywhere, this guide explains that too I guess.

The process is semi-automated, it's not exactly a push-button solution. It's much faster than manually re-uploading everything though.

You need a computer running Windows, macOS or Linux. Windows 8, 8.1, 10 and 11 should all work. Windows 7 and below are not supported. Mobile devices running Android and iOS aren't supported either.


## 1. Archiving Your Gallery

The first step is to download everything from your FurAffinity gallery, including titles, descriptions, keywords etc.

There's two options here. You can either use my tool, fa_archive, or SpottedSqueak's tool, FA-Gallery-Downloader. Both will give you the same results that you can use in step 2. SpottedSqueak's tool is probably nicer.

Continue with [section 1a for fa_archive](#1a-archiving-with-fa_archive) or [section 1b for FA-Gallery-Downloader](#1b-archiving-with-fa-gallery-downloader). Don't do both, you only need to download your gallery once.


### 1a. Archiving with fa_archive

1. Make sure your FurAffinity account is in the correct mode. On [the account settings page](https://www.furaffinity.net/controls/settings/), under `Account Personalization`, the "Template" must be set to `Modern`, *not* `Classic`. Otherwise the downloader gets confused and will tell you that you're not logged in.

2. Grab the `fa_archive` archiving program from [the releases section](https://github.com/askmeaboutlo0m/faescape/releases). Just pick the latest release. If you're on Windows, there's an executable to download. On Linux and macOS, you do it the "normal" way as described [in the README](https://github.com/askmeaboutlo0m/faescape/blob/main/README.md).

3. Run it. You should see an ugly, little window that looks something like this:

![fa_archive window](https://github.com/askmeaboutlo0m/faescape/assets/13625824/cf16acf9-87ab-4442-bbbb-be633c580386)

4. Fill in the information required for the download.

`Output directory` is where you want to save the files to. Make a new, empty directory for this.

`Artist` is the username for the gallery you want to download. Probably your own username, but you can also archive other people's galleries, if they can't figure out how to use this program or something.

`Cookie a` and `Cookie b` are the login information for FurAffinity. You need to grab this out of your browser that's logged into FurAffinity. It works pretty much the same in Firefox, Chrome and any derivative: open the developer console (easiest way is to hit F12), go to the Network tab. Visit any FurAffinity page or refresh if you're already on one. Click on the top entry (marked in pink), look on the right and scroll down until you find the "Cookie" entry. The `a` cookie is marked in red, the `b` cookie in green. Don't include the `=` or the `;`.

**DO NOT share your cookies with anyone else.** Treat them like a password.

![cookie extraction](https://github.com/askmeaboutlo0m/faescape/assets/13625824/97901625-e56b-40ab-92fd-7756a3163627)

`Chunk size` isn't needed yet, that's for later.

5. Click on "Download Archive". It should start downloading stuff. This will take a while, the downloads are spaced out a bit so that FA doesn't ban you for blasting their site too hard. You can interrupt it and resume it later, it will pick up where it left off.

6. After it's run to completion, you have an archive of your data in the directory you specified. There'll be directories for your gallery, scraps and journal. Inside these, there's the submissions, the thumbnails and the metadata (titles, descriptions, comments, keywords and stuff) in triplets of files.

7. To be able to repost this stuff, you have to split it up, since PostyBirb (the program used to repost it) doesn't handle large volumes of submissions well. The `chunk size` says how many submissions are in each split-up portion. The default 50 should be a safe enough value for anything. If you have a bit more than an office PC, 100 should also work fine. Don't go overboard though, the slowdown is exponential.

8. Click on `Split Archive for PostyBirb` and it will separate your archive into chunks. You can now close the program.

9. Proceed with [section 2](#2-reposting-to-other-sites).


## 1b. Archiving with FA-Gallery-Downloader

If you already did section 1a, go to [section 2](#2-reposting-to-other-sites) instead. You don't need to download your gallery twice.

1. Get the program here: <https://github.com/SpottedSqueak/FA-Gallery-Downloader/releases>

2. Use it to download your gallery and export it for PostyBirb. I think it's mostly self-explanatory.

3. Proceed with [section 2](#2-reposting-to-other-sites).


## 2. Reposting to Other Sites

To re-upload stuff to other sites, PostyBirb is used. It's a program meant for cross-posting to various art galleries, a full list can be found [on their homepage](https://www.postybirb.com/). It's not really intended for bulk uploads of this kind of scale, but I've co-opted it into working. After doing your gallery import with it, you can continue using PostyBirb to cross-post stuff to multiple sites.

1. Get PostyBirb+ 3.X from <https://www.postybirb.com/download.html>. If you already have it, you might have to update it, version 3.1.22 or later is required.

2. Run PostyBirb. If this is the first time you run it, read the notice it shows you and accept it.

3. On the left, look at the `Settings` and adjust them to your liking. For example, you might want to turn off the PostyBirb advertising added by default, turn on tag search or switch the theme to dark mode. To get out of the settings, click on the X at the top-right.

4. On the left, click on `Accounts` and add the accounts of sites you want to post to. After logging in, they might take a moment to show up.

5. On the left, click on `Templates > Submission`. Create a new template here and give it whatever name you want, then hit `Edit`. You should see a form like this:

![submission template](https://github.com/askmeaboutlo0m/faescape/assets/13625824/33c4bf21-d538-4bff-b6c1-234a187dcc21)

**Do not fill in anything in the `DEFAULTS` section.** Otherwise this will clobber anything you imported. Instead, in the `WEBSITES` section, click on `Select websites to post to` and pick your websites.

6. Fill in the template for your websites. Important considerations:

* On non-furry websites (e.g Itaku, Newgrounds), add `furry` and maybe `anthro` to your tags.
* Turn **off** any `share on feed` or `notify followers` options so that you don't cause spam.
* Leave the `Title` field empty. Keep the `Description` field set to `Use default`. Keep `Tags` set to `Combine with default`. Otherwise you will clobber your imported data.

As an example, here's my Itaku configuration:

![Itaku template](https://github.com/askmeaboutlo0m/faescape/assets/13625824/4a19ffae-a148-49de-b204-62f2bd4df1f1)

7. Once you're done setting up your template, hit save. You can create additional templates if you think that will be useful, to save you from manually editing individual submissions.

8. On the left, go to `Submissions > File`. Click on `Import directory` and pick your first chunk directory, it should be called `00001`. **Do not** pick the gallery or scraps directory underneath it, that won't import your descriptions and stuff.

9. Wait for the import to finish. You should see the submissions and their titles. If you see only weird file names, you picked the wrong directory. Use `Delete Many` to remove them all and try again.

10. **Important: *DO NOT* use `Post Many`.** This will blast out the submissions *way* too fast and might get you banned.

11. Do a test post. Edit the first submission you want to post. Click on `Import Template` and import it. Verify that everything looks correct and hit `Post`. It should post that submission to the selected websites.

12. If that worked, you can now move on to bulk uploading. Delete any submissions you don't want to upload. Click on `Edit Many`. Hit `Import Template` and pick your template. Make sure `Keep defaults` is checked, otherwise you will clobber your imported data. Click on `Save To Many` and pick the submissions you want to edit.

13. Edit individual submissions if needed. For example, kinks that are considered General by FurAffinity are considered Questionable by Itaku. Some websites ask you to provide content warnings. If you didn't tag your submissions properly, you might have to do that now, because some websites don't allow you to upload stuff without tags.

14. Use `Schedule Many` and set a reasonable interval. I used 5 minutes myself, but this is totally arbitrary. Again, **do not** use `Post Many`. It doesn't take breaks and might get you banned for spam.

15. Wait for everything to get posted. If you need to interrupt it, go to the `Scheduled` tab and hit `Unschedule All`. **Do not** import the next chunk until it's all done, otherwise you might get big slowdowns from too many submissions being inside of PostyBirb at once and might cause the ordering to get messed up in some cases.

16. Once the first chunk is posted, import the next one and repeat until your gallery is all mirrored.


## 3. Epilog

If you need help, send me a message somewhere. Please don't use the official PostyBirb Discord for it, but you can find me there and send me a DM.

If you want to thank me, go use [Drawpile](https://drawpile.net/), it's the multiplayer drawing program I develop and there's a new beta release out that's very cool and needs testing. There's no way to donate to the project right now, but maybe later.

If you want to say thanks to the author of PostyBirb, you can [donate to them here](https://www.postybirb.com/donate.html).