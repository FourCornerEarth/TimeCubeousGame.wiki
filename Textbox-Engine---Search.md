## TextBox Engine, original creator: nacho101 (Caleb Padron)

### Edits:

- Commented code
- Edits to get and set, more to come
- Switch from pointer-based information to fetching via a specific tag.

### Tag-based search:

On the merged text file, the best way to find text information is by tagging it. The tag works as such

[SE:(variable)]

That should be placed at the start of each line that you want to be search-able. It can simply be the NPC name and a number, for easy remembrance. Example:

[SE:Narrator1]

On the code itself, when calling the textbox, to call the 'search' is done as the previous code, similar to it, worked before (textbox_loadbox). The script is called __textbox_loadbysearch__

It can be called in the following way: textbox_loadbysearch(searchtagname, filename)

the searchtag name is only the variable itself. From the previous example, it's Narrator1

