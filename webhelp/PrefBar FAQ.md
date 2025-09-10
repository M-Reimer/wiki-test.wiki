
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
      <a href="buttons.html">Button List</a>
      <span>PrefBar FAQ</span>
      <a href="credits.html">Credits</a>
      <a href="feedback.html">Help/Feedback</a>
    </div>

    <div id="content">
      <h1>PrefBar FAQ</h1>
      <p>
        If you have a question, check here before sending me an email; chances are your question has already been asked and is included below.
      </p>

      <h3>General</h3>
      <p>
        <a href="#whatis">What is the PrefBar?</a>
      </p>

      <h3>Use</h3>
      <p>
        <a href="#resetbuttons">How do I reset the buttons on PrefBar?</a><br/>
        <a href="#imagereload">Why doesn't the images pref work correctly?</a><br/>
      </p>

      <h3>Feature Requests</h3>
      <p>
        <a href="#buttonvaluesask">I want to add a button to do such and such. Do you know what the onclick value is?</a><br/>
        <a href="#buttonvaluesgive">I added a button to do such and such; Do you want the values I used?</a>
      </p>

      <h3>Other</h3>
      <p>
        <a href="#nightly">Why do I see such and such a bug with a current mozilla nightly?</a><br/>
        <a href="#foundabug">I discovered a bug! What should I do?</a><br/>
        <a href="#notlisted">My question isn't listed here. Now what?</a><br/>
      </p>


      <hr/>

      <h2 id="whatis">What is the PrefBar?</h2>
      <p>
        The PrefBar is an Addon designed to make your web browsing experience more enjoyable and annoyance free by allowing you to quickly toggle certain navigator preferences and perform certain utility functions.
      </p>
      <p>
        For example, if you happen to find yourself visiting a site who's author thinks that red text on a yellow background constitutes an attractive color scheme, The PrefBar allows you to quickly turn off the &quot;Custom Colors&quot; pref, and browse that site in browser's default colors (usually white on black).
      </p>
      <p>
        Web developers will also enjoy being able to clear their browser cache with a single click, and just about everyone could use a quick user agent spoof now and then.
      </p>

      <h2 id="resetbuttons">How do I reset the buttons on PrefBar?</h2>
      <p>
        To reset all the buttons on your PrefBar to the factory default, use the &quot;Reset&quot;-Button in the &quot;Options&quot; pane of the PrefBar configuration dialog. This might be useful if you have deleted something and want it back, or have edited one of the default buttons and want it restored to its original state. (Note that doing this will destroy any changes you have made to the PrefBar. New buttons, you have created, aren't touched!)
      </p>

      <h2 id="imagereload">Why doesn't the images pref work correctly?</h2>
      <p>
        The images preference does work, it just had one weird quirk: it requires you to reload the page in order to see the effect.
      </p>
      <p>
        A few people have suggested that I have the page automatically reload when you click that pref, but I think that could have some pretty bad unwanted side effects. Plus I think users are perfectly capable of reloading the page themselves if they want to see the current page without images immediately, but most of the time I think people set that pref because they want the <i>next</i> page they plan to view to be loaded without images, so I won't set prefbar to do any automatic reloading.
      </p>

      <h2 id="buttonvaluesask">I want to add a button to do such and such. Do you know what the onclick value is?</h2>
      <p>
        No. If I did, I likely would have included that button with the default installation. Although I can go look up the values for this stuff, doing so is partly why it took me four months to get a Firefox compatible version of the PrefBar released. In the future, I probably will not have time to answer these sorts of questions anymore.
      </p>


      <h2 id="buttonvaluesgive">I added a button to do such and such; Do you want the values I used?</h2>
      <p>
        Yes, definitely. A good number of the new buttons in each new version come by way of users who send in the values for them. If someone just sends in an idea for a new button, it can take me an hour or more to go hunt down the values for it and get into the PrefBar; when someone sends me those values, I can usually get it finished in less than ten minutes.
      </p>

      <h2 id="nightly">Why do I see such and such a bug with a current mozilla nightly?</h2>
      <p>
        Well, the thing is, maintaining the PrefBar takes a lot of work. The people who write the XUL stuff in mozilla have a way of changing things (and breaking everybody's extensions) every few releases. Keeping the PrefBar working in two different browsers is a sizeable task. Nightlies are also called &quot;unstables&quot; which means that nightlies may have major bugs that could cause PrefBar to fail. I don't have the time to spend several hours on writing &quot;workaround-code&quot; for nightlies which can be removed in the final version, if the mozilla bugs are fixed.
      </p>

      <h2 id="foundabug">I discovered a bug! What should I do?</h2>
      <p>
        First check this FAQ to make sure I don't already know about the issue. If you don't see anything related to your bug, <a href="feedback.html#myaddress">send me an email</a> about it and I'll see what I can do. Be sure to include the exact version of the PrefBar you are using, as well as what operating system and mozilla build you see it with.
      </p>

      <h2 id="notlisted">My question isn't listed here. Now what?</h2>
      <p>
        If you've checked here and don't see your question, go ahead and <a href="feedback.html#myaddress">send me an email</a> about it. I'll try my best to get back to you as soon as possible, although it might take a while depending on how many other emails I get that day.
      </p>

    </div>
  