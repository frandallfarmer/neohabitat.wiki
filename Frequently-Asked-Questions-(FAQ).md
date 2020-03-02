# Was there any press coverage on Habitat back in the day?

Yes! Especially since LucasFilm Games' parent company - LucasFilm Ltd. - was so well known for the Star Wars movies.

Many Commodore magazines back in the day ran articles on Habitat. Today, thanks to archiving efforts, many scans of Commodore magazines can be found online.

**Habitat Articles**

[Ahoy! - Nov. 1986](https://archive.org/stream/ahoy-magazine-35/Ahoy_35_November_1986#page/n43)

[Commodore Microcomputers - Nov/Dec 1986](https://archive.org/stream/Commodore_Microcomputers_Volume_7_Number_6_Issue_44_1986-11_Commodore_US#page/n115/mode/2up)

[Compute! - Oct. 1986](https://archive.org/stream/1986-10-compute-magazine/Compute_Issue_077_1986_Oct#page/n33)

[Run - Nov. 1986](https://archive.org/stream/run-magazine-32/Run_Issue_32_1986_Aug#page/n25)

[CVG Magazine - Interview with Chip Morningstar - May 1987](http://archive.org/stream/cvg-magazine-067/CVG_067_May_1987#page/n77/mode/2up)

**Club Caribe Articles**

[Nov. 1989 issue of Run Magazine](https://archive.org/stream/run-magazine-71/Run_Issue_71_1989_Nov#page/n51)

# What about videos?
YouTube has a few Habitat / Club Caribe related videos.

[Q-Link / LucasFilm Habitat promotional video - Circa 1986](https://www.youtube.com/watch?v=VVpulhO3jyc)

[LucasFilm 1987 Company Meeting (Features Habitat along with other LucasFilm games)](https://www.youtube.com/watch?v=UWI8f9QpnR8)

[Live footage of Habitat from summer of 1988](https://www.youtube.com/watch?v=KTtIzLZGNLw)

[Live footage of Habitat / Club Caribe from Summer of 1988](https://www.youtube.com/watch?v=l7KwdqyyUO8)

[Live footage/documentary of Club Caribe from 1994](https://www.youtube.com/watch?v=liQ_H1FXTlA&list=PL6o_B0g-S4Mdcd3AIuRUJnIPcHIwiihSx)

[LGR Tech Tales - Quantum Link: Origins of AOL (Mentions Habitat)](https://www.youtube.com/watch?v=x7jLBOIvxhg)

# What about other places online that have Habitat info?

[The Lessons of LucasFilm's Habitat by Chip Morningstar and F. Randall Farmer (Paper from 1990)](http://www.fudco.com/chip/lessons.html)

[Habitat Anecdotes](http://www.crockford.com/ec/anecdotes.html)

[Habitat Chronicles](http://habitatchronicles.com/2004/07/the-birth-of-habitat-with-many-digressions-on-the-early-history-of-lucasfilm-games-and-all-that/)

[Room 321 Club Caribe Page](https://textfiles.meulie.net/artifacts/Large%20Commercial%20Networks/Quantum%20Link/The%20Squirrel's%20Nest%20-%20Remembering%20Q-Link%20(071904)(Archive)/www2.ari.net/jpurkey/caribe.html)

[Reno Project](http://www.renoproject.org)

[VZones Network's Guide to Club Caribe](http://vzn.eddcoates.com/clubcaribe/index.html)

[Wikipedia has a page on Habitat](https://en.wikipedia.org/wiki/Habitat_(video_game))

[Eurogamer article on Habitat](http://www.eurogamer.net/articles/2012-08-05-retrospective-habitat)

[Engadget article](https://www.engadget.com/2012/01/10/the-game-archaeologist-moves-into-lucasfilms-habitat-part-1/)

[The Digital Antiquarian article](http://www.filfre.net/2015/07/a-new-force-in-games-part-2-a-habitat-in-cyberspace/)

[The C64 Games That Weren't Site](http://www.gamesthatwerent.com/gtw64/habitat/)

# What are some of the technical details of the Commodore 64 computer that Habitat was designed for?
Habitat is truly an amazing technical feat when you consider that it was all stuffed into a Commodore 64, which is a 64K computer running at 1 MHZ!

The Commodore 64 (C64) was released in 1982 by Commodore Business Machines and became the most popular home computer of the 1980's. For most of the 1980's, the C64 platform was the entertainment standard, many games were designed on the C64 first and then ported to other machines later. Even though it was not the most powerful computer at the time, it was considered a low-end machine even in 1986, considering its popularity and its large user base, it was only natural that Habitat would be developed on the C64.

Basic C64 stats:
*64K of memory
*6502 processor running at 1 MHZ clock speed
*Serial port
*Cartridge port
*User port (Used by modems - most Commodore users if they had a modem would either have a 300 or 1200 baud modem)
*2 Joystick ports
*SID chip - 3 voice music and sound chip

Some info on the VIC II graphic chip:
*16 colors
*40x24 text mode with the option of "re-definable" / custom character sets
*Hi-Res Bitmap mode (320X200) with 2 colors per 8x8 pixel square (card)
*Medium-Res AKA Multi-Color Bitmap mode (160x200) with 4 colors per 4x8 square (card)
*All 16 colors can be used on a bitmap screen, but have to follow "card" restrictions
*8 software sprites
*Sprites can be 24x21 pixel Hi-Res or 12 (Medium-Res double wide pixels) by 21 pixels
*Hi-res sprites can be 1 color and Medium-Res sprites can be 3 colors but 2 of them must be shared across all sprites and only 1 color can be independent / original
*Sprites can also be "expanded" thus making them twice as large vertically, horizontally, or both ways - but at a loss of resolution as the sprite's pixels are doubled
*"Raster interrupt" is a technique used to "interrupt" raster lines on the screen to produce effects like having split text / bitmap screens or having more than 8 sprites on a screen

So on one hand, the VIC II was pretty impressive for its day - remember at this time, most IBM PC's had 4 color CGA graphics! - but on the other hand, while it does have bitmap graphics and 16 colors there are color limitations to the bitmap screen that can make it hard to exploit its full potential.

1541 disk drive stats:
*Most US users had at least one 1541 drive while there were other floppy drives - the 1541 was the most common
*5.25" Floppy drive
*Single sided drive - the back side of a disk can be used - but has to be manually "flipped" over
*A standard 1541 formatted disk holds 170K per side
*Up to four drives can be "daisy-chained" together
*The 1541 drive is notorious for being slow - this is because of a cost saving measure by Commodore where they slowed the transfer rate between the drive and the computer in the standard DOS routines *By 1985-1986, most commercial games and programs used "fast-loaders" which are custom disk access routines designed to communicate with the drive faster (Habitat uses a custom "fast-loader" for faster disk access)

# What are some of the technical details of Habitat?

*Avatars are drawn directly on the bitmap screen. This is why avatars have a limited color palette.

*The only sprites on the screen are the cursor and the "quip" point that hangs down from text balloons.

*The screen is split between a text mode screen and a multi-color bitmap (160x200) screen. The text mode is used up top and the graphics window below uses the bitmap mode. Habitat uses the bitmap screen for its background. A lot of C64 games used "redefined" / custom character sets to design their backgrounds from "character tiles". The later SCUMM system used in Maniac Mansion and Zak McKracken uses custom characters instead of a bitmap screen.

*The player game disk fits on a single 1541 double sided disk. (Disk has to be manually flipped over to access the other side)