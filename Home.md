Welcome to the PP4 wiki!

I’m new to GitHub and in the process of learning how all this stuff works.  Please bear with me.

I will attempt to describe my intended flow for PP4 here.

First, initial data parameters such as window size, location, and scale need to be retrieved.  These will be used to filter out drawing commands that draw things outside of the view.  Ideally, the program should be able to retrieve a datum from the script and draw it immediately, preventing the program from taking up too much memory.  The program will have to make decisions about which file to write the datum to.  After all the objects have been read in and written out, the program should apply details about the drawing to all the files, such as star colors and magnitude scaling.  Then, the program calls LaTeX on each of the files.