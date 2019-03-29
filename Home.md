Welcome to the HDHRProxyIPTV wiki!

# If you like to run this HDHR emulator in Linux:

- It runs without troubles with WINE (the only requirement is the “oledgl.dll”).
- You can use the “xpra” tool for starting a virtual X11 server, and run WINE inside this graphical environment.
- Then you can use WINE for running this software.
- It be more simple if you use a x32 Linux instead of x64.

**In a Debian 8 i386:**

Install packages:

`# apt-get install wine, wine-bin`

`# apt-get install xvfb, x11vnc, fluxbox`

`# apt-get install xpra`


Start the virtual X11 session:

`# xpra --no-mdns start :100`

Configure your WINE environment (
http://www.winehq.org/docs/wineusr-guide/config-wine-main ):

`# DISPLAY=:100 winecfg`

(to see the virtual X11 session: `# xpra attach :100` )

Run the emulator:

`# DISPLAY=:100 nice -n 10 wine /$wine-path/drive_c/HDHR/HDHRProxyIPTV.exe`


If you configure the HDHR emulator for auto-starting it, then you don’t need to open the X11 session. You can execute all commands via the command line.

Enjoy!
