
    <div id="headerblock">
      <span id="headertextleft">PrefBar</span><span id="headertextright">&nbsp;ヘルプ
        <span id="headerlineleft">&nbsp;</span>
        <span id="headerlineright">&nbsp;</span>
      </span>
    </div>

    <div id="buttons">
      <a href="index.html">はじめに</a>
      <span>PrefBar の使い方</span>
      <a href="newstuff.html">最新情報</a>
      <a href="buttons.html">ボタンの一覧</a>
      <a href="faq.html">PrefBar の質問と答え</a>
      <a href="credits.html">クレジット</a>
      <a href="feedback.html">ヘルプとフィードバッグ</a>
    </div>

    <div id="content">
      <h1>PrefBar の使い方</h1>
      <p>
        これは PrefBar のユーザーガイドです。PrefBar を使用するのに必要な情報はすべてこのページに収められています。
      </p>
      <p>
        <a href="#showing">PrefBar を表示する</a><br/>
        <a href="#moving">ほかのツールバーに PrefBar ボタンを表示する</a><br/>
        <a href="#menu">PrefBar をメニューボタンとして表示する</a><br/>
        <a href="#customizing">PrefBar をカスタマイズする</a><br/>
        <a style="margin-left: 2em;" href="#noeditbuttons">プリセットされたボタンを編集するべきではないのはなぜですか?</a><br/>
        <a style="margin-left: 2em;" href="#editbuttons">ボタンの編集方法</a><br/>
        <a href="#importexport">ボタンのインポートとエクスポート</a><br/>
        <a href="#preferences">隠された設定</a><br/>
      </p>

      <hr/>

      <h2 id="showing">PrefBar を表示する</h2>
      <p>
        PrefBar を表示するには [表示] -&gt; [表示/非表示] メニュー (Firefox の場合は [表示] -&gt; [ツールバー] メニュー) で PrefBar を選択するか、キーボードの [F8] キーを押してください。
      </p>

      <h2 id="moving">ほかのツールバーに PrefBar ボタンを表示する</h2>
      <p>
        PrefBar は新しいツールバーの形でインストールされますが、それはそのツールバー上でしか PrefBar のボタンを使用する事ができない、ということではありません。PrefBar は &quot;カスタマイズ可能なツールバー&quot; になっています。この事は PrefBar のツールバーに他の拡張機能のボタンを配置することや、逆に PrefBar のボタンを他のツールバーに配置できることを意味しています。実際に他のツールバーで PrefBar を表示する時はツールバー上で右クリックをして &quot;カスタマイズ...&quot; を選択し、移動したい項目をドラッグ &amp; ドロップしてください。
      </p>

      <h2 id="menu">PrefBar をメニューボタンとして表示する</h2>
      <p>
        PrefBar はメニューボタン形式でも使用出来ます。このメニューボタンは &quot;PrefBar メニュー&quot; と呼ばれ、ツールバーのカスタマイズダイアログ (詳しくは次を参照:  <a href="#moving">ほかのツールバーに PrefBar ボタンを表示する</a> ) から使用する事ができます。このボタンには PrefBar のすべての機能が収められているのでツールバーを使用したくない場合に便利です。
      </p>

      <h2 id="customizing">PrefBar をカスタマイズする</h2>
      <p>
        PrefBar をカスタマイズする場合は PrefBar を右クリックし &quot;カスタマイズ...&quot; を選択してください(ツールバー形式のみ)。ブラウザのアドオンマネージャー等からもカスタマイズする事はできますが、コンテキストメニュー経由でカスタマイズダイアログを開く方が簡単でしょう。
      </p>
      <p>
        カスタマイズウィンドウの左側に使用可能なボタンが、右側に現在ツールバーに表示中のボタンが表示されます。ボタンをツールバーに表示するには表示するボタンを左から右にドラッグ &amp; ドロップしてください。逆にボタンをツールバーから削除する時は、削除するボタンを右から左へドラッグ &amp; ドロップします。またドラッグ &amp; ドロップすることによって表示される順番を変更することも可能です。ボタンの編集などさらなる機能はコンテキストメニューから使用できます。
      </p>
      <p>
        新しいボタンの作成や編集をするさい次の属性を使用してボタンをカスタマイズできます:
      </p>
      <dl>
        <dt>ID</dt>
        <dd>
          すべてのボタンには重複しない固有の ID を割り振る必要があります。ID の長さや使用できる文字に特に制限はありませんが、作成したボタンをインターネット上で公開する場合、すでに存在するボタンの ID と競合しないよう注意する必要があります。
        </dd>

        <dt>表示名</dt>
        <dd>
          これはボタンの表示名です。
        </dd>

        <dt>onClick</dt>
        <dd>
          この属性はボタン形式でのみ使用出来ます。マルチラインエディターを使用して実行したいコードを入力します。ここで書かれたコードはボタンがクリックされると実行されます
        </dd>

        <dt>Prefstring</dt>
        <dd>
          制御したいブラウザの設定名を入力します。一般的にブラウザで使用可能な設定名を見つけるにはオプション画面等のソースコードをみるか about:config を調べる必要があります。
        </dd>

        <dt>fromPref &amp; topPref</dt>
        <dd>
          この属性はチェックボックスでのみ使用出来ます。ブラウザの設定は (整数値、真偽値、文字列など) 複数の形式にくわえ、そのうちの幾つかは特殊な値を使用します。fromPref &amp; toPref 属性はそれら設定の状態をチェックボックスに表示します。
          <br/><br/>
          fromPref 属性はチェックボックスの状態 (true か false) を返します。また JavaScript 形式である必要があります。変数 &quot;value&quot; はチェックボックスの値を返します。そして fromPref 属性に用意されている値は &quot;value&quot; と &quot;!value&quot; です。(あるいは設定の値が整数値の場合 &quot;Boolean(value)&quot; と &quot;Boolean(!value)&quot; が使用されます。いずれの場合にしても最終的な出力は真偽値になります。) また設定の値が文字列の場合、特殊な toPref および fromPref の値を要求します。)
          <br/><br/>
          toPref 属性は fromPref 属性の逆の動作をします。つまりチェックボックスの状態をブラウザの設定に反映します。fromPref 属性同様 JavaScript 形式でなくてはならず、ブラウザの設定が使用するのと同じ形式の値である必要があります。変数 &quot;value&quot; にはチェックボックスの状態が &quot;true&quot; か &quot;false&quot; で出力されます。そして toPref 属性に用意されている値は &quot;value&quot; と &quot;!value&quot; に &quot;2*Number(!value)&quot; です。
          <br/><br/>
          ブラウザの設定名とその値はドキュメント化されていないため、それらを探すには設定項目を制御するための UI のソースコードを見るのが最善の方法です。もし探している設定が UI 化されていないなら根気が必要となるでしょう。
        </dd>

        <dt>Get-function &amp; Set-function</dt>
        <dd>
          この属性はボタンと拡張チェックボックスに拡張メニューリストでのみ使用出来ます。この属性を使用すると指定された PrefBar ボタンがクリックしたりチェックボックスやリストに変更があった時に JavaScript を使用してブラウザの設定の変更や取得を行います。
          <br/><br/>
          Get-function は JavaScript を使用してブラウザの設定を PrefBar ボタンに読み込みます。この機能は PrefBar が最新の状態にするたびに実行されます。PrefBar がブラウザの設定値を PreBar ボタンに反映させるために必ず &quot;value&quot; という変数に現在の値を代入してください。
          <br/><br/>
          Set-function は JavaScript を使用して PrefBar ボタンの値をブラウザの設定値に代入します。この機能は PrefBar のボタンの状態が変更されるたびに (リストの項目が選択されたりチェックボックスのチェックが付いたり外されたりする) 実行されいます。PrefBar ボタンの値は &quot;value&quot; という名前の変数に収納されています。
        </dd>

        <dt>Init-function</dt>
        <dd>
          Init-function は JavaScript を入力して使用します。ここで入力されたコードはボタンの初期化時に実行されます。ここでいうボタンの初期化時にはブラウザの起動時だけでなく PrefBar のボタンデータベースへの変更時も含まれます。ですからここに入力されたコードはセッション中に1回だけ実行されるものではない事に気をつけるべきです。
        </dd>

        <dt>Framescript</dt>
        <dd>
          Framescript が必要とされる状況は限りなく少ないでしょう。そのためこの機能に関する情報はこの文章だけです。簡単に説明すると Framescript は分離プロセス上のタブで PrefBar を使用するためのものです。&quot;Framescript&quot; は &quot;content - process&quot; で動作します。Framescript だけを使用している場合 event - functions で &quot;CallFrameScript&quot; を使用して呼び出すことができます。関数は変数を通して &quot;Framescript&quot; に渡されます。&quot;CallFrameScript&quot; 関数の最初の引数は変数として Framescript に送られます。複数以上の値を扱うために配列やオブジェクトを使用したいと思うかもしれません。&quot;CallFrameScript&quot; 関数の2番目の引数には Framescript が実行後に呼び出されるコールバック関数を使用します。あなたが Framescript に戻り値を指定するなら、その変数はコールバック関数に送られます。非同期処理を行いたい時は &quot;SetValue&quot; を使用します。戻り値を必要としないのであれば &quot;CallFrameScript&quot; の2番目の引数に直接 &quot;SetValue&quot; を指定することもできます。
        </dd>

        <dt>表示名 &amp; 値</dt>
        <dd>
          メニューリスト形式のボタンでのみ使用出来ます。Prefstring で指定したブラウザへの設定の値と表示名を入力します。値に &quot;!RESET!&quot; と入れるならその設定はリセット (about:config で [リセット] を選択するのと同じ効果) が得られます。また表示名が入力されていない場合、その項目は無視され表示されません。
        </dd>

        <dt>URL</dt>
        <dd>
          クリックした時に表示するページの URL を入力します(これはリンクタイプでのみ使用できます)。
        </dd>

        <dt>ホットキー</dt>
        <dd>
          PrefBar ボタンに &quot;ホットキー&quot; を設定することで、キーボードからそのボタンの機能を呼び出せます。
        </dd>
      </dl>

      <h3 id="noeditbuttons">プリセットされたボタンを編集するべきではないのはなぜですか?</h3>
      <p>
        カスタマイズの一環としてプリセットされているボタンに変更を加えるべきではありません。仮にプリセットされたボタンに変更を加えたとしても PrefBar のアップデート時にプリセットされたボタンも最新のものへ上書きされるので、変更はすべて元に戻ってしまいます。もしプリセットされたボタンに変更を加えたい場合は、カスタマイズウィンドウで変更を加えたいボタンを右クリックしコンテキストメニュー内にある &quot;コピー&quot; をクリックして作られた複製に変更を加えて使用してください。
      </p>
      <p>ただし次の場合は除きます:</p>
      <ul>
        <li> <a href="#editbuttons">ボタンの編集方法</a> にある、使用するのにボタンの編集を前提としているもの。</li>
        <li>ボタンの表示名。<b>ボタンの表示名は、短くしたり、あなたが覚えやすいものといったように、好みに応じて自由に変更してください。</b></li>
        <li>もちろんあなたが自分で作ったボタンやインポートしたボタンはその対象ではありません。</li>
      </ul>
      <p>
        編集すべきでないボタンはヘルプページ内にあるボタンの一覧で知ることができます。もしボタンにバグを発見した場合は私に連絡をください。自分で修正して使い続けるべきではありません。PrefBar ボタンの修正は PrefBar チームが責任をもってやります。
      </p>

      <h3 id="editbuttons">ボタンの編集方法</h3>
      <p>
        いくつかのボタンの中には特殊な入力形式やプリセットされた変数を使用するものがあります。ここではそれら特殊なボタンの編集方法について説明します。
      </p>

      <dl>
        <dt><a name="editresize" href="buttons.xhtml#resize">画面の大きさ</a></dt>
        <dd>
          <p>
            画面の解像度を追加したい場合は次の形式で入力してください:
          </p>
          <p>
            <i>$WIDTH</i><b>x</b><i>$HEIGHT</i>
          </p>
          <p>
            ウィンドウの横幅と高さのどちらか片方だけを指定したい場合は、片方の値だけを入力する事で設定できます。例えば横幅だけを設定したい時は &quot;1024x&quot; と入力してください。
          </p>
        </dd>

        <dt><a name="edituseragent" href="buttons.xhtml#useragent">ユーザーエージェント</a></dt>
        <dd>
          次のふたつの方法でユーザーエージェントを追加できます:
          <dl>
            <dt>文字列を入力してユーザーエージェントを追加する</dt>
            <dd>
              <p>
                ユーザーエージェント文字列を入力することで、新しいユーザーエージェントを追加できます。例えば Linux 版 Mozilla 1.7.12 を追加する場合は次のように入力します:
              </p>
              <p>
                <b>Mozilla/5.0 (X11; U; Linux i686; de-AT; rv:1.7.12) Gecko/20050923</b>
              </p>
            </dd>
            <dt>JavaScript を使用してユーザーエージェントを追加する</dt>
            <dd>
              <p>
                JavaScript を使用することでブラウザのユーザーエージェントや名前にバージョン、さらに使用している OS を分割して入力できます。
              </p>
              <p>
                JavaScript を使用してユーザーエージェントを追加する場合、文字列の先頭は必ず &quot;js:&quot; で始めます。例えば Windows XP 版の Internet Explorer を追加する場合は次のように入力します:
              </p>
              <p>
                <b>js:useragent="Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)"; appname="Microsoft Internet Explorer"; appversion="4.0 (compatible; MSIE 6.0; Windows NT 5.1)"; platform="Win32";</b>
              </p>
            </dd>
          </dl>
        </dd>

        <dt><a name="editproxylist" href="buttons.xhtml#proxylist">プロキシを選択</a></dt>
        <dd>
          <p>
            [プロキシを選択] ボタンは、あなたが使用するプロキシサーバーを設定しないと使用することができません。次の形式で設定してください:
          </p>
          <p>
            <b>$SERVER</b>:<b>$PORT</b>
          </p>
          <p>
            次の形式で SOCKS プロキシサーバーを使用出来ます:
          </p>
          <p>
            socks:<b>$SERVER</b>:<b>$PORT</b>
          </p>
          <p>
            &quot;$SERVER&quot; にはサーバーの名前か IP アドレスが &quot;$PORT&quot; にはポート番号が入ります。 FTP/HTTP と SOCKS プロキシサーバー をリストに加えることができます。
          </p>
        </dd>

        <dt><a name="editlanglist" href="buttons.xhtml#langlist">言語識別子</a></dt>
        <dd>
          <p>
            言語識別子を自由に追加したり削除できます。
          </p>
        </dd>
      </dl>

      <h2 id="importexport">ボタンのインポートとエクスポート</h2>
      <p>
        &quot;インポート&quot; と &quot;エクスポート&quot; 機能を使って PrefBar ボタンを &quot;btn&quot; ファイルとして保存したり、逆に PrefBar へボタンをインポートできます。エクスポートしたファイルをインターネット上で配布することであなたが作ったボタンを多くの PrefBar ユーザーに配ることも可能です。
      </p>
      <dl>
        <dt>エクスポート</dt>
        <dd>
          PrefBar ボタンをエクスポートするにはカスタマイズダイアログでエクスポートしたいボタンを右クリックし &quot;エクスポート&quot; を選択してください。保存先とファイル名を指定して &quot;保存&quot; をクリックすると指定した保存先に &quot;btn&quot; 拡張子のファイルが作成されます。
        </dd>
        <dt>インポート</dt>
        <dd>
          &quot;btn&quot;　拡張子のファイルを簡単にインポートするにはカスタマイズダイアログで適当な PrefBar ボタンを右クリックし &quot;インポート&quot;  を選択して下さい。ファイルの選択画面でインポートしたい btn ファイルを選択し &quot;開く&quot; をクリックするとインポートが開始されます。もしインポートするボタンの &quot;Id&quot; が既に PrefBar で使用されている場合は上書きを行うか確認します。
        </dd>
      </dl>

      <h2 id="preferences">隠された設定</h2>
      <p>
        PrefBar の動作に影響を与えるいくつかの設定があります。今後この設定を変更するための GUI が用意されるかもしれませんが、about:config を使用して設定を変更する事ができます。
      </p>
      <dl>
        <dt><h3 id="preferences.plugintoggle.mode">extensions.prefbar.plugintoggle.mode</h3></dt>
        <dd>
          これは Firefox 23 以降のプラグインの動作を切り替えるチェックボックス (例えば PrefBar に標準で付属する Flash や Java 等のチェックボックス) 用のオプションです。
          <dl>
            <dt>0</dt><dd>&quot;動作させない&quot; と &quot;常に動作させる&quot; を切り替えます (初期設定)</dd>
            <dt>1</dt><dd>&quot;動作させない&quot; と &quot;毎回確認する&quot; を切り替えます</dd>
            <dt>2</dt><dd>&quot;毎回確認する&quot; と &quot;常に動作させる&quot; を切り替えます</dd>
          </dl>
        </dd>
      </dl>
    </div>
  