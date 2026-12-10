<h1>💭Anti Rounded Corners YouTubeUIとは？</h1>
<p>このカスタムCSSファイルは、2022年10月ごろから導入されてしまったYouTubeの角丸UIを以前のカクカクUI(YouTubeアプリのAPKのバージョンで言うと16.10辺り)に戻すカスタムCSSファイルです。</p>
<p>このカスタムCSSファイルは、<a href=https://m.youtube.com>モバイルブラウザ版YouTube(m.youtube.com)</a>を対象に作成されています。<a
        href=https://www.youtube.com>PCブラウザ版YouTube(www.youtube.com)</a>や、アプリ版YouTubeでは使用することができないのでご注意ください。</p>
<p>🛠開発/動作検証環境(故に動作確認済み環境)は以下の通りです。</p>
<ul>
    <li>ブラウザ(開発):Firefox Developer Edition 163.0b2(基本的には最新版)</li>
    <li>ブラウザ(デバッグ):Firefox Nightly 140.0a1(StylusとTampermonkeyが入る環境ならどのブラウザでも動くと思います)</li>
    <li>拡張機能：Stylus(カスタムCSSを読みこむのに必要)、Tampermonkey(JavaScriptで作られたスクリプトを動作させるのに必要)</li>
    <li>スマホ：Galaxy S22</li>
</ul>
<p>以前使用していた拡張機能</p>
<ul>
    <li>Stylebot(バージョン1.4まで使用されていました。カスタムCSSを動かす為の拡張機能です。現在はStylusに置き換えられています。)</li>
    <li>uBlock Origin(バージョン1.19まで使用していました。要素のブロック用です。現在は要素ブロックをカスタムCSSに混ぜ混んだ(display:none;を使用)為廃止されました。)</li>
</ul>
<h2>✨機能紹介</h2>

<h3>🔳YouTubeの角丸UIを抹消！！</h3>
<p>このCSSを適用すると、モダンな角丸UIを以前のカクカクしたUIに戻すことが出来ます！！</p>
<img src=assets/202612/demo/arcytui_demo_1.png alt="適用前後比較" width=500px>
<h5>
    ※Android版YouTubeアプリv16.10辺りを基にして作成しています。
</h5>
<br>

<h3>👍再生画面の評価ボタンやチャンネル情報が以前のスタイルに近い状態に！！</h3>
<p>
    高評価ボタンや低評価ボタンが以前の縦型のボタンになります！！<br>
    また、簡略化されすぎてアイコンのみになっていたチャンネル情報や登録者数の表示も復活します！！
</p>
<img src=assets/202612/demo/arcytui_demo_2.png alt="評価ボタンとチャンネル情報のUI比較" width=500px>
<h5>
    ※評価ボタンの配置変更はv1.56から実装しています。<br>
    ※チャンネル情報の配置変更はv1.54から実装しています。<br>
    ※登録者数が1万人以上のチャンネルにおいて、登録者数自体が1人単位で見えるようになるものではありません。<br>
    ※撮影したときに使用した動画の関係上、チャンネル登録ボタンが表示されていませんが、他の動画では正常に表示されます。
</h5>
<br>

<h3>⚡概要欄に素早くアクセス！！</h3>
<p>
    タイトルをタップした後さらにもう1回タップしなきゃいけないのは意味不明！！ということでタイトルをタップしたらその時点で概要欄がすべて見えるように改良しました！！<br>
    また、概要欄上側の窮屈な感じの表示の修正や、Geminiの要約機能の非表示機能も搭載しています！！
</p>
<img src=assets/202612/demo/arcytui_demo_3.png alt="概要欄のUI比較" width=500px>
<h5>
    ※素早くアクセスする機能はv1.3から実装しています。<br>
    ※概要欄ヘッダーの修正機能はv1.55から実装しています。<br>
    ※Gemini系の項目の非表示機能はv1.48から実装しています。
</h5>
<br>

<h3>🔠縦長なフォントを無効化！！</h3>
<p>2026年7月頃～から報告が上がっている縦長なフォント(YouTube Marquee)を無効化し、従来のRobotoに戻せます！！</p>
<img src=assets/202612/demo/arcytui_demo_4.png alt="概要欄でのフォント比較" width=500px>
<h5>
    ※v1.55から実装しています。
</h5>
<br>

<h2>📲導入方法(v1.57～)</h2>

<ol start="0">
    <li>
        あらかじめ使用するブラウザに<a href="https://addons.mozilla.org/ja/firefox/addon/styl-us/">Stylus</a>と<a
            href="https://addons.mozilla.org/ja/firefox/addon/tampermonkey/">Tampermonkey</a>をインストールします。<br>
        また、YouTubeアプリの「対応するリンクを開く」設定を無効化してください。<br>
        <h5>※リンク先はFirefox Add-onsです。</h5>
    </li>
    <li>
        <a
            href="https://userstyles.world/style/21139/anti-rounded-corners-youtubeui">こちら</a>からUserStyles.worldのArcYTUIのページに移動します。
    </li>
    <li>
        リンク先に飛ぶとこのようなページが表示されます。<br>
        <img src="assets/202612/install/arcytui_install_1.png" alt="UserStyles.worldにあるArcYTUIのページ" height="500">
    </li>
    <li>
        左下の「Install」をクリックします。<br>
        <img src="assets/202612/install/arcytui_install_2.png" alt="左下のInstallを強調している画像" width="500">
    </li>
    <li>
        クリックするとこのようにStylusが起動します。<br>
        <img src="assets/202612/install/arcytui_install_3.png" alt="Stylusが立ち上がった画面" height="500">
    </li>
    <li>
        左上の「インストール」をクリックします。<br>
        <img src="assets/202612/install/arcytui_install_4.png" alt="左上のインストールを強調している画像" width="500"><br>
        <h5>※「暗い/明るいモード設定」は必ず「なし」に設定してください。<br>
            「暗い」または「明るい」に設定すると正常に動作しない可能性があります。</h5>
    </li>
    <li>
        「スタイルがインストールされています」と表示されればカスタムCSSの導入は完了です。<br>
        <img src="assets/202612/install/arcytui_install_5.png" alt="カスタムCSSのインストールが完了した画面" width="500">
    </li>
    <li>
        <a
            href="https://github.com/LixyChino/Anti-Rounded-Corners-YouTubeUI/releases">Releases内</a>の最新バージョンの「Assets」の中にある「ArcYTUI.Loader-x.x.user.js」をタップします。<br>
        <img src="assets/202612/install/arcytui_install_6.png" alt="Assets内のArcYTUI Loaderを強調している画像" height="500"><br>
        <h5>※ここより下にある「ArcYTUI_1-0.1.1.user.js」などの個別のスクリプトは原則インストール不要です。<br>
            スクリプトを個別にインストールしたい場合などにのみ使用します。</h5>
    </li>
    <li>
        タップすると以下のような画面が表示されます。<br>
        <img src="assets/202612/install/arcytui_install_7.png" alt="Tampermonkeyのスクリプトインストール確認画面" height="500">
    </li>
    <li>
        左下にある「インストール」をタップします。<br>
        <img src="assets/202612/install/arcytui_install_8.png" alt="左下にあるインストールを強調している画像" width="500">
    </li>
    <li>
        インストールが完了しても特に完了画面は表示されませんが、インストール画面が閉じればArcYTUI Loaderの導入は完了です。
    </li>
</ol>
<p>以上で導入は終了です。お疲れさまでした。</p>

<h2>🎯あると便利なWebアプリ版</h2>
<p>Anti Rounded Corners YouTubeUIにはWebアプリ版が用意されています。<br>Webアプリ版を使用すると、より一層アプリ版を使用しているような使い心地になります。</p>
<p>Webアプリ版は以下の手順を踏むことでインストールすることができます。</p>
<ol>
    <li>まず、以下のリンク先に飛ぶ。<br><a href="https://lixychino.github.io/arcytui/">https://lixychino.github.io/arcytui/</a></li>
    <li>YouTubeアプリの起動画面風の画面が表示されるので、右下の点3つのアイコンをタップする。</li>
    <img src="assets/arcytui_install_1.jpg" alt="Webアプリ" height=500px>
    <li>少し下にスライドして、「ホーム画面に追加」(または「ホーム画面にアプリを追加」)をタップする。</li>
    <img src="assets/arcytui_install_2.jpg" alt="Webアプリ" height=500px>
    <li>(Galaxyの場合)「ホーム画面に追加しますか？」というポップアップが表示されたらホーム画面の好きな場所にアイコンを追加する。</li>
    <img src="assets/arcytui_install_3.jpg" alt="Webアプリ" height=500px>
    <p>これでWebアプリ版のインストールは完了です。お疲れさまでした。</p>
    <p>起動してみるとこのような画面が表示されます。</p>
    <img src="assets/arcytui_install_4.jpg" alt="Webアプリ" height=500px>
    <p>3秒経過後、自動的にYouTubeへリダイレクトされます。</p>
    <img src="assets/arcytui_install_5.jpg" alt="Webアプリ" height=500px>
    <h3>注意点</h3>
    <ul>
        <li>手順2～3は<span sytle="color:red;">3秒以内</span>に行ってください。<br>(正確にはYouTubeにリダイレクトされる前)</li>
        <li>手順4で、以下のような画面が表示されたときは失敗です。もう一度手順1からやり直してください。</li>
        <img src="assets/arcytui_install_6.jpg" alt="Webアプリ" height=500px>
    </ul>
</ol>
<h2>🔄Anti Rounded Corners YouTubeUIの自動更新について</h2>
<p>バージョン1.32からUserStyles.worldを用いた自動アップデートが利用可能となりました。</p>
<p>
    <s>なお、対応しているのはメインのカスタムCSSファイルのみです。Tampermonkeyのスクリプトはこの方法ではアップデートできません。</s><br>
    2026年11月26日に導入されたArcYTUI Loaderの実装によりTampermonkeyのスクリプトの自動更新にも対応しました。
</p>
<p>Release内で公開されているZIPファイルから手動でインストールした場合は、この機能はご利用いただけません。</p>
<p>スクリプトの場合、Assets内の「ArcYTUI_○-0.x.user.js」から個別にインストールした際は自動更新することができません。</p>
<p>デフォルトでは、24時間に1回更新をチェックし、更新が存在した場合は自動的に更新されるという設定になっています。</p>
<p>更新間隔は、Stylusの管理画面→設定アイコン→「更新設定」から変更できます。</p>
<p>すぐに更新の有無を確認するには、Stylusの管理画面のスタイル一覧→「Anti Rounded Corners
    YouTubeUI」の右側にある3つのアイコンのうち、一番右側の更新アイコン(環境によっては「更新をチェック」)を押してください。</p>
<img src=assets/ytui_autoupdate_1.jpg width=500px>
<p>自動更新を無効化するには、Stylusの管理画面のスタイル一覧→「Anti Rounded Corners YouTubeUI」→「スタイル設定」→「更新をチェック」のチェックを外してください。</p>
<img src=assets/ytui_autoupdate_2.jpg width=500px>
<p>
    Tampermonkeyのスクリプトは、「設定」→「ArcYTUIの設定」→「スクリプト」の中のバージョンの部分の表示が「最新（v0.x）」となっている場合、アップデートが配信された際に自動で更新されます。<br>
    自動更新を無効化したい場合は、このバージョンの部分を「最新（v0.x）」と書かれていないものにすれば自動更新を無効化できます。
</p>

<details>
    <summary><b>手動での更新方法(非推奨)</b></summary>
    <p>古いバージョンを利用したい場合や、その他何らかの理由などで、ZIPファイル内のCSSファイルから直接導入/更新をする場合は、以下の方法をご利用ください。</p>
    <ol>
        <li>「Releases」から最新のファイルをダウンロードする。</li>
        <li>ファイルエディターからでもなんでもいいのでダウンロードしたzipファイルを解凍する。</li>
        <li>
            解凍したら、「Anti Rounded Corners YouTubeUI_v1.x.txt」というtxtファイルと、<br>
            「ArcYTUI Loader-1.x.user.js」(v1.57～)、<br>
            「ArcYTUI_〇-0.x.user.js」(v1.35～)、<br>
            「Enable viewport in YouTube Studio_0.1.user.js」(v1.33,v1,34)、<br>
            「uBlock」フォルダ(v1.19以前)ができます。
        </li>
        <li>
            「Anti Rounded Corners YouTubeUI_v1.x」というtxtファイルの中にcssが入っているので、内容をすべて選択し、クリップボードにコピーする。</li>
        <li>Firefox Betaを開いて、「Stylus」→ 右上の点３つ→「アドオン」→「Stylus」→「管理」→Anti Rounded Corners
            YouTubeUIを記載したスタイルの名前をタップします(この段階でデスクトップサイトを有効化しておいてください。)。</li>
        <li>「インポート」をタップします。</li>
        <img src=assets/css_apply_1.jpg width=500px>
        <li>するとこのような入力画面が表示されます。ここに先ほどコピーしたCSSファイルの内容を貼り付けてください。</li>
        <img src=assets/css_apply_2.jpg width=500px>
        <li>完了したら「スタイルを上書き」をタップしてください。</li>
        <img src=assets/css_apply_3.jpg width=500px>
        <li>最後に「保存」をタップして完了です！！</li>
        <img src=assets/css_apply_4.jpg width=500px>
        <li>
            新規導入の場合は、「<a href="#導入方法v157">導入方法</a>」の7番以降の手順も行ってください。<br>
            (v1.57以降を手動インストールする場合です。v1.20～v1.56は「導入方法(v1.32～v1.56)」の6番以降の手順、<br>
            v1.19以前のバージョンは「バージョン1.19以前の導入方法」の8番以降の手順を行ってください。)
        </li>
    </ol>
    <h3>Tampermonkeyのスクリプト</h3>
    <p>
        各ReleasesのAssetsの中にある.jsファイルをタップすると、自動的にTampermonkeyが開きます。
        <br>更新するか聞かれるので「更新」を押してください。
        <br>これでスクリプトの更新は完了です。
    </p>
</details>
<h2>⚠Anti Rounded Corners YouTubeUIの注意点</h2>
<ul>
    <li>通知バーはモバイルブラウザ版YouTubeの仕様上見ることが出来ません。</li>
    <li><s>全画面表示にするとブラウザを再起動するまでホームの下のタブが消えます。</s><br>Firefoxの更新で解決しました。</li>
    <li><s>事前にアンビエントモード(シネマティックライティング)をオフにしておく必要があります。(遅くてもカスタムCSSを適用する前までには)</s><br>v1.28でカスタムCSSの追加によりアンビエントモードを有効化したままでもアンビエントモードを無効化できるようになりました。<br>ですが、たまに動作しないこともあるので事前に無効化することを推奨します。
    </li>
    <li>素人が自分用に作ったものなのでバグ多めです。たまに修正しますが、完全に直せるわけではないのでご了承ください。</li>
    <li>まともな仕上がりになっているのはv1.5以降です。それ以前は実質ベータ版だとお考え下さい(v0.xとかじゃないけど)。</li>
    <li>現時点ではダークモード以外には対応していません。ライトモードを使用している方ごめんなさい。</li>
    <li><s>仕様上、2本以上の広告が流れる際の「1/2」などの表示には対応していません。ご了承ください。</s><br>YouTube側の仕様変更により表示されるようになりました。</li>
    <li>このカスタムCSSは日本語版向けに制作されています。他の言語には対応していません。ごめんなさい。This CSS file is only available in Japanese.</li>
    <li>低評価の表示にはAnarios & JRWR様が制作した「Return YouTube Dislike」(Tampermonkey版)を使用しています。</li>
    <li>もしかしたら環境によっては動かないかもしれません。ゆるして</li>
    <li>一部のスクリプトにinnerHTMLを使用しているため、innerHTMLの実行がブロックされる環境では一部機能が動かない可能性があります。</li>
    <li>iOS環境ではStylusに該当する拡張機能が存在しない(@-moz-documentと個別のURL設定に対応したカスタムCSS管理ができるものがない)ため動かないと思います。<br>
        2026年12月現在、iOS環境への対応を目標にアプリ版の開発も進めています。お楽しみに</li>
</ul><br>
<h2>©クレジット表記</h2>
<p>このCSSの一部にはクリエイティブコモンズやその他クレジット表記が必要なコンテンツが含まれています。<br>それらの表記を追加しています。</p>
<h3>使用API</h3>
<table>
    <thead>
        <th>用途</th>
        <th>API名</th>
        <th>作者</th>
        <th>配布元</th>
    </thead>
    <tbody>
        <tr>
            <td>
                <p>低評価数の取得</p>
            </td>
            <td>
                <a href="https://returnyoutubedislike.com" class="text-underline font-size-sm" target="_blank">Return
                    YouTube Dislike(API)</a>
            </td>
            <td>
                Anarios & JRWR
            </td>
            <td>
                <a href="https://www.returnyoutubedislike.com/" target="_blank" rel="noopener noreferrer">Return YouTube
                    Dislike</a>
            </td>
        </tr>
    </tbody>
</table>

<h3>アイコン類</h3>
<table>
    <thead>
        <tr>
            <th>用途</th>
            <th>アイコン名</th>
            <th>作者</th>
            <th>配布元</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>履歴アイコン</td>
            <td>
                <a href="https://iconscout.com/icons/history" target="_blank" rel="noopener noreferrer">History</a>
            </td>
            <td>
                <a href="https://iconscout.com/contributors/icon-stockes" target="_blank"
                    rel="noopener noreferrer">Stockes Design</a>
            </td>
            <td><a href="https://iconscout.com" target="_blank" rel="noopener noreferrer">IconScout</a></td>
        </tr>
        <tr>
            <td>再生リストへ保存のアイコン(v1.28～)</td>
            <td>
                <a href="https://iconscout.com/icons/library-add" target="_blank" rel="noopener noreferrer">library
                    add</a>
            </td>
            <td>
                <a href="https://iconscout.com/contributors/graphic-room" target="_blank"
                    rel="noopener noreferrer">Venus</a>
            </td>
            <td><a href="https://iconscout.com" target="_blank" rel="noopener noreferrer">IconScout</a></td>
        </tr>
        <tr>
            <td>チェックマーク</td>
            <td>
                <a href="https://iconscout.com/icons/check" target="_blank" rel="noopener noreferrer">check</a>
            </td>
            <td>
                <a href="https://iconscout.com/contributors/google-inc" target="_blank" rel="noopener noreferrer">Google
                    Inc.</a>
            </td>
            <td>
                <a href="https://iconscout.com" target="_blank" rel="noopener noreferrer">IconScout</a>
            </td>
        </tr>
        <tr>
            <td>詳細を表示するときの下アイコン</td>
            <td>
                <a href="https://iconscout.com/icons/down" target="_blank" rel="noopener noreferrer">下</a>
            </td>
            <td>
                <a href="https://iconscout.com/jp/contributors/lucia-gonzalez/:asset" target="_blank"
                    rel="noopener noreferrer">Lucía González</a>
            </td>
            <td><a href="https://iconscout.com" target="_blank" rel="noopener noreferrer">IconScout</a></td>
        </tr>
        <tr>
            <td>送信アイコン</td>
            <td>
                <a href="https://iconscout.com/icons/send" target="_blank" rel="noopener noreferrer">送信</a>
            </td>
            <td>
                <a href="https://iconscout.com/jp/contributors/google-inc/:assets" target="_blank"
                    rel="noopener noreferrer">Google Inc.</a>
            </td>
            <td>
                <a href="https://iconscout.com" target="_blank" rel="noopener noreferrer">IconScout</a>
            </td>
        </tr>
        <tr>
            <td>ダウンロードアイコン</td>
            <td>
                <a href="https://iconscout.com/icons/download" target="_blank" rel="noopener noreferrer">ダウンロード</a>
            </td>
            <td>
                <a href="https://iconscout.com/jp/contributors/parul/:assets" target="_blank"
                    rel="noopener noreferrer">Parul Gupta</a>
            </td>
            <td><a href="https://iconscout.com" target="_blank" rel="noopener noreferrer">IconScout</a></td>
        </tr>
    </tbody>
</table>

<h3>過去に使用していたアイコン(バージョンアップに伴い使用しなくなったアイコン)</h3>
<table>
    <thead>
        <tr>
            <th>用途</th>
            <th>アイコン名</th>
            <th>作者</th>
            <th>配布元</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>再生リストのアイコン(不明)</td>
            <td>Library Add</td>
            <td><a href="https://commons.wikimedia.org/wiki/File:Ic_library_add_48px.svg" target="_blank">Google
                    Inc.</a></td>
            <td><a href="http://www.apache.org/licenses/LICENSE-2.0" target="_blank">Apache License 2.0</a></td>
        </tr>
        <tr>
            <td>履歴アイコン(不明)</td>
            <td>History (CoreUI Icons v1.0.0)</td>
            <td><a href="https://commons.wikimedia.org/wiki/File:History_(CoreUI_Icons_v1.0.0).svg"
                    target="_blank">CoreUI</a></td>
            <td><a href="https://creativecommons.org/licenses/by/4.0" target="_blank">CC BY 4.0</a></td>
        </tr>
        <tr>
            <td>ユーザーアイコン(v1.25～v1.37)</td>
            <td><a href="https://iconscout.com/icons/user" target="_blank" rel="noopener noreferrer">User</a></td>
            <td><a href="https://iconscout.com/jp/contributors/dalpattapaniya/:assets" target="_blank">Dalpat
                    Prajapati</a></td>
            <td><a href="https://iconscout.com" target="_blank" rel="noopener noreferrer">IconScout</a></td>
        </tr>
        <tr>
            <td>再生リストのアイコン(v1.16～v1.27)</td>
            <td>
                <a href="https://iconscout.com/icons/add-playlist" target="_blank" rel="noopener noreferrer">add
                    playlist</a>
            </td>
            <td>
                <a href="https://iconscout.com/contributors/google-inc" target="_blank" rel="noopener noreferrer">Google
                    Inc.</a>
            </td>
            <td>
                <a href="https://iconscout.com" target="_blank" rel="noopener noreferrer">IconScout</a>
            </td>
        </tr>
    </tbody>
</table>

<h3>以下旧バージョン向けの説明</h3>
<details>
    <summary>
        <b>📲導入方法(v1.32～v1.56)</b>
    </summary>
    <ol start="0">
        <li>あらかじめFirefox BetaまたはFirefox Nightlyに<a
                href="https://addons.mozilla.org/ja/firefox/addon/styl-us/">Stylus</a>と<a
                href="https://addons.mozilla.org/ja/firefox/addon/tampermonkey/">Tampermonkey</a>をインストールします。<br>また、YouTubeアプリの「対応するリンクを開く」設定を無効化してください。
        </li>
        <li><a
                href="https://userstyles.world/style/21139/anti-rounded-corners-youtubeui">こちら</a>からUserStyles.worldのAryYTUIのページに飛ぶ。
        </li>
        <li>リンク先に飛ぶとこのようなページが表示されます。</li>
        <img src="assets/ytui_update1.png" alt="更新" width=500px>
        <li>右下の「Install」をクリックします。</li>
        <img src="assets/ytui_update2.png" alt="更新" width=500px>
        <li>クリックするとこのようにStylusが起動します。</li>
        <img src="assets/ytui_update3.png" alt="更新" width=500px>
        <li>左上の「インストール」をクリックします。</li>
        <img src="assets/ytui_update4.png" alt="更新" width=500px>
        <p>「スタイルがインストー­ルされています」と表示されれば完了です。お疲れさまでした。</p>
        <img src="assets/ytui_update5.png" alt="更新" width=500px>
        <li>「<a href="https://github.com/LixyChino/Anti-Rounded-Corners-YouTubeUI/releases">Releases</a>」から最新のリリースを確認する。
        </li>
        <li>最新のリリースの「Assets」の中にある「ArcYTUI_○-0.x.user.js」をすべてTampermonkeyにインストールする。</li>
        <li><a href=https://greasyfork.org/en/scripts/436115-return-youtube-dislike/code>こちらのリンク</a>からReturn YouTube
            Dislike(Tampermonkey版)のインストール画面へ行く。</li>
        <li>「Install this sctipt」をタップする。</li>
        <li>「インストール」をタップする。</li>
    </ol>
    <p>以上で導入は終了です。お疲れさまでした。</p>
</details>

<details>
    <summary>
        <b>バージョン1.19以前の導入方法</b>
    </summary>
    <p>バージョン1.20以降では要素のブロックに「display:none;」を使用していますが、バージョン1.19以前の場合uBlock
        Originを使用して要素をブロックしていました。<br>その為最新バージョンのインストール工程に加えてuBlock Originのセットアップ工程も必要です。</p>
    <ol start="0">
        <li>あらかじめFirefox BetaにStylusとuBlock OriginとTampermonkeyをインストールします。</li>
        <li>「Releases」から最新のファイルをダウンロードする。</li>
        <li>ファイルエディターからでもなんでもいいのでダウンロードしたzipファイルを解凍する。</li>
        <li>解凍したら「uBlock」フォルダと「Anti Rounded Corners YouTubeUI_v1.x」というtxtファイルができます。</li>
        <li>「Anti Rounded Corners YouTubeUI_v1.x」というtxtファイルの中にcssが入っているので、内容をすべて選択し、クリップボードにコピーする。</li>
        <li>Firefox
            Betaを開いて、右上の点３つ→「アドオン」→「Stylus」→「管理」→「スタイルを新規作成」の順にタップする。(この段階でデスクトップサイトを有効化しておいてください。そうしないと「スタイルに追加」が上手く押せないんですよね)
        </li>
        <li>「インポート」をタップして、「Mozilla形式のコードを貼り付ける」というものが出たら、そこに先ほどコピーしたcssをペーストする。</li>
        <li>「スタイルに追加」をタップして、左上の「保存」をタップする。</li>
        <li>右上の点３つ→「アドオン」→「uBlock Origin」→「ダッシュボードを開く」をタップ</li>
        <li>上の「マイフィルター」をタップする。</li>
        <li><img src=assets/ublock_demo_1.jpg alt="インポート" width=50px>このアイコンをタップする。</li>
        <li>「ublock_arcytui_v1.x」という名前のtxtファイルを選択する。</li>
        <li>マイルールが追加されたのを確認したら左上のチェックボタンをタップする。</li>
        <li><a href=https://greasyfork.org/en/scripts/436115-return-youtube-dislike/code>こちらのリンク</a>からReturn YouTube
            Dislike(Tampermonkey版)のインストール画面へ行く。</li>
        <li>「Install this sctipt」をタップする。</li>
        <li>「インストール」をタップする。</li>
    </ol>
    <p>以上で導入は終了です。お疲れさまでした。</p>
</details>

<details>
    <summary>
        <b>uBlock Originを使用しているバージョン(～v1.19)の注意点</b>
    </summary>
    <ul>
        <li>uBlock Originの「フィルターリスト」の以下の項目(主に広告ブロッカー)は必ず無効にしてください。 </li>
        <li>uBlock filters - Ads</li>
        <li>AdGuard - Ads</li>
        <li>AdGuard - Mobile Ads</li>
        <li>EasyList</li>
        <li>AdGuard Tracking Protection</li>
        <li>AdGuard URL Tracking Protection</li>
        <li>Peter Lowe's Ad and tracking server list</li>
        <li>jp: AdGuard Japanese</li>
        <p>これら以外にも広告ブロッカーだと思うものは無効にしておくことを推奨します。なぜなら、YouTubeは広告ブロッカーを使用していると再生をブロックしてくるからです。(モバイルブラウザ版はやったことないのでわからないけど少なくともPCブラウザ版では摘発されました)
        </p>
    </ul>
</details>
