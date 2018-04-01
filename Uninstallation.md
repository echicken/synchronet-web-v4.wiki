When you installed Synchronet, it should have come along with a `web` directory containing an older web UI (known as the *stock* or *Runemaster* web interface).  You can grab a copy of the stock `web` directory [here](http://cvs.synchro.net/cgi-bin/viewcvs.cgi/web/?view=tar) if you didn't retain a local copy.  Make sure that this `web` directory is sitting at the top level of your Synchronet installation (eg. at `c:\sbbs\web` or `/sbbs/web`).

You may have renamed the stock `web` directory to `web.old` if performing a manual installation of this web interface in the past; if so, you can rename it back to `web`, moving aside any existing `web` directory beforehand.

- The `[web]` section added to `ctrl/modopts.ini` won't hurt anything if you leave it there, but you can delete it if you want
- If you will no longer need a websocket proxy server (eg. for *ftelnet*), remove the `WS` and `WSS` sections from `ctrl/services.ini`, and undo any related changes you made to your firewall (forwarding ports *1123* and *11235* to your BBS, for example)
- Edit the `[Web]` section of `ctrl/sbbs.ini`, changing the `RootDirectory` value to `../web/root` and changing the `ErrorDirectory` value to `../web/root/error`
- Delete the `webv4` subdirectory of your Synchronet installation if you no longer need anything in it
- Delete `mods/webv4-installer.js`
- Restart your BBS to ensure that changes made to `ctrl/sbbs.ini` and `ctrl/services.ini` take effect