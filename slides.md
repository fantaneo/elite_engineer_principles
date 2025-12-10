---
theme: seriph
colorSchema: 'light'
background: '#ffffff'
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## 世界一流のエンジニアの思考法
  プレゼンテーション資料
drawings:
  persist: false
transition: slide-left
title: 世界一流のエンジニアの思考法
---

# 世界一流のエンジニアの思考法

<div class="text-2xl opacity-80 mb-8">
価値を最大化するマインドセットと実践
</div>

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-4 py-2 rounded-full bg-blue-600 text-white hover:bg-blue-700 cursor-pointer transition duration-300 shadow-lg">
    Start Presentation <carbon:arrow-right class="inline align-middle"/>
  </span>
</div>

---
layout: two-cols
---

# 著者について

<div class="text-lg mt-8">

## 牛尾剛（うしお つよし）

<div class="mt-6 space-y-4">

### 🎯 出発点
- プログラマーとして**3流**と自己評価
- 子供の頃からの夢をあきらめず努力と工夫を重ねる
- 人をまとめたり指導することが得意

### 🚀 転機：44歳で米マイクロソフトへ
- クラウドサービス開発チームに参加
- **圧倒的な生産性**と**自由な判断体制**に衝撃

</div>

</div>

::right::

<div class="mt-16 ml-8">

### 💡 成長のプロセス

<div class="space-y-6 mt-8">

<div class="bg-blue-50 p-4 rounded-lg">
  <div class="font-bold text-blue-700 mb-2">観察と学び</div>
  <div class="text-sm">
    一流の同僚を観察し、日常的な良い習慣が高い生産性を生むことに気づく
  </div>
</div>

<div class="bg-green-50 p-4 rounded-lg">
  <div class="font-bold text-green-700 mb-2">実践と模倣</div>
  <div class="text-sm">
    同僚の思考法を注意深く真似し、徐々にスキルアップ
  </div>
</div>

<div class="bg-purple-50 p-4 rounded-lg">
  <div class="font-bold text-purple-700 mb-2">成果</div>
  <div class="text-sm">
    世界最高峰のチームの一員として活躍できるように
  </div>
</div>

</div>

<div class="mt-8 text-sm opacity-70 italic">
「教えを受け継ぎ実践する」姿勢が本書の出発点
</div>

</div>

---
layout: default
---

# アジェンダ

<div class="grid grid-cols-1 gap-4 mt-8 text-xl">

<div class="hover:bg-gray-100 p-2 rounded transition">
  <carbon:time class="inline-block mr-2 text-blue-500" />
  <b>1. Be Lazy（怠惰であれ）</b>
  <div class="text-sm opacity-60 ml-9">価値最大化のマインドセット</div>
</div>

<!-- <div class="hover:bg-gray-100 p-2 rounded transition">
  <carbon:chart-pie class="inline-block mr-2 text-blue-500" />
  <b>2. 20/80 の法則と優先順位</b>
  <div class="text-sm opacity-60 ml-9">一点突破の極意</div>
</div> -->

<div class="hover:bg-gray-100 p-2 rounded transition">
  <carbon:idea class="inline-block mr-2 text-blue-500" />
  <b>2. 仮説思考</b>
  <div class="text-sm opacity-60 ml-9">手を動かす前に頭を動かす</div>
</div>

<div class="hover:bg-gray-100 p-2 rounded transition">
  <carbon:education class="inline-block mr-2 text-blue-500" />
  <b>3. 基礎への向き合い方</b>
  <div class="text-sm opacity-60 ml-9">急がば回れ</div>
</div>

</div>

---
layout: section
class: text-center
---

# 1. Be Lazy
## （怠惰であれ）

---
layout: center
class: text-center
---

# 「怠惰であれ」とは？

<div class="text-3xl font-bold mb-8">
  世界一流のエンジニアが持つマインドセット <br>
  <span class="text-blue-600 text-6xl block mt-4">"Be Lazy"</span>
</div>

<div class="grid grid-cols-2 gap-12 text-left max-w-4xl mx-auto">
  <div class="bg-gray-100 p-6 rounded-xl border border-gray-200 opacity-70">
    <div class="flex items-center text-xl font-bold mb-4 text-gray-600">
      <carbon:warning class="text-red-500 mr-2"/> 誤解
    </div>
    <div class="text-lg">
      ぼーっと怠けることではない
    </div>
  </div>

  <div class="bg-blue-50 p-6 rounded-xl border-2 border-blue-500 shadow-lg transform scale-105">
    <div class="flex items-center text-xl font-bold mb-4 text-blue-800">
      <carbon:checkmark class="text-green-500 mr-2"/> 本質
    </div>
    <div class="text-2xl font-bold text-red-600 leading-relaxed">
      「より少ない時間で<br>最大の価値を生み出す」こと
    </div>
  </div>
</div>

---
layout: default
---

# 価値の最大化 (Efficient Value Maximization)

<div class="flex flex-col h-full justify-center">

<div class="grid grid-cols-1 gap-8">
<div class="bg-white p-8 rounded-xl shadow-md border-l-8 border-blue-500">
<ul class="space-y-6 text-xl">
<li class="flex items-start">
<carbon:arrow-right class="mt-1.5 mr-3 text-blue-500 flex-shrink-0" />
<span>少ない努力と時間で<span class="font-bold text-blue-700">大きな結果</span>を出す</span>
</li>
<li class="flex items-start">
<carbon:arrow-right class="mt-1.5 mr-3 text-blue-500 flex-shrink-0" />
<span>数や長時間労働ではなく、<span class="font-bold text-red-600">「価値の高いものだけをやる習慣」</span></span>
</li>
</ul>
</div>

<div class="text-center mt-8">
<div class="inline-block bg-blue-600 text-white text-2xl font-bold px-12 py-6 rounded-full shadow-lg">
<carbon:idea class="inline-block mr-3 mb-1"/>
「どうすればこの作業を減らせるか？」
</div>
</div>
</div>

</div>

---
layout: default
---

# 20/80 の法則（パレート原則）

<div class="grid grid-cols-2 gap-8 mt-4 items-center h-full">

<div class="flex flex-col items-center justify-center">
<div class="bg-gradient-to-br from-blue-600 to-indigo-700 text-white p-8 rounded-full aspect-square flex flex-col justify-center items-center shadow-2xl text-center transform hover:scale-105 transition duration-500 w-72 h-72 border-4 border-blue-200">
<div class="text-6xl font-bold filter drop-shadow-lg">20%</div>
<div class="text-lg mt-1 font-medium opacity-90">の仕事が</div>
<div class="w-12 h-1 bg-white/30 my-2 rounded-full"></div>
<div class="text-6xl font-bold filter drop-shadow-lg">80%</div>
<div class="text-lg mt-1 font-medium opacity-90">の成果を生む</div>
</div>
</div>

<div class="flex flex-col gap-4">

<div class="bg-blue-50 border-l-8 border-blue-600 p-4 rounded-r-xl shadow-sm">
<h3 class="font-bold text-blue-800 text-lg mb-1 flex items-center">
<carbon:checkbox-checked-filled class="mr-2 text-2xl"/> 集中すべき 20%
</h3>
<p class="text-blue-900 text-sm">最もインパクトの大きい仕事にリソースを全振りする。</p>
</div>

<div class="bg-gray-100 border-l-8 border-gray-400 p-4 rounded-r-xl shadow-sm opacity-80">
<h3 class="font-bold text-gray-700 text-lg mb-1 flex items-center">
<carbon:trash-can class="mr-2 text-2xl"/> 捨てるべき 80%
</h3>
<p class="text-gray-800 text-sm">「やったほうがいい」程度の仕事は、<br>思い切って捨てるか後回しにする。</p>
</div>

<div class="mt-1 bg-yellow-50 p-3 rounded-xl border border-yellow-200 text-sm text-yellow-900 flex items-start shadow-sm">
<carbon:light-filled class="text-yellow-500 text-2xl mr-3 flex-shrink-0 mt-1"/>
<div>
<b>具体例：資料作成</b><br>
フォントや体裁の微調整（80%の労力）よりも、<br>
<span class="font-bold underline decoration-yellow-500 decoration-2">「伝わる内容構成」（20%の核心）</span>に時間を使う。
</div>
</div>

</div>

</div>

---
layout: default
---

# 具体例
## システム開発

<div class="grid grid-cols-2 gap-4">
<div>

### 100%の品質のシステムを構築
膨大な開発時間が必要

### 80%の品質のシステムを構築
100%の品質に比べてかなりの開発時間を短縮

</div>
<div>

![パレートの法則](/assets/2025-12-11%204.05.17.png)

</div>
</div>


---
layout: default
---

# 優先順位の極意：「あえて 1 つだけ」

<div class="grid grid-cols-2 gap-6 mt-8 h-80">

<div class="bg-gray-100 p-6 rounded-xl relative overflow-hidden group hover:shadow-lg transition">
  <div class="absolute top-0 right-0 p-4 opacity-10 group-hover:opacity-20 transition">
    <carbon:user-multiple class="text-9xl text-gray-800"/>
  </div>
  <h3 class="text-xl font-bold text-gray-700 mb-4 flex items-center">
    <span class="text-2xl mr-2">🇯🇵</span> 一般的な傾向
  </h3>
  <ul class="space-y-3 text-gray-600">
    <li class="flex items-center"><carbon:close-outline class="mr-2 text-red-500"/> 「全て重要。全部やりたい」</li>
    <li class="flex items-center"><carbon:list class="mr-2"/> 優先順位はただの実施順序</li>
    <li class="flex items-center"><carbon:chart-scatter class="mr-2"/> 結局リソースが分散し、中途半端に</li>
  </ul>
</div>

<div class="bg-blue-600 text-white p-6 rounded-xl relative overflow-hidden shadow-lg transform hover:-translate-y-1 transition duration-300">
  <div class="absolute top-0 right-0 p-4 opacity-10">
    <carbon:earth-filled class="text-9xl text-white"/>
  </div>
  <h3 class="text-xl font-bold mb-4 flex items-center">
    <span class="text-2xl mr-2">🌎</span> 世界一流の思考
  </h3>
  <ul class="space-y-3">
    <li class="flex items-center"><carbon:star class="mr-2 text-yellow-300"/> 「<b>最初の 1 個</b>以外はやらない」</li>
    <li class="flex items-center"><carbon:trophy class="mr-2 text-yellow-300"/> 最も効果が大きいものだけピックアップ</li>
    <li class="flex items-center"><carbon:locked class="mr-2"/> 終わるまで他のことには手を出さない</li>
  </ul>
</div>

</div>

---
layout: default
---

# やることを減らす 4 つの方法

<div class="grid grid-cols-2 gap-4 mt-6">

<div class="card bg-white border border-gray-200 p-4 rounded shadow-sm hover:shadow-md transition">
  <div class="text-blue-600 font-bold mb-2 flex items-center"><carbon:number-1 class="mr-2 text-xl"/> 1 つだけピックアップする</div>
  <div class="text-sm opacity-80">マルチタスクを排除し、シングルタスクに徹底する</div>
</div>

<div class="card bg-white border border-gray-200 p-4 rounded shadow-sm hover:shadow-md transition">
  <div class="text-blue-600 font-bold mb-2 flex items-center"><carbon:number-2 class="mr-2 text-xl"/> 時間を固定して成果を最大化</div>
  <div class="text-sm opacity-80">「終わるまでやる」ではなく「時間内で終わらせる」</div>
</div>

<div class="card bg-white border border-gray-200 p-4 rounded shadow-sm hover:shadow-md transition">
  <div class="text-blue-600 font-bold mb-2 flex items-center"><carbon:number-3 class="mr-2 text-xl"/> 準備・持ち帰りをやめて即解決</div>
  <div class="text-sm opacity-80">会議の準備や持ち帰りは時間の無駄</div>
</div>

<div class="card bg-white border border-gray-200 p-4 rounded shadow-sm hover:shadow-md transition">
  <div class="text-blue-600 font-bold mb-2 flex items-center"><carbon:number-4 class="mr-2 text-xl"/> 物理的にやることを減らす</div>
  <div class="text-sm opacity-80">不要な機能、不要な会議、不要なコードを削除する</div>
</div>

</div>

---
layout: default
---

# 実践例：会議と集中

<div class="grid grid-cols-2 gap-8 mt-8">

<div>
  <h3 class="font-bold text-lg mb-4 flex items-center border-b-2 border-blue-500 pb-2">
    <carbon:group-presentation class="mr-2"/> 会議のハック
  </h3>
  <div class="space-y-4">
    <div class="opacity-60 text-sm">
      <div class="font-bold mb-1">Before (日本的)</div>
      事前準備 → 会議 → 持ち帰り → 議事録
    </div>
    <div class="bg-blue-50 p-4 rounded-lg text-blue-900 border border-blue-100 shadow-sm relative overflow-hidden">
      <div class="absolute top-0 right-0 p-2 opacity-10">
        <carbon:rocket class="text-6xl"/>
      </div>
      <div class="font-bold mb-2">After (一流)</div>
      <ul class="list-disc pl-4 space-y-1 text-sm z-10 relative">
        <li>アジェンダは大まかのみ</li>
        <li>議事録はその場で要点だけメモ</li>
        <li><b>意思決定もその場で行う</b></li>
      </ul>
    </div>
  </div>
</div>
</div>

---
layout: default
---

# プログラマーの三大美徳（ラリー・ウォール）

<div class="mt-8">
  <div class="bg-gray-50 p-6 rounded-xl border-l-4 border-gray-500 mb-8">
    <div class="text-lg mb-2">プログラミング言語 <span class="font-bold">Perl</span> の生みの親であるラリー・ウォールは、優秀なプログラマーには3つの美徳があると提唱しました。その筆頭が「怠惰」です。</div>
  </div>

  <div class="bg-blue-50 p-6 rounded-xl border border-blue-100 shadow-lg">
    <h3 class="text-2xl font-bold text-blue-800 mb-4 flex items-center">
      <carbon:star class="mr-2 text-yellow-500"/> 怠惰 (Laziness)
    </h3>
    <div class="text-lg space-y-4 text-blue-900">
      <p>
        全体の労力を減らすために、手間を惜しまず自動化スクリプトを書いたり、ドキュメントを書いたりする気質。
      </p>
      <div class="font-bold text-xl text-center py-2 bg-white rounded-lg shadow-sm text-blue-600">
        「後で自分が楽をするために、今苦労する」
      </div>
      <p class="text-right text-sm opacity-70">—— という姿勢です。</p>
    </div>
  </div>
</div>

---
layout: section
class: text-center
---

# 2. 仮説思考のアプローチ
<div class="mt-4 opacity-60">「まずは手を動かせ」は悪である</div>

---
layout: default
---

# 手を動かす前に「頭」を動かす

<div class="grid grid-cols-2 gap-8 mt-12">

<div class="opacity-70 grayscale transition hover:grayscale-0 hover:opacity-100 duration-500">
  <h3 class="text-red-500 font-bold mb-4 flex items-center">
    <carbon:close-filled class="mr-2"/> やってはいけないこと
  </h3>
  <ul class="space-y-2 list-disc pl-5">
    <li>「とりあえず手を動かして試行錯誤する」</li>
    <li>「闇雲にいじってみる」</li>
  </ul>
  <div class="mt-4 text-sm text-red-500 border border-red-200 bg-red-50 p-3 rounded">
    → 時間の浪費<br>
    → 根本原因にたどり着けない
  </div>
</div>

<div class="transform scale-105 bg-white shadow-xl p-6 rounded-xl border-t-4 border-green-500">
  <h3 class="text-green-600 font-bold mb-4 flex items-center">
    <carbon:checkmark-filled class="mr-2"/> 合理的アプローチ
  </h3>
  <div class="flex flex-col space-y-4">
    <div class="flex items-center p-2 rounded hover:bg-green-50 transition">
      <div class="w-8 h-8 rounded-full bg-green-100 text-green-600 flex items-center justify-center font-bold mr-3">1</div>
      <div><b>情報収集</b> <span class="text-sm opacity-60 ml-2">事実・ログ・データ</span></div>
    </div>
    <div class="flex items-center p-2 rounded hover:bg-green-50 transition">
      <div class="w-8 h-8 rounded-full bg-green-100 text-green-600 flex items-center justify-center font-bold mr-3">2</div>
      <div><b>仮説構築</b> <span class="text-sm opacity-60 ml-2">「何が起きているか」推測</span></div>
    </div>
    <div class="flex items-center p-2 rounded bg-green-50 border border-green-100 shadow-sm">
      <div class="w-8 h-8 rounded-full bg-green-600 text-white flex items-center justify-center font-bold mr-3 shadow-lg ring-2 ring-green-200">3</div>
      <div><b>検　　証</b> <span class="text-sm opacity-60 ml-2">ここで初めて手を動かす</span></div>
    </div>
  </div>
</div>

</div>

---
layout: default
---

# 網羅思考 vs 仮説思考

<div class="grid grid-cols-2 gap-8 mt-8">

<div class="bg-gray-100 p-6 rounded-lg border border-gray-300 opacity-80">
  <h3 class="font-bold text-gray-700 mb-4 flex items-center">
    <carbon:search class="mr-2"/> 網羅思考 (Bad)
  </h3>
  <div class="text-sm space-y-3">
    <p>「まずは情報を集めよう」</p>
    <ul class="list-disc pl-5 space-y-1">
      <li>手当たり次第に調査する</li>
      <li>情報が多すぎて整理できない</li>
      <li>「何が重要か」がわからない</li>
    </ul>
    <div class="mt-4 pt-2 border-t border-gray-300 text-center font-bold text-red-600">
      → 情報の海で溺れ、時間切れ
    </div>
  </div>
</div>

<div class="bg-blue-50 p-6 rounded-lg border-l-8 border-blue-500 shadow-lg transform scale-105">
  <h3 class="font-bold text-blue-800 mb-4 flex items-center">
    <carbon:idea class="mr-2 text-yellow-500"/> 仮説思考 (Good)
  </h3>
  <div class="text-sm space-y-3 text-blue-900">
    <p>「まず仮説（ストーリー）を作る」</p>
    <ul class="list-disc pl-5 space-y-1">
      <li><b>調べずに</b>仮説を立てる</li>
      <li>仮説検証に必要な情報<b>だけ</b>調べる</li>
      <li>間違っていたら仮説を修正する</li>
    </ul>
    <div class="mt-4 pt-2 border-t border-blue-200 text-center font-bold text-blue-700">
      → 1/10 の時間で質の高い結論
    </div>
  </div>
</div>

</div>

<div class="mt-8 text-center text-sm opacity-60">
  (例：ラーメン屋の売上改善。エリア全ての店を調べる vs 「客単価が低いのでは？」と仮説を立てて検証する)
</div>

---
layout: default
---

# 仮説は「地図」である

<div class="flex items-center justify-center h-full mt-4">

<div class="grid grid-cols-1 gap-6 max-w-3xl">

<div class="bg-white p-6 rounded-xl border-l-4 border-indigo-500 shadow-md flex items-start">
  <carbon:map class="text-5xl text-indigo-500 mr-6 flex-shrink-0"/>
  <div>
    <h3 class="text-xl font-bold text-gray-800 mb-2">地図があれば、迷わない</h3>
    <p class="text-gray-600">
      仮説は「現時点での目的地までの地図」です。<br>
      もし地図が間違っていても、「ここが違う」と修正して進むことができます。<br>
      地図がないと、自分がどこにいるのかすら分からなくなります。
    </p>
  </div>
</div>

<div class="bg-white p-6 rounded-xl border-l-4 border-pink-500 shadow-md flex items-start">
  <carbon:favorite class="text-5xl text-pink-500 mr-6 flex-shrink-0"/>
  <div>
    <h3 class="text-xl font-bold text-gray-800 mb-2">間違ってもいい</h3>
    <p class="text-gray-600">
      多くの人は「間違ったらどうしよう」と恐れて仮説を立てられません。<br>
      しかし、仮説に正解・不正解はありません。あるのは「精度の向上」だけです。<br>
      <span class="font-bold text-pink-600">早く間違えて、早く修正する</span>ことが、正解への最短ルートです。
    </p>
  </div>
</div>

</div>

</div>

---
layout: default
---

# 事例：エラー対応の差

<div class="grid grid-cols-2 gap-6 mt-8">

<div class="bg-red-50 p-6 rounded-lg border border-red-100">
  <h3 class="font-bold text-red-800 mb-4 flex items-center"><carbon:user class="mr-2"/> 凡人のアプローチ</h3>
  <div class="space-y-3 text-sm text-red-900">
    <div class="flex items-center"><carbon:arrow-right class="mr-2 opacity-50"/> エラーが出た！</div>
    <div class="flex items-center"><carbon:arrow-right class="mr-2 opacity-50"/> とりあえず怪しそうなところを書き換えて実行</div>
    <div class="flex items-center"><carbon:arrow-right class="mr-2 opacity-50"/> ダメだった、次ここを直してみよう</div>
    <div class="flex items-center font-bold"><carbon:time class="mr-2"/> （数時間経過）</div>
    <div class="flex items-center"><carbon:face-dizzy class="mr-2"/> 結局直らない、疲弊する</div>
  </div>
</div>

<div class="bg-blue-50 p-6 rounded-lg border border-blue-100 shadow-md">
  <h3 class="font-bold text-blue-800 mb-4 flex items-center"><carbon:badge class="mr-2"/> 一流のアプローチ</h3>
  <div class="space-y-3 text-sm text-blue-900">
    <div class="flex items-center"><carbon:arrow-right class="mr-2 opacity-50"/> エラーが出た。ログを見る</div>
    <div class="flex items-center bg-white p-2 rounded shadow-sm border border-blue-100">
      <carbon:idea class="mr-2 text-yellow-500"/> 「Aモジュールのメモリリークの可能性が高い」
      <span class="ml-auto text-xs font-bold text-blue-500 border border-blue-500 px-1 rounded">仮説</span>
    </div>
    <div class="flex items-center"><carbon:code class="mr-2 opacity-50"/> Aモジュールを検証するコードを少し書く</div>
    <div class="flex items-center font-bold text-lg text-blue-700 mt-2 bg-blue-100 p-2 rounded justify-center">
      <carbon:checkmark-outline class="mr-2"/> 一発で解決
    </div>
  </div>
</div>

</div>

---
layout: default
---

# 事例2：パフォーマンス改善

<div class="grid grid-cols-2 gap-6 mt-8">

<div class="bg-red-50 p-6 rounded-lg border border-red-100">
  <h3 class="font-bold text-red-800 mb-4 flex items-center"><carbon:warning class="mr-2"/> 試行錯誤（Bad）</h3>
  <div class="space-y-3 text-sm text-red-900">
    <div class="font-bold mb-2">「なんか重い...DBかな？」</div>
    <ul class="list-disc pl-4 space-y-2">
      <li>とりあえずインデックスを追加してみる</li>
      <li>メモリ設定を適当に増やしてみる</li>
      <li>キャッシュを入れてみる</li>
    </ul>
    <div class="mt-4 pt-4 border-t border-red-200 text-center font-bold">
      → 改善せず、コードだけが複雑化
    </div>
  </div>
</div>

<div class="bg-blue-50 p-6 rounded-lg border border-blue-100 shadow-md">
  <h3 class="font-bold text-blue-800 mb-4 flex items-center"><carbon:idea class="mr-2"/> 仮説思考（Good）</h3>
  <div class="space-y-3 text-sm text-blue-900">
    <div class="flex items-center"><carbon:search class="mr-2"/> <b>事実</b>：計測ツールでボトルネック特定</div>
    <div class="bg-white p-2 rounded shadow-sm border border-blue-100">
      「DBは速い。外部API待ちが長い」<br>
      <span class="text-xs text-blue-500">→ APIタイムアウト設定が原因では？（仮説）</span>
    </div>
    <div class="flex items-center"><carbon:settings-check class="mr-2"/> <b>検証</b>：設定変更のみでテスト</div>
    <div class="mt-2 text-center font-bold text-blue-700">
      → 設定1行の修正で解決！
    </div>
  </div>
</div>

</div>

---
layout: section
class: text-center
---

# 3. 基礎への向き合い方
<div class="mt-4 opacity-60">急がば回れ</div>

---
layout: default
---

# 基礎への向き合い方

<div class="flex gap-8 mt-8">
  <div class="w-1/3 relative">
    <div class="text-9xl font-serif opacity-5 absolute -top-10 -left-4">?</div>
    <div class="font-bold text-xl mb-4 relative z-10 pt-4">一流は「何でもすぐ分かる天才」ではない</div>
    <p class="text-sm opacity-80 leading-relaxed">
      一流とは「分からないことがない人」ではなく、<br><br>
      <span class="font-bold text-blue-600 border-b-2 border-blue-200">「分からないことに<br>正しく向き合える人」</span>
    </p>
  </div>

  <div class="w-2/3 grid grid-cols-1 gap-4">
    <div class="p-4 bg-gray-50 rounded border-l-4 border-gray-400 opacity-70">
      <div class="text-xs font-bold text-gray-500 mb-1">凡人の態度</div>
      <div>焦って「とりあえず動くもの」を作ろうとする（コピペなど）</div>
    </div>
    <div class="p-5 bg-blue-50 rounded border-l-4 border-blue-500 shadow-md">
      <div class="text-xs font-bold text-blue-500 mb-1 flex items-center"><carbon:star-filled class="mr-1"/> 一流の態度</div>
      <div class="text-lg font-bold mb-2 text-blue-900">分からないからこそ、立ち止まる</div>
      <ul class="list-disc pl-5 text-sm space-y-2 text-blue-800">
        <li>基礎の理解、根本的な仕組みの理解に時間をかける</li>
        <li>納得するまで1時間でも質問を続ける（たとえマネージャーでも）</li>
        <li>知識を積み重ねる「急がば回れ」の精神</li>
      </ul>
    </div>
  </div>
</div>

---
layout: default
---

# プラクティス1：理解に時間をかける

<div class="grid grid-cols-2 gap-8 mt-8">

<div class="space-y-6">
  <div class="bg-yellow-50 p-6 rounded-xl border-l-4 border-yellow-500">
    <h3 class="font-bold text-yellow-800 mb-3 flex items-center">
      <carbon:warning class="mr-2"/> よくある誤解
    </h3>
    <div class="text-sm space-y-2 text-yellow-900">
      <p>「理解が十分でないまま手を動かして努力」</p>
      <div class="pl-4 border-l-2 border-yellow-300 mt-2">
        → 空回りになるだけで身につかない<br>
        → あやふやの試行錯誤は忘れやすい<br>
        → 「早くできるように急ぐ努力」が本質的な理解を遠ざける
      </div>
    </div>
  </div>

  <div class="bg-blue-50 p-6 rounded-xl border-l-4 border-blue-500 shadow-md">
    <h3 class="font-bold text-blue-800 mb-3 flex items-center">
      <carbon:idea class="mr-2"/> 真実
    </h3>
    <div class="text-sm text-blue-900">
      <p class="font-bold mb-2">どんなに頭がいい人でも理解には時間がかかる</p>
      <p class="text-xs opacity-80">
        頭のいい人が理解が早いように見えるのは、時間をかけて基礎を積み重ねているので、
        既に理解していることに関して頭のメモリにコンテキスト（文脈）が載っているから。
      </p>
    </div>
  </div>
</div>

<div class="bg-white p-6 rounded-xl border border-gray-200 shadow-md">
  <h3 class="font-bold text-lg mb-4 flex items-center border-b pb-2">
    <carbon:checkmark-outline class="mr-2 text-green-500"/> 理解の3要素
  </h3>
  <div class="space-y-4">
    <div class="flex items-start p-3 bg-green-50 rounded-lg">
      <div class="w-8 h-8 rounded-full bg-green-500 text-white flex items-center justify-center font-bold mr-3 flex-shrink-0">1</div>
      <div>
        <div class="font-bold text-green-800">構造をつかんで説明できる</div>
        <div class="text-xs opacity-70 mt-1">人に説明できるレベルまで理解する</div>
      </div>
    </div>
    <div class="flex items-start p-3 bg-blue-50 rounded-lg">
      <div class="w-8 h-8 rounded-full bg-blue-500 text-white flex items-center justify-center font-bold mr-3 flex-shrink-0">2</div>
      <div>
        <div class="font-bold text-blue-800">即座に取り出して使える</div>
        <div class="text-xs opacity-70 mt-1">いつでもどこでも応用できる状態</div>
      </div>
    </div>
    <div class="flex items-start p-3 bg-purple-50 rounded-lg">
      <div class="w-8 h-8 rounded-full bg-purple-500 text-white flex items-center justify-center font-bold mr-3 flex-shrink-0">3</div>
      <div>
        <div class="font-bold text-purple-800">知見を踏まえて応用がきく</div>
        <div class="text-xs opacity-70 mt-1">新しい状況にも適用できる</div>
      </div>
    </div>
  </div>
</div>

</div>

---
layout: default
---

# プラクティス2：小さなドキュメントを書く

<div class="mt-6 space-y-4">

<div class="bg-gradient-to-r from-orange-50 to-yellow-50 p-6 rounded-xl border-l-4 border-orange-500 shadow-md">
  <h3 class="text-xl font-bold text-orange-900 mb-2 flex items-center">
    <carbon:document class="mr-2"/> コードの前にドキュメントを書く
  </h3>
  <div class="text-orange-900 text-base">
    考えているときに書けば、自動的に〝ドキュメント〟になる
  </div>
</div>

<div class="grid grid-cols-2 gap-4">
  <div class="bg-white p-4 rounded-xl border border-blue-200 shadow-sm">
    <div class="flex items-center mb-3">
      <div class="bg-blue-100 p-2 rounded-full mr-2">
        <carbon:idea class="text-xl text-blue-600"/>
      </div>
      <h4 class="font-bold text-base text-blue-900">メリット1：頭の整理</h4>
    </div>
    <p class="text-xs text-gray-700 leading-relaxed">
      ドキュメントを書くことで<span class="font-bold text-blue-700">自分の頭が整理される</span>。
      抜け落ちていた視点などに気づくことができる。
    </p>
  </div>

  <div class="bg-white p-4 rounded-xl border border-green-200 shadow-sm">
    <div class="flex items-center mb-3">
      <div class="bg-green-100 p-2 rounded-full mr-2">
        <carbon:time class="text-xl text-green-600"/>
      </div>
      <h4 class="font-bold text-base text-green-900">メリット2：時間節約</h4>
    </div>
    <p class="text-xs text-gray-700 leading-relaxed">
      考えているときに書けば、それをシェアするだけですむ。
      <span class="font-bold text-green-700">後でまとめて退屈なドキュメントを書かなくてよい</span>。
    </p>
  </div>
</div>

<div class="bg-blue-50 p-4 rounded-xl border border-blue-200">
  <h4 class="font-bold text-blue-900 mb-2 flex items-center">
    <carbon:light-filled class="mr-2 text-yellow-500"/> 実践のポイント
  </h4>
  <ul class="space-y-1.5 text-xs text-blue-900">
    <li class="flex items-start">
      <carbon:arrow-right class="mr-2 mt-0.5 flex-shrink-0"/>
      <span>完璧なドキュメントを目指さない（小さく始める）</span>
    </li>
    <li class="flex items-start">
      <carbon:arrow-right class="mr-2 mt-0.5 flex-shrink-0"/>
      <span>思考の過程をそのまま書き留める</span>
    </li>
    <li class="flex items-start">
      <carbon:arrow-right class="mr-2 mt-0.5 flex-shrink-0"/>
      <span>コードを書く前に「何をするか」「なぜそうするか」を書く</span>
    </li>
  </ul>
</div>

</div>

---
layout: default
---

# プラクティス3：メンタルモデルをつくる

<div class="mt-4 space-y-4">

<div class="bg-gradient-to-r from-purple-50 to-pink-50 p-6 rounded-xl border-l-4 border-purple-500 shadow-lg">
  <h3 class="text-xl font-bold text-purple-900 mb-2 flex items-center">
    <carbon:chart-network class="mr-2 text-2xl"/> メンタルモデルとは？
  </h3>
  <p class="text-base text-purple-900 leading-relaxed">
    人々が世界を理解し、予測し、解釈し、新しい状況に適用するための、
    <span class="font-bold text-purple-700">自己の心の中のイメージや理論</span>のこと。
  </p>
</div>

<div class="grid grid-cols-2 gap-4">
  <div class="bg-white p-5 rounded-xl border border-gray-200 shadow-md">
    <h4 class="font-bold text-base mb-3 text-gray-800 flex items-center border-b pb-2">
      <carbon:flash class="mr-2 text-yellow-500"/> なぜ重要か？
    </h4>
    <div class="space-y-2 text-sm">
      <div class="flex items-start">
        <carbon:arrow-right class="mr-2 mt-0.5 text-blue-500 flex-shrink-0 text-xs"/>
        <span>頭の中で素早く情報処理をするために有効</span>
      </div>
      <div class="flex items-start">
        <carbon:arrow-right class="mr-2 mt-0.5 text-blue-500 flex-shrink-0 text-xs"/>
        <span>頭の中で考えを整理できる</span>
      </div>
      <div class="flex items-start">
        <carbon:arrow-right class="mr-2 mt-0.5 text-blue-500 flex-shrink-0 text-xs"/>
        <span>問題発見に至るプロセスが大幅に高速化</span>
      </div>
    </div>
  </div>

  <div class="bg-blue-50 p-5 rounded-xl border-l-4 border-blue-500 shadow-md">
    <h4 class="font-bold text-base mb-3 text-blue-900 flex items-center border-b border-blue-200 pb-2">
      <carbon:tools class="mr-2"/> どう作るか？
    </h4>
    <div class="space-y-2 text-sm text-blue-900">
      <div class="flex items-start">
        <carbon:checkmark-outline class="mr-2 mt-0.5 text-green-500 flex-shrink-0 text-xs"/>
        <span>自分の業種・業態に合った思考の枠組みを学ぶ</span>
      </div>
      <div class="flex items-start">
        <carbon:checkmark-outline class="mr-2 mt-0.5 text-green-500 flex-shrink-0 text-xs"/>
        <span>経験を通じて自分なりの脳内イメージをつくる</span>
      </div>
      <div class="flex items-start">
        <carbon:checkmark-outline class="mr-2 mt-0.5 text-green-500 flex-shrink-0 text-xs"/>
        <span>時間をかけて練り上げる（人それぞれ異なる）</span>
      </div>
    </div>
  </div>
</div>

</div>

---
layout: default
---

# プラクティス4：偉大な習慣を身につける

<div class="mt-3 space-y-3">

<div class="bg-gradient-to-r from-indigo-50 to-blue-50 p-4 rounded-xl border-l-4 border-indigo-500 shadow-lg">
  <div class="flex items-center mb-2">
    <carbon:trophy class="text-3xl text-yellow-500 mr-2"/>
    <div>
      <h3 class="text-lg font-bold text-indigo-900">ケント・ベックの言葉</h3>
      <div class="text-xs text-indigo-700 opacity-70">eXtreme Programming 開発者</div>
    </div>
  </div>
  <div class="bg-white p-3 rounded-lg shadow-md border-l-4 border-yellow-500">
    <p class="text-lg font-bold text-gray-800 text-center leading-snug">
      「私は偉大なプログラマではなく、<br>
      <span class="text-blue-600">偉大な習慣を身につけたプログラマだ</span>」
    </p>
  </div>
</div>

<div class="grid grid-cols-2 gap-3">
  <div class="bg-white p-3 rounded-xl border border-gray-200 shadow-md">
    <h4 class="font-bold text-sm mb-2 text-gray-800 flex items-center border-b pb-1.5">
      <carbon:light-filled class="mr-2 text-yellow-500"/> 本質的な気づき
    </h4>
    <div class="space-y-1.5 text-xs">
      <p class="font-bold text-blue-700">
        どんな人も、最初は難しく、理解には時間がかかる
      </p>
    </div>
  </div>

  <div class="bg-green-50 p-3 rounded-xl border-l-4 border-green-500 shadow-md">
    <h4 class="font-bold text-sm mb-2 text-green-900 flex items-center border-b border-green-200 pb-1.5">
      <carbon:star-filled class="mr-2 text-yellow-500"/> 得られるもの
    </h4>
    <div class="space-y-1.5 text-xs text-green-900">
      <div class="flex items-start">
        <carbon:checkmark-outline class="mr-1.5 mt-0.5 text-green-600 flex-shrink-0"/>
        <span class="font-bold">自分が仕事をコントロールできているという感覚</span>
      </div>
      <div class="flex items-start">
        <carbon:checkmark-outline class="mr-1.5 mt-0.5 text-green-600 flex-shrink-0"/>
        <span class="font-bold">何かわからないことがあっても「自分ならやれる」と思える感覚</span>
      </div>
    </div>
  </div>
</div>

<div class="bg-gradient-to-r from-blue-600 to-indigo-600 text-white p-4 rounded-xl shadow-lg">
  <div class="text-center space-y-2">
    <div class="text-xl font-bold">
      才能ではなく、習慣が人を作る
    </div>
    <div class="text-sm opacity-90">
      基礎を大切にする習慣を身につけることで、<br>
      誰でも一流のエンジニアになれる
    </div>
  </div>
</div>

</div>

---
layout: center
class: text-center
---

# まとめ

---
layout: default
---

# Takeaways

<div class="grid grid-cols-2 gap-6 mt-4">

<div class="bg-white border border-gray-100 p-5 rounded-xl shadow-sm hover:shadow-md transition">
  <div class="flex items-center mb-2">
    <div class="bg-blue-100 p-2 rounded-full mr-3"><carbon:time class="text-blue-600"/></div>
    <h3 class="font-bold">Be Lazy</h3>
  </div>
  <p class="text-sm opacity-70 pl-11">「より少ない時間で最大の価値」を目指す。<br>忙しいことは美徳ではない。</p>
  <p class="text-sm opacity-70 pl-11">本当に重要な「1つ」以外は捨てる勇気を持つ。</p>
</div>

<div class="bg-white border border-gray-100 p-5 rounded-xl shadow-sm hover:shadow-md transition">
  <div class="flex items-center mb-2">
    <div class="bg-yellow-100 p-2 rounded-full mr-3"><carbon:idea class="text-yellow-600"/></div>
    <h3 class="font-bold">仮説思考</h3>
  </div>
  <p class="text-sm opacity-70 pl-11">手を動かす前に、情報を集め、仮説を立てる。</p>
</div>

<div class="bg-white border border-gray-100 p-5 rounded-xl shadow-sm hover:shadow-md transition">
  <div class="flex items-center mb-2">
    <div class="bg-green-100 p-2 rounded-full mr-3"><carbon:education class="text-green-600"/></div>
    <h3 class="font-bold">基礎を大切に</h3>
  </div>
  <p class="text-sm opacity-70 pl-11">分からない時は立ち止まり、根本理解に時間を割く。</p>
</div>

</div>

---
layout: default
---

# 世界一流のエンジニアは仕事を楽しんでいる

<div class="mt-3">

## 楽しむことが最高のパフォーマンスを生む

<div class="grid grid-cols-1 gap-6 mt-8">

<div class="bg-gradient-to-r from-purple-50 to-pink-50 p-3 rounded-xl border border-purple-100">
  <div class="flex items-start">
    <div class="bg-purple-100 p-3 rounded-full mr-4 mt-1">
      <carbon:face-satisfied class="text-purple-600 text-2xl"/>
    </div>
    <div>
      <h3 class="font-bold text-lg mb-3">楽しさが生産性を高める</h3>
      <p class="text-sm leading-relaxed opacity-80">
        一流のエンジニアは、難しい問題を解くことにワクワクし、<br/>
        新しい技術を学ぶことに喜びを感じている。<br/>
        <span class="font-semibold text-purple-700">楽しむことで、集中力と創造性が最大化される。</span>
      </p>
    </div>
  </div>
</div>

<div class="bg-gradient-to-r from-orange-50 to-amber-50 p-3 rounded-xl border border-orange-100">
  <div class="flex items-start">
    <div class="bg-orange-100 p-3 rounded-full mr-4 mt-1">
      <carbon:light class="text-orange-600 text-2xl"/>
    </div>
    <div>
      <h3 class="font-bold text-lg mb-3">楽しむための実践ポイント</h3>
      <ul class="text-sm space-y-2 opacity-80">
        <li>✓ <span class="font-semibold">好奇心を大切に</span>：「なぜ？」「どうやって？」を追求する</li>
        <li>✓ <span class="font-semibold">小さな成功を祝う</span>：バグ修正や新機能実装を楽しむ</li>
        <li>✓ <span class="font-semibold">学びをゲーム化</span>：新しい技術習得を冒険として捉える</li>
        <li>✓ <span class="font-semibold">仲間と共有</span>：チームで喜びを分かち合う</li>
      </ul>
    </div>
  </div>
</div>

</div>
</div>

---
layout: center
class: text-center
---

<div class="mt-8 p-6 bg-gradient-to-r from-indigo-500 to-purple-600 text-white rounded-xl shadow-lg">
  <div class="flex items-center justify-center">
    <carbon:favorite class="text-7xl mr-10"/>
    <p class="text-3xl font-bold">
      「楽しむこと」こそが、一流への最短ルート
    </p>
  </div>
</div>

---
layout: center
class: text-center
---

# Thank you

<div class="mt-8 text-sm opacity-60">
  Reference: 『世界一流エンジニアの思考法』 (牛尾 剛 著)
</div>
