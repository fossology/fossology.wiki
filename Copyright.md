This agent find statements within code that could indicate ownership of the copyright. This obviously includes a standard copyright statement, but can also include statements beginning with "written by" or "maintained by." This agent also finds emails and urls embedding in source code, since these can also indicate the ownership of the code.

## Inner Workings

The copyright agent uses to two dictionaries to determine if a sentence is, or is not a copyright statement. The first dictionary is a list of trigger words and should be very small. The second is a list of words that will be used to validate a statement found using the first dictionary. The second dictionary used by the copyright agent is much larger than the first and mostly contains names. The idea behind this is to find a statement like "copyright (c) 2010 hewlett-packard development company, l.p." by finding the work "copyright" and matching it with one of the other words in the sentence, in this case the agent would match it with "2010" since years are an excellent method for identifying copyrights.

The entirety of the first dictionary used currently by the copyright agent:

```
copyright (c) written modified patched maintained contributed &copy; &#169; &#xa9; author
```

A section of the second dictionary used by the copyright agent:

... hartzel haruko harv harvard harvey harville harvison harwell harwerth harwilll harwood hasan ...

## Command Line

Copyright can be run from the command line:

```
./copyright -c file1.c -c file2.c 
```

The output is formated like this:

```
file1.c :: [start_byte:end_byte:statement] 'text of statement' [start_byte:end_byte:url] 'text of url' file2.c :: [start_byte:end_byte:url] 'text of url' [start_byte:end_byte:email] 'text of email'
```

## Copyright doesn't find a specific copyright?

If the copyright agent isn't finding a copyright that you know is present in a file, there are a couple simple changes that can be made to the dictionaries to cause it to find your copyright.

**Change copyright.dic**

This is the best choice if the copyright agent is missing an entire class of copyrights. If there is some word that whenever it is seen, the agent should look for a name match nearby then simply add it to this file. Run a "make install" on the directory and restart the scheduler. Then run the copyright agent on the files again. See [Useful SQL ](http://www.fossology.org/projects/fossology/wiki/UsefulSQL_)for a method to delete the results for a particular upload.

**Change names.dic**

This is the best choice when there is a specific person that you are looking for. If you know that a piece of code has an author, but the copyright agent is unable to find any statements relating them, add that name to the names.dic file. As with changes to the copyright.dic file, simply run a "make install" and restart the scheduler. Then run the copyright agent on the files again. See [Useful SQL ](http://www.fossology.org/projects/fossology/wiki/UsefulSQL_)for a method to delete the results for a particular upload.