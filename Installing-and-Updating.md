## Caution

It is strongly recommended that you back up your BBS before proceeding.

The installation script makes changes to the following files:

* `ctrl/sbbs.ini`
* `ctrl/services.ini`
* `ctrl/modopts.ini`

These files are automatically backed up before changes are made.  You can find the backups at:

* `ctrl/sbbs.ini.#`
* `ctrl/services.ini.#`
* `ctrl/modopts.ini.#`

Where `#` is the number of the backup file, with `0` being the most recent.  Five backups will be retained.

If this script doesn't work the first time, don't run it repeatedly; your original configuration files may get pushed out of the backup window.

This script copies and deletes files and entire directories as part of its process.  Though I've tried to be careful about that, it's an inherently scary prospect.  Use at your own risk.  Did I mention making a backup first?

## Installing

Download a copy of the [installation script](https://raw.githubusercontent.com/echicken/synchronet-web-v4/master/mods/webv4-installer.js), and place it in the `mods` directory of your Synchronet BBS installation.

Execute the installation script via `jsexec`:

_Windows:_

`C:\sbbs\mods> ..\exec\jsexec webv4-installer.js`

_Linux:_

`bbs@bbs:/sbbs/mods$ ../exec/jsexec webv4-installer.js`

Follow the prompts.  Hit `enter` at any prompt to accept the default setting.

At the `Guest user alias` prompt, enter the alias of a generic user account (often _Guest_) that you have configured on your BBS.  All unauthenticated visitors to your site will be logged in as this user, and will have access to everything this account has permission to see.  The guest user is not allowed to post messages.  (Any other access control for this account is dependent on how you have configured your BBS.)

You may need to restart your BBS in order for changes to take effect, however this may (and should) happen automatically.

Assuming no errors were encountered, your new web interface is now installed inside of your Synchronet directory in the `webv4` subdirectory.

### Pre-Download the installation archive (optional)

The install script occasionally fails to download the [installation archive](https://codeload.github.com/echicken/synchronet-web-v4/zip/master).  You can work around this by [grabbing a copy of the archive](https://codeload.github.com/echicken/synchronet-web-v4/zip/master) and moving it to `temp/webv4.zip`.  If the installer detects this file at startup, it will ask if you want to overwrite it (by downloading a new copy); answer _No_ to use the existing copy. 

## Updating

Execute the installation script via `jsexec`:

_Windows:_

`C:\sbbs\mods> ..\exec\jsexec webv4-installer.js`

_Linux:_

`bbs@bbs:/sbbs/mods$ ../exec/jsexec webv4-installer.js`

Follow the prompts.  Hit `enter` at any prompt to keep your current setting.

### Pages & Sidebar Modules

During first installation, the default Pages and Sidebar Modules are copied from `web/pages/.examples/` and `webv4/sidebar/.examples/` into `webv4/pages/` and `webv4/sidebar/`.  When you update, the files in `webv4/pages/.examples/` and `webv4/sidebar/.examples/` are updated, but the files in `webv4/pages/` and `webv4/sidebar/` are left untouched.

This is done so that you can modify the files in `webv4/pages/` and `webv4/sidebar/` without losing your changes during an update.  If you want to update to the latest default versions of these files, you'll need to manually copy them out of the `.examples` directory and up one level.