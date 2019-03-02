1. Check to make sure the file is a bitmap file.
1.a. Do other kinds of files throw an error?
1.b. Does a 24-bit file throw an error?
2. Greyscale test, read in the new file to check new file
2a. Are index 0-2 the same. 
3. Blue test, read in the new file to check the new file
3a. Are all index 0 = 255?
4. Acid test, read in the new file to check the new file
4a. Are indexes different?
5. Invert test, read in the new file to check the new file
5a. At 0 index of the array, do the indexes all equal 255?
