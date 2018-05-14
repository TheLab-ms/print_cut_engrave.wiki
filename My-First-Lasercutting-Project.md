This simple project will help you to create a lasercut tag in Inkscape and cut it out in RDWorks using a 3mm thick piece of MDF.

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
1. File > Save As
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

### **Import Into RDWorks**

1. File > Import
2. "HEY MY FILE DOESN'T LOOK RIGHT!"
3. Adjust settings. For this project: 
     * Everything in the BLUE layer will be engraved.
     * Everything in the RED layer will be cut. 
4. BLUE Layer settings:
     * SCAN, 50 power, speed 150. "Scan" means the laser isn't trying to cut through, it's going over the surface of an item, firing off at possibly different intensities.
5. RED Layer settings:
     * CUT, 85 power, speed 15. "Cut: means the laser is traveling along a single path. You don't have to necessarily be trying to cut through a material, but can also outline text, or create perforations.

