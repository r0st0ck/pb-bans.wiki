Setup for AAO Servers
For Americas Army servers please try the FTP Guide first. If that does not work please continue reading. 

Connect as admin to your server and type the following commands: 

admin pb_sv_writecfg pbucon.use
admin pb_sv_restart 

Wait for PB to restart (approximately 10-30 seconds) 

admin pb_sv_usessionlimit 10
admin pb_sv_uconadd 1 66.55.152.232 pbbhub3-1 pbbanshub
admin pb_sv_uconadd 1 66.55.152.233 pbbhub3-2 pbbanshub
admin pb_sv_uconadd 1 66.55.152.234 pbbhub3-3 pbbanshub
admin pb_sv_task 0 3600 pb_sv_ver
pb_sv_task 0 86400 pb_sv_update
admin pb_sv_AutoUpdBan 1
admin pb_sv_writecfg


To verify that all is working ,type admin pb_sv_uconlist the server should give the following response: 

PunkBuster Client: [Slot] [Type] [Mask] [Name]
PunkBuster Client: 1 1 66.55.152.232 pbbhub3-1
PunkBuster Client: 2 1 66.55.152.233 pbbhub3-2
PunkBuster Client: 3 1 66.55.152.234 pbbhub3-3
PunkBuster Client: End of PB UCON Profile List (1 Entry)

Once complete, add your server info to your account located here 

If your server will not stream please refer to the Troubleshooting section at the end of this guide.




Troubleshooting
If you have followed one of the above procedures and you failed to get the proper server response to the pb_sv_uconlist command, please use the following checks to verify all is correct: 

There are two things you should check first before continuing: 

Make sure PunkBuster is enabled on the server.
Make sure the Server IP and Port at PBBans is correct.
If you cannot see the server console the following will be logged to the pb/svlogs directory. The latest is commonly the highest number (ex pb000001.log) 



Problem: Server will not stream. 

- Check The version of PB that is running on the server by typing pb_sv_ver via RCON. The server version MUST be at least 1.225. 

PunkBuster Server v1.265 | A1381 C1.289) Enabled

Issue the command pb_sv_update if your server is outdated. Contact your GSP should this fail. 

- Check that the file pbucon.use is in your PB folder. If it's not found by PB the following message will appear in the logs: 

PB UCON Cannot be configured without presence of 'pbucon.use' file in 'pb' homepath

Issue the command pb_sv_writecfg pbucon.use and restart PB if it's not found. 

- Check that the server ip and port matches the one you entered in the server manager at PBBans. 

- Check that your pbsv.cfg does not contain these (or similar) lines at the end of your pbsv.cfg:

;PB UCON Settings / Lists
pb_sv_usessionlimit 0
pb_sv_ucontimeout 300
pb_sv_uconempty
pb_sv_uconignoreempty

It should look like the following: 

pb_sv_USessionLimit 10
pb_sv_ucontimeout 300
pb_sv_uconempty
pb_sv_uconignoreempty
pb_sv_uconadd 1 "66.55.152.232" "pbbhub3-1" "pbbanshub" pb_sv_uconadd 1 "66.55.152.233" "pbbhub3-2" "pbbanshub" pb_sv_uconadd 1 "66.55.152.234" "pbbhub3-3" "pbbanshub"


For particularly stubborn servers that refuse to stream a working quick fix can be tried. 

pb_sv_update 

Wait for PB to update (approximately 20 seconds to 5 minutes) 

pb_sv_writecfg pbucon.use
pb_sv_restart 

Wait for PB to restart (approximately 10-30 seconds) 

pb_sv_usessionlimit 10
pb_sv_uconadd 1 66.55.152.232 pbbhub3-1 pbbanshub
pb_sv_uconadd 1 66.55.152.233 pbbhub3-2 pbbanshub
pb_sv_uconadd 1 66.55.152.234 pbbhub3-3 pbbanshub
pb_sv_task 0 3600 pb_sv_ver
pb_sv_task 0 86400 pb_sv_update
pb_sv_AutoUpdBan 1
pb_sv_writecfg


As long as your server is running the latest version of PB, streaming via the PBBans Hub requires 2 files in your PB folder (pbucon.use and pbsv.cfg). Nothing else is required for PBBans Hub streaming and it will run quite happily alongside the Rep method of streaming or any existing streaming if you use another anti-cheat site. 



Insomnia 365 Users: Users of the Cortex game panel will have to issue the pb_sv_writecfg pbucon.use through the server RCON as PB will not see the pbucon.use file uploaded via cortex. 



Problem: Bans are not saving. 

- Check that the setting pb_sv_autoupdban 1 is present in your pbsv.cfg file and has a value of 1
