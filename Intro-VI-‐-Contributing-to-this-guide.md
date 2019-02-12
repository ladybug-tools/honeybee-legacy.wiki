For those of you who would like to contribute to this project, let this page serve as a home for sharing markdown tips, work-arounds, points of hygiene, and other important notes.

- The Single Zone Model serves as a formatting guide. The most important point to mention here is that all steps should be clearly numbered by section number followed by a decimal point followed by step number, as in **iii.05** to refer to introduction III, step 5. This will make it easy to refer to the guide on the forums when people need help. 

- When creating example grasshopper files:
1.  Create clearly labeled groups that correspond to the sections of the guide. This will prevent confusion and makes it easy for readers of the guide to follow-along.
2. Provide at least one overview image of the entire script, with the distinct groups clearly visible.

- To upload images in markdown, simply create a new issue on the wiki and drag-and-drop an image file into the issue comment section. Try this link: https://github.com/mostaphaRoudsari/honeybee/issues/new

- To create a new page in the table of contents which includes a hyphen, it is necessary to use the unicode character '‐' instead of a standard hyphen. This is necessary because Gollum uses dashes in filenames on the filesystem to represent spaces (you should see 'a-b-c-d-e-f.md' on yours), so it assumes that dashes are really spaces. I worked around this using the unicode character ‐ (Hyphen or U+2010) as opposed to the - (Hyphen-Minus or U+002D). The solution is to simply copy paste this character: ‐

- When working on a page or section which is unfinished, simply exclude it from the Table of Contents. It will show up in the 'pages' section above the table of contents, which makes it publicly accessible for other editors to pick up where you left off, but only those who are actively looking for the page will come across it.

- On pages which are currently under development, here is a method for creating an exclamation icon. Use this to indicate that there is a problem with this area of the guide, and provide notes about your doubt in **bold**. 
\<img src="https://user-images.githubusercontent.com/44324576/49518217-67839d00-f89e-11e8-9b63-e16b5618a9af.png" width="50" height="50" />
 <img src="https://user-images.githubusercontent.com/44324576/49518217-67839d00-f89e-11e8-9b63-e16b5618a9af.png" width="50" height="50" />

### Creating Drawings Directly from Rhino
All the images in this guide have been screen-printed directly from Rhino 6. Here are notes on creating the drawings themselves:
- Use the 'arctic' preview setting 
- Type 'LinetypeDisplay' into Rhino's command line and turn it on. 
- Type 'SetLineTypeScale' into Rhino's command line and enter 250. 
- You should now be able to edit line types and scales under Rhino Layers. 
- I have been exporting images at 1000x600 pixels to keep files small.
- 'Dot' can be helpful for labeling in Rhino.
- Type 'Options' in Rhino command line, scroll to 'Display Modes' on the bottom, create a new one, and change the following inputs:
 - Change the Background color to white.
 - Under 'Objects' go to 'Curves' and set the diameter to 1 pixel. 