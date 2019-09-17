The installation script adds a `[web]` section to your `ctrl/modopts.ini` file, and prompts you to supply some settings that will be stored there.  The full list of settings is shown below, with comments explaining their purpose, and with default values specified:

```ini
[web]
	; Unauthenticated visitors will be logged in as the user with this alias
	; (Only give this user privileges you want unknown web visitors to have)
	guest = Guest
	; Login sessions expire after this many seconds of inactivity
	timeout = 43200
	; Web-based users disappear from the "Who's online" list after this many seconds
	inactivity = 900
	; Allow new users to register via the web interface (default: no)
	user_registration = false
	; Enforce a minimum password length if user_registration is true
	; (This should probably '8', which is also Synchronet's unfortunate maximum.)
	minimum_password_length = 6
	; Limit the length of a telegram (in characters) that a web user can send
	maximum_telegram_length = 800
	; Where (absolute or relative to 'exec') the 'lib' and 'root' directories live
	web_directory = ../webv4
	; Enable ftelnet / display on Home page
	ftelnet = true
	; Path to a .ans file to use as the ftelnet splash screen
	ftelnet_splash = ../text/synch.ans
	; Display the fTelnet menu bar / buttons?
	ftelnet_menubar = false
	; Use an fTelnet variant with RIP support?
	ftelnet_rip = false
	; Use an fTelnet variant with YModem G file transfer support?
	ftelnet_xfer = false
	; Enable or disable keyboard navigation in message threads
	keyboard_navigation = false
	; Display upvote/downvote buttons in message threads (3.17)
	vote_functions = true
	; Refresh nodelist, vote counts, etc. this often (in milliseconds)
	refresh_interval = 60000
	; External Programs (or entire sections) to exclude from the Games page
	xtrn_blacklist = scfg,oneliner
	; Disable the sidebar altogether
	layout_sidebar_off = false
	; Place the sidebar on the left-hand side of the page
	layout_sidebar_left = false
	; Make the page consume the entire width of the browser window
	layout_full_width = false
	; Only show active nodes in the sidebar, hide Who's Online if nobody is
	active_node_list = true
	; Don't show lame stats in the sidebar (no calls today, etc.)
	hide_empty_stats = true
	; Include "Other Systems" in the Who's Online list
	; Uses http://wiki.synchro.net/module:sbbsimsg (also enables inter-BBS messaging)
	nodelist_ibbs = true
	; The localization settings to use (web/lib/locale/*.[ini,js])
	locale = en_us
```

Optional new user account settings are available.  If these are absent from `ctrl/modopts.ini`, the system defaults will be applied.  Note that **you should either customize these values or omit these settings altogether**, as you probably don't want to give all new users every flag, exemption, and restriction, or set their security level to zero:

```ini
	; Users who register via the web are given this security level:
	newuser_level = 0
	; Users who register via the web are given these flags / exemptions / restrictions:
	newuser_flags1 = ABCDEFGHIJKLMNOPQRSTUVWXYZ
	newuser_flags2 = ABCDEFGHIJKLMNOPQRSTUVWXYZ
	newuser_flags3 = ABCDEFGHIJKLMNOPQRSTUVWXYZ
	newuser_flags4 = ABCDEFGHIJKLMNOPQRSTUVWXYZ
	newuser_exemptions = ABCDEFGHIJKLMNOPQRSTUVWXYZ
	newuser_restrictions = ABCDEFGHIJKLMNOPQRSTUVWXYZ
```

Advanced settings are available but not included by default.  These are:

```ini
	; Use extended-ASCII characters when displaying forum messages (default: true)
	forum_extended_ascii = false
	; Only load this many messages from each sub (default: 0 for all)
	max_messages = 500
	; Text to use in place of system name at top of page (HTML is okay here)
	brand = <img src="/images/my-bbs-logo.png">
	; Override WS and WSS (websocket, websocket-secure) service ports
	; (Will be looked up from services.ini otherwise, via exec/load/ftelnethelper.js)
	wsp = 1123
	wssp = 11235
```

Only include these settings if you wish to override the built-in defaults.

* Setting forum_extended_ascii to false may resolve problems with displaying UTF-8 encoded characters; character codes > 127 will not be assumed to be extended-ASCII references to CP437 characters.

* Tweaking the `max_messages` setting may help if you get _out of memory_ errors or find your site being hit hard by bots / search indexers.