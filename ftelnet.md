[ftelnet](https://www.ftelnet.ca/) is a web-based telnet/rlogin client designed for use with bulletin board systems.  Many sysops like to include ftelnet on their system's home page, as it provides a taste of the classic BBS experience to casual visitors from the web.

## Requirements

In order to get ftelnet working, you'll need the following files present on your system:

* [exec/load/ftelnethelper.js](http://cvs.synchro.net/cgi-bin/viewcvs.cgi/*checkout*/exec/load/ftelnethelper.js)
* [exec/websocketservice.js](http://cvs.synchro.net/cgi-bin/viewcvs.cgi/*checkout*/exec/websocketservice.js)

If your Synchronet installation is reasonably up to date (as of late March, 2018) then you should already have these files.  If not, they can be retrieved from the above links.

(Do not follow the setup instructions at the top of `websocketservice.js`.  They are inaccurate and the install script has already taken care of that part for you.)

## Enabling ftelnet

If you answered *yes* to enable ftelnet while installing (or if you have `ftelnet` set to `true` in the `[web]` section of `ctrl/modopts.ini`), an embedded ftelnet client should be included in your Home page.  This client is loaded remotely from its author's website, so that you're always using the latest version, and you don't have to take additional steps to install it.  (Thanks, Rick!)

If you answered *no* to enabling ftelnet during installation and now want to enable it, you can run the installer again and answer *yes*, or you can edit `ctrl/modopts.ini` and set `ftelnet` to `true` in the `[web]` section.

## WebSocket

A browser-based javascript application can only communicate with remote hosts via HTTP(S) or [WebSocket](https://en.wikipedia.org/wiki/WebSocket), and fTelnet uses WebSocket.  Your BBS' telnet server does not natively speak WebSocket, so fTelnet cannot communicate with it directly.  Instead, fTelnet connects via a **WebSocket proxy server**, which mediates between fTelnet and the telnet server.

The **WebSocket proxy server** runs on your server.  The install script configures two WebSocket proxy services in your `ctrl/services.ini` file - one for HTTP clients, and one for HTTPS clients - and prompts you to confirm which ports you want these services to listen on.  Be sure to open these ports in your firewall, and forward them to your BBS server.

The most common reason that ftelnet is not working on some sysop's website is a failure to understand this proxying workflow, and for these ports not to be open.

Another common problem would be to have some older version of the WebSocket proxy service already running.  After the installer has finished, you should have a section like this in your 'ctrl/services.ini' file:

```
[WS]
Port=1123
Options=NO_HOST_LOOKUP
Command=websocketservice.js
```

You may also have a `[WSS]` section for secure connections.  The port number may vary depending on what you provided when installing.

If you have any other services described in `ctrl/services.ini` that are using the same port(s) as the `[WS]` or `[WSS]` service, comment them out (put a semicolon at the start of the line) and restart your BBS.

### Specifying target host and port

websocketservice.js attempts to determine how it should connect to your Telnet and RLogin servers by reading values from `ctrl/sbbs.ini`.  Sometimes this doesn't work, or you may wish to override that behaviour.  You can do this by specifying a hostname and port on the websocketservice.js command line, like so:

```
[WS]
Port=1123
Options=NO_HOST_LOOKUP
Command=websocketservice.js some.other.bbs 2323
```

## Additional Customization

Four keys are available in the `[web]` section of `ctrl/modopts.ini` to further customize your fTelnet setup:

```
; The path to a .ans file to display in the fTelnet window prior to connecting
ftelnet_splash = /path/to/some.ans
; Display the fTelnet menu bar / buttons?
ftelnet_menubar = false
; Use an fTelnet variant with RIP support?
ftelnet_rip = false
; Use an fTelnet variant with YModem G file transfer support?
ftelnet_xfer = false
```