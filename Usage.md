Using Wine Staging
==================

Since we don't want to duplicate a lot of information here, we recommend
to take a look at the [official Wine FAQ](http://wiki.winehq.org/FAQ) for
general information about how to use Wine. The following part will mainly
concentrate on the differences between wine and Wine Staging.


Running Wine Staging
--------------------

**Using multiple Wine versions:** For all distributions except Fedora and
CentOS our Wine package is installed to `/opt/wine-staging/` and will not
replace your regular Wine installation. The following section will explain
how to use Wine Staging on these systems. For Fedora and CentOS you must
omit the `/opt/wine-staging/bin/` part.

Unless you specify a special `WINEPREFIX` environment variable, Wine  Staging
will use the same wineprefix `~/.wine` (in your home directory) like regular
wine. This allows you to use your already installed programs directly, without
much effort or reinstalling them. Often you have both regular wine and Wine
Staging installed at the same time, which is *absolutely no problem* - by typing
in either `wine` (=regular wine) or `/opt/wine-staging/bin/wine` you can decide,
which wine version you want to run. You can switch between versions as often as
you like - just make sure that all Windows programs have terminated before
starting them with a different version.

To run Wine Staging always type `/opt/wine-staging/bin/wine`, for example:
```bash
cd ~/.wine/drive_c/<your path>/
/opt/wine-staging/bin/wine game.exe
```

You also have to add `/opt/wine-staging/bin/` when running other wine
related programs, here are some additional example:
```bash
# Initialize the wine prefix
/opt/wine-staging/bin/wineboot

# Open the wine configuration
/opt/wine-staging/bin/winecfg

# Run winepath to convert paths
/opt/wine-staging/bin/winepath --unix 'c:\Windows'

# Kill the running wineserver instance
/opt/wine-staging/bin/wineserver -k

...
```

If you're an experienced user, and always want to use Wine Staging, you
can also add `/opt/wine-staging/bin` to your bash profile. We will not
go into detail here, because such a setup has the big disadvantage, that
it hides which version you're using - which is very important for getting
support or reporting bugs.