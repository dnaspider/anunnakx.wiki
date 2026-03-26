<pre>
       /    \
  __ // \  / \\ __
 / / \\  \/  // \ \
/ /   ANUNNAKi   \ \
\ \   // .8 \\   / /
 \_\ //  /\  \\ /_/
     \\ /  \ //
       \    /

Anunnaki Keyboard

?+ESC           Help
X+ESC           Exit
H+ESC           Toggle visibility
P+ESC           &lt;xy:>
A+ESC           &lt;ifapp~:>
R+ESC           &lt;ifrgb:>
L+ESC           Toggle [se.txt RSHIFT+LSHIFT_Only]
G+ESC           RGBXY to clipboard (cb) in 3 sec.
Set mouse pointer over target, press G+ESC, then move it away

Input Output Syntax (c:\anu\db.txt)
i:o
i o             Use space or - for auto backspace input
i-o
i>o             Use > for remember input for [RepeatKey]

i\>o            Use this format to ignore tabs and new lines
\

&lt;i:>o           Link
i &lt;i:>

i               Fallthrough
ii o

Use RCTRL, F2, PAUSE, RSHIFT+LSHIFT, or COMMA+ESC after input to run

Repeat:
Use SCROLL [RepeatKey 70], RCTRL+LCTRL, or EQUAL+ESC

Clear input:
Hold RSHIFT, Press LSHIFT three times

Settings
&lt;se>            Reload and show
&lt;se:>           Load other (&lt;se:c:\anu\se1.txt>)
&lt;SE>            Reload
&lt;SE:>           Soft load

Database
&lt;db>            Show
&lt;db:>           Load too. Use se.txt [Database] for fresh db
&lt;DB>            Reload

Mouse event
&lt;~>             Set current position
&lt;xy:>           Move to
&lt;xy~:>          Auto set
&lt;~~>            Return
&lt;lc>            LEFT CLICK
&lt;rc>            RIGHT
&lt;mc>            MIDDLE
&lt;lh>            HOLD
&lt;rh>
&lt;mh>
&lt;lr>            RELEASE
&lt;rr>
&lt;mr>
&lt;sl>            SCROLL LEFT
&lt;su>            UP
&lt;sr>            RIGHT
&lt;sd>            DOWN
&lt;test:>&lt;xy: 0 0>&lt;lc 2>

Window controls:
&lt;ifapp:>        If app is open
&lt;ifapp~:>       Use ~ to move app to foreground
&lt;ifApp:>        Use A to check if app window is in focus

Syntax
&lt;ifapp~: 'title | Title, *, ms n, t: f:'>

Stop if false
&lt;ifapp~: title>

Loop. Check every 160ms
&lt;ifapp~: title,>

Check 3 times. 3000ms delay
&lt;ifapp~: t, 3, 3000>

Loop infinitely
&lt;ifapp~: t, 1, 1000,> or
&lt;ifapp~: t, 1, 1000, :> or - instead of :

Link to false if false
&lt;ifapp~: t, 1, 1, f:>
&lt;f:>&lt;'F>

Open true false link slots with SPACE
&lt;ifapp~: t, 1, 1, t: f:>
&lt;t:>&lt;'T>
&lt;f:>&lt;'F>

Continue if true or false. Use &lt;
&lt;ifapp~:t,1,1,&lt; &lt;>

Loop feedback message. Use '
&lt;ifapp~:'?'t,1,1,&lt;t: &lt;f:> (extended)

Link and continue. Use &lt;
&lt;ifapp~:t, 1, 1, &lt;t: &lt;f:>&lt;'1>

Use , in false slot for retry
&lt;ifapp~:'t,1,1,&lt;t: ,>&lt;:1>

Use ' before the closing > for final ms delay (optional)

Example:
in &lt;out:>
&lt;out:>&lt;ifapp~: '\R?\7'db.txt, 1, 1000, &lt;t: f:'>&lt;'true>
&lt;t:>&lt;'\Gtrue\W>
&lt;f:>&lt;'\Rfalse\W>

Print to Terminal:
&lt;:x\n>  Custom message
&lt;'x>    Auto newline
&lt;' x>   No print. Use SPACE
&lt;'>     Print input

Options:
\1-9    Color (or use \012\, \R, \G, \B, \W)
\n      Newline
\t      Tab
\T      Time
\g      >
\c      Cb
\0C\    Toggle

&lt;''x>0          Use '' to dead line to the right
&lt;'''            0 db underneath

Use &lt;anu> to run on start
&lt;anu>&lt;'\T>

Keyboard
&lt;ctrl>          Hold key
&lt;shift>
&lt;alt>
&lt;win>
&lt;ctrl->         Release key
&lt;shift->
&lt;alt->
&lt;win->
&lt;up>            Press key
&lt;right>
&lt;down>
&lt;left>
&lt;delete>
&lt;esc>
&lt;bs>
&lt;home>
&lt;end>
&lt;space>
&lt;tab>
&lt;enter>
&lt;pause>
&lt;caps>
&lt;menu>
&lt;win 1>         Multi press

in &lt;shift>&lt;left 3>&lt;shift->&lt;ctrl>x&lt;ctrl->

Sleep
&lt;,>             160 milliseconds
&lt;,1000>         1000 ms
&lt;,10000 40>     Make it escapable (Hold ESC; F12 pause/resume)

Output speed
&lt;speed:160>

Message box. Options: \SPACE \g \n
&lt;yesno: title continue?>

Replace cb
&lt;replace:(\r\n) x$1>

&lt;upper>         Uppercase cb
&lt;lower>

Set se.txt [ReplacerDb c:\anu\db.txt] for replacer ability
te {x:}
x:1

Audio:
&lt;Audio: c:\anu\fx.wav>
&lt;audio: play c:\anu\fx.mp3>

Set se.txt [RgbScaleLayout] to match Display settings > Scale & layout. [1.00] is 100%
&lt;ifrgb:>        Continue running if rgbxy is true
&lt;ifrgb~:>       Use ~ to move mouse pointer to x y if r g b x y is true

Syntax          Use either & or | (optional)
&lt;ifrgb~: 'r g b x y & r g b x y, *, ms n, t: f:'>

&lt;ifcb:>         Options:
&lt;ifcble:>       == != &lt; &lt;= g g= (logical)
&lt;ifcbf:>        Regex find
&lt;ifcbF:>        Find
&lt;ifcbS:>        Starts with
&lt;ifcbE:>        Ends with
&lt;ifcblen:>      Length

&lt;ifxy:>         Same logical options

&lt;xy>    Type
&lt;rgb>
&lt;app>   Cb
&lt;cb>    Paste
&lt;cb:>   Set

Manual controls:
&lt;!:>    Set input; return
&lt;!!:>   Set repeat
&lt;!!!:>  Detach run

&lt;db> algos:
&lt;in:>           Scan db from top to bottom
&lt;!in:>          Strat scan at next line for &lt;in:> (full circle). Use !
&lt;^in:>          Upwards scan. Use ^
&lt;!#!>           Get output from line #
&lt;!#!in:>        With sanity check

Misc.
Use \\\\g for > in &lt;ifapp:>. Everywhere else \g
Other: \, \| \&

CTRL+S inside
[EditorDb] to rebuild [Database]
[EditorSe] push new settings

[Debug 2] Assume

External:
Use legacy terminal: WIN + "Terminal settings" > Windows Console Host
VS Code: "[plaintext]": { "editor.insertSpaces": false,
</pre>