[ftelnet](https://www.ftelnet.ca/) is a web-based telnet/rlogin client designed for use with bulletin board systems.

## Requirements

In order to get ftelnet working, you'll need the following files present on your system:

* [exec/load/ftelnethelper.js](http://cvs.synchro.net/cgi-bin/viewcvs.cgi/*checkout*/exec/load/ftelnethelper.js)
* [exec/websocketservice.js](http://cvs.synchro.net/cgi-bin/viewcvs.cgi/*checkout*/exec/websocketservice.js)

If your Synchronet installation is reasonably up to date (as of late March, 2018) then you should already have these files.  If not, they can be retrieved from the above links.

(Do not follow the setup instructions at the top of `websocketservice.js`.  They are inaccurate and the install script has already taken care of that part for you.)

## Enabling ftelnet

If you answered *yes* to enabling ftelnet while installing or updating (or if you have `ftelnet` set to `true` in the `[web]` section of `ctrl/modopts.ini`) then an embedded ftelnet client should be included in your Home page (if you're using the default Home page).  This client is loaded remotely from its author's website, so that you're always using the latest version, and you don't have to take additional steps to install it.  (Thanks, Rick!)

If you answered *no* to enabling ftelnet during installation and now want to enable it, you can either run the installer again and answer yes, or you can edit `ctrl/modopts.ini` and set `ftelnet` to `true` in the `[web]` section.

## Websockets

As with any other modern browser-based application that needs to connect to an arbitrary (non-HTTP(S)) server, ftelnet must communicate with your telnet/rlogin server via an intermediary service called a **websocket proxy**.  The proxy routes traffic between the in-browser application (ftelnet) and the remote server (your BBS).  In other words, ftelnet does not connect directly to your telnet server; it connects to a proxy server, which in turn connects to your telnet server.

The install script configures two websocket proxy services in your `ctrl/services.ini` file - one for HTTP clients, and one for HTTPS clients - and prompts you to confirm which ports you want these services to listen on.  Be sure to open these ports in your firewall, and forward them to your BBS server.

The most common reason that ftelnet is not working on some sysop's website is a failure to understand this proxying workflow, and for these ports not to be open.

Another common problem would be to have some older version of the websocket proxy service already running.  After the installer has finished, you should have a section like this in your 'ctrl/services.ini' file:

`[WS]`
`Port=1123`
`Options=NO_HOST_LOOKUP`
`Command=websocketservice.js`

You may also have a '[WSS]' section for secure connections.  The port number may vary depending on what you provided when installing.

If you have any other services described in 'ctrl/services.ini' that are using the same port(s) as the [WS] or [WSS] service, comment them out (put a semicolon at the start of the line) and restart your BBS.