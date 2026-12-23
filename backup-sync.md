---
title: Backup, restore and sync
---
# Backup, restore and sync

Everything is kept on your phone, so a backup is how you keep it safe. Open **Settings → Backup**.

![Settings, Backup](images/backup.png)

## Back up now

Saves one file with your shows, places, Up Next, settings, stations, shelf and transcripts. Downloaded audio isn't included; it can be downloaded again.

Your own recordings aren't included either: Whisper's voice memos and recordings shared into the app stay only on this phone. Their transcripts are in the backup.

## Daily backup

Choose a file once (on Google Drive, or anywhere your phone can save) and Bootleg Still replaces it each day when something has changed.

If a day's backup doesn't work, it tries again later that day. A day when nothing has changed counts as backed up. After three days without a backup, the Daily backup line in Settings says so. If the daily backup keeps failing, a notification tells you too, at most once every three days.

## Restore

Choose a backup file. Bootleg Still checks it, keeps a copy of what's on the phone now, and restarts with the backup in place. **Put back what was here before** undoes it. Putting back can be undone too: afterwards, the same row holds what was here just before you put it back.

The whole backup is written out first and only then put in place, so a restore that can't finish leaves the app as it was. If it's stopped part-way, Bootleg Still tries again; if it still can't finish, it puts back what was here before and tells you. If the phone hasn't room, it says how much to free up.

A restore never deletes downloaded audio. Episodes already downloaded on the phone stay downloaded, and **Put back what was here before** finds them again.

If you choose the shared sync file, it holds a whole backup of each of your phones. Bootleg Still offers this phone's own first, and you can pick another phone's instead: on a new phone, that brings back everything from the old one.

## Sync with another phone or your PC

Two phones, or a phone and the Windows app, can keep each other up to date through the same shared backup file:

1. On each device, choose the **same file** in your cloud storage (Google Drive, Dropbox, OneDrive or Box) for the daily backup. On a PC, sign in to Google Drive in Bootleg Still.
2. Turn on **Sync with my other devices**.

With sync on, **Save now** under Daily backup syncs first, so it never writes over what your other devices saved.

Before a sync brings anything in, Bootleg Still keeps a copy of what's on the phone. **Put back what was here before the last sync** in Settings → Backup undoes it. It's kept apart from the copy kept by a restore, so each can be put back. Once you've put it back, the row says **Undo the last put-back**, in case you change your mind; the next sync that brings something in keeps a fresh copy there.

If the shared file gets damaged (say a phone was switched off while saving it), a phone that has saved to it before writes it afresh at its next sync. Nothing is lost: each device still has its own listening.

What syncs: the shows you follow and unfollow, played marks, favourites, bookmarks, history, your place in each episode, stations, texts to read aloud, books and transcripts.

For your place in an episode, the place saved more recently wins. If the two were saved within a few minutes of each other, the one further on wins. An episode finished on one device counts as finished on the others. If the episode is paused on this phone when a newer place arrives, the player moves to it. If it was finished on the other device, it goes back to the start here.

What doesn't: downloads and Up Next stay each device's own. They aren't lost, though: the shared file keeps a whole backup of each phone, with its Up Next, saved lists, settings and audiobooks.

> Something you remove on one device is removed on the others at their next sync, and doesn't come back: a show you unfollow, a station, a book, a text, a transcript, a bookmark or note, a smart list, a favourite or played mark you take off, or History you clear. If you add it again later, on any device, that later change wins.

A new phone with nothing in it yet offers to restore your other phone's whole backup from the shared file first, when you choose that file.
