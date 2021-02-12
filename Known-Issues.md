# Antivirus software
I've had a few reports that the antivirus might block or remove "B3HM" and McAffee in particular seemed to even remove chrome.

Read the warning :)

https://github.com/c0dycode/BL3HotfixWebUI/wiki/B3HM-Wiki#warning

# Hotfixes are not applying
I personally have not had this issue in a long time. So it's difficult for me to judge if this is a user-error or not.
However, this usually can be fixed by either requesting the hotfixes again (go back to the Title Screen and then proceed into the main menu) or restarting the game.

# Websocket takes a long time to connect
This happens for unknown reasons and the only workaround I've found was to use a different browser. Surprisingly Edge worked the best for me.

# I closed B3HM but the icon always stays behind in the systray
Yeah, I know :/ It's an annoying little bug. I'll try to figure out why that is on the future. For now, just move the cursor over it and it should disappear.

# Websocket just won't connect. No matter how long I wait!
We've seen this happening with the "Brave" browser. Apparently this can easily be fixed by turning "the shield" off. Apparently this is not possible to do on a per-website basis. Your best bet is to either work around this issue by using the separate browser for the webui (if you decide to make changes frequently) or temporarily disable the shield, setup the mods how you'd like and then activate it again.

# The log says it could not inject the dll
So far this seems to be fixed by installing all of the possibly missing "vcredist"s. So make sure you download the AIO package linked [here](https://github.com/c0dycode/BL3HotfixWebUI/wiki/B3HM-Wiki#requirements), extract it, run the **install_all.bat** and THEN restart your PC once it's done installing.

# I'm having a hard time getting this to work with the EGS version.
The EGS-version has some quirks which are difficult for me to debug, since I don't own the game on EGS.
If you experience ANY issues with this on EGS you can try the following workarounds:
1.) Use "B3HM.dll" instead of manually launching "B3HM.exe" everytime.
2.) First launch the game, wait a couple seconds, then launch "B3HM.exe".