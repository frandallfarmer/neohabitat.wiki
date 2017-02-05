#Region Creation and Testing
Notes on the creation of new regions, the translation of original Habitat regions and testing of said regions.

#Region Creation
Coming soon

#Region Testing
To test a region that you have created, we recommend the use of Telko to test the region with bots without logging in to speed up the process.

Perform the following commands inside your neohabitat VM:

* Use `node Telko.js --context=context-library` when you start the bridge it will put any c64 users into that region.
* Bring the server and bridge up with your changes.
* `cd /test`  
* `node Telko.js --context=context-library`
* type `<chip` to login the chip bot.
* Look at the log by hand to see if all your objects were sent or not. If not, look closely at the bridge and server logs for clues.
* If you have SSH'ed into your VM, you can use `journalctl -f` to watch stdout in real time.
* If everything is fine, keep the bot connected, and bring up the c64 client.
* If you aren't just translating a region with existing classes in, you'll be testing the behavior and your bridge translation once you're inworld.
* If you have problems (black screen, no avatars, broken graphics) something is wrong - check your db entries and the logs.
* If you are still struggling, come visit us in [Slack](http://neohabitat.slack.com) and we'll try our best to help.

#Logging
If you are using a Docker or Vagrant build, you can use the following instructions to get logging working. We highly recommend having both Elko and Bridge output running at all time. If you do run into issues and need help troubleshooting, these will be major time savers.

* SSH into your virtual machine
* To view the Elko server output use `journalctl -fau neohabitat`
* To view the Bridge output use `journalctl -fau neohabitat-bridge`
* You may need to precede these with a sudo if you're not logged in as root