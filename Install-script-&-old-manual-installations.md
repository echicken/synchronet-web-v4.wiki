If you manually installed this web interface in the past, and if you followed the instructions, then you have a copy in the `web` subdirectory of your Synchronet BBS installation.

The [install script](https://github.com/echicken/synchronet-web-v4/wiki/Installing-and-Updating) downloads the latest copy of this web interface and puts it in a `webv4` subdirectory of your Synchronet installation.

You'll want to migrate any custom content from your old installation location to the new one, specifically moving:

* `web/root/css/custom.css` (if it exists) to `webv4/root/css/custom.css`
* Any files and directories in `web/root/pages/` to `webv4/pages/`
* Any files in `web/root/sidebar/` to `webv4/sidebar/`
* Any other _custom_ content (images, etc.) can generally be moved to the location under `webv4` corresponding to its previous location under `web`

Once that's done, you may want to back up your old `web` directory and then remove it to avoid confusion.  In any case, remember that your web interface is now stored under the `webv4` directory.

## ftelnet adjustments

You may have two sections in `ctrl/services.ini` called `[Websocket-Telnet]` and `[Websocket-RLogin]`.  Delete these.  They have been replaced by the `[WS]` and `[WSS]` sections, and there may be port conflicts between the new and old entries.