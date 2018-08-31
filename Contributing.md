Pull requests are welcome, however please keep in mind the following:

## Style

If you're modifying an existing script, please make your changes in the code style of the rest of that script.  If you're adding a new script, it should be similar in style to the rest of this project.  There is no style guide; this is just a loose suggestion to be enforced at the maintainer's discretion.

Pull requests that introduce a functional change but also include sweeping changes to formatting (altering indentation, dropping semi-colons and curly braces all over the place, etc.) will be rejected.

## Keep it simple

Your pull request should fix one bug (or a closely-related set of bugs) or introduce one new feature (or a set of closely-related features) but never both or more than one of each at the same time.

Your new feature might need some work, or might not be wanted.  Meanwhile your bug fix might be useful.  If they're bundled together in one request, we either have to accept both or neither.

If you propose ten bug fixes but two of them are problematic, we either have to accept two new bugs in order to receive eight fixes, or reject the whole thing.

You might want to introduce a handful of new features, but we might not want all of them.  Separate new features where it makes sense to do so (it's unlikely that a change to the User List page and the Forum page would be part of the same pull request, etc.).

## Discuss

If you're about to fix a bunch of things that you see as broken, or make a large change to some portion of this project, open an issue or discuss it via one of the [suggested support channels](https://github.com/echicken/synchronet-web-v4/wiki/Getting-Support) first.  It would be unfortunate if you put in a large amount of effort only to have your request rejected for one reason or another.

## Seamless changes

Your change should not drastically alter the appearance of websites using this application, unless the maintainer (and the community) agree that it would be a positive thing.  This means that changes to the stock CSS files, the layout script (`web/root/index.xjs`) and so on should be discussed in advance and generally avoided.  When possible, changes to the default appearance of the application should be opt-in; sysops should be able to choose between the current appearance and the new option.

Your change should not place any setup burden on sysops using this application.  If they update their local install, your change should not break their website until they make some manual changes (add settings keys, copy files around, etc.)  If your change relies on some new setting (eg. in `modopts.ini`) it should also account for the possibility of that setting being missing, and set some sane default (eg. in `web/lib/init.js`).

### Many of our users are non-technical

Your change should *not* introduce new setup steps, tooling, etc. that complicates the install/update process or requires sysops to install additional software on their server.  Installation and updating of this application should be as simple as possible, with no dependencies outside of a normal Synchronet instance, requiring as few manual setup steps as possible of the user (sysop).

## Fork

Changes to the fundamental design, layout, and concepts of this project will likely be rejected.  You may be keen on single-page applications, or some other front-end framework, etc., but I only have so much time to take on new things and review your changes.  I am not a big front-end web developer, and have limited interest in adopting your favourite flavour-of-the-month JS framework, tooling, deployment/release strategy, no matter how amazing you assure me it is.

You are more than welcome to fork this project and cannibalize whatever parts of it are useful to you in pursuit of your own vision of what this sort of application should look like.

## Arbitrary exceptions & rejections

Notwithstanding the above, the maintainer may accept or reject any change for any reason if it is deemed appropriate.  If you submit some big crazy change that goes against these rules but it seems awesome, it may just be accepted.  If you submit a change that violates none of these rules but I think it smells funny, it may be rejected.  This is where it's good to discuss such stuff in advance.