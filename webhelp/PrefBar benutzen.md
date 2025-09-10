
    <div id="headerblock">
      <span id="headertextleft">PrefBar</span><span id="headertextright">&nbsp;Hilfe
        <span id="headerlineleft">&nbsp;</span>
        <span id="headerlineright">&nbsp;</span>
      </span>
    </div>

    <div id="buttons">
      <a href="index.html">Einführung</a>
      <span>PrefBar benutzen</span>
      <a href="newstuff.html">Was ist neu?</a>
      <a href="buttons.html">Button Liste</a>
      <a href="faq.html">PrefBar FAQ</a>
      <a href="credits.html">Credits</a>
      <a href="feedback.html">Hilfe/Feedback</a>
    </div>

    <div id="content">
      <h1>PrefBar benutzen</h1>
      <p>
        Dies ist das Prefbar Benutzerhandbuch. Alles das Sie über den Gebrauch der Prefbar wissen müssen steht hier in dieser Datei. Nun, vielleicht nicht <i>alles</i> aber vielleicht fast.
      </p>
      <p>
        <a href="#showing">Die PrefBar Toolbar anzeigen</a><br/>
        <a href="#moving">PrefBar Buttons auf andere Toolbars verschieben</a><br/>
        <a href="#menu">PrefBars buttons unterhalb eines einzigen Menü-Buttons anzeigen</a><br/>
        <a href="#customizing">Die PrefBar anpassen</a><br/>
        <a style="margin-left: 2em;" href="#noeditbuttons">Warum Sie die meisten eingebauten Buttons nicht bearbeiten sollten</a><br/>
        <a style="margin-left: 2em;" href="#editbuttons">Eingebaute Buttons, die Sie bearbeiten können</a><br/>
        <a href="#importexport">Importieren/Exportieren von Elementen</a><br/>
        <a href="#preferences">Versteckte Einstellungen</a><br/>
      </p>

      <hr/>

      <h2 id="showing">Die PrefBar Toolbar anzeigen</h2>
      <p>
        Um die PrefBar Toolbar anzuzeigen, können Sie sie entwender über das Menü &quot;Ansicht-&gt;Anzeigen/Verstecken&quot; (bzw. das Menü &quot;Ansicht&quot; in Firefox) oder durch Drücken von F8 aktivieren. Wenn die zweite Methode nicht funktioniert, dann versuchen Sie die erste.
      </p>

      <h2 id="moving">PrefBar Buttons auf andere Toolbars verschieben</h2>
      <p>
        PrefBar startet als neue Toolbar, welche mit jeder Tastenkombination, die Sie dafür einstellen, ein- und ausgeblendet werden kann. Aber das bedeutet nicht, dass Sie die Buttons auf einer eigenen Toolbar lassen müssen. Beginnend mit PrefBar 5.0 ist PrefBar eine sogenannte &quot;anpassbare Symbolleiste&quot;. Das bedeutet, dass Sie sowohl beliebige fremde Buttons auf die PrefBar Symbolleiste platzieren (und mit der festgelegten Tastenkombination ein- und ausblenden!) können als auch die PrefBar Button Gruppe selbst auf beliebige andere Toolbars verschieben können. Wenn Sie die PrefBar Buttons von ihrer eigenen Symbolleiste genommen haben, dann können Sie diese einfach ausblenden, um Platz zu sparen. Um dies zu erreichen, rechtsklicken Sie auf eine beliebige Symbolleiste, außer PrefBar selbst, und wählen Sie &quot;Anpassen...&quot;. Mit diesem Weg betreten Sie den &quot;Symbolleisten-Anpassmodus&quot; in dem Sie die Elemente via &quot;Drag&amp;Drop&quot; verschieben können.
      </p>

      <h2 id="menu">PrefBars buttons unterhalb eines einzigen Menü-Buttons anzeigen</h2>
      <p>
        Beginnend mit PrefBar 5.1 ist es möglich, PrefBars buttons unterhalb eines einzigen Menü-Buttons anzuzeigen. Sie finden diesen Button, der mit &quot;PrefBar Menü&quot; benannt ist, im Symbolleisten-Anpassen-Dialog (siehe auch:  <a href="#moving">PrefBar Buttons auf andere Toolbars verschieben</a> ). Nachdem Sie diesen Button an beliebige Stelle geschoben haben, können Sie die PrefBar-Toolbar ausblenden.
      </p>

      <h2 id="customizing">Die PrefBar anpassen</h2>
      <p>
        Um die PrefBar anzupassen, rechtsklicken Sie auf die PrefBar und wählen Sie &quot;PrefBar anpassen...&quot;. Sie erreichen das gleich auch über das Konfigurationsfenster im SeaMonkey oder über den Addon-Manager in SeaMonkey und Firefox, aber das Kontextmenü ist der schnellste Weg.
      </p>
      <p>
        Die Buttons, die gerade auf der PrefBar zu sehen sind, werden in der rechten Liste, und die verfügbaren, nicht auf der PrefBar sichtbaren, Buttons sind in der linken Liste aufgelistet. Um einen existierenden Button zur PrefBar hinzuzufügen, ziehen Sie ihn von der linken in die rechte Liste. Um ein Element von der PrefBar zu entfernen, machen Sie das selbe andersrum. Zum Sortieren der Elemente kann ebenfalls Drag&amp;Drop verwendet werden. Alle weiteren Befehle sind im Kontextmenü untergebracht.
      </p>
      <p>
        Wenn Sie existierende Buttons editieren, oder neue erstellen, werden ihnen folgende Attribute begegnen:
      </p>
      <dl>
        <dt>Id</dt>
        <dd>
          Alles hat eine Id. Die Id sollte kurz und knapp beschreiben, was Sie für einen Button erstellen. Wenn ihre Zeichenfolge nicht einzigartig ist und sie exportieren den Button, dann könnte derjenige, der ihre Button-Datei erhält, Probleme mit existierenden Buttons bekommen. Dies ist besonders wichtig, wenn Sie den Button im Internet anbieten.
        </dd>

        <dt>Label</dt>
        <dd>
          Dies ist das Label, das auf dem Button und im Einstellungs-Dialog erscheint.
        </dd>

        <dt>Onclick</dt>
        <dd>
          Für einen Button ist dies der Code, der ausgeführt wird, wenn jemand auf den Button klickt. Die eingebauten Buttons haben eingebaute Funktionen, und dadurch auch kurze onclick Werte. Wenn Sie einen eigenen Button hinzufügen, können Sie den Code-Editor nutzen, und ihren Code mehrzeilig, oder mit Kommentaren, eingeben.
        </dd>

        <dt>Prefstring</dt>
        <dd>
          Dies ist der Name der Eigenschaft, der durch das Element verändert wird. Diese sind nirgends exakt dokumentiert. Der beste Weg, den Prefstring für ein neues Element herauszufinden, ist es, ihn im XUL Sourcecodes der Eigenschaftsseite, die diese Eigenschaft normalerweise verändert, zu suchen.
        </dd>

        <dt>fromPref &amp; topPref</dt>
        <dd>
          Diese beiden treten nur bei Checkboxen auf. Weil es verschiedene Typen von Eigenschaften gibt (int, bool, string, etc.), und viele von ihnen merkwürdige Werte nutzen, setzt die PrefBar diese in den Status &quot;an&quot; und &quot;aus&quot;, durch das  frompref und topref Attribut, um.
          <br/><br/>
          Das frompref Attribut ist eine Javascript Ausdruck der, wenn aufgelöst, den Status der Checkbox zurückgibt, auf den die Checkbox gesetzt werden soll (z.B. entweder &quot;an&quot; oder &quot;aus&quot;). Die Variable &quot;value&quot; enthält den aktuellen Status der Eigenschaft. Deshalb sind übliche frompref Werte &quot;value&quot; und &quot;!value&quot;. (oder &quot;Boolen(value)&quot; und &quot;Boolean(!value)&quot;, wenn value eine Zahl ist). Denken Sie daran, dass das Resultat ein boolescher Wert sein muss. Zeichenfolgen-Eigenschaften erfordern normalerweise kompliziertere topref und frompref Werte.
          <br/><br/>
          Das topref Attribut ist das Gegenteil des frompref Attributs. Es wird genutzt, um den booleschen Checkbox-Status in den entsprechenden Eigenschaftswert zu übersetzen. Wie frompref muss topref ein Javascript Ausdruck sein, der den richtigen Eigenschaftswert im richtigen Datenformat erzeugt. Die &quot;value&quot; Variable enthält den &quot;true&quot; oder &quot;false&quot; Wert der Checkbox. Übliche topref Werte sind &quot;value&quot;, &quot;!value&quot; und &quot;2*Number(!value)&quot;.
          <br/><br/>
          Wie bereits erwähnt sind die Eigenschaften nicht sehr gut dokumentiert. Der beste Weg, um herauszufinden, welche Eigenschaft auf welchen Wert gesetzt werden müss, ist es im XUL Sourcecode zu suchen.
        </dd>

        <dt>Get-Funktion &amp; Set-Funktion</dt>
        <dd>
          Diese zwei treten nur bei Buttons, Extchecks und Extlists auf. Diese Button-Typen wurden speziell für Skripte entwickelt. Sie setzen keine Eigenschaften, sondern rufen Skripte auf, wenn der Benutzer den Button anklickt, die Checkbox/Liste ändert oder wenn Mozilla den aktuellen Status erhalten möchte.
          <br/><br/>
          Die Get-Function ist ein Javascript Ausdruck, der immer aufgerufen wird, wenn die Prefbar aktualisiert werden muss. Hier möchte die PrefBar wissen, was der aktuelle Status des Elements ist. Sie müssen die Variable &quot;value&quot; auf den aktuellen Wert setzen.
          <br/><br/>
          Die Set-Funktion ist ein Javascript Ausdruck, der immer aufgerufen wird, wenn der Benutzer den Status des Elements verändert (einen Eintrag in der Liste wählt oder die Checkbox aktiviert/deaktiviert). Der neue Status ist in der Variable &quot;value&quot;.
        </dd>

        <dt>Init-Funktion</dt>
        <dd>
          Die Init-Funktion ist ein optionaler Javascript Ausdruck, der genutzt werden kann, um Code unterzubringen, der nötig ist, um die Funktion für den Button zu initialisieren. Der Code wird einmal beim Starten des Browsers und nach jeder PrefBar-Datenbankänderung aufgerufen. Es kann demnach also vorkommen, dass die Init-Funktion mehrfach in einer Browsersitzung ausgeführt wird!
        </dd>

        <dt>Framescript</dt>
        <dd>
          Das Framescript wird, bis jetzt, nur in sehr seltenen Situationen überhaupt benötigt und wird detaillierter dokumentiert, sobald sich dies ändert. In Kürze ist das Framescript der erste Schritt um PrefBar kompatibel zu machen mit Mozillas Plan, Inhalt in Tabs in eigenen Prozessen laufen zu lassen. Das &quot;Framescript&quot; ist gedacht um in diesem &quot;Content-Prozess&quot; zu laufen. Es gibt nur ein Framescript, also muss dieses von den anderen Ereignis-Funktionen über &quot;CallFrameScript&quot; aufgerufen werden. Der Name der Funktion, die das Framescript aufgerufen hat, wird in der <b>caller</b> Variable an das &quot;Framescript&quot; übergeben. Das erste Argument an die &quot;CallFrameScript&quot; Funktion wird an das Framescript über eine Variable mit dem Namen <b>argument</b> übergeben. Sie können ein Array oder ein Objekt verwenden um mehr als einen Wert zu übergeben. Das zweite Argument an &quot;CallFrameScript&quot; kann eine Callback-Funktion sein, die aufgerufen wird, sobald Ihr Framescript ausgeführt wurde. Wenn Sie in ihrem Framescript etwas in die Variable <b>reply</b> schreiben, dann wird dieser Wert an Ihre Callback-Funktion übergeben. Um asynchrone Funktionen wie diese in Get-Funktionen zu ermöglichen ist dort eine Funktion mit dem Namen &quot;SetValue&quot; verfügbar. Wenn Sie keine Anpassungen am Wert vornehmen müssen, dann können Sie &quot;SetValue&quot; auch direkt als zweites Argument an &quot;CallFrameScript&quot; übergeben.
        </dd>

        <dt>Bezeichnung &amp; Wert</dt>
        <dd>
          Bei Dropdown-Listen hat jeder Eintrag einen dazugehörigen Wert, auf den die Eigenschaft, die durch den Prefstring definiert ist, gesetzt wird, wenn der Listeneintrag ausgewählt ist. Wenn der Wert eines Eintrags &quot;!RESET!&quot; ist, dann wird die Eigenschaft beim Auswählen dieser Option auf den Standardwert zurückgesetzt (Wie &quot;Reset&quot; in about:config). Wenn der Wert und das Label leer sind, dann wird dieser Eintrag beim Bestätigen des Dialogfensters ignoriert.
        </dd>

        <dt>Url</dt>
        <dd>
          Für einen Link ist dies die URL, auf die Sie verwiesen werden, wenn Sie auf den Link klicken.
        </dd>

        <dt>Hotkey</dt>
        <dd>
          Das Feld &quot;Hotkey&quot; ermöglicht es, Tastenkombinationen für diesen Button zu definieren. Wird diese Tastenkombination später im Browser gedrückt, wird die entsprechendne Funktion des Buttons ausgelöst, ganz so, als hätte man den Button mit der Maus angeklickt.
        </dd>
      </dl>

      <h3 id="noeditbuttons">Warum Sie die meisten eingebauten Buttons nicht bearbeiten sollten</h3>
      <p>
        Auch wenn Sie nun wissen, wie man Buttons bearbeitet, ist es nicht empfehlenswert, dies mit den meisten Eingenschaften der eingebauten Buttons zu tun, ohne vorher eine Kopie des Buttons zu erstellen (Auf den Button im PrefBar-Einstellungsfenster rechtsklicken, &quot;Kopieren&quot; wählen und neue ID vergeben). Der Grund ist einfach: Sobald Sie eine neue PrefBar Version einrichten, und die Buttons aktualisieren, wird PrefBar umgehend ihre eingebauten Buttons aktualisieren, und Ihre Änderungen sind verloren!
      </p>
      <p>Ausnahmen von dieser Regel sind:</p>
      <ul>
        <li>Dinge die in <a href="#editbuttons">Eingebaute Buttons, die Sie bearbeiten können</a> behandelt werden.</li>
        <li>Die Label Eigenschaft. Diese wird nicht vom Update-Prozess angefasst, also <b>zögern Sie nicht und geben Sie jedem Button einen kürzeren Namen oder einfach einen Namen den Sie lieber mögen</b></li>
        <li>Natürlich alles, was kein eingebauter Button ist, wie selbsterstellte Buttons oder importierte Buttons</li>
      </ul>
      <p>
        Sie können auch einen Blick auf die Button-Liste werfen, um im Detail zu sehen, welche Buttons Sie nicht bearbeiten sollten. Wenn diese Buttons wirklich einen Bug haben, dann teilen Sie mir das mit. Sie sollten keinen Grund haben, diese Buttons selber zu bearbeiten.
      </p>

      <h3 id="editbuttons">Eingebaute Buttons, die Sie bearbeiten können</h3>
      <p>
        Einige Buttons sind ein Spezialfall. Da diese nicht brauchbar sind, ohne einige Dinge zu bearbeiten, sind einige Teile vom Update ausgeschlossen. Hier möchten ich Sie informieren, wie Sie diese Buttons bearbeiten, um Sie für sich nutzbar zu machen.
      </p>

      <dl>
        <dt><a name="editresize" href="buttons.xhtml#resize">Resize</a></dt>
        <dd>
          <p>
            Hier können Sie Ihre eigenen Bildschirmauflösungen mit dem Bearbeiten-Button eintragen. Das Format ist:
          </p>
          <p>
            <i>$BREITE</i><b>x</b><i>$HÖHE</i>
          </p>
          <p>
            Wenn Sie nur die Breite oder die Höhe festlegen wollen, dann können Sie einen der Werte weglassen. Zum Beispiel setzt der Wert &quot;1024x&quot; nur die Breite des Fensters.
          </p>
        </dd>

        <dt><a name="edituseragent" href="buttons.xhtml#useragent">User Agent</a></dt>
        <dd>
          Sie können hier problemlos eigene User Agents einfügen. Seit PrefBar 3.3 gibt es zwei Wege, um dies zu tun:
          <dl>
            <dt>Einfach den User Agent String eintragen</dt>
            <dd>
              <p>
                Als Wert für den neuen User Agent können Sie einfach einen User Agent Wert, Ihrer Wahl, eintragen. Dies ist zum Beispiel der User Agent von Mozilla 1.7.12, der unter Linux läuft:
              </p>
              <p>
                <b>Mozilla/5.0 (X11; U; Linux i686; de-AT; rv:1.7.12) Gecko/20050923</b>
              </p>
            </dd>
            <dt>Nutzen von Javascript Syntax, um mehr als nur den User Agent anzugeben</dt>
            <dd>
              <p>
                Dies ist ein neues Feature, das mit PrefBar 3.3 gekommen ist. Sie können nun jedes der folgenden mit Javascript festlegen: useragent, appname, appversion und platform. Dies wird es erlauben, an noch mehr Browserweichen vorbeizukommen.
              </p>
              <p>
                Um PrefBar mitzuteilen, dass Sie Javascript verwenden, müssen Sie dem Wert ein &quot;js:&quot; voranstellen. Zum Beispiel wäre dies die Zeichenfolge, die Sie eintragen würden, um Internet Explorer auf Windows XP vorzutäuschen:
              </p>
              <p>
                <b>js:useragent="Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)"; appname="Microsoft Internet Explorer"; appversion="4.0 (compatible; MSIE 6.0; Windows NT 5.1)"; platform="Win32";</b>
              </p>
            </dd>
          </dl>
        </dd>

        <dt><a name="editproxylist" href="buttons.xhtml#proxylist">Proxyserver-Liste</a></dt>
        <dd>
          <p>
            Eine Proxy Server Liste würde Ihnen nicht helfen, wenn es Ihnen nicht erlaubt wäre, Ihre Proxies hier einzutragen ;-) Sie können problemlos eigene Proxies nach folgender Syntax eintragen:
          </p>
          <p>
            <b>$SERVER</b>:<b>$PORT</b>
          </p>
          <p>
            Seit PrefBar 4.2 ist es möglich, auch SOCKS-Proxies in folgender Form in die Liste einzutragen:
          </p>
          <p>
            socks:<b>$SERVER</b>:<b>$PORT</b>
          </p>
          <p>
            In beiden Fällen ist &quot;$SERVER&quot; der Server-Name oder die Server-IP-Adresse und &quot;$PORT&quot; ist die Port-Nummer. FTP/HTTP und SOCKS-Proxies können in der Liste beliebig gemischt werden.
          </p>
        </dd>

        <dt><a name="editlanglist" href="buttons.xhtml#langlist">Sprach-Liste</a></dt>
        <dd>
          <p>
            Sie können hier ihre nach Ihren Wünschen Sprachkennungen hinzufügen, löschen oder verschieben.
          </p>
        </dd>
      </dl>

      <h2 id="importexport">Importieren/Exportieren von Elementen</h2>
      <p>
        Sie können die Menüpunkte &quot;Import&quot; und &quot;Export&quot; des Kontextmenüs im Einstellungs-Dialog verwenden, um Buttons in &quot;btn&quot;-Dateien zu exportieren und Buttons von diesen Dateien zu importieren. Dies macht es möglich, Buttons sehr einfach an andere zu geben und Buttons, oder Button-Packete, im Internet anzubieten.
      </p>
      <dl>
        <dt>Exportieren</dt>
        <dd>
          Zum Exportieren von Buttons müssen Sie erst die Buttons, die Sie exportieren wollen, in einer der Listen im Einstellungs-Dialog auswählen. Sie können nicht von beiden Listen auf einmal Buttons exportieren. Dann klicken Sie mit der rechten Maustaste in eine Liste und wählen aus dem Kontextmenü den Punkt &quot;Export&quot;. Nun werden Sie gefragt, wohin Sie die &quot;btn&quot;-Datei speichern wollen. Nach dem Klicken von &quot;Speichern&quot; wird die Datei erstellt.
        </dd>
        <dt>Importieren</dt>
        <dd>
          Wenn Sie eine &quot;btn&quot;-Datei bekommen, dann können Sie diese einfach mit dem Menüpunkt &quot;Import&quot; des Kontextmenüs einer der beiden Listen importieren. Nachdem Sie ihn angeklickt haben, wird ein Dialog angezeigt, in dem sie ihre &quot;btn&quot;-Datei auswählen können. Nach einem Klick auf &quot;Öffnen&quot;, wird die Datei importiert. Es ist möglich, dass Sie gefragt werden, ob sie exitierende Elemente überschreiben wollen, wenn eines der Elemente, dass Sie importieren wollen, die gleiche &quot;Id&quot;, wie ein bereits existierendes Element auf der PrefBar, hat.
        </dd>
      </dl>

      <h2 id="preferences">Versteckte Einstellungen</h2>
      <p>
        Es gibt einige Einstellungen, die beeinflussen wie PrefBar einige Dinge behandelt. Vielleicht gibt es für diese in Zukunft ein GUI um sie zu verändern aber in der Zwischenzeit müssen Sie diese über about:config anpassen.
      </p>
      <dl>
        <dt><h3 id="preferences.plugintoggle.mode">extensions.prefbar.plugintoggle.mode</h3></dt>
        <dd>
          Diese Einstellung funktioniert nur mit Firefox 23 und höher und gibt Ihnen die folgenden Möglichkeiten für alle Plugin-Auswahlboxen (wie die eingebaute Java und Flash Checkbox).
          <dl>
            <dt>0</dt><dd>Wechseln zwischen &quot;Nie aktivieren&quot; und &quot;Immer aktivieren&quot; (Standard)</dd>
            <dt>1</dt><dd>Wechseln zwischen &quot;Nie aktivieren&quot; und &quot;Immer fragen&quot;</dd>
            <dt>2</dt><dd>Wechseln zwischen &quot;Immer fragen&quot; und &quot;Immer aktivieren&quot;</dd>
          </dl>
        </dd>
      </dl>
    </div>
  