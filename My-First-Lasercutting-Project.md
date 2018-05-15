<img align="right" src="https://i.imgur.com/bwWCPvPm.jpg">This simple project will help you to create a lasercut tag in Inkscape and cut it out in RDWorks using a 3mm thick piece of MDF.

### Build Your Thing In Inkscape

**Make the Text**
1. Select the type tool and type out your name in a 40pt font.
2. Select the text and choose: Object > Object to Path
3. Set the stroke of the text blue and to .01mm, remove the fill.

**Make the Box**
1. Select the rectangle tool and draw a box around your text, leaving about a 20mm margin.
2. Press F4 to bring up the rectangle tool options.
3. Enter in a RY of 4mm. This will round your rectangle's corners.
4. Set the stroke of the box red and to .01mm, remove the fill.
5. Select rectangle and choose: Path > Object to Path

**Make the Tag Hole**
1. Select the circle tool.
2. Hold down CTRL+ALT and draw a perfect circle.
3. Click the lock button, and change the size of your circle to 4mm
4. Move your circle to an end of your tag. You may wish to adjust the size of the rectangle to allow for room.
5. Set the stroke of the circle to red and .01mm, remove the fill.

**Save Your Art for RDWorks**
1. File > Save As > .DXF
2. A dialog box will pop up. Do this:

     * Uncheck "use ROBO-Master type of spline output."
     * Uncheck "use LWPOLYLINE type of line output."
     * For "Base unit" select "mm" if you set up your document for millimeters.  If you used a different unit of measurement, select that here.
     * Leave "Character Encoding" on the default, which should be "Latin 1."
     * Also leave "Layer export selection" set to "Visible only" which means the export will contain only what you currently see in Inkscape, so hidden layers won't be exported.
     * Leave "Layer match name" blank.


**WHY?**
* Most lasercutter setups use .01mm as the "standard" size for width. While this isn't always EXACTLY true, it's a good starting point; you can adjust your art as you see fit.
* Most lasercutter programs use colors to differentiate between commands items are given. E.G., Blue = an engraved area, Red = an area to be cut out
* RDWorks can import .DXF and .AI files. Inkscape can export .DXF files, not .AI files. Do the math.
* BONUS FACT! .DXF = Drawing Exchange Format and is a file format used by plotters etc. Some users report derpiness when going from Inkscape to DXF to RDWorks, so always check yourself before you wreck yourself.

### **Import Into RDWorks and Set Settings**

1. File > Import
2. "HEY MY FILE DOESN'T LOOK RIGHT!"
3. Adjust settings. For this project: 
     * Everything in the BLUE layer will be engraved.
     * Everything in the RED layer will be cut. 
4. BLUE Layer settings:
     * SCAN, 50 power, speed 150. "Scan" means the laser isn't trying to cut through, it's going over the surface of an item, firing off at possibly different intensities.
5. RED Layer settings:
     * CUT, 85 power, speed 15. "Cut: means the laser is traveling along a single path. You don't have to necessarily be trying to cut through a material, but can also outline text, or create perforations.
6. Move your art to economize material and space.
     1. Select ALL of your art.
     2. Click "Transform"
     3. Type in 685 for H and 487 for W.
     4. Make sure "Relative Position" is unchecked, and check the bottom left box.
     5. Click "Apply": This moves your art to the bottom corner of the lasercutter position so you can not cut through the middle of your material like a dingus.

### OMG CAN I PLEASE BURNINATE SOMETHING ALREADY
1. Save your file first, you've done a lot of work!
2. No seriously save your file. 
3. Eyeball the cutter:
   * Are there any signs or notices? (This includes Slack channels!)
   * Is there excess material on the bed or in the cutter?
   * Does everything look **_clean_** and plugged in?
3. Get your material and put it in the lasercutter, aligning it with the bottom left-hand corner.
4. Main Screen Turn On: Power up the machine and wait for it to go through it's bootup. If it makes any super-loud noises, or otherwise seems in a bad way, turn it off and contact Leadership ASAP.
5. Use the little arrows to move the laser head over your material.
6. Use the little white box to focus the laser: it should slide between your material and the head firmly, with no wiggle room.
7. Back at your computer: Click "Download" to download your file to Trogdor. Wait for Success!
8. Back at the cutter: Press FRAME. This ensures your design is where it should be, and won't go off the edge of your material. If it's not, go back a few steps and see what's up.
9. Shut the lid.
10. Press START.
11. _**MONITOR. YOUR. CUT.**_
12. _Seriously, monitor it. You go out for some food and leave that machine running for an hour? You will quickly find yourself without membership at the Lab._

### DING FRIES R DONE!

If everything went well, the machine will beep a few times and the laser head will move off to the side. Open the lid and inspect your cut. It should fall out of place and boom! Your first project is done.

A few tips:
* Take. Notes. You can only have one file open in RDWorks at a time, making it difficult to compare settings. Make notes as to what settings work right for you on your materials.
* Utilize the Parameter Library: Did you find your perfect setting for cutting out hoodygooders? Save the settings in the Parameter Library in RDWorks for later. It's super-handy.
* Test test test. Don't fire up that giant project without testing settings first. The laser doesn't need to run for 3 hours for you to discover you hate the settings you chose. Test small first.
* When in doubt, ask. #print_cut_engrave exists for a reason in Slack. To HELP YOU! Join it, and ask away. Your fellow members love to help.