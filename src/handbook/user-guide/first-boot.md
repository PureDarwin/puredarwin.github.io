# First Boot and Login

## The First Boot

A desktop image comes with one account already made. Its account name is `user` and its
full name is `User`. It's an administrator. It has no password yet, and the system is
set to log it in at startup.

On the first boot, the login screen shows this account and asks you to choose a
password:

1. Type a new password in the field that says **New Password** and press Return.
2. Type it again in the field that says **Verify Password** and press Return.
3. If the two don't match, the screen says "The passwords don't match." and you start
   again at step 1.

When the password is saved, your desktop starts. The system then writes the file
`/var/db/.AppleSetupDone`, the same mark macOS uses, and doesn't ask again.

This password step is all of PureDarwin's first-boot setup. There is no separate Setup
Assistant app that asks for a language, a time zone or a network. Set those later in
[Settings](settings.md).

## The Login Screen

After the first boot, the login screen shows the picture, the full name and a password
field for one account. If there are several accounts, the others sit to either side.
Click one to choose it. The bottom of the screen has **Sleep**, **Restart** and
**Shut Down** buttons. The top shows the system name, its version and the computer's
host name.

Type the password and press Return. If it's wrong, the screen shakes and says
"Incorrect password". After three wrong tries it also names the account the password
belongs to. From the fourth wrong try on, you have to wait before the next one: 2
seconds, then 4, then 8, up to 30 seconds.

## Automatic Login

The image sets the first account to log in by itself at startup. The setting lives in
`/Library/Preferences/com.apple.loginwindow.plist` under the key `autoLoginUser`, as on
macOS. It works once per boot. When you log out, the login screen asks for the password
like it would for anyone.

To stop automatic login, delete that file as an administrator:

```
sudo rm /Library/Preferences/com.apple.loginwindow.plist
```

Images built with a different first account, or with automatic login turned off, don't
have the file. The image used for automated tests is one of them.

## Logging Out

Open the system menu at the left end of the menu bar and choose **Log Out User...**
(the menu names your account). Every app in your session is asked to quit. Whatever is
still running a few seconds later is stopped, and the login screen comes back.

## The Text Console

Besides the desktop, the system runs a text login on its console (the screen before the
desktop starts, or the serial port in a virtual machine). `getty` and `login` run it, as
on macOS.

Whether the console asks for a password depends on the first account:

* While that account has **no password**, the console logs it in without asking.
* Once it **has a password**, set in any way (the first-boot screen, Settings, `passwd`),
  the console asks for a name and a password.
* An image with **no accounts at all**, such as the minimal images, logs in as `root`
  without a password.

To see what the console will do on your system, run:

```
/usr/libexec/pd-autologin
```

It prints the account the console would log in, or nothing when the console will ask.

## Accounts

Accounts are kept the macOS way, one property list per person in
`/var/db/dslocal/nodes/Default/users/`. Passwords are stored as salted PBKDF2 hashes,
never in plain text. Home folders are in `/Users`. A new home has `Desktop`,
`Documents`, `Downloads`, `Library` and `Pictures` folders.

An administrator is a member of the `admin` group. Administrators can install apps,
change other accounts and run commands as root with `sudo`.

### In Settings

The **Users & Groups** pane in [Settings](settings.md#users--groups) is the easiest
way to manage accounts. You can change your own password and picture without unlocking
it. To add, delete or change other accounts, click **Unlock...** and give an
administrator's name and password first. From there you can:

* **Add User...**: give a full name, an account name (made from the full name if you
  leave it empty) and a password. Tick "Allow this user to administer this computer" to
  make an administrator.
* **Make Admin** or **Make Standard** for another account. At least one administrator
  has to stay.
* **Reset Password...** for another account. Files that person locked with the old
  password stay locked.
* **Delete...** an account, keeping or deleting its home folder. You can't delete the
  account you are logged in with, or the last administrator.

### From the Command Line

`dsuser` does the same from a shell. Run it as root:

```
sudo dsuser list
sudo dsuser add NAME -n "Real Name" -a
sudo dsuser passwd NAME
sudo dsuser picture NAME /path/to/picture.png
sudo dsuser delete NAME
```

`-a` makes the new account an administrator. `delete -r` also removes the home folder.
`passwd` asks for the new password when you leave out `-p`. Leave it out, so the password
doesn't end up in your shell history.

## Fingerprint Login

If the computer has a fingerprint reader that PureDarwin has a driver for, you can log in
with a finger. Today one kind of reader is supported: the Broadcom ControlVault reader
used in some Dell laptops. Other readers show no fingerprint option.

Fingerprint login is off by default in 2026.12. On a Dell laptop whose reader never answered,
the fingerprint service kept retrying it and the mouse froze. It's planned to be fixed in
2027.1. To try it anyway, turn the service on:

```
sudo launchctl load -w /System/Library/LaunchDaemons/org.puredarwin.fingerprintd.plist
```

`fingerprintd` is the service that talks to the reader. It keeps its records in
`/var/db/fingerprintd` and logs to `/var/log/fingerprintd.log`.

### Enrolling a Finger

Enrolling is done from Terminal with `fingerprintctl`:

```
fingerprintctl enroll
```

It asks for your password first, then tells you how to touch the reader, and asks
for several samples. You can give the finger a name, for example
`fingerprintctl enroll right-index`. Other commands:

```
fingerprintctl list               # your enrolled fingers
fingerprintctl delete             # forget your fingers
```

An administrator can add `-u NAME` to work on another account.

Deleting a finger only makes this computer forget it. The template stays in the
reader's own memory.

### Logging In

When the account shown on the login screen has a finger enrolled, just touch the reader.
The password field keeps working at the same time. Only a definite match for that same
account logs you in. Any error, a timeout, or a missing reader leaves the password as the
way in.

After five failed fingerprint tries in a row, fingerprints are locked out and you have to
use the password.
