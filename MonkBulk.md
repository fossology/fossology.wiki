# The Monk bulk scan is a way to conclude licenses based on text snippets contained in a file

The license events are made if the entered text is matched to 100% (Some tokens like # // /* ... do not need to be matched). 
From these events a decision is made if it can be made without conflicts or the 'ignoreConflicts' option is checked.

A typical use case would be to remove a license finding hint like 'See file' and to replace it with the correct license.
The text used for that can just be copied out of the file into the bulk search box. 
If you wish to remove comments you can do it manually, as Monk does ignore them anyway.

