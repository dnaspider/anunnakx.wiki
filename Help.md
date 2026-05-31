<pre>?+ESC           Help
X+ESC           Exit
H+ESC           Toggle visibility
P+ESC           &lt;xy:>
A+ESC           &lt;ifapp~:>
R+ESC           &lt;ifrgb:>
L+ESC           Toggle se.txt [RSHIFT+LSHIFT_Only]
G+ESC           RGBXY to clipboard (cb) in 3 sec.
Set mouse pointer over target, press G+ESC, then move it away

Input Output Syntax (c:\anu\db.txt)
i:o
i o             Use space or - for auto backspace input
i-o
i>o             Use > for remember input for [RepeatKey]

i\>             Use this format to ignore tabs and newlines
        o
\

&lt;i:>o           Link. Use : or -
i &lt;i:>

i               Fallthrough
ii o

Use RCTRL, F2, PAUSE, RSHIFT+LSHIFT, or COMMA+ESC after input to run (or to toggle &lt; if no input)

Repeat
Use SCROLL [RepeatKey 70], RCTRL+LCTRL, or EQUAL+ESC

Clear input
Hold RSHIFT, Press LSHIFT three times

Use &lt;anu> to run its output when program starts

&lt;'''            0 db underneath

Output section:

Settings
&lt;se>            Reload and show
&lt;se:>           Load other (&lt;se:c:\anu\se1.txt>)
&lt;SE>            Reload
&lt;SE:>           Soft load

Database
&lt;db>            Show
&lt;db:>           Load too. Use se.txt [Database] for fresh db
&lt;DB>            Reload

Mouse controls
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
in &lt;xy: 0 0>&lt;lc 2>

Window controls
&lt;ifapp:>        If app is open; continue
&lt;ifapp~:>       Use ~ to move app to foreground
&lt;ifApp:>        Use A to check if app window is in focus

Full syntax
&lt;ifapp~: 'title | Title, *, ms n, t: f:'>

Use ' before the closing > for final ms delay (optional)

Stop if false
&lt;ifapp~: title>

Loop. Check every 160ms
&lt;ifapp~: title,>

Loop feedback message. Use ' (prepend to title)
&lt;ifapp~: '?'t,> (extended)

Check 3 times. 3000ms delay
&lt;ifapp~: 't, 3, 3000>

Loop infinitely
&lt;ifapp~: 't, 1, 1000,>

Link to &lt;f:> if false
&lt;ifapp~: t, 1, 1, f:>
&lt;f:>&lt;'F>

Link to &lt;t:> if true (true false slot)
&lt;ifapp~: t, 1, 1, t: f:>
&lt;t:>&lt;'T>
&lt;f:>&lt;'F>

Link and continue. Use &lt;
&lt;ifapp~: t, 1, 1, &lt;t: &lt;f:>&lt;'1>

Options for true false slot. Use &lt;db> algos or
&lt;               Continue
,               Retry (false slot)
!               Link to output below
^               Above

Print to Terminal
&lt;:x\n>          Custom message
&lt;'x>            Auto newline
&lt;' x>           No print. Use SPACE
&lt;''x>0          Use '' to dead line to the right

Print options
\1              Color (1-9). Or use \012\ \R \G \B \W \00\
\n              Newline
\t              Tab
\T              Time
\g              >
\c              Cb
\i              Input
\+              Counter
\'              Ignore
\,              Use before and after codes for time elapsed (ms)
\*              Block input until finished
\0C\            Toggle slash commands. Newline only

Keyboard controls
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
&lt;pause>
&lt;ins>
&lt;pu>
&lt;pd>
&lt;ps>
&lt;f12>
&lt;win 1>         Multi press
in &lt;shift>&lt;left 3>&lt;shift->&lt;ctrl>x&lt;ctrl->

Sleep
&lt;,>             160 milliseconds
&lt;,1000>         1000 ms
&lt;,10000 40>     Make it escapable (Hold ESC; F12 pause/resume)

Output speed
&lt;speed: 160>

Message box
&lt;yesno: Title\ here Continue\n?>

Replace cb
&lt;replace: (\r\n) x$1>

&lt;upper>         Uppercase cb
&lt;lower>

&lt;Audio: c:\anu\fx.wav>
&lt;audio: play c:\anu\fx.mp3>

Set se.txt [RgbScaleLayout] to match Display settings > Scale & layout. [1.00] is 100%
&lt;ifrgb:>        Continue running if rgbxy is true (x y optional or use . for current location)
&lt;ifrgb~:>       Use ~ to move mouse pointer to x y if r g b x y is true

Syntax          Use either & or | (optional)
&lt;ifrgb~: 'r g b x y & r g b x y, *, ms n, t: f:'>

&lt;ifcb:>         Options:
&lt;ifcb!=:>       == != &lt; &lt;= g g= (logical)
&lt;ifcbf:>        Regex find
&lt;ifcbF:>        Find
&lt;ifcbS:>        Starts with
&lt;ifcbE:>        Ends with
&lt;ifcblen:>      Length

&lt;ifxy:>         Same logical options

Counter
&lt;+>             Out
&lt;+:1>           Adjust counter with math. Use + - * / %
&lt;+: 1>          Use space for cb counter
&lt;if+:>          Stop if counters value is true. Same logical options
&lt;if+:1 x:>      Link to &lt;x:> if counters value equals 1. Use space followed by the link

Manual controls
&lt;!:>            Set input; return
&lt;!!:>           Set repeat
&lt;!!!:>          Detach run

&lt;app>           To cb
&lt;xy>            Out
&lt;rgb>
&lt;time>
&lt;time:>

&lt;cb>            Paste
&lt;cb:>           Set
&lt;cb+:>          Append
&lt;cb-:>          Prepend
&lt;cl>            Length

&lt;db> algos. Use : or -
&lt;in:>           Scan db from top to bottom
&lt;!in:>          Strat scan at next line for &lt;in:> (full circle). Use !
&lt;^in:>          Upwards scan. Use ^
&lt;!#!>           Get output from &lt;db> line #. Use . for current
&lt;!#!in:>        With sanity check
&lt;!>             Get output from line below
&lt;^>             Above

Misc.
\\\\g           Inside &lt;ifapp:>... for >
Other           \g \, \| \&

CTRL+S inside
[EditorDb]      Rebuild [Database]
[EditorSe]      Push new settings

[Debug 2]       Assume

Set se.txt [ReplacerDb c:\anu\db.txt] for replacer ability
in {x:}
x:out

VS Code:        "[plaintext]": { "editor.insertSpaces": false, "editor.detectIndentation": false
</pre>