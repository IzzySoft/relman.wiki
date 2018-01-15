### Normal Case
If everything is configured properly and has been proved to work, relman will only need two parameters: The projects reference name, plus the version to be released. So an example call for our example project from the configuration page would look like

```
relman vlpn 0.9.3
```

to release "verylongprojectname version 0.9.3". No more things to remember (like what files need to be uploaded to which server, updating of download directories, and the like). However, at least for testing you might need additional parameters:

### More Complex Case
In some cases, e.g. for testing, you might want to switch on/off some functionality. You might want to run the build only (but not to distribute anything):

```
relman vlpn 0.9.3 -nodist
```

Or you don't trust the app, and want it to do nothing but to show what it _would_ do instead:

```
relman vlpn 0.9.3 -dryrun
```

You even could switch off the distribution of Debian packages only (`-nodebdist`), or all ftp distribution (`-noftp`), suppress the postbuild script (`-nopostbuild`) or don't create RPMs at all (`-norpm`). Or you don't want to approve anything, since you know it works perfect (`-y`). Plenty of possibilities are there - for details, please refer to the manpage of relman.


### Interactive Use
Some very basic interactive use is, at least theoretically, also available if you call relman without any parameters. This would allow you to process projects you have not (yet) set up. But this should be done in very rare cases only - you still would need to provide all information one-by-one, and not all of the functionality of relman would be available to you. Hence this is not recommended and no longer supported - though you _may_ do so, if you insist…


### Getting help
Two parameters help you here: `relman --help` will display general syntax help (`man relman` is more detailed), and `relman --list` will list up all configured packages.
