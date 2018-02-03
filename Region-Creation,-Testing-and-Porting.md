Here you will find notes on the creation of new regions, the translation of original Habitat regions and testing of said regions.

# Region Creation
Creating a new region from scratch is pretty simple, all you need is a little imagination and a text editor of your choice!

First of all, we recommend reading this [Region Design](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/devdocs/regdesign.pdf) document written by Chip back in December 1987. It goes into more technical detail than we will be covering here and will give you a solid grounding in how a region works. For our purposes however, we are going to simpify things.

We recommend exploring the NeoHabitat world to get an idea of the kind of regions that already exist and the artwork available to you. Once you've got an idea, you have three options.

1. Draw a map using any method you feel comfortable with and get an idea of how you want it to look. You could go old school and put pencil to paper or use any image editing software of your choice.

2. You can copy an existing regions JSON file and modify it.

3. Once you become more acquainted with things, you could create a region from scratch with nothing more than a text editor and experiment on the fly.

Break down what objects your region will consist of. For example, every region will require either a wall or a sky object and a ground. What else do you want to add to make your region more interesting? An ATM? Door? Fountain?

Currently, the fastest way to build a region is to copy pre-existing JSON for an object and copy it into your regions JSON file.

If you would like a basic region to use as a base, we have included a blank region JSON file in the repo named "empty.json" which you can grab [here](https://github.com/frandallfarmer/neohabitat/tree/master/db/Empty/empty.json). If you teleport to this region ingame, it'll look like this:

![empty region](http://www.renoproject.org/habitat/emptyRegion.png)

Say we would like to add a choke machine to this region, search the [db](https://github.com/frandallfarmer/neohabitat/tree/master/db) folder using the class name of the object to find it. Here is an example of a Choke Machine object:

```json
  {
    "ref": "item-choke.d9k1.empty",
    "mods": [
      {
        "y": 30,
        "x": 120,
        "type": "Coke_machine",
      }
    ],
    "type": "item",
    "name": "Choke Machine",
    "in": "context-empty"
  }
```
Lets break this object down so you know what each thing means. For the most part, the only things you'll often need to modify are the objects specific property values and the region/context the object will appear in but it's good to have an understanding of how an object is constructed.

This list follows the same order as the object, so although a couple of names are identical they have different meanings depending on where they are placed.

* ref - _The unique identifier of this object in the database_
* mods - _The object mods. Object specific properties and values are listed here_
* y - _The items y-coordinate as displayed in Habitat_
* x - _The items x-coordinate as displayed in Habitat_
* type - _The items object class_
* type - _This identifies the object as an item as opposed to a context (the Elko name for a region)_
* name - _The objects name in the database_
* in - _The region/context this item will appear in_

If you copy this example into your empty.json region file and recompile it, you should see it inworld like so:

![empty region 2](http://www.renoproject.org/habitat/emptyRegion2.png)

That is pretty much all creating NeoHabitat regions consists of. Find an existing object in the other JSON files, copy it into your file and modify the properties as necessary in order to place/color it.

Here are a couple of common issues to look out for when creating a region:

* Ensure your JSON is correct by using something like [JSONLint](https://jsonlint.com/)

* When you want to fill in the port_dir or town_dir for a region, you can write in UP, DOWN, LEFT or RIGHT and the NeoHabitat server will parse it for you. However, it will not be JSONLint compliant as you do not need to enclose the direction in quotation marks.

* Ensure that each object's ref is unique. We recommend using the following as a naming scheme: **"item-objectClass.letterNumberLetterNumber.regionName"** so if we had a door in a region named foon, the object ref for the door could be **"item-door.n2m5.foon"**.

* When you add a connection to another region context, the direction you exit the region in will be different depending on your regions orientation. If you are holding a God tool and have the correct permissions set on your avatar, when you enter a region it will tell you which connections go in which direction on your clients screen.

* Remember that orientation not only refers to the direction a region is facing, but also its color or pattern and whether it's flipped left or right. You can read this [guide](https://github.com/frandallfarmer/neohabitat/wiki/Notes-on-Setting-Habitat-Patterns-and-Colors) on how to color objects.

* To see the different styles and gr_states available to you for each object class, please check out this [guide](https://github.com/frandallfarmer/neohabitat-doc/blob/master/docs/devdocs/objman.pdf) written by Chip that lists all of the variations at your disposal. If you use a value that isn't correct, your region will be glitchy and may not even load. If you experience any glitching, it's often due to an incorrect property value in one or more of the objects in your region JSON.

* Be sure to give your region a name and remember it will be seen when a user presses F7 on the ground.

If you would like help with your new region creations, please join the #geography channel on [Slack](http://neohabitat.slack.com)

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