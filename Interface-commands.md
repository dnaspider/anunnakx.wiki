<img width="450" height="274" alt="image" src="https://github.com/user-attachments/assets/6a0b2031-0b55-4e25-8e98-7ed8d557e605" />

<br>
<br>
<kbd>?+ESC</kbd>ㅤㅤㅤHelp
<br>
<br>Display commands and other info about the program.


<hr>
<kbd>X+ESC</kbd>ㅤㅤㅤExit
<hr>


<kbd>H+ESC</kbd>ㅤㅤㅤToggle visibility
<hr>


<kbd>P+ESC</kbd>ㅤㅤㅤPrint <strong>&lt;xy:></strong>
<br>
<br>Click inside of your code editor (db.txt - Visual Studio Code), hover over where you want the mouse arrow to teleport to, then press <kbd>P+ESC</kbd> and the program will print out the coordinates.
<br>
<br>Example line in db.txt: <br>
<code>in &lt;xy~:882 839></code>
<br>
<br>
<kbd>LCTRL+S</kbd> inside of <strong>db.txt - Visual Studio Code</strong> to save (updates the db.txt in the background) then after pressing <kbd>I</kbd> <kbd>N</kbd> <kbd>F2</kbd>, it will teleport the mouse pointer to the coordinates. Can also use <kbd>RCTRL</kbd> instead of <kbd>F2</kbd> to run this code. If you want to use a different <kbd>F Key</kbd> instead of <kbd>F2</kbd>, inside of the settings file (c:/anu/se.txt), use <kbd>LCTRL+S</kbd> to save this on one of the lines: <strong>Kb_Key_F4: ></strong>. To see all settings, run this code: <code>in &lt;se></code>
<hr>


<kbd>A+ESC</kbd>ㅤㅤㅤPrint <strong>&lt;ifapp~:></strong>
<br>
<br>Click on an app window then click back into the editor and press <kbd>A+ESC</kbd> and the program will print out that apps title. Use this code to check if the app is open and if it is to bring it to the front.
<br>
<br>
Example:<br>
<code>in &lt;ifapp~:anunnaki>&lt;:true\n></code>
<br>
<br>
There are many options you can add. For instance, to make it loop until the window title is true, put a <code>,</code> before the closing bracket. To show feedback on every iteration, add a <code>'</code> before the title name. Or extend like this <code>'loop'</code>. To make it check for the title 3 times every 1000 milliseconds: <code>&lt;ifapp~: 'anunnaki, 3, 1000>&lt;:true\n></code>. Even if it's true and you want that last 1000ms as a pause before proceeding to the <code>&lt;:true\n></code> (console print), add a <code>'</code> before the closing bracket of the ifapp. This is needed sometimes or you can put a manual millisecond in between the two using <code>&lt;,1000></code>. There's more. Look: <code>&lt;ifapp~: anunnaki, 3, 1000, t: f:></code>. You can make it run a <code>&lt;t:></code> or <code>&lt;f:></code> line depending if it's true or false. You can make it connect back to the original line by adding a <code>&lt;</code> to the beginning of <code>t:</code> or <code>f:</code>. Or, if it's true and you just want it to continue, use a stand alone <code>&lt;</code> in the true slot. Use a stand alone <code>,</code> in the false slot for retry. So pretty much the syntax looks like this: <br><code>&lt;ifapp~:'msg'title|title,1,1000,t: f:'></code>
<br>
<br>Example of how to use it:
<pre>
&lt;wr:>&lt;win>r&lt;win~>&lt;ifapp~:run,6,9>
<br>
d
dd &lt;ifapp~:● db.txt - Visual Studio Code | db.txt - Visual Studio Code,1,1,&lt; odb:>
&lt;odb:>&lt;wr:>c:\anu\db.txt&lt;enter>
<br>
s
ss &lt;ifapp~:● se.txt - Visual Studio Code | se.txt - Visual Studio Code,1,1,&lt; ose:>
&lt;ose:>&lt;wr:>c:\anu\se.txt&lt;enter></pre>
<br>
Notice, this example is using the fall through option where <code>D</code> <code>RCTRL</code> or <code>D</code> <code>D</code> <code>RCTRL</code> are setup to run the same code.
<br>
<br>
There's a way to compress this using the setting <strong>ReplacerDb</strong>. To enable it, save this setting: <code>ReplacerDb c:/anu/db.txt</code>. That tells it it's storing the replacer stuff in db.txt. ReplacerDb example:
<br><br>
<pre>
&lt;wr:>&lt;win>r&lt;win~>&lt;ifapp~:run,6,9>
<br>
vs:.txt - Visual Studio Code 
<br>
d
dd &lt;ifapp~:● db{vs:}| db{vs:},1,1,&lt; odb:>
&lt;odb:>&lt;wr:>c:\anu\db.txt&lt;enter>
<br>
s
ss &lt;ifapp~:● se{vs:} | se{vs:},1,1,&lt; ose:>
&lt;ose:>&lt;wr:>c:\anu\se.txt&lt;enter></pre>

<hr>
<kbd>R+ESC</kbd>ㅤㅤㅤPrint <strong>&lt;ifrgb:></strong>
<br>
<br>
(Similar syntax as ifapp) Check to see if the pixel the mouse arrow is pointing to matches the values. You might have to set something up first to use this. Or maybe not. Right click on your desktop and click display then click on the monitor you're using. If the scale and layout is 100%, you're good. If it's not and it's set to 150% or a different value, add <strong>RgbScaleLayout</strong> and the value in decimal form to a line in se.txt and press <kbd>LCTRL+S</kbd>. For instance. 150% = 1.5, 125% = 1.25. Example: <code>RgbScaleLayout 1.25</code>
<hr>


<kbd>G+ESC</kbd>ㅤㅤㅤRGBXY to clipboard (cb) in 3 sec.
<br>
<br>Set mouse pointer over target, press G+ESC, then move it away
<hr>


<kbd>L+ESC</kbd>ㅤㅤㅤToggle [se.txt RSHIFT+LSHIFT_Only]