---
theme: default
title: 竹プロさんの思考をトレースしたNumbersシステムを作りたい
info: ナンバーズカンファレンス2026 · すー
lang: ja
layout: none
aspectRatio: 16/9
canvasWidth: 1000
colorSchema: light
favicon: "data:,"
fonts:
  provider: none
transition: none
---

<div class="frame dark cover">
  <div class="eyebrow">ナンバーズカンファレンス2026</div>
  <div class="cover-numbers" aria-hidden="true">941</div>
  <h1 aria-label="竹プロさんの思考をトレースしたNumbersシステムを作りたい">竹プロさんの思考をトレースした<br>Numbersシステムを作りたい</h1>
  <p class="byline">すー</p>
</div>

<!--
**0:00–0:15**

941を見て、何を思い浮かべますか。竹プロさんはこの数字で何着もTシャツを作りました。その作例を手がかりに、名前から数字のデザインを作る仕組みを考えました。
-->

---
layout: none
clicks: 1
---

<div class="frame dark time-slide">
  <h2><span class="tabular">941</span> を、時刻として読む。</h2>
  <div class="time-composition" :class="{ 'is-time': $clicks > 0 }">
    <div class="time-display tabular" :aria-label="$clicks > 0 ? '9時41分' : '941'">
      <span>9</span><span class="colon" aria-hidden="true"></span><span>41</span>
    </div>
    <div class="clock" aria-hidden="true">
      <span v-for="tick in 12" :key="tick" class="clock-tick" :style="{ rotate: tick * 30 + 'deg' }"></span>
      <span class="hand minute"></span>
      <span class="hand hour"></span>
      <span class="hub"></span>
    </div>
  </div>
  <p class="caption muted">竹プロさんの制作記より · 時計は発表用の模式図</p>
</div>

<!--
**0:15–0:50**

941は櫛井さんの数字です。竹プロさんは、ポッドキャストのコミュニティでこの数字をよく見かけ、夢で見たTシャツの案を起きてすぐ描き留めたそうです。

[click] 最初の一着は、針が9時41分を指す時計でした。見慣れた数字を時刻として読み直すと、時計というモチーフが見えてきます。櫛井さんを知っている人には、その人の数字にも見えます。
-->

---
layout: none
---

<div class="frame paper variations">
  <h2>同じ数字で、<br>見せ方を変える。</h2>
  <div class="material-grid">
    <figure>
      <div class="material-art lcd tabular" aria-label="液晶の941">941</div>
      <figcaption>計算機の液晶</figcaption>
    </figure>
    <figure v-click="1" class="flipping">
      <div class="material-art flap tabular" aria-label="パタパタ時計の941">
        <span>9</span><span>4</span><span>1</span>
      </div>
      <figcaption>パタパタ時計</figcaption>
    </figure>
    <figure v-click="2">
      <div class="material-art matches" role="img" aria-label="マッチ棒で組んだ941">
        <span v-for="(segments, digitIndex) in [['top', 'upper-left', 'upper-right', 'middle', 'lower-right', 'bottom'], ['upper-left', 'upper-right', 'middle', 'lower-right'], ['upper-right', 'lower-right']]" :key="digitIndex" class="match-digit">
          <span v-for="segment in segments" :key="segment" class="match" :class="segment"></span>
        </span>
      </div>
      <figcaption>マッチ棒</figcaption>
    </figure>
  </div>
  <p class="takeaway" v-click="3">数字が自然に現れる場所を探す。</p>
  <p class="caption muted">竹プロさんの作例から3つ · 図は発表用に作成</p>
</div>

<!--
**0:50–1:15**

941の初期の図案は7つです。これは、そのうちの一つ、計算機の液晶です。

[click] パタパタ時計。

[click] マッチ棒の線でも、941を組めます。

[click] 作例を見て、数字が自然に現れる場所を探すと、同じ数字でもいくつも図案が作れそうだと考えました。
-->

---
layout: none
clicks: 1
---

<div class="frame paper tilt-slide">
  <h2>傾きにも、<span class="tabular">941</span>。</h2>
  <div class="tilt-composition" :class="{ 'is-tilted': $clicks > 0 }">
    <div class="tilt-sample" role="img" :aria-label="$clicks > 0 ? '上端が右に9.41度傾いた941' : '垂直な941'">
      <span class="tilt-digits tabular" aria-hidden="true">941</span>
    </div>
    <div class="tilt-guide">
      <p class="tilt-measure" v-click="1"><strong class="tabular">9.41°</strong><span>垂直から右へ</span></p>
      <div class="tilt-lines" aria-hidden="true"><span></span><span></span></div>
    </div>
  </div>
  <p class="caption muted">竹プロさんの941 Tシャツより · 発表用の模式図</p>
</div>

<!--
**1:15–1:35**

櫛井さんは、竹プロさんが作った941 Tシャツに、数字を傾ける仕掛けがあったと話しています。

[click] その角度が9.41度です。試作では、上下を水平に保って字の上端を右に傾け、この角度を初期値にしました。
-->

---
layout: none
---

<div class="frame dark cases">
  <h2>名前から、数字の手がかりを探す。</h2>
  <div class="case-grid">
    <div class="case">
      <p class="case-label">えびさんの字形</p>
      <p class="case-start">えび</p>
      <figure class="ebi-example" v-click="1">
        <div class="ebi-glyph" role="img" aria-label="数字と横線で『えび』を描いた右傾の字形">
          <span class="ebi-bar"></span>
          <span class="ebi-dot"></span>
          <span class="ebi-dot"></span>
          <span class="ebi-e"></span>
          <span class="ebi-bi-left"></span>
          <span class="ebi-bi-base"></span>
          <span class="ebi-bi-right"></span>
        </div>
        <figcaption class="ebi-caption">模式図 · 本人の表記 <span class="tabular">-727-7- -</span></figcaption>
      </figure>
    </div>
    <div class="case">
      <p class="case-label">wabiさんの活動名</p>
      <p class="case-start">俺の勉強会</p>
      <p class="case-number tabular" v-click="2"><span class="case-reading">おれ →</span> 00</p>
      <p class="case-caption" v-click="2">活動の名前から、数字が生まれる。</p>
    </div>
    <div class="case">
      <p class="case-label">名前の読み</p>
      <p class="case-start">しょうご → 正午</p>
      <p class="case-number tabular" v-click="3">12:00</p>
    </div>
  </div>
  <p class="own-number" v-click="4">すー → 四暗刻（スーアンコー）の「四」 → <strong class="tabular">4</strong></p>
  <p class="caption muted">ソラの字形 <strong class="tabular">7-7</strong> · 竹プロさんは「巧」の形から <strong class="tabular">25</strong> · ナンバーズのDiscordより</p>
</div>

<!--
**1:35–2:20**

名前から数字を考える入口も、Discordで探しました。竹プロさんは「巧」の形から25。ソラさんの7-7は、二つの7の切り欠きを変えると「ソ」と「ラ」に見えます。

[click] えびさんは、数字と横線で濁点まで作っています。

[click] wabiさんの00は、活動名の「俺の勉強会」から。

[click] しょうごさんは、同じ音の「正午」から12時。

[click] 僕の「すー」は、麻雀で使う中国語由来の読みから4にしました。音と形をそれぞれ手がかりにすると、名前からもいくつか候補が出せそうです。
-->

---
layout: none
---

<div class="frame paper input-flow">
  <p class="eyebrow">Number Studio</p>
  <h2>「マサ」から、3通りの候補を出す。</h2>
  <div class="candidate-examples">
    <div class="candidate-example" v-click="1">
      <h3>語呂合わせ</h3>
      <strong class="tabular">03</strong>
      <p>ま → 0 ／ さ → 3</p>
    </div>
    <div class="candidate-example" v-click="2">
      <h3>字形</h3>
      <strong class="tabular">7/-11</strong>
      <p>マ → 7/ ／ サ → -11</p>
    </div>
    <div class="candidate-example" v-click="3">
      <h3>語呂＋字形</h3>
      <strong class="tabular">7/3</strong>
      <p>マ → 7/ ／ さ → 3</p>
    </div>
  </div>
  <p class="caption muted">Number Studioで「マサ」を入力したときの候補</p>
</div>

<!--
**2:20–3:10**

そこでNumber Studioでは、名前を読みと字形の両方から見ます。「マサ」を入れると、同じ入力から3通りの案が出ます。

[click] 語呂合わせ。「ま」は丸の0、「さ」は三の3で03。

[click] 字形。「マ」は7と斜線、「サ」は横線と二本の1で組んで7/-11。

[click] 組み合わせると、マだけ字形にして、さは3と読む7/3が出ます。「ごとう」のように読みが合えば510が先に出ます。一つの候補で使う語呂は一言語に揃え、かなコードは最後に出します。
-->

---
layout: none
---

<div class="frame dark">
  <h2>数字の字形に、点と輪を足す。</h2>
  <div class="kana-steps-grid">
    <section aria-labelledby="kana-marks">
      <h3 id="kana-marks">濁音と半濁音</h3>
      <div class="kana-tiles">
        <figure>
          <img src="/kana-ha.png" alt="数字の線で描いた、はとハ">
          <figcaption>は・ハ<span>元の字形</span></figcaption>
        </figure>
        <figure v-click="1">
          <img src="/kana-ba.png" alt="元の字形の右上に二点を足した、ばとバ">
          <figcaption>ば・バ<span>点を2つ</span></figcaption>
        </figure>
        <figure v-click="2">
          <img src="/kana-pa.png" alt="元の字形の右上に四角い輪を足した、ぱとパ">
          <figcaption>ぱ・パ<span>0の輪</span></figcaption>
        </figure>
      </div>
    </section>
    <section aria-labelledby="kana-sokuon">
      <h3 id="kana-sokuon">促音</h3>
      <div class="kana-tiles">
        <figure>
          <img src="/kana-tsu.png" alt="数字の線で描いた、つとツ">
          <figcaption>つ・ツ<span>元の字形</span></figcaption>
        </figure>
        <figure v-click="3">
          <img src="/kana-small-tsu.png" alt="元の字形を縮めて下を揃えた「っ」と「ッ」">
          <figcaption>っ・ッ<span>72%・下揃え</span></figcaption>
        </figure>
      </div>
    </section>
  </div>
  <p class="caption muted">Number Studioの太字から抜粋 · 上段はひらがな、下段はカタカナ · 右に9.41°</p>
</div>

<!--
**3:10–3:45**

数字のパーツで名前の形を作ると、えびさんのように濁点も必要です。ひらがなとカタカナの両方で扱えるように、印を重ねる処理を共通にしました。

[click] 「は」「ハ」の右上に点を二つ置くと「ば」「バ」。

[click] 0に見立てた四角い輪を足すと「ぱ」「パ」。

[click] 小さい「っ」「ッ」は元の形を72%に縮め、下を揃えました。これで名前の字形を作る部品が揃ってきました。

補足（質疑用）

- 破裂音を含むか行・た行の基本字形と濁音・半濁音に対応しました。「っ」「ッ」は促音です。
- 半角の「ﾊﾟｯ」は「パッ」に、別々に入力された「か」と濁点は「が」に正規化してから候補を探します。
- 「は」は単独だと語呂の8が出るため、スライドでは「はつ」の字形案から、最初の字形を抜き出しました。
- [ひらがなの濁点・半濁点などの対応表](https://numbers-name-studio.pages.dev/hiragana-sounds-sheet.png) · [カタカナの対応表](https://numbers-name-studio.pages.dev/katakana-sheet.png)
-->

---
layout: none
---

<div class="frame dark outputs">
  <h2><span class="tabular">7/3</span> を、4通りに描く。</h2>
  <div class="output-grid">
    <figure>
      <img src="/card-dot.png" width="1200" height="750" alt="ドット表示の7/3。マサのカード">
      <figcaption>ドット表示</figcaption>
    </figure>
    <figure v-click="1" class="flipping">
      <img src="/card-flip.png" width="1200" height="750" alt="フリップ時計風の7/3。マサのカード">
      <figcaption>フリップ時計</figcaption>
    </figure>
    <figure v-click="2">
      <img src="/card-type.png" width="1200" height="750" alt="マを字形で、サを数字の3で描いた太字のカード">
      <figcaption>太字</figcaption>
    </figure>
    <figure v-click="3" class="shape-output">
      <img src="/card-shape.png" width="1200" height="750" alt="7/3を繰り返し並べて、マサの形を描いたカード">
      <figcaption>名前の字形</figcaption>
    </figure>
  </div>
  <p class="caption muted">Number Studioの実出力 · 由来を添えてPNGで保存</p>
</div>

<!--
**3:45–4:20**

マサの候補から7/3を選びました。941の図案を見たときと同じように、数字を固定して見せ方を変えます。まずはドット表示。

[click] 板の継ぎ目が見えるフリップ時計。

[click] 太字では、マの字形と、さを表す3が並びます。傾きは試作の初期値で、右に9.41度です。

[click] 「名前の字形」では、小さな7/3を並べて「マサ」を描きます。4つとも試作から保存したPNGです。
-->

---
layout: none
---

<div class="frame paper closing">
  <div>
    <h2>あなたの数字は、<br>何から作りますか？</h2>
    <p>最初は941。「試す」には竹プロさんの25。</p>
  </div>
  <a class="demo-link" href="https://numbers-name-studio.pages.dev/" target="_blank" rel="noreferrer">
    <img src="/number-studio-qr.png" width="222" height="222" alt="Number Studioを開くQRコード">
    <strong>Number Studio を試す</strong>
    <span>numbers-name-studio.pages.dev</span>
  </a>
</div>

<!--
**4:20–4:45**

開くと、最初に見た941が出ます。「試す」には竹プロさんの25も入れました。活動の思い出や日付が数字の由来なら、直接入力してその話もカードに載せられます。

よければ自分の名前でも試して、どんな由来の数字になったか教えてください。
-->

---
layout: none
---

<div class="frame paper sources">
  <h2>参考資料</h2>
  <div class="sources-grid">
    <section>
      <h3>ナンバーズで見つけた作り方</h3>
      <dl>
        <dt>日本語の語呂合わせ</dt>
        <dd>読みの一部で 084 · ごとう → 510（試作例）</dd>
        <dt>別の言語や麻雀の読みを借りる</dt>
        <dd>四暗刻の「スー」→ 4 · 410の4は中国語の「四」から</dd>
        <dt>同じ音や言葉の意味から連想する</dt>
        <dd>しょうご → 正午 → 12:00 · ソラ → 空 → 0（別案）</dd>
        <dt>文字を数字や記号に見立てる</dt>
        <dd>Mを90°回して3 · S → 5 · 竹プロさんの「巧」→ 25</dd>
        <dd>ソラ → 7-7 · 7の上部に違う形のすき間</dd>
        <dt>日付や活動を手がかりにする</dt>
        <dd>月＋日 · おれ → 00 · 吉祥寺.pmで一句 → 575</dd>
      </dl>
    </section>
    <section>
      <h3>出典と試作</h3>
      <ul>
        <li><a href="https://note.com/takeuchitakumi/n/neeb5f7122069" target="_blank" rel="noreferrer">竹プロ「941Tシャツ、はじまりの話」↗</a></li>
        <li><a href="https://listen.style/p/tsunagimefm/hssw08qm#t2569.48" target="_blank" rel="noreferrer">櫛井さんが語る941 Tシャツの傾き ↗</a></li>
        <li><a href="https://blog.kushii.net/archives/2025/12/10/000000" target="_blank" rel="noreferrer">941::blogのナンバーズ作例 ↗</a></li>
        <li><strong>ナンバーズのDiscord</strong><span>自己紹介・作例、241さんのアイデア<br>ソラさんの自己紹介での表記は 7-7</span></li>
        <li><a href="https://suzuri.jp/takepro/sections/59465" target="_blank" rel="noreferrer">竹プロ「ソラ」の字形 ↗</a></li>
        <li><a href="https://speakerdeck.com/wabi_1318/an-nomian-qiang-hui-gahazimaruyo" target="_blank" rel="noreferrer">wabi「俺の勉強会」がはじまるよ！↗</a></li>
        <li><a href="https://tsunagi.me/ep172/" target="_blank" rel="noreferrer">ツナギメエフエム 第172回（575の由来）↗</a></li>
        <li><a href="https://numbers-name-studio.pages.dev/" target="_blank" rel="noreferrer">Number Studio ↗</a></li>
      </ul>
    </section>
  </div>
</div>

<!--
発表は前のスライドで終了。参考資料は質疑や後から見返すときに使う。時計・液晶・パタパタ時計・マッチ棒の図は制作記のモチーフをもとに描いた。傾きの図は、櫛井さんがツナギメエフエムの42分49秒付近で紹介した9.41度をもとに描いた。

ソラさんが自己紹介に書いた表記は7-7。制作の会話では「空」から0、「S0ら」から505という案も出ています。「おれ」から取った番号は00。別の図案では0と1で「俺」の字を組み、3と8で「宮」を組んだ習作もあります。

901はローマ字の名前が読める図案に加え、本人の希望で数字のまま見える図案も作られました。使い続けてきたハンドルネーム「ななうぇぶ」から77を選んだ例と、「なってぃ」から「なっTシャツ」を経て7にした例もあります。

723は名前の語呂と7月23日が重なり、575は吉祥寺.pmで一句読む習わしから。Number Studioの「数字を直接指定」欄には、点・ハイフン・等号・空白が入った表記や、5/24のような日付も入力できます。

61-72と6151172は字形や文字組みで表した例。「た」を「さ」に寄せた332や、本人が「無理しました」と振り返る605は、個別の語呂です。

「ふみふみ」は「ふ」を2、「み」を3と読んで23を繰り返し、2323に。96は「くろ」の読みと9月6日が重なります。05は本人が自己紹介で使っていた表記で、数字ごとの内訳は不明です。
-->
