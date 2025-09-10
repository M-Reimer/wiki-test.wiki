
    <div id="headerblock">
      <span id="headertextleft">PrefBar</span><span id="headertextright">&nbsp;Help
        <span id="headerlineleft">&nbsp;</span>
        <span id="headerlineright">&nbsp;</span>
      </span>
    </div>

    <div id="buttons">
      <a href="index.html">Introduction</a>
      <span>Using the PrefBar</span>
      <a href="newstuff.html">What's New?</a>
      <a href="buttons.html">Button List</a>
      <a href="faq.html">PrefBar FAQ</a>
      <a href="credits.html">Credits</a>
      <a href="feedback.html">Help/Feedback</a>
    </div>

    <div id="content">
      <h1>Using the PrefBar</h1>
      <p>
        This is the PrefBar User's Guide. Everything you need to know about using the PrefBar is right here in this file. Well, maybe not <i>everything</i>, but pretty darn close.
      </p>
      <p>
        <a href="#showing">Showing the PrefBar toolbar</a><br/>
        <a href="#moving">Moving PrefBar buttons to other toolbars</a><br/>
        <a href="#menu">Showing PrefBar contents as menu button</a><br/>
        <a href="#customizing">Customizing the PrefBar</a><br/>
        <a style="margin-left: 2em;" href="#noeditbuttons">Why you shouldn't edit most of the built in buttons</a><br/>
        <a style="margin-left: 2em;" href="#editbuttons">Built in buttons you may edit</a><br/>
        <a href="#importexport">Importing/Exporting Items</a><br/>
        <a href="#preferences">Hidden preferences</a><br/>
      </p>

      <hr/>

      <h2 id="showing">Showing the PrefBar toolbar</h2>
      <p>
        To show the PrefBar toolbar, either enable it via the &quot;View-&gt;Show/Hide&quot; menu (or the &quot;View-&gt;Toolbars&quot; menu in Firefox), or by pressing the F8 key. If the second method doesn't work, try the first.
      </p>

      <h2 id="moving">Moving PrefBar buttons to other toolbars</h2>
      <p>
        PrefBar starts up as a new toolbar, which may be toggled by any hotkey, you define for it, but this doesn't mean, that you have to keep the buttons on their own toolbar. Starting with PrefBar 5.0, PrefBar is a so called &quot;customizable toolbar&quot;. This means, that you may either place foreign buttons to the PrefBar toolbar (and toggle them together with the other PrefBar items using your defined hotkey!) or place the PrefBar button group to any toolbar, you want. If you moved the PrefBar stuff from their own toolbar, you may just hide it to save space. To do this, right click on any toolbar, despite PrefBar itself, and choose &quot;Customize...&quot; there. This way, you enter &quot;toolbar customize mode&quot;, where you may drag&amp;drop items around.
      </p>

      <h2 id="menu">Showing PrefBar contents as menu button</h2>
      <p>
        Starting with PrefBar 5.1, you may also place PrefBar's buttons below one single menu button. You find this button, named &quot;PrefBar menu&quot; in the toolbar customize dialog of your browser (see:  <a href="#moving">Moving PrefBar buttons to other toolbars</a> ). After placing this button to anywhere, you like, you may just hide the PrefBar toolbar completely.
      </p>

      <h2 id="customizing">Customizing the PrefBar</h2>
      <p>
        To customize the PrefBar, right click onto PrefBar and choose &quot;Customize PrefBar...&quot; from there. You may also reach this from the main browser configuration in SeaMonkey and via the Addons manager in SeaMonkey and Firefox, but the context menu is the fastest way.
      </p>
      <p>
        The UI for customizing the PrefBar is fairly straight forward. The buttons, currently on the PrefBar, are shown in the right tree, and the available buttons, not on the PrefBar, in the left tree. To add an existing button to the PrefBar, you drag it from the left list to the right list. To remove an item, do it the other way round. You'll also use drag&amp;drop to sort the items in both lists. All additional functions are available via context menu.
      </p>
      <p>
        When editing existing buttons or creating new ones, you may encounter one or more of the following attributes:
      </p>
      <dl>
        <dt>Id</dt>
        <dd>
          Everything has an Id. You need to be sure, that the Id is unique. Use an Id, that tells, what your button does, in one little word. If your Id is not equal and you export the button, to give it to someone, then the person, who gets your button-file, may get problems with existing buttons. This is particularly important, if you like to share your button on the internet.
        </dd>

        <dt>Label</dt>
        <dd>
          This is the label that will appear on the button and in the customization dialog.
        </dd>

        <dt>Onclick</dt>
        <dd>
          For a button, this is the code that is executed when someone clicks the button. The built in buttons have built in functions and therefore have very short onclick values. If you add your own buttons, you can use the multiline code editor to add multiline code with comments.
        </dd>

        <dt>Prefstring</dt>
        <dd>
          This is the name of the preference the widget deals with. These aren't exactly documented anywhere, so the best way to find the prefstring of a new preference you want to add would be to look at the XUL source code for whatever preferences panel sets it normally.
        </dd>

        <dt>fromPref &amp; topPref</dt>
        <dd>
          This applies only the Pref checks. Because there are multiple types of prefs (int, bool, string, etc.) and because some of them take weird values, the PrefBar maps them to the on and off state of the checkboxes using the frompref and topref attributes.
          <br/><br/>
          The frompref attribute is a javascript expression which, when evaluated, will return the state the checkbox is to be set to (i.e. either true or false.) The variable &quot;value&quot; holds the current state of the preference, so common frompref values are &quot;value&quot; and &quot;!value&quot;. (Or &quot;Boolean(value)&quot; and &quot;Boolean(!value)&quot; if value is an int. Remember, the end result must be a bool.) Char prefs usually require weirder topref and frompref values.)
          <br/><br/>
          The topref attribute is the reverse of the frompref attribute. It is used to turn the boolean checkbox state variable into the appropriate pref value. Like frompref, topref must be a javascript expression which evaluates to the correct preference value, which must be of the same type as the preference involved. The &quot;value&quot; variable holds the &quot;true&quot; or &quot;false&quot; state of the checkbox in question. Common topref values are &quot;value&quot;, &quot;!value&quot; and &quot;2*Number(!value)&quot;.
          <br/><br/>
          Once again, the preferences are not very well documented, so the best way to find out what values a certain preference takes is by examining the XUL source code of the UI for that preference. If the preference in question doesn't have a UI, then you're pretty much on your own.
        </dd>

        <dt>Get-function &amp; Set-function</dt>
        <dd>
          This applies only the Buttons, Extchecks and the Extlists. These button types are designed specially for scripts. They don't set preferences, but call the script, if the user clicks the button, sets the checkbox/list or if Mozilla wants to get the current state.
          <br/><br/>
          The Get-function is a javascript expression which is called everytime when the PrefBar needs update. Here PrefBar wants to know what the current state of the item is. You have to set the variable &quot;value&quot; to the current value.
          <br/><br/>
          The Set-function is a javascript expression which is called whenever the user changes the state of your item (selects item in list or checks/unchecks the checkbox). The new state is in the variable &quot;value&quot;.
        </dd>

        <dt>Init-function</dt>
        <dd>
          The Init-function is an optional javascript expression, which may be used to place code, which is required to initialize your button. The code will be called once on startup of the browser and on any PrefBar database change. This means, that the Init-function may get called more than once in one browser session!
        </dd>

        <dt>Framescript</dt>
        <dd>
          The Framescript is, so far, only needed in very few situations and will be documented more in detail as soon as there is more need for it. In short this is the first step to make PrefBar compatible to Mozilla's attempt to run the content in tabs in separate processes. The &quot;Framescript&quot; is meant to run in this &quot;content-process&quot;. There is only one Framescript, so you have to call it using &quot;CallFrameScript&quot; from the other event-functions. The name of the function, who called, is passed to the &quot;Framescript&quot; via the <b>caller</b> variable. The first argument to the &quot;CallFrameScript&quot; function is forwared to the Framescript via a variable named <b>argument</b>. You may use an array or object to pass more than one value. The second argument to &quot;CallFrameScript&quot; may be a callback function which is called as soon as your Framescript is finished. If you write something to the variable <b>reply</b> in your Framescript, then this value is passed to your callback. To make asynchronous stuff like this work in Get-functions, a function called &quot;SetValue&quot; is available, there. If you don't need to modify anything in the value, you may pass &quot;SetValue&quot; directly as second argument to &quot;CallFrameScript&quot;.
        </dd>

        <dt>Label &amp; Value</dt>
        <dd>
          When dealing with menulists, each option has a corresponding value which the preference defined in prefstring will be set to when that option is chosen. If the value for an option is &quot;!RESET!&quot;, then the preference will be resetted to its default setting (like &quot;Reset&quot; in about:config). If both the value and label for a given option are empty, then those items will be ignored if you accept the dialog window.
        </dd>

        <dt>Url</dt>
        <dd>
          For a link, this is the url you will be taken to if you click on the link.
        </dd>

        <dt>Hotkey</dt>
        <dd>
          The field &quot;hotkey&quot; enables you to set a hotkey for this button. If this hotkey is pressed in the browser window, then the function of the button gets called, just as if you had clicked the button with your mouse.
        </dd>
      </dl>

      <h3 id="noeditbuttons">Why you shouldn't edit most of the built in buttons</h3>
      <p>
        Even as you know now how to edit buttons it's not recommended to do so with most properties of the built in buttons without creating a copy of the button before (right click on button in customize window, choose &quot;Copy&quot; and enter a new ID for your button). The reason is simple: As soon as you get a new PrefBar version and update the buttons, PrefBar will immediately update its built in buttons and your changes are lost!
      </p>
      <p>Exceptions to this rule are:</p>
      <ul>
        <li>Things discussed in <a href="#editbuttons">Built in buttons you may edit</a> </li>
        <li>The label property. This one isn't touched by the update process, so <b>feel free to give each button a shorter name or just give it a name you like better</b></li>
        <li>Of course everything that isn't built in such as self-created buttons or imported buttons</li>
      </ul>
      <p>
        You may also have a look at the button list to see in detail which buttons you should not edit. If those buttons really have a bug, please tell me. It's the task of the PrefBar team to fix this. You should have no reason to modify the buttons on your own.
      </p>

      <h3 id="editbuttons">Built in buttons you may edit</h3>
      <p>
        There are some buttons that are a special case. As they are not usable without editing some things there are some parts excluded from update. Here I want to inform you how to edit those buttons to make them usable for you.
      </p>

      <dl>
        <dt><a name="editresize" href="buttons.xhtml#resize">Resize</a></dt>
        <dd>
          <p>
            Here you may add your own screen resolutions using the edit button. The format is:
          </p>
          <p>
            <i>$WIDTH</i><b>x</b><i>$HEIGHT</i>
          </p>
          <p>
            If you only want to set the width or the height of the window, you may leave out one of the values. For example, a value &quot;1024x&quot; will only set the width of the window.
          </p>
        </dd>

        <dt><a name="edituseragent" href="buttons.xhtml#useragent">User Agent</a></dt>
        <dd>
          Feel free to add own user agents here. Starting with PrefBar 3.3 there are two ways to do this:
          <dl>
            <dt>Just entering the User Agent string</dt>
            <dd>
              <p>
                As value for your new user agent you may just enter a user agent value of your choice. For example this is the user agent of mozilla 1.7.12 running under Linux:
              </p>
              <p>
                <b>Mozilla/5.0 (X11; U; Linux i686; de-AT; rv:1.7.12) Gecko/20050923</b>
              </p>
            </dd>
            <dt>Using Javascript syntax to specify more than just the agent</dt>
            <dd>
              <p>
                This is a new feature which came with PrefBar 3.3. You may now specify each of the following using Javascript: useragent, appname, appversion and platform. This will allow you to pass even more browser selection scripts.
              </p>
              <p>
                To tell PrefBar you like to use Javascript you have to prefix your value with &quot;js:&quot;. For example this would be the string you enter to spoof Internet Explorer on Windows XP:
              </p>
              <p>
                <b>js:useragent="Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)"; appname="Microsoft Internet Explorer"; appversion="4.0 (compatible; MSIE 6.0; Windows NT 5.1)"; platform="Win32";</b>
              </p>
            </dd>
          </dl>
        </dd>

        <dt><a name="editproxylist" href="buttons.xhtml#proxylist">Proxy Serverlist</a></dt>
        <dd>
          <p>
            A proxy server list won't help you if you wouldn't be allowed to enter your proxies here ;-) Feel free to add some in the following syntax:
          </p>
          <p>
            <b>$SERVER</b>:<b>$PORT</b>
          </p>
          <p>
            Starting with PrefBar 4.2, it's also possible to enter SOCKS proxies into the list, in the following form:
          </p>
          <p>
            socks:<b>$SERVER</b>:<b>$PORT</b>
          </p>
          <p>
            In both cases &quot;$SERVER&quot; is the server name or server IP and &quot;$PORT&quot; is the port number. You may mix FTP/HTTP and SOCKS proxies in your list, if you like.
          </p>
        </dd>

        <dt><a name="editlanglist" href="buttons.xhtml#langlist">Language list</a></dt>
        <dd>
          <p>
            Feel free to add, delete or move language identifiers, here.
          </p>
        </dd>
      </dl>

      <h2 id="importexport">Importing/Exporting Items</h2>
      <p>
        You can use the &quot;Import&quot; and &quot;Export&quot; entries of the context menu of the PrefBar Buttons customization dialog to export buttons to &quot;btn&quot;-files and to import buttons from those files. This makes it possible to easily give buttons to others or to share buttons or button collections on the internet.
      </p>
      <dl>
        <dt>Exporting</dt>
        <dd>
          To export buttons you first have to select the buttons you want to export in one of the lists in the preferences dialog. You can't export buttons from both lists at once! Then right click on the list and choose &quot;Export&quot;. Now you'll be asked where you want to save the &quot;btn&quot;-file to. After clicking on &quot;Save&quot; the file gets created.
        </dd>
        <dt>Importing</dt>
        <dd>
          If you get a &quot;btn&quot;-file you can easily import it by right clicking into one of the two lists and choosing &quot;Import&quot; in this menu. This opens a dialog where you may navigate to your btn file. After clicking on &quot;Open&quot; the file gets imported. You may be asked, if you want to override existing items, if one oft the buttons, you want to import, has the same &quot;Id&quot; as an existing button on PrefBar.
        </dd>
      </dl>

      <h2 id="preferences">Hidden preferences</h2>
      <p>
        There are a few preferences that influence how PrefBar handles some things. Maybe there will be a GUI to edit them, in future, but in the meantime you'll have to use about:config to edit them.
      </p>
      <dl>
        <dt><h3 id="preferences.plugintoggle.mode">extensions.prefbar.plugintoggle.mode</h3></dt>
        <dd>
          This one only works with Firefox 23 and above and allows you the following options for all plugin toggle checkboxes (like the builtin Java and Flash checkbox).
          <dl>
            <dt>0</dt><dd>Toggle between &quot;Never activate&quot; and &quot;Always activate&quot; (default)</dd>
            <dt>1</dt><dd>Toggle between &quot;Never activate&quot; and &quot;Always ask&quot;</dd>
            <dt>2</dt><dd>Toggle between &quot;Always ask&quot; and &quot;Always activate&quot;</dd>
          </dl>
        </dd>
      </dl>
    </div>
  