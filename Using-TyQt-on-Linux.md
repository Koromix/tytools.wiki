## Tytools and TyQt on Linux
I hope this is an OK place to do this: ask questions and write some tips on use. I'm a longtime TyQt 0.8.0 user on Windows. Now I have built a Linux PC and I'm lost how to use the tools on Linux. 
- I cloned the [tytools repo](https://github.com/Koromix/tytools/wiki/_new) and 
- built both the master and static-qt-linux branches
- is the static-qt-linux branch moving ahead or ??? Not much recent committing vs the master branch.

### But how do I get TyQt to execute in Linux?
- I'm lost.
- In tytools/build/linux/tyqt there is a tyqt file 1.4 MB, I have execute rights but it is apparently not the executable. TyQt 182 bytes won't launch either. There's a file which comes and goes (really, sometimes it is there an then a minute later I can't see it with ls or the gui file manager) called tyqt_linux.desktop.
- I realize these must be stupid questions. I looked for some documentation on running after building but could not find any.
- Can it integrate with Arduino so any load triggers TyQt instead of TeensyDuino?

Thanks

### Answer (Koromix)

This would probably be better as a GitHub issue but we'll continue here for now.

Right now, TyTools works well on Linux but it does not support "static" builds, meaning the binaries depend on shared libraries (Qt5 and libudev). This is not necessarily a problem unless you want to distribute compiled binaries. `static-qt-linux` is an old branch I made when I tried to fix that but it was unstable and I never finished the job, so consider this branch abandoned (at least for a while).

The `master` branch is all you need. I've just updated the section `Build on Linux` in README.md with installation instructions. TyCommander can be integrated to Arduino, just point the integration tool to the Arduino directory, most likely `/usr/share/arduino` if you have installed it through the distribution package manager (but it could also be /opt/arduino or something like that).

Edit: I've added pkg-config to the Ubuntu prerequisites, in case you had problems because of that.