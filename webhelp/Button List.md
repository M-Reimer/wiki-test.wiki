
    <div id="headerblock">
      <span id="headertextleft">PrefBar</span><span id="headertextright">&nbsp;Help
        <span id="headerlineleft">&nbsp;</span>
        <span id="headerlineright">&nbsp;</span>
      </span>
    </div>

    <div id="buttons">
      <a href="index.html">Introduction</a>
      <a href="use.html">Using the PrefBar</a>
      <a href="newstuff.html">What's New?</a>
      <span>Button List</span>
      <a href="faq.html">PrefBar FAQ</a>
      <a href="credits.html">Credits</a>
      <a href="feedback.html">Help/Feedback</a>
    </div>

    <div id="content">

      <h1>Button List</h1>
      <p>
        This file contains a list of every button (checkbox, button, link, menulist, etc.), available in the default Prefbar installation, along with information on using each. All items are listed in the order, in which they appear, when first installed.
      </p>

      <table border="0" cellspacing="0" cellpadding="0">
        <tr>
          <td>Nav buttons:</td>
          <td><a href="#home">Home</a></td>
        </tr>
        <tr>
          <td>Pref checks:</td>
          <td><a href="#tabjavascript">Javascript (Tab)</a> | <a href="#tabimages">Images (Tab)</a> | <a href="#tabplugins">Plugins (Tab)</a> | <a href="#fonts">Fonts</a> | <a href="#colors">Colors</a> | <a href="#systemcolors">System Colors</a> | <a href="#images">Images</a> | <a href="#animation">Animation</a> | <a href="#javascript">JavaScript</a> | <a href="#java">Java</a> | <a href="#popups">Popups</a> | <a href="#proxies">Proxies</a> | <a href="#cookies">Cookies</a> | <a href="#cookiewarning">Cookie Warning</a> | <a href="#Flash">Flash</a></td>
        </tr>
        <tr>
          <td>Dev checks:</td>
          <td><a href="#pipelining">Pipelining</a> | <a href="#cacheenabled">Cache</a> | <a href="#sendreferrer">Send Referrer</a></td>
        </tr>
        <tr>
          <td>Dev buttons</td>
          <td><a href="#clearallcache">Clear Cache</a> | <a href="#clearhist">Clear History</a> | <a href="#clearurlbar">Clear Location Bar</a> | <a href="#clearcookies">Clear Cookies</a> | <a href="#clearall">Clear All</a> | <a href="#resize">Resize</a></td>
        </tr>
        <tr>
          <td>Command buttons:</td>
          <td><a href="#newtab">New Tab</a> | <a href="#restoretab">Restore Tab</a> | <a href="#killflash">Kill Flash</a> | <a href="#fontdown">Font -</a> | <a href="#fontup">Font +</a> | <a href="#customize">Customize</a> | <a href="#hidetoolbar">Hide Toolbar</a></td>
        </tr>
        <tr>
          <td>Menulists:</td>
          <td><a href="#useragent">User Agent</a> | <a href="#proxymenulist">Proxy Menulist</a> | <a href="#proxylist">Proxy Serverlist</a> | <a href="#prefbarlanglist">Language</a></td>
        </tr>
        <tr>
          <td>Help Links:</td><td><a href="#help">Help</a> | <a href="#whatsnew">What's New</a></td>
        </tr>
        <tr>
          <td>Web Links:</td>
          <td><a href="#prefbarhomepagelink">PrefBar homepage</a> | <a href="#mozilla.org">Mozilla.org</a> | <a href="#mozillazine.org">MozillaZine.org</a></td>
        </tr>
      </table>

      <hr/>

      <!--
          <h2 id=""></h2>
          <div class="buttonstats">
            Type:
            <br>Default Status:
          </div>
          <p>

          </p>
          -->

      <h2 id="home">Home</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Although this button doesn't look as nice as the real home button (it doesn't have the icon, at least not yet) clicking it will bring you to your homepage just as fast.
      </p>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        A separator, designed to go to the right of the home button. You can (of course) move this to where ever place on the toolbar you want.
      </p>

      <hr/>

      <h2 id="tabjavascript">Javascript (Tab)</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This toggles javascript for the selected tab.
      </p>

      <h2 id="tabimages">Images (Tab)</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This toggles images for the selected tab.
      </p>

      <h2 id="tabplugins">Plugins (Tab)</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This toggles plugins for the selected tab.
      </p>

      <hr/>

      <h2 id="fonts">Fonts</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This toggles the &quot;Allow documents to use other fonts&quot; preferences. When you encounter a webpage with really horrible font settings, turn this off to have the page rendered with normal fonts instead.
      </p>

      <h2 id="colors">Colors</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Perhaps the most useful checkbox of them all, this turns off author specified colors, rendering everything with your defaults instead. Just because some moron thinks that yellow text on a red background looks good doesn't mean you should have to read it like that. From now on, you don't.
      </p>

      <h2 id="systemcolors">System Colors</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Toggles between the colors chosen in the prefs dialog and your system colors. Only useful when the Colors pref is turned off.
      </p>

      <h2 id="images">Images</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This switches the image loading pref from &quot;Accept all images&quot; when enabled, to &quot;Don't load any images&quot; when disabled. You have to either set this before loading a page or reload the page after changing the pref. (I have no idea why this one doesn't work automatically like the fonts and colors prefs; it's probably a bug, but I don't know the number.)
      </p>

      <h2 id="animation">Animation</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This switches controls whether animated images are allowed. It does not affect other kinds of animation such as Javascript or Flash. You have to either set this before loading a page or reload the page after changing the pref.
      </p>

      <h2 id="javascript">JavaScript</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Enables or disables JavaScript. This can be very useful at times. Note that--like all preferences--this is global, so turning it off in one browser window or tab will disable JavaScript for the entire product.
      </p>

      <h2 id="java">Java</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Enables or disables Java. Personally, I like to leave java off most of the time, and only turn it on when I encounter a java applet that I really need. That way I don't have to deal with java based advertisements, or wait for java to load before viewing a page containing one.
      </p>
      <p>
        <b>Note: Starting with Firefox 23 it is possible to change the behaviour of plugin toggles via the <a href="use.html#preferences.plugintoggle.mode">extensions.prefbar.plugintoggle.mode</a> preference.</b>
      </p>

      <h2 id="Flash">Flash</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This is a checkbox to completely deactivate flash if it isn't needed.
      </p>
      <p>
        <b>Note: Starting with Firefox 23 it is possible to change the behaviour of plugin toggles via the <a href="use.html#preferences.plugintoggle.mode">extensions.prefbar.plugintoggle.mode</a> preference.</b>
      </p>

      <h2 id="popups">Popups</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Toggles the &quot;Open unrequested windows&quot; pref. I have heard that there are still some popups that can get through this, but I don't know any details.
      </p>

      <h2 id="proxies">Proxies</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This switches the proxy settings between &quot;No Proxies&quot; (disabled) and the last setting, you had set, before unchecking the box (enabled).
      </p>

      <h2 id="proxymenulist">Proxy Menulist</h2>
      <div class="buttonstats">
        Type: Menulist<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This allows you to chose which type of proxy you currently need. You need to have the info setup in the preferences dialog for whatever type(s) of proxies you plan to use.
      </p>
      <div class="menulistoptions">Options:
        No Proxies      (Proxies are disabled)
        Manual Proxy    (Manual proxy setup used)
        Automatic Proxy (Automatic proxy configuration url used)
      </div>

      <h2 id="cookies">Cookies</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This toggles the cookie preferences from &quot;Enable all cookies&quot; (enabled) to &quot;Disable cookies&quot; (disabled).
      </p>

      <h2 id="cookiewarning">Cookie Warning</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        When turned on, mozilla will put up a warning dialog before any site it allowed to store a cookie or modify a cookie.
      </p>

      <h2 id="pipelining">Pipelining</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Enables or disables http pipelining. This is supposed to speed up page loads over dialup, but not all servers support it.
      </p>

      <h2 id="cacheenabled">Cache</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This toggles the browser cache on and off.
      </p>

      <h2 id="sendreferrer">Send Referrer</h2>
      <div class="buttonstats">
        Type: Checkbox<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        When disabled, mozilla will not send referrer url information with page requests.
      </p>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <hr/>

      <h2 id="clearallcache">Clear Cache</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This clears mozilla's browser cache.
      </p>

      <h2 id="clearhist">Clear History</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Clears mozilla's global browser history.
      </p>

      <h2 id="clearurlbar">Clear Location Bar</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Clears the history of urls you typed into the location bar.<br/>
        <span style="color: red;">This does not longer work with Firefox 3.0 and above, as those versions use your bookmarks and your regular history to create the dropdown menu. Use &quot;ClearHistory&quot; as an replacement.</span>
      </p>

      <h2 id="clearcookies">Clear Cookies</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Clears all Cookies.
      </p>

      <h2 id="clearall">Clear All</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Clears the History, the Location Bar, Disk Cache, and Memory Cache.
      </p>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <hr/>

      <h2 id="resize">Resize</h2>
      <div class="buttonstats">
        Type: Extlist<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#editresize" style="color:green">YES</a>
      </div>
      <p>
        Resizes the browser window to the resolution you select in the menulist.
      </p>


      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <hr/>

      <h2 id="newtab">New Tab</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Opens a new browser tab. I don't really know how useful this would be, but somebody wanted it so I put it in.
      </p>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <hr/>


      <h2 id="restoretab">Restore Tab</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This button will restore the last closed tab.
      </p>


      <h2 id="killflash">Kill Flash</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Click this button, to remove all flash embeds in the current page.
      </p>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <hr/>

      <h2 id="fontdown">Font -</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Decrease the font size.
      </p>

      <h2 id="fontup">Font +</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Increase the font size.
      </p>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <hr/>

      <h2 id="useragent">User Agent</h2>
      <div class="buttonstats">
        Type: Menulist<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#edituseragent" style="color:green">YES</a>
      </div>
      <p>
        This allows you to quickly change mozilla's user agent string, which is useful when viewing sites that attempt to block non-IE browsers. This works for all server side and some client side detectors. The entry &quot;Real UA&quot; represents the correct value for whatever mozilla build you are using
      </p>
      <p>
        The PrefBar automatically resets your user agent to the default (correct) value when you exit mozilla. This prevents you from running into <a href="http://bugzilla.mozilla.org/show_bug.cgi?id=83376">Bug 83376</a> (unless mozilla crashes), and makes sure you don't forgot that you changed the UA string and leave it spoofed for three weeks.
      </p>

      <h2 id="uaspacer">Spacer</h2>
      <div class="buttonstats">
        Type: Spacer<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This widget doesn't display anything, but expands as big as it can, taking up all the extra space available and forcing everything to its right to the far right edge of the toolbar.
      </p>

      <hr/>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <h2 id="help">Help</h2>
      <div class="buttonstats">
        Type: Link<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        A link to the index page of this help system.
      </p>

      <h2 id="whatsnew">What's New</h2>
      <div class="buttonstats">
        Type: Link<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        A link to the <i>What's New?</i> page in this help system.
      </p>

      <hr/>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <h2 id="prefbarhomepagelink">PrefBar homepage</h2>
      <div class="buttonstats">
        Type: Link<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        A link to the homepage of the PrefBar project.
      </p>

      <h2 id="mozilla.org">Mozilla.org</h2>
      <div class="buttonstats">
        Type: Link<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        A link to mozilla.org, homepage of the mozilla project.
      </p>

      <h2 id="mozillazine.org">MozillaZine.org</h2>
      <div class="buttonstats">
        Type: Link<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        A link to MozillaZine.org, gathering place for mozila developers and users.
      </p>

      <hr/>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <h2 id="customize">Customize</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Visible<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        This will quickly take you to the PrefBar customization dialog.
      </p>

      <hr/>

      <h2>Separator</h2>
      <div class="buttonstats">
        Type: Separator<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        Another separator.
      </p>

      <h2 id="hidetoolbar">Hide Toolbar</h2>
      <div class="buttonstats">
        Type: Button<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#noeditbuttons" style="color:red">NO</a>
      </div>
      <p>
        A button to hide the PrefBar toolbar. Does the same thing as pressing F8.
      </p>

      <h2 id="proxylist">Proxy Serverlist</h2>
      <div class="buttonstats">
        Type: Menulist<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#editproxylist" style="color:green">YES</a>
      </div>
      <p>
        A list, where you can add some proxies, you need, with the needed ports. This makes it easy to switch between the proxies.
      </p>

      <h2 id="prefbarlanglist">Language</h2>
      <div class="buttonstats">
        Type: Extlist<br/>
        Default Status: Hidden<br/>
        Customizable: <a href="use.html#editlanglist" style="color:green">YES</a>
      </div>
      <p>
        Enables to switch the language identifier, sent to webservers. The entry &quot;Default&quot; resets the setting of this preference back to the default setting, the author of your Firefox/SeaMonkey language pack defined for your locale.
      </p>

      <hr/>
      <br/>

      That should be all of them. If you notice any errors in this file, be sure to <a href="feedback.html">let me know</a>.

    </div>

  