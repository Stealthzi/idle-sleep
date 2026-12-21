# Idle Sleep

**Puts your PC to sleep when you stop using it, even while a game is open.**

Windows' own sleep timer gets stuck when a game, video or download is running, so the PC stays on all night.
Idle Sleep doesn't care what is open. If nobody touches the mouse, keyboard or controller for the time you
choose, it puts the PC to sleep for you. That helps save electricity, heat and wear on your computer, and you
don't have to remember to do it.

![Idle Sleep turned on](screenshots/2-turned-on.png)

## What it can do

- **Works while games and programs are open.** Leave a game running, walk away, and the PC still goes to sleep.
- **Pick one action:** Sleep, Hibernate, Shut down, Restart or Lock.
- **Switch just that part off** with one tick, and the PC won't sleep by itself while everything else (night light,
  muting, closing WoW, OLED mode) keeps working.
- **You choose the time,** in minutes or hours. For example 30 minutes of no use.
- **Or a random time.** Pick a random wait between two numbers, in minutes or hours (for example 1 to 5 hours). It does not show how long is left.
- **Says it in plain words:** "The PC will fall asleep after 30 minutes of no use."
- **You choose what counts as using the PC:** Mouse, Keyboard and/or game controller. For example, tick only the mouse and typing won't stop it.
- **OLED mode (optional).** A button that opens all the burn-in protection in one place, with the helpful options
  ticked for you: black screen saver after 5 minutes of no use, screen off after 10, screen off when the PC is
  locked, hide a still mouse pointer. Also: hide the taskbar while you're away, black out a screen the mouse hasn't
  been on, and a break reminder. Using the PC again puts everything back the way it was. Works even when the main timer is off.
- **Close World of Warcraft (optional)** after a while with no use, or after a while stuck at the login screen
  (for example after a disconnect), with a 1-minute warning and Cancel.
- **Night light that learns from you, with no location (optional, on at first).** Warmer screen colours in the
  evening, made by Idle Sleep itself (Windows 11 26H2 no longer lets programs switch Windows' own Night light).
  Windows' own Night light needs your location to follow sunset; this one needs no location, no internet and no
  tracking. It learns from what you do with it: when you switch it on or off, when you leave it on, and when you put it
  straight back on after it went off. You can also tell it outright ("My night starts now", "My day starts now", and
  "Good time" / "Bad time" after it switches by itself). It goes by the middle of your last 7 days, so one odd day can't throw it off,
  counted from when your day starts (coming back after 5+ hours away). It never uses the time of day, so changing the
  PC's time or time zone doesn't matter, and it shows no times or countdowns. There's also a button to switch it
  straight away, and a strength slider on the same scale as Windows' Night light, starting at whatever Windows' own
  slider is set to (past about 60%, Windows needs one setting changed first; the program offers to do it, and it
  works after a restart).
- **Mute when idle (optional).** Its own Sound box: mutes the sound after as many minutes of no real use as you like, and unmutes it at the same volume
  the moment you're back. Sound you muted yourself stays muted.
- **Night light only (optional).** One tick on a PC where you only want the night light: sleep, closing WoW and OLED
  mode stay off, even when it starts with Windows, and the window shrinks to just the night light.
- **Optional warning and beep** 1 minute before, with a Cancel button. Both are off at first. No countdowns are
  shown anywhere, so it never tells you the time.
- **Make the window any size.** Drag a corner or edge. When it's narrow the boxes go into one column with a scroll bar,
  and it remembers the size you leave it at.
- **Sits by the clock** as a small moon icon. Right-click it to turn off, do it now, switch the night light, or exit.
- **Can start with Windows** (starts turned on).
- **Works over remote control.** While you use the PC from another computer (RustDesk, Chrome Remote Desktop), the
  mouse you move counts as using it, and a hidden pointer always comes back as soon as it moves.
- Small, free, no install, no internet, no location, no tracking. Nothing leaves your PC.

| Window | Random time | Warning (optional) |
|---|---|---|
| ![Main window](screenshots/1-main-window.png) | ![Random time](screenshots/3-random-time.png) | ![Warning](screenshots/4-warning.png) |

## How to use it

1. Download **IdleSleep.exe** (click it above, then the download button).
2. Double-click it. It always opens **turned off**.
3. Pick what to do and how many minutes.
4. Click the big **TURN ON** button.
5. Close the window. It keeps running as a moon icon by the clock (it may be under the `^` arrow).

Windows may show a blue "Windows protected your PC" box because the program is new and not signed.
Click **More info** then **Run anyway**. The full source code is in this repo if you want to check it or build it yourself.

## Good to know

- **Shut down / Restart:** a program with unsaved work can stop Windows from finishing. "Force programs to close" always
  makes it go through, but unsaved work is lost. It is off at first.
- **Controllers:** Xbox-style controllers count as "using the PC", and so do others that Windows sees as a gamepad, such as
  a PlayStation 4 one. If yours doesn't seem to count, turn Idle Sleep off while you play.
- **Muting and films:** if you watch films or TV on the PC without touching it, untick the mute or give it more minutes.
- **Some laptops:** Windows may hibernate instead of doing a normal sleep on some laptops. Hibernate still saves power.
- **Night light:** leave Windows' own Night light off, or the two add up. Some games in true fullscreen reset the
  colours; the warmth comes back within a few seconds. With HDR on, the warmth doesn't show.
- Settings are saved in `IdleSleep-settings.txt` next to the program, what the night light has learned in
  `IdleSleep-nightlight.txt` (with a record of every day you switched it yourself, kept for about 3 years).
  `IdleSleep-log.txt` lists what it did and when. All of it stays on your PC.

## Build it yourself

Windows already has the C# compiler. Double-click `build.bat` and it makes `IdleSleep.exe` from `IdleSleep.cs`.
No other tools are needed.

## Open source

This is free and open source under the [MIT License](LICENSE). You can use it, change it and share it.
Ideas and fixes are welcome: open an issue or a pull request.
