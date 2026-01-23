<pre>se.txt [RepeatKey: 69] (This is set to the PAUSE_BREAK key).
This is the default setting for repeat (v1.0.0.5).
Note: When using PAUSE key for repeat, and using the (console log) &lt;:test> &lt;'test> or &lt;&lt;:test> option, it 
won't work unless you put something like &lt;esc> before the &lt;:test> because it pauses/break's
it from outputting to the console. Just the nature of the key.
Workaround: Set it to [RepeatKey: 70] (Scroll) or to a different key and won't have to put the &lt;esc>.
To get a keys scan code (69), set se.txt [Debug: 1] and press a key.
</pre>
<pre>se.txt [CtrlKey: 29 2]
The first slot is set to the scan code for RCTRL and can only be set to 29 or 0 (v1.0.0.5).
If set to 0, it will disable CtrlKey, RCTRL+LCTRL, and RSHIFT+RCTRL.
The second slot is set to 2 and is a limiter. Most likely you won't have to adjust this.
</pre>
<pre>When using &lt;db> algos &lt;!#!> (get output from line #) or &lt;!#!in:> (with sanity check),
run &lt;db> to print the database to the terminal and get the line # from there
because pressing CTRL+S (db.txt update) will compress multi-line io's to one line
(blank lines in the editor won't be added as well as lines that start with a space).
</pre>
<pre>Easter egg:
Use &lt;dna:> to change the title of the program. 
To make it change when the program starts, add this to db.txt:
&lt;anu>&lt;dna:new title here>
</pre>