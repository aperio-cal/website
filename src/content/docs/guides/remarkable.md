---
title: "Aperio on the reMarkable"
---

Aperio also runs on the **tablets of reMarkable**. You see your events and
tasks there, add new ones, change and delete them. Calendars, task lists and
accounts come from the [sync](/guides/tutorial/09-synchronization/) of your other
devices, or you set them up on the tablet.

This app is made for sighted people: the tablet has no screen reader. With a
screen reader, use Aperio on the computer or the [phone](/guides/mobile/).

:::note[State of January 2027]
There is no finished version to download yet. The app runs on a Paper Pro Move
already, and this page shows how you get it there yourself: with the file that GitHub
builds from every change, or with one you build. Expect changes, and the odd
fault.
:::

## What you need

- A **reMarkable tablet** with the system version **3.28 or 3.29**. The app is
  tried on the **Paper Pro Move** with 3.29. We build it for the **Paper Pro**,
  the **Paper Pure** and the **reMarkable 1 and 2** as well, but nobody has tested
  it there yet. If you try it, please
  [tell us how it went](https://github.com/aperio-cal/aperio/issues).
- A **computer with a terminal** and the USB cable. Windows, macOS and Linux
  have `ssh` and `scp` on board.
- A free **GitHub account**, for the finished file.
- For your calendars either the **sync** of your other devices, over WebDAV, SFTP
  or FTPS, or accounts you set up on the tablet. Google Drive and Dropbox do not
  work as a sync there yet, because you would have to sign in with a browser.
- The **newest version** of Aperio on your other devices, if the tablet is to join
  their sync. Update them first. Older ones stop syncing after that, until they
  are updated too.

## Preparing the tablet

### 1. Turn on developer mode

The reMarkable 1 and 2 do not need it. Start with the second step there.

:::caution
Turning on developer mode **erases everything on the tablet**. Sync or back up
your notes first. It also weakens the protection of the tablet, shows a warning
at every start, and what you change in this mode is not covered by the
manufacturer's warranty. Read
[reMarkable's page about it](https://developer.remarkable.com/documentation/developer-mode)
before you decide.
:::

1. On the tablet, open **Settings**, **General**, **Paper Tablet**, **Software**,
   **Advanced**, **Developer mode**, and follow the steps there.
2. Turn the **automatic updates** of the tablet off. AppLoad, which starts Aperio,
   has to follow every new version of the system. Until it does, Aperio does not
   start.
3. Write down the **password**. It is under **Settings**, **General**, **Help**,
   **About**, **Copyrights and licenses**, in the section "General information".

### 2. Install AppLoad

AppLoad is a free extension that starts apps on the tablet. It comes from the
package manager **Vellum**. Neither belongs to Aperio or to reMarkable.

1. Connect the tablet with the USB cable, open a terminal on the computer and sign
   in to the tablet:

   ```sh
   ssh root@10.11.99.1
   ```

2. Install Vellum as
   [its own guide](https://github.com/vellum-dev/vellum-cli#installation) says.
3. Then install AppLoad, and with it an extension that starts it:

   ```sh
   vellum add appload tripletap
   ```

4. **Press the power button three times** quickly. The tablet starts its interface
   anew, and AppLoad is in the menu. You do the same after every restart of the
   tablet.

## Getting Aperio

### The finished file

GitHub builds the app from every change. You have to be signed in there.

1. Open the
   [latest successful builds](https://github.com/aperio-cal/remarkable/actions/workflows/ci.yml?query=branch%3Amain+is%3Asuccess)
   and choose the topmost.
2. At the bottom of that page, under **Artifacts**, download the file for your
   tablet. GitHub keeps it for 90 days.
   - **aperio-paper** for the Paper Pro, the Paper Pro Move and the Paper Pure,
   - **aperio-remarkable-1-2** for the reMarkable 1 and 2.
3. Unpack the ZIP file. It holds `aperio.tar`. Leave that one packed.

### Building it yourself

For the Paper models you can build the file instead. That works on a **64-bit ARM computer with
Linux**, such as a Raspberry Pi with a 64-bit system, or a virtual machine on a
Mac with Apple silicon. Its glibc must not be newer than 2.39, or the program does
not start on the tablet: Ubuntu 22.04 and 24.04 and Debian 12 fit. Ours is built on
Ubuntu 22.04.

You need [Rust](https://rustup.rs), Git and a C compiler (`build-essential`).

```sh
git clone --recurse-submodules https://github.com/aperio-cal/remarkable
cd remarkable
cargo build --release --locked
cargo xtask bundle target/release/aperio aperio
tar -cf aperio.tar aperio
```

### Trying it without a tablet

On any computer with Rust the app also runs in a terminal. What you would tap has a
number there.

```sh
cargo run -- --text some-folder en
```

## Copying it to the tablet

1. Connect the tablet with the USB cable, and open a terminal on the computer in
   the folder that holds `aperio.tar`.
2. Copy the file. The password is the one from above.

   ```sh
   scp -O aperio.tar root@10.11.99.1:/tmp/
   ```

3. Unpack it there:

   ```sh
   ssh root@10.11.99.1 tar -xf /tmp/aperio.tar -C /home/root/xovi/exthome/appload
   ```

4. Open AppLoad on the tablet, tap "Reload" at the top right, and then Aperio.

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
- If you have check-in items, **Check-in** is at the very top of the day. There you
  tick what applies to it.
- You tap the day in a month, and the time in a grid.
- What Aperio has to tell you is at the bottom of the page. If something went well, the sentence
  goes after ten seconds. What went wrong stays until you tap.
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

- **General:** language, date format, first day of the week, time steps, week
  numbers, and how often Aperio looks for changes.
- **Calendars:** the visible hours, cancelled events, and whether hidden calendars
  are offered for a new event.
- **Tasks:** what a tap on the box does, whether tasks and subtasks follow each
  other, two or three priorities and more. Under **Per task list** you decide some
  of it for a single list.
- **Check-in:** the items you record
  [what a day was like](/guides/tutorial/06-views/#check-in-what-a-day-was-like) with.
  Tap an emoji for one under **Choose an emoji**, as the keyboard of the tablet has
  none.

Aperio shows emojis in the titles of events and tasks as well: in color on the Paper Pro
and the Paper Pro Move, as an outline on the other tablets.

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

## If it does not start

- **The page stays white:** it may be the file for the other tablets. Look up
  [which one you need](#the-finished-file).
- **AppLoad is not there** after a restart: press the power button three times.
- **Aperio is not in AppLoad:** tap "Reload". If it is still missing, look whether
  the folder `/home/root/xovi/exthome/appload/aperio` exists on the tablet.
- **After an update of the system** neither starts: sign in to the tablet by `ssh`
  and run `vellum upgrade`. If AppLoad does not support the new version yet, you
  have to wait for it.

Anything else you find, please [report it](https://github.com/aperio-cal/aperio/issues).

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

The Paper models encrypt their storage themselves. We assume that the reMarkable 1
and 2 do not: whoever finds such a tablet could read the credentials. So Aperio
asks you there once, before it stores the first ones.

## Updating and removing

For a new version, close Aperio on the tablet, get the new file and
[copy it](#copying-it-to-the-tablet) as you did the first time. You do not need
"Reload" for it. Your data stays.

To remove Aperio and its data:

```sh
ssh root@10.11.99.1 rm -r /home/root/xovi/exthome/appload/aperio /home/root/.local/share/aperio
```

Your calendars and the sync are not touched by this.
