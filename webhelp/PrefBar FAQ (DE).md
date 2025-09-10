
    <div id="headerblock">
      <span id="headertextleft">PrefBar</span><span id="headertextright">&nbsp;Hilfe
        <span id="headerlineleft">&nbsp;</span>
        <span id="headerlineright">&nbsp;</span>
      </span>
    </div>

    <div id="buttons">
      <a href="index.html">Einführung</a>
      <a href="use.html">PrefBar benutzen</a>
      <a href="newstuff.html">Was ist neu?</a>
      <a href="buttons.html">Button Liste</a>
      <span>PrefBar FAQ</span>
      <a href="credits.html">Credits</a>
      <a href="feedback.html">Hilfe/Feedback</a>
    </div>

    <div id="content">
      <h1>PrefBar FAQ</h1>
      <p>
        Wenn Sie eine Frage haben dann lesen Sie erst hier, bevor Sie eine E-Mail senden. Es besteht die Chance, dass ihre Frage bereits gefragt und unten hinzugefügt wurde.
      </p>

      <h3>Allgemein</h3>
      <p>
        <a href="#whatis">Was ist die PrefBar?</a>
      </p>

      <h3>Gebrauch</h3>
      <p>
        <a href="#resetbuttons">Wie kann ich die Buttons auf der PrefBar zurücksetzen?</a><br/>
        <a href="#imagereload">Warum funktioniert die &quot;Bilder&quot; Einstellung nicht?</a><br/>
      </p>

      <h3>Feature Anfragen</h3>
      <p>
        <a href="#buttonvaluesask">Ich möchte einen Button hinzufügen um dies und jenes zu machen. Wissen Sie wie der onclick-Wert ist?</a><br/>
        <a href="#buttonvaluesgive">Ich habe einen Button hinzugefügt der dies und jenes macht. Wollen Sie wissen welche Werte ich genutzt habe?</a>
      </p>

      <h3>Anderes</h3>
      <p>
        <a href="#nightly">Warum sehe ich diesen oder jenen Bug mit einem aktuellen Mozilla Alpha, Beta oder Nightly?</a><br/>
        <a href="#foundabug">Ich habe einen Bug gefunden! Was sollte ich tun?</a><br/>
        <a href="#notlisted">Meine Frage ist nicht hier gelistet. Was jetzt?</a><br/>
      </p>


      <hr/>

      <h2 id="whatis">Was ist die PrefBar?</h2>
      <p>
        Die PrefBar ist ein Addon, welches erstellt wurde, um Ihnen das Surfen angenehmer zu gestalten indem sie erlaubt, schnell Navigator-Eigenschaften zu verändern und verschiedene Funktionen auszuführen.
      </p>
      <p>
        Zum Beispiel wenn Sie eine Seite betrachten, deren Autor glaubt, dass roter Text auf gelbem Hintergrund schön aussieht, dann macht es die PrefBar möglich, schnell die &quot;Custom Colors&quot;-Eigenschaft zu deaktivieren und die Seite in den Browser-Standardfarben (normalerweise schwarz auf weiß) zu betrachten.
      </p>
      <p>
        Webdesigner werden auch die Möglichkeit, das Browser Cache mit einem Klick zu leeren, mögen und auch das schnelle Vortäuschen eines falschen User Agent dürfte für viele interessant sein.
      </p>

      <h2 id="resetbuttons">Wie kann ich die Buttons auf der PrefBar zurücksetzen?</h2>
      <p>
        Um alle Buttons auf der PrefBar in den Auslieferungszustand zurückzusetzen, können Sie die Zurücksetzen-Funktion im Einstellungsdialog der PrefBar verwenden. Dies kann sinnvoll sein, wenn Sie etwas Gelöschtes wieder zurück haben wollen oder wenn Sie einen der Standardbuttons geändert haben und diesen in den Originalzustand zurücksetzen wollen. (Beachten Sie, dass dieses Vorgehen alle Änderungen, die Sie an der PrefBar gemacht haben, zerstört. Buttons, die neu erstellt wurden, werden nicht angefasst!)
      </p>

      <h2 id="imagereload">Warum funktioniert die &quot;Bilder&quot; Einstellung nicht?</h2>
      <p>
        Die &quot;Bilder&quot;-Einstellung funktioniert. Es ist nur ein seltsamer Kniff erforderlich: Sie müssen die Seite neu laden, um den Effekt zu sehen.
      </p>
      <p>
        Ein paar Leute haben vorgeschlagen, dass die Seite automatisch neu geladen werden sollte, wenn diese Eigenschaft verändert wird, aber ich glaube dass dieses einige unerwünschte Nebeneffekte hätte. Des Weiteren denke ich, dass die Benutzer fähig sind, die Seite selber neu zu laden, wenn sie die aktuelle Seite sofort ohne Bilder sehen wollen. Aber ich glaube, die meisten Leute ändern diese Einstellung, wenn sie vorhaben die nächste Seite ohne Bilder zu sehen. Deshalb wird die PrefBar nicht automatisch neu laden.
      </p>

      <h2 id="buttonvaluesask">Ich möchte einen Button hinzufügen um dies und jenes zu machen. Wissen Sie wie der onclick-Wert ist?</h2>
      <p>
        Nein. Wenn, dann hätte ich den Button vielleicht bereits in der Standard-Installation hinzugefügt. Es wäre zwar möglich diese Werte herauszufinden, jedoch ist dies einer der Gründe warum es vier Monate gedauert hat eine Firefox-kompatible Version der PrefBar zu veröffentlichen. In Zukunft werde ich wahrscheinlich keine Zeit mehr haben um solche Fragen zu beantworten.
      </p>


      <h2 id="buttonvaluesgive">Ich habe einen Button hinzugefügt der dies und jenes macht. Wollen Sie wissen welche Werte ich genutzt habe?</h2>
      <p>
        Ja, absolut. Eine große Anzahl der neuen Buttons in jeder neuen Version kommen von Benutzern, die ihre Werte für diese Buttons einsenden. Wenn jemand nur eine Idee für einen Button einsendet, dann kann es Stunden oder länger dauern bis die Werte dafür herausgefunden werden. Wenn jemand diese Werte sendet, dann dauert es normalerweise weniger als 10 Minuten um den Button hinzuzufügen.
      </p>

      <h2 id="nightly">Warum sehe ich diesen oder jenen Bug mit einem aktuellen Mozilla Alpha, Beta oder Nightly?</h2>
      <p>
        Nun, das Problem ist, dass das Warten der PrefBar viel Arbeit kostet. Die Leute, die den XUL-Code von Mozilla schreiben, haben die Angewohnheit alle paar Releases alles zu verändern (und dadurch dafür zu sorgen das es zu Problemen mit Extensions kommt). Die PrefBar in zwei verschiedenen Browsern am Laufen zu halten ist eine schwierige Aufgabe. Nightlies werden auch &quot;unstables&quot; (also &quot;nicht stabile&quot;) genannt, was bedeutet, dass Nightlies größere Bugs haben können, die dafür sorgen, dass die PrefBar nicht funktioniert. Ich habe nicht die Zeit, um viele Stunden in das Schreiben von &quot;Workaround-Code&quot; für Nightlies zu investieren, der dann in der &quot;Final-Version&quot; wieder entfernt werden kann, wenn die Mozilla-Bugs gefixt sind.
      </p>

      <h2 id="foundabug">Ich habe einen Bug gefunden! Was sollte ich tun?</h2>
      <p>
        Lesen Sie zuerst diese FAQ um sicherzustellen, dass ich nicht bereits von dem Bug weiß. Wenn Sie ihren Bug nirgends finden können, dann <a href="feedback.html#myaddress">senden Sie mir eine E-Mail</a> mit der Problembeschreibung und ich werde sehen was ich tun kann. Stellen Sie sicher, dass Sie die exakte Version der PrefBar, die Sie nutzen, das Betriebssystem und die Mozilla-Version mit angeben.
      </p>

      <h2 id="notlisted">Meine Frage ist nicht hier gelistet. Was jetzt?</h2>
      <p>
        Wenn Sie hier gelesen haben und ihre Frage nicht finden, dann <a href="feedback.html#myaddress">senden Sie mir eine E-Mail</a> mit ihrer Frage. Ich werde mein Bestes versuchen so bald wie möglich wieder mit Ihnen in Kontakt zu treten. Es kann jedoch einige Zeit dauern, abhängig von der Anzahl der E-Mails, die ich pro Tag erhalte.
      </p>

    </div>
  