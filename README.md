# Spec-Driven AI Music Development（AI音楽 仕様駆動開発）

[日本語](README.md) | [English](README.en.md)

**Google Flow Music（Lyria 4）** を用いた、エンジニアリング志向の楽曲制作および音響検証ワークフローの記録リポジトリです。偶発的なプロンプトの試行錯誤（いわゆる「ガチャ」）に頼るのではなく、ソフトウェア開発と同様に **要件定義 $\rightarrow$ アーキテクチャ・プロンプト仕様設計 $\rightarrow$ バイナリビルド（48kHz ステレオ WAV） $\rightarrow$ DSP／MIDI リバースエンジニアリング $\rightarrow$ リファレンス実機による検収** という体系的なプロセスで楽曲を開発します。

---

## 1. システム構成と制作パイプライン（System Architecture & Production Pipeline）

### 1.1 ソフトウェア・クラウド環境
* **生成エンジン:** Google Flow Music (`Lyria 4`) — ブラウザベースの事前プランニングおよび音響合成（`48kHz` ステレオ リニアPCM WAV出力）
* **開発・同期環境:** Android スマートフォン ブラウザ（外出先でのアイデア出し・仕様実行） $\leftrightarrow$ Windows 11 PC (`PC-HM750PAW`)（Google アカウントによるクラウド同期）
* **MIDI 採譜・スコア解析:**
  * **Basic Pitch (Spotify):** クライアントサイドのニューラルネットワークによるポリフォニック（和音対応）音声 $\rightarrow$ MIDI 自動採譜（`WAV` $\rightarrow$ `SMF`）
  * **世界樹 (Sekaiju v8.3):** オープンソースの MIDI シーケンサーによるピアノロール検証、五線譜（譜面）表示、および GM 音源割り当て

### 1.2 リファレンス再生ハードウェア構成（ビットパーフェクト検証環境）
OS 側でのリサンプリングや DSP による音色変化（脚色）を排除し、倍音バランス・ステレオ定位・ダイナミックレンジを正確に評価するための基準再生チェーンです。

```text
[Windows 11 PC (PC-HM750PAW)]
   │  出力形式: リニア PCM（OS・アプリ音量 100%、DSP エフェクト無効）
   ▼  HDMI デジタル出力
[AVアンプ: SONY STR-DN2030]
   │  再生モード: 2CH DIRECT（純粋ステレオバイパス）
   ▼  スピーカー出力
[リファレンススピーカー: SONY SS-CS5]
```

*(注：PC から STR-DN2030 の `HDMI IN (for AUDIO)` へ直接 HDMI 接続することで、テレビ側の ARC パススルー上限である `16-bit / 48kHz` の制限を回避し、最大 `24-bit / 192kHz` LPCM 伝送に対応します。)*

---

## 2. 楽曲仕様書（Track Specifications）

### Track 01: *Shinjuku Twilight* (`Spec v1.0`)

#### 概要・メタデータ
* **タイトル:** *Shinjuku Twilight*
* **ジャンル / ムード:** アーバン・ナイトジャズ / シティ・ポップ（メロウ＆ノスタルジック）
* **再生時間:** `03:13`
* **出力フォーマット:** `48kHz` ステレオ WAV
* **ビルドバリエーション:**
  * **`v1.0-inst`（インストゥルメンタル版）:** サックス四重奏（ソプラノ、アルト、テナー、バリトン）
  * **`v1.1-vocal`（ボーカルアレンジ版）:** リードボーカル ＋ ジャズ・バッキングアンサンブル

#### 音響・楽器編成仕様
* **アンサンブル構成:** 同族シングルリード木管楽器（ソプラノ・アルト・テナー・バリトンサックス）による4声部ハーモニー。
* **倍音特性:** テンションコードを含む密集ジャズボイシングと、偶数次・奇数次倍音（$2f_0, 3f_0, 4f_0, \dots$）の重なり合いにより、弱奏部ではクラリネットアンサンブルをも思わせる温かく溶け合った木管の響きを形成。

#### DSP・MIDI 解析ノート（`Basic Pitch` $\rightarrow$ `Sekaiju`）
* **解析結果:** ポリフォニック自動採譜により、楽曲全体のコード進行および高音域メロディの輪郭が大譜表（ピアノ／オルガン譜形式）として高精度に抽出されることを確認。
* **技術的課題（高調波オーバーラップ）:** 4本のサックスが類似したリード音色と倍音構造を持つため、上声部の基本周波数（$f_0$）とバリトン／テナーの低音域が発する第2・第3倍音（$2f_0, 3f_0$）の周波数がスペクトル上で一致・衝突する。1トラックに統合された和音 MIDI データから、人間が実際に演奏可能な4パート分の単音移調譜（$B\flat$ 管 / $E\flat$ 管）へ自動分離するには、ボイシング分離アルゴリズムや専用の音源分離前処理が必要となる。

---

### Track 02: *Summer Breeze on Route 134* (`Spec v2.0`)

#### 概要・メタデータ
* **タイトル:** *Summer Breeze on Route 134*（仮題: *Coastal Sunset '85*）
* **ジャンル / ムード:** 1980年代 日本のシティ・ポップ / AOR バラード（明るく開放的でノスタルジックな夏の海辺）
* **テンポ / 拍子:** `84 BPM` / 4/4拍子
* **出力フォーマット:** インストゥルメンタルのみ（`48kHz` ステレオ WAV）

#### 音響・楽器編成仕様（異種楽器による定位・分離設計）
`Spec v1.0` での知見を踏まえ、楽器ごとの空間定位と周波数分離を明確化するために設計した異種編成モデルです。

* **リードメロディ（センター定位）:** **テナーサックス（Tenor Saxophone）** — 歌心のある表現力豊かなフレージング。豊かな息遣い（ブレス感）、金属的なリードの共鳴、滑らかなビブラートを強調。
* **和声・伴奏（ステレオ広がり定位）:** **アコースティックピアノ ＆ エレクトリックピアノ（Rhodes系）** — 透明感のあるコードバッキングと煌びやかなアルペジオ。
* **リズム・パーカッション（タイト＆軽快）:** **サマー・パーカッション** — コンガ、シェイカー、ウインドチャイム、軽いリムショット（重厚なドラムセットをあえて外し、爽やかな空気感を維持）。
* **低域基盤（ボトム定位）:** **ソフトなフレットレス／エレクトリックベース** — テナーサックスの帯域をマスクせず、ピアノの低音域を温かく支えるベースライン。

#### 楽曲構成タイムライン
1. **`[0:00 - 0:25]` Intro:** ウインドチャイム、透明感のあるピアノの和音、軽やかなシェイカーで夏の海辺の空気感を提示。
2. **`[0:25 - 1:10]` Verse A（Aメロ）:** 優しいピアノとコンガの伴奏に乗せ、テナーサックスが抒情的な主旋律を奏で始める。
3. **`[1:10 - 1:55]` Chorus B（サビ）:** 視界が開けるような明るい転調。テナーサックスが表現力豊かな高音域へと伸びやかに歌い上げる。
4. **`[1:55 - 2:35]` Bridge / Solo（間奏）:** 煌びやかなピアノソロと情熱的なテナーサックスソロによるコール＆レスポンス（掛け合い）。
5. **`[2:35 - 3:20]` Final Chorus & Outro:** メインテーマの再現後、ピアノとパーカッションの余韻を残しながら穏やかにフェードアウト。

#### Lyria 4 入力用プロンプト仕様
```text
1980s Japanese City Pop ballad instrumental, bright and uplifting summer ocean breeze atmosphere, 84 BPM. Expressive and warm tenor saxophone playing the main vocal-like melody with rich breathy tone and smooth vibrato, clearly separated in the center mix. Accompanied by sparkling acoustic and electric piano chords, light summer percussion including congas, shakers, and subtle wind chimes, supported by a warm soft bassline. No vocals, instrumental only. Clean audiophile studio recording, wide stereo imaging, nostalgic 80s Tokyo seaside resort vibe.
```

---

## 3. 今後のエンジニアリング・ロードマップ（Future Roadmap）

* **オーディオ伝送経路のアップグレード:** `PC-HM750PAW` から `SONY STR-DN2030`（`HDMI IN - for AUDIO`）へ専用の 5m 4K ハイスピード HDMI ケーブルを直結し、完全な `24-bit / 192kHz` LPCM 再生環境を構築する。
* **マルチトラック楽譜の自動生成アルゴリズム検証:** 基本周波数（$f_0$）トラッキング、振幅エンベロープによる発音時間（オンセット／オフセット）の量子化、および楽器固有の音域・フォルマント特性を用いたパート振り分けにより、WAV マスター音源から演奏可能なマルチトラック `SMF Format 1` 譜面を直接出力するパイプラインを探求する。

## 🎵 BGM / Audio Assets（音源について）

本リポジトリに含まれる音声ファイル（`.mp3`）は、Googleの音楽生成AI（Lyria）を使用して生成したオリジナル音源です。

* **ライセンス / 利用条件:** フリー音源として公開しています。個人・商用を問わず、ダウンロード、再生、動画やソフトウェアへの組み込みなど自由にご利用いただけます（クレジット表記は任意です）。
* **AI生成物に関する注記:** 本音源はAIによって生成されたものであり、公開者は著作権を主張しません。また、Googleの電子透かし技術（SynthID）が含まれている場合があります。
* **免責事項:** 本音源は現状のまま（AS-IS）提供されます。既存の楽曲との偶発的な類似や、本音源の利用によって生じたいかなる損害・トラブルについても、公開者は一切の責任を負いません。利用者ご自身の責任においてご使用ください。

### Audio Assets (English)
The audio files (`.mp3`) included in this repository were generated using Google's music generation AI (Lyria).

* **Terms of Use:** Released as royalty-free audio. You are free to download, play, and use these files in personal or commercial projects (attribution is optional).
* **AI Generation Notice:** These tracks are AI-generated, and the publisher claims no copyright over them. They may contain Google's SynthID audio watermark.
* **Disclaimer:** These audio files are provided "AS IS", without warranty of any kind. The publisher assumes no responsibility or liability for any accidental similarity to existing copyrighted works or any damages arising from the use of these files. Use at your own risk.

* [Seaside Breeze.mp3](https://github.com/YoshiakiKoizumija142397/spec-driven-ai-music/raw/main/Music/Seaside%20Breeze.mp3)
* [Shinjuku Twilight (Vocal Ver).mp3](https://github.com/YoshiakiKoizumija142397/spec-driven-ai-music/raw/main/Music/Shinjuku%20Twilight%20(Vocal%20Ver).mp3)
* [Shinjuku Twilight.mp3](https://github.com/YoshiakiKoizumija142397/spec-driven-ai-music/raw/main/Music/Shinjuku%20Twilight.mp3)