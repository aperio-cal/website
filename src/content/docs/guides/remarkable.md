---
title: "Aperio on the reMarkable"
---

Aperio also runs on the **reMarkable Paper Pro Move**. You see your events and
tasks there, add new ones, change and delete them. Calendars, task lists and
accounts come from the [sync](/guides/tutorial/09-synchronization/) of your other
devices, or you set them up on the tablet.

This app is made for sighted people: the tablet has no screen reader. With a
screen reader, use Aperio on the computer or the [phone](/guides/mobile/).

## What you need

- A **reMarkable Paper Pro Move** in **developer mode**. Turning that mode on
  erases everything on the tablet. Back up your notes first.
- **AppLoad**, which starts Aperio on the tablet. You install it with
  [Vellum](https://github.com/vellum-dev/vellum). AppLoad 0.6 runs on the system
  versions 3.28 and 3.29.
- A computer and the USB cable, to copy Aperio to the tablet.
- A **sync** the tablet can reach by itself: WebDAV, SFTP or FTPS. Google Drive
  and Dropbox do not work there yet, because you would have to sign in with a
  browser.
- The **newest version** of Aperio on your other devices. Update them before the
  tablet joins. Older ones stop syncing after that, until they are updated too.

Turn the tablet's **automatic updates** off. AppLoad has to follow every new
version of the system. Until it does, Aperio does not start.

## Installing

1. Download `Aperio-…-remarkable.tar` from the
   [releases page](https://github.com/aperio-cal/remarkable/releases) and name the
   file `aperio.tar`.
2. Connect the tablet with the USB cable, and open a terminal on the computer in
   the folder that holds the file.
3. Copy it to the tablet. The password is in the tablet's settings.

   ```sh
   scp -O aperio.tar root@10.11.99.1:/tmp/
   ```

4. Unpack it there:

   ```sh
   ssh root@10.11.99.1 tar -xf /tmp/aperio.tar -C /home/root/xovi/exthome/appload
   ```

5. Open AppLoad on the tablet, tap "Reload" at the top right, and then Aperio.

## The first start

Aperio asks **where you are**. The tablet does not know your time zone. Search for
a city and tap it. You can change it later in the settings.

Then tap **Join the sync**. Enter the same location and the same passphrase as on
your other devices. After that your accounts are there with their credentials, and
Aperio loads the calendars.

If an account needs a sign-in with a browser that does not come along, Aperio
names it. You do not see its events on the tablet then.

## Using it

- Below the title you switch between **Day**, **Week** and **Tasks**.
- In the week, a tap on the name of a day opens that day.
- What does not fit on one page is in several: you **turn the pages** instead of
  scrolling.
- At the top right you add something: an event for the day that is shown in the
  calendar, a task in the task list. A new event can still be switched to a task
  and back.
- Tap an event or a task to open it. The **box** of a task ticks it off.
- You tap the day in a month, and the time in a grid.
- To **close** Aperio, drag down from the middle of the top edge. Save first: what
  stands in an open form is lost otherwise.

### View

Under **View** you choose what you see. That applies to this tablet only:

- Aperio shows the **day** and the **week** as a **list** or on the **hour grid**.
- You hide single **calendars and task lists**, and show them again.

The hour grid goes from 7:00 to 22:00. If you set other hours on the computer or
the phone, under "Visible hours", they apply here as well. What is earlier stands
above the hours, together with all-day events and tasks without a time. What is
later stands below.

If you **turn the tablet**, Aperio lays everything out anew. Sideways, the days of
the week are wider.

### Settings

You find the **Settings** in the **Menu**. They apply on all your devices:

- **General:** language, first day of the week, time steps, week numbers, and how
  often Aperio looks for changes.
- **Calendars:** the visible hours, cancelled events, and whether hidden calendars
  are offered for a new event.
- **Tasks:** what a tap on the box does, whether tasks and subtasks follow each
  other, two or three priorities and more. Under **Per task list** you decide some
  of it for a single list.

Only the **time zone** is for this tablet alone. Reminders and sounds you still set
on the computer or the phone.

### Accounts

Under **Settings**, **Accounts** you add an account, test the connection, change
its credentials, rename or remove it. If the tablet does not have the password of
an account, the list says so, and you enter it there.

Google, Microsoft 365, Webex and Dropbox sign you in on a web page, which the
tablet cannot open. Add such an account on the computer or the phone: with
encrypted sync it arrives on the tablet already signed in.

### Sync

Under **Settings**, **Sync** you see what the tablet syncs through and whether it
worked the last time. There you can:

- sync **now**,
- choose **another account** for it, or **disconnect** the sync,
- turn **encryption** on and off, and change the passphrase,
- change the **name** of the tablet, and take devices off the list,
- choose which version counts when there is a **conflict**.

Cleaning up old data and the log are only on the computer and the phone.

## What is different on the tablet

- **No reminders.** The tablet cannot speak up at a certain time. The reminders of
  an event are kept and go off on your other devices.
- **No mail app.** If your calendar does not invite the guests itself, Aperio tells
  you after saving that you have to let them know.
- Contacts, answering invitations and online meetings are only on the computer and
  the phone.

## Where your data is

Everything is on the tablet, in `/home/root/.local/share/aperio`. The credentials
are in a file there that only the user `root` can read. The tablet has no key store
of its own. Whoever has your tablet in their hands and knows its password can get
at them.

## Updating and removing

For a new version, close Aperio on the tablet and go through the steps under
[Installing](#installing) once more. You do not need "Reload" for it. Your data
stays.

To remove Aperio and its data:

```sh
ssh root@10.11.99.1 rm -r /home/root/xovi/exthome/appload/aperio /home/root/.local/share/aperio
```

Your calendars and the sync are not touched by this.
