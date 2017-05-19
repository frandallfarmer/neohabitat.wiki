Here you will find notes on the creation of new regions, the translation of original Habitat regions and testing of said regions.

# Region Creation
Coming soon

# Region Porting using Regionator

Regionator is a tool that converts riddle format region files into JSON for use in Neohabitat. Riddle was the format used in Habitat for region creation and we have an archive of these files from the original world. Regionator is handy for translating these into something usable for our project.

To use Regionator you must have the following installed in your build environment:

* [Python](https://www.python.org/)
* [Python Package Index](https://pypi.python.org/pypi/pip) (aka PIP)
* [PyParsing](https://sourceforge.net/projects/pyparsing/)
* [PyYAML] (http://pyyaml.org/)

Ubuntu users can use the following commands to set up the necessary stuff for the operation of the Regionator.

`sudo apt-get install python-pip`

`sudo pip install pyparsing`

`sudo pip install pyyaml`

Once these have been installed, change to the regionator directory if you aren't already there and type the following:

`python app.py yourRegionName.rdl`

Replacing "yourRegionName.rdl" with the name of the source file which should be in the same directory as regionator.

You now have a converted Riddle file in JSON format. You should always manually check the output however as regionator is currently incomplete and may parse certain fields incorrectly.

# Region Testing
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

# Logging
If you are using a Docker or Vagrant build, you can use the following instructions to get logging working. We highly recommend having both Elko and Bridge output running at all time. If you do run into issues and need help troubleshooting, these will be major time savers.

* SSH into your virtual machine
* To view the Elko server output use `journalctl -fau neohabitat`
* To view the Bridge output use `journalctl -fau neohabitat-bridge`
* You may need to precede these with a sudo if you're not logged in as root