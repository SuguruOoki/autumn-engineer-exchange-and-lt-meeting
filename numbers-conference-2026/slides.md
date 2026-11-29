---
theme: default
title: 数字を、名札にするまで。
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
  <h1>数字を、<br>名札にするまで。</h1>
  <p class="byline">すー</p>
</div>

<!--
**0:00–0:20**

この「941」、最初に何に見えますか。IDか、部屋番号か。ナンバーズにいると「あの人だ」と思うかもしれません。今日は竹プロさんが描いた941から、数字が自己紹介になるまでの話をします。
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
**0:20–0:55**

竹プロさんが制作記に書いていたのは、ポッドキャストのコミュニティで櫛井さんの「941」をよく見かけていたことです。夢で見たTシャツの案を、起きてすぐ描き留めたそうです。

[click] 最初の一着は、針が9時41分を指す時計。間に点をふたつ入れると、僕にも時計が思い浮かびました。知っている人には櫛井さんの数字として見える。ひとつの図案に、そういう二通りの見え方があるのが面白いです。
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
  <p class="takeaway" v-click="3">その数字が自然に現れる場所を探す。</p>
  <p class="caption muted">竹プロさんの作例から3つ · 図は発表用に作成</p>
</div>

<!--
**0:55–1:30**

竹プロさんは941で最初に7つの図案を作っています。これは、そのうち3つのモチーフを僕が描き直したものです。ここは、計算機の液晶。

[click] 今度はパタパタ時計。

[click] マッチ棒を並べても、941です。

[click] 僕は作例を見て、「その数字が自然に現れる場所を探す」と考えました。液晶は数字を表示するもの。マッチ棒は数字の線にもなります。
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
  <p class="caption muted">竹プロさんの2024年のワンポイントTより · 発表用の模式図</p>
</div>

<!--
**1:30–1:50**

2024年のワンポイントTでは、数字の形にも仕掛けがあります。

[click] 字の上端を右に9.41度傾けています。上下のラインは水平です。941をそのまま読めるし、角度にも同じ数字が入っています。表紙の941にも、この角度を使いました。
-->

---
layout: none
---

<div class="frame dark cases">
  <h2>数字は、どこから来る？</h2>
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
  <p class="caption muted"><strong>ソラ → <span class="tabular">7-7</span></strong> · 7の上部に違う形のすき間（竹プロさんの作例）　ナンバーズのDiscordより</p>
</div>

<!--
**1:50–2:30**

ソラさんは自己紹介に「7-7」と書いています。竹プロさんの作例をよく見ると、左の7は上の線の途中に、右の7は上の線の下にすき間があります。「ソ」と「ラ」に見えてきます。

[click] えびさんのTシャツの模式図です。数字と横線を傾けると、濁点までついた「えび」に見えてきます。

[click] wabiさんの00は、「俺の勉強会」の「おれ」から。

[click] 「しょうご」は、同じ音の「正午」を時刻で書いて12:00。

[click] 僕の「すー」は、中国語での「四」の読みも手がかりにして、麻雀の四暗刻の「スー」から4にしました。
-->

---
layout: none
---

<div class="frame paper input-flow">
  <p class="eyebrow">Number Studio</p>
  <h2>名前から、数字の候補を出す。</h2>
  <div class="flow">
    <div class="flow-step">
      <p>カードに載せる名前</p>
      <strong>ナナコ</strong>
    </div>
    <span class="flow-arrow" aria-hidden="true">→</span>
    <div class="flow-step">
      <p>数字にする読み</p>
      <strong>な・な・こ</strong>
    </div>
    <span class="flow-arrow" v-click="1" aria-hidden="true">→</span>
    <div class="flow-step chosen" v-click="1">
      <p>近い音を使う</p>
      <strong class="tabular">775</strong>
    </div>
  </div>
  <p class="breakdown" v-click="2">な <b>→ 7</b><span>／</span>な <b>→ 7</b><span>／</span>こ <b>→ 5</b></p>
  <p class="caption muted">架空の例 · 勉強会やチームの名前も読み欄に入力できる</p>
</div>

<!--
**2:30–3:10**

自分でも試せるように、Number Studioを作りました。語頭から読みが合う語呂合わせを優先し、「ごとう」なら最初に510が出ます。今回はカードに「ナナコ」を載せ、読みは「な・な・こ」と中点で区切ります。

[click] 今回は「近い音を使う」775を選びます。数字を字形に見立てる案もあり、かなコードは最後の手段です。

[click] 「な」は7、「こ」は「ご」に寄せて5です。
-->

---
layout: none
---

<div class="frame dark outputs">
  <h2><span class="tabular">775</span> を、名札にする。</h2>
  <div class="output-grid">
    <figure>
      <img src="/card-dot.png" width="1200" height="750" alt="ドット表示の775。ナナコのカード">
      <figcaption>ドット表示</figcaption>
    </figure>
    <figure v-click="1" class="flipping">
      <img src="/card-flip.png" width="1200" height="750" alt="フリップ時計風の775。ナナコのカード">
      <figcaption>フリップ時計</figcaption>
    </figure>
    <figure v-click="2">
      <img src="/card-type.png" width="1200" height="750" alt="太い活字の775。ナナコのカード">
      <figcaption>活字</figcaption>
    </figure>
    <figure v-click="3" class="shape-output">
      <img src="/card-shape.png" width="1200" height="750" alt="775を繰り返して、ナナコの文字を描いたカード">
      <figcaption>数字で描く字形</figcaption>
    </figure>
  </div>
  <p class="caption muted">Number Studioの実出力 · 由来を添えてPNGで保存</p>
</div>

<!--
**3:10–3:45**

ここからは、同じ入力で実際に保存したカードです。最初はドット表示。数字が光る表示器のように見えます。

[click] フリップ時計。板の継ぎ目を入れるだけで、次にパタッと数字が変わりそうです。

[click] 活字。数字の形をそのまま大きく見せています。

[click] 最後は、小さな7、7、5を並べて描いた「ナナコ」です。少し離れると名前が読めます。どのカードも由来を添えてPNGで保存できます。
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
**3:45–4:15**

えびさんの作例で見た濁点をヒントに、太字の字形案では、文字の形を数字や横線のパーツで作ります。

[click] 「は」「ハ」の右上に点を二つ置くと「ば」「バ」。土台の字形はそれぞれ用意して、濁点を載せる処理は共通にしました。

[click] 点を0に見立てた四角い輪に替えると「ぱ」「パ」。

[click] 小さい「っ」「ッ」は、字形の枠の下端を基準に、元の形を72%に縮めます。プレビューでも保存したPNGでも、同じ形が出ます。

補足（質疑用）

- 破裂音を含むか行・た行の基本字形と濁音・半濁音に対応しました。「っ」「ッ」は促音です。
- 半角の「ﾊﾟｯ」は「パッ」に、別々に入力された「か」と濁点は「が」に正規化してから候補を探します。
- 「は」は単独だと語呂の8が出るため、スライドでは「はつ」の字形案から、最初の字形を抜き出しました。
- [ひらがなの濁点・半濁点などの対応表](https://numbers-name-studio.pages.dev/hiragana-sounds-sheet.png) · [カタカナの対応表](https://numbers-name-studio.pages.dev/katakana-sheet.png)
-->

---
layout: none
---

<div class="frame paper closing">
  <div>
    <h2>その数字、<br>どんな話から<br>生まれますか？</h2>
    <p>数字から、名前や活動の話が始まる。</p>
  </div>
  <a class="demo-link" href="https://numbers-name-studio.pages.dev/" target="_blank" rel="noreferrer">
    <img src="/number-studio-qr.png" width="222" height="222" alt="Number Studioを開くQRコード">
    <strong>Number Studio を試す</strong>
    <span>numbers-name-studio.pages.dev</span>
  </a>
</div>

<!--
**4:15–4:45**

数字を見て「それ、何の数字ですか？」と聞くと、名前の読み方や、その人がやっている活動の話が始まります。僕はそこが、ナンバーズの数字の面白さだと思っています。

もし自分で番号をつけるなら、どんな話から始めますか。よければ、休憩中にみなさんの数字の由来も教えてください。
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
        <dd>Mを90°回して3 · S → 5 · 巧 → 25</dd>
        <dd>ソラ → 7-7 · 7の上部に違う形のすき間</dd>
        <dt>日付や活動を手がかりにする</dt>
        <dd>月＋日 · おれ → 00 · 吉祥寺.pmで一句 → 575</dd>
      </dl>
    </section>
    <section>
      <h3>出典と試作</h3>
      <ul>
        <li><a href="https://note.com/takeuchitakumi/n/neeb5f7122069" target="_blank" rel="noreferrer">竹プロ「941Tシャツ、はじまりの話」↗</a></li>
        <li><a href="https://blog.kushii.net/archives/2025/12/10/000000" target="_blank" rel="noreferrer">941::blogの番号紹介 ↗</a></li>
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
発表は前のスライドで終了。参考資料は質疑や後から見返すときに使う。時計・液晶・パタパタ時計・マッチ棒・傾きの図は制作記に掲載されたモチーフをもとに、この発表用に描いた。

ソラさんが自己紹介に書いた表記は7-7。制作の会話では「空」から0、「S0ら」から505という案も出ています。「おれ」から取った番号は00。別の図案では0と1で「俺」の字を組み、3と8で「宮」を組んだ習作もあります。

901はローマ字の名前が読める図案に加え、本人の希望で数字のまま見える図案も作られました。使い続けてきたハンドルネーム「ななうぇぶ」から77を選んだ例と、「なってぃ」から「なっTシャツ」を経て7にした例もあります。

723は名前の語呂と7月23日が重なり、575は吉祥寺.pmで一句読む習わしから。Number Studioの「数字を直接指定」欄には、点・ハイフン・等号・空白が入った表記や、5/24のような日付も入力できます。

61-72と6151172は字形や文字組みで表した例。「た」を「さ」に寄せた332や、本人が「無理しました」と振り返る605は、個別の語呂です。

「ふみふみ」は「ふ」を2、「み」を3と読んで23を繰り返し、2323に。96は「くろ」の読みと9月6日が重なります。05は本人が自己紹介で使っていた表記で、数字ごとの内訳は不明です。
-->
