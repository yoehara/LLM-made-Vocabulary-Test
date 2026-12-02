# An LLM-made vocabulary size test for English

140 items · 14 levels (the 1st to the 14th 1,000 word families) · CC BY-SA 4.0 · [日本語](#日本語)

Yo Ehara, 2026. The items were written by a large language model (Anthropic's Claude) under the author's direction. Item set dated 2026-11-24.

This is a 140-item multiple-choice test of written receptive vocabulary size.
It follows the design of Nation and Beglar's (2007) Vocabulary Size Test (VST), but every target word, sentence and answer option was newly written.
The test is licensed under CC BY-SA 4.0: you may copy, share and adapt it, including commercially, as long as you give credit and release adapted versions under the same licence.

> **Status: not yet checked by native speakers.**
> The items have not been reviewed by human native-speaker item writers or trialled with learners, and the conversion from score to vocabulary size is provisional.
> Treat scores as rough estimates.
> This is not the VST, and it is not affiliated with or endorsed by the VST's authors.

## Files

| File | Contents |
| --- | --- |
| `vocabulary_size_test.txt` | Instructions, the 140 items and the answer key (plain ASCII text) |
| `LICENSE` | Creative Commons Attribution-ShareAlike 4.0 International legal code |
| `README.md` | This file |

The answer key is at the end of the text file. Remove it before giving the file to learners, but keep the author and licence lines at the top.

## Format

The test has 14 levels of 10 items.
Level *n* samples the *n*th 1,000 word families of Paul Nation's BNC/COCA word family lists, so each item stands for 100 word families.

Each item gives the target word, a short sentence that uses the word without defining it, and four options.
In the text file the target is marked with asterisks:

```
54. etch: The glass was *etched*.
   a. broken into pieces
   b. marked with lines cut into its surface
   c. painted gold
   d. covered with a thin piece of white cloth
```

Every option can replace the starred word or words and leave a grammatical sentence ("The glass was painted gold.").
There is no "I don't know" option, and test-takers are asked to answer every item.
Spelling is British.

## Scoring

Give one point for each correct answer. There is no penalty for wrong answers.
The score multiplied by 100 is a provisional estimate of receptive vocabulary size in word families (maximum 14,000).

Blind guessing scores about 35 out of 140 on average, which the conversion would read as 3,500 word families.
The estimate is therefore inflated for test-takers who guess a lot, and low scores carry little information.

## How the items were made

1. **Target words.** For each level, 70 headwords were drawn at random (fixed seed) from the corresponding BNC/COCA list, after removing the VST's target words. Ten of the 70 were then chosen by judgement: words with one dominant meaning that can be defined in more frequent words. Function words, proper nouns, offensive words and highly technical terms were passed over. The levels are therefore not strict random samples.
2. **Defining vocabulary.** Every word in the sentences and options, other than the target itself, comes from a more frequent level than the target. Items at the first level use only first-1,000 words. A script checked this against the lists.
3. **Distractors.** The distractors are meanings of unrelated words of the same part of speech that fit the same sentence. Unlike the VST, they are not systematically the meanings of other words from the same level.
4. **Guessing cues.** Each of a, b, c and d is correct 35 times, at most 3 times in a level and never 3 times in a row. The length of the correct answer is balanced too: by character count it is the longest option in 35 items, the second longest in 36, the third in 34 and the shortest in 35. Simple rules such as "choose the longest option", "choose the shortest", or "choose the option that contains a comma, *and*, *or* or a relative clause" each score between 27 and 40 out of 140, against 35 for random guessing.
5. **Drafting and review.** The items were drafted with an AI system (Anthropic's Claude) under the author's direction. They were revised after two AI-assisted reviews that looked for ambiguous keys, competing senses, regional usage and ungrammatical substitutions. The last revision, which balanced the lengths of the options, was checked only by script and by the drafting system.

## Relationship to the VST and other rights

- **Not the VST.** The levels, item format and scoring follow the published description of the VST (Nation & Beglar, 2007). No VST item text is reproduced. None of the 140 target words, and no word in the same word family, is a target word in the 14,000 version or in versions A and B of the 20,000 version of the monolingual VST (340 items, 217 distinct target words). Overlap with other vocabulary tests was not checked.
- **Word lists.** The BNC/COCA word family lists were used only to choose words and to check frequency levels. The copy used is the release labelled `basewords_130`. The lists are not included in this repository; they are available from Paul Nation's resources pages (see References).
- **Licence.** © 2026 Yo Ehara. This test and its documentation are licensed under the [Creative Commons Attribution-ShareAlike 4.0 International licence](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). The full text is in `LICENSE`. You may copy, redistribute and adapt the material for any purpose, including commercially, provided that you give appropriate credit, link to the licence, say whether you made changes, and distribute any adapted version under the same licence.
- **How to credit.** For example: "*An LLM-made vocabulary size test for English* by Yo Ehara (item set dated 2026-11-24), <https://github.com/yoehara/LLM-made-Vocabulary-Test>, licensed under CC BY-SA 4.0". In a paper: Ehara, Y. (2026). *An LLM-made vocabulary size test for English* (item set dated 2026-11-24). <https://github.com/yoehara/LLM-made-Vocabulary-Test>
- **AI-drafted text.** The items were drafted by an AI system. In some jurisdictions, text produced in this way may not be protected by copyright, or may be protected only in part. Where that is so, the licence conditions may not be legally enforceable. The author asks you to follow them in any case. This is not legal advice.

## Known limitations

- There are no validation data. Nothing yet shows that item difficulty rises with level or that "score × 100" is accurate for this test.
- The target words were chosen by judgement from random samples, which favours concrete words that are easy to define. Each level may be easier or harder than a random sample of that level would be.
- The options are in English, so the test also depends on reading the definitions.
- The lists combine British and American corpora, so a few targets are mainly North American (*snicker*, *tuxedo*, and *casket* in the sense of "coffin").
- Some items test an inflected form (for example *rent*, the past participle of *rend*).
- The answer key is public, so the test is unsuitable for high-stakes use.

## References

- Nation, I. S. P., & Beglar, D. (2007). A vocabulary size test. *The Language Teacher, 31*(7), 9–13.
- [The Vocabulary Size Test](https://www.wgtn.ac.nz/lals/resources/vocabulary-tests), Paul Nation's resources, Te Herenga Waka—Victoria University of Wellington.
- [Vocabulary lists](https://www.wgtn.ac.nz/lals/resources/paul-nations-resources/vocabulary-lists) and [Vocabulary analysis programs](https://www.wgtn.ac.nz/lals/resources/paul-nations-resources/vocabulary-analysis-programs) (the Range program includes the BNC/COCA word family lists), Paul Nation's resources.

---

## 日本語

作者: Yo Ehara（2026年）。問題は作者の指示のもとで大規模言語モデル（Anthropic の Claude）が作成しました。問題セットの日付: 2026-11-24

英語の受容語彙サイズ（読んで意味がわかる語の数）を測る、140問の四択テストです。
Nation & Beglar (2007) の Vocabulary Size Test（VST）の設計にならっていますが、出題語・例文・選択肢はすべて新しく書いたものです。
CC BY-SA 4.0 で公開しています。作者名を表示し、改変版を同じライセンスで公開することを条件に、営利目的を含めて複製・再配布・改変ができます。

> **現状: 未検証です。**
> 人間の英語母語話者による校閲も、学習者に実施したデータによる検証も行っていません。得点から語彙サイズへの換算は暫定値です。
> 本テストは VST そのものではなく、VST の作者とは無関係です。

### ファイル

| ファイル | 内容 |
| --- | --- |
| `vocabulary_size_test.txt` | 受験者向けの指示、140問、解答キー（ASCII のプレーンテキスト） |
| `LICENSE` | CC BY-SA 4.0（Creative Commons Attribution-ShareAlike 4.0 International）の全文 |
| `README.md` | この文書 |

解答キーはテキストファイルの末尾にあります。受験者に配るときは削除してください。冒頭の作者名とライセンスの行は残してください。

### 形式と採点

- 14レベル × 10問。レベル *n* は Paul Nation の BNC/COCA 語族リストの第 *n* 1,000語族から出題しており、1問が100語族を代表します。
- 各問は、出題語、その語を使った短い文（語の意味は説明しない）、4つの選択肢からなります。文中の出題語は `*` で囲んであります。
- どの選択肢も、`*` で囲まれた部分とそのまま置き換えて文が成立します。
- 「わからない」の選択肢はなく、全問に答えるよう指示しています。綴りは英式です。
- 正答1問につき1点、誤答の減点はありません。得点 × 100 が語族数の暫定的な推定値です（最大 14,000）。
- でたらめに答えても平均35点（3,500語族相当）になるため、推測の多い受験者では過大に出ます。

### 作成方法

1. **出題語**: 各レベルの BNC/COCA リストから、VST の出題語を除いたうえで、固定シードで見出し語を70語ずつ無作為抽出しました。その70語から、意味が一つに定まりやすく、より高頻度の語で定義しやすい語を判断で10語選んでいます（機能語・固有名詞・卑語・専門用語は除外）。したがって各レベルは厳密な無作為標本ではありません。
2. **定義に使う語**: 例文と選択肢に使った語は、出題語自身を除き、すべて出題語より高頻度のレベルの語です（第1レベルの問題は第1 1,000語のみ）。スクリプトでリストと照合しました。
3. **誤答**: 同じ文に当てはまる、同じ品詞の無関係な語の意味として書いています。VST のように「同じレベルの別の語の定義」に揃えることはしていません。
4. **推測の手がかり**: 正答位置は a〜d が各35回です。正答の長さの順位も均等にしてあり、文字数では最長35問、2番目36問、3番目34問、最短35問です。「最長を選ぶ」「最短を選ぶ」「カンマ・and・or・関係節を含む選択肢を選ぶ」といった単純な規則の得点は 27〜40点で、でたらめの期待値35点と大差ありません。
5. **作成と点検**: 問題は作者の指示のもとで AI（Anthropic の Claude）が起草し、AI を使った2回のレビュー（正答の曖昧さ、別語義、地域差、置き換え時の文法）を受けて修正しました。選択肢の長さを均等にした最後の修正は、スクリプトと起草した AI 自身による点検しか受けていません。

### VST との関係と権利

- レベル構成・問題形式・採点方法は、公開されている VST の説明（Nation & Beglar, 2007）にならっています。VST の問題文は転載していません。140語の出題語は、単一言語版 VST の 14,000版と 20,000版 A・B の出題語（延べ340項目、異なり217語）と、語の単位でも語族の単位でも重複していません。他の語彙テストとの重複は確認していません。
- BNC/COCA 語族リストは、語の抽出と頻度レベルの確認にだけ使いました（使用したのは `basewords_130` と表示された配布版）。リスト自体はこのリポジトリに含めていません。
- © 2026 Yo Ehara。本テストと文書は [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)（クリエイティブ・コモンズ 表示 - 継承 4.0 国際）で提供します。全文は `LICENSE` にあります。適切なクレジットの表示、ライセンスへのリンク、変更の有無の明示、改変版を同じライセンスで公開することを条件に、営利目的を含めて複製・再配布・改変ができます。
- クレジットの表記例: 「*An LLM-made vocabulary size test for English* by Yo Ehara (item set dated 2026-11-24), <https://github.com/yoehara/LLM-made-Vocabulary-Test>, licensed under CC BY-SA 4.0」。論文での表記例: Ehara, Y. (2026). *An LLM-made vocabulary size test for English* (item set dated 2026-11-24). <https://github.com/yoehara/LLM-made-Vocabulary-Test>
- 問題は AI が起草したものです。こうした文章は、国や地域によっては著作権で保護されない、または一部しか保護されない可能性があります。その場合、ライセンスの条件に法的な拘束力が及ばないことがありますが、作者としては条件に従っていただくようお願いします。これは法的助言ではありません。

### 既知の制約

- 検証データがありません。レベルが上がるほど難しくなるか、「得点 × 100」が妥当かは未確認です。
- 出題語を判断で選んだため、定義しやすい具体的な語に偏っています。
- 選択肢が英語なので、定義文を読む力にも左右されます。
- リストが英米のコーパスを合わせたものなので、主に北米で使われる語が少数あります（*snicker*、*tuxedo*、「棺」の意味の *casket*）。
- 活用形の知識を含む問題があります（*rend* の過去分詞 *rent* など）。
- 解答キーを公開しているので、合否などに関わる用途には向きません。
