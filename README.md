# User Interface in the AI Era

**AI時代のユーザーインターフェース ── 人とAIの関係性を再定義する / User Interface in the AI Era: Redefining the Relationship Between Humans and AI**

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Language](https://img.shields.io/badge/Language-Japanese%20%7C%20English-blue)](docs/)

<p align="left">
  <img src="./assets/ogp_design.png" width="90%">
</p>

*Read this in other languages: [English](README_en.md)*

---

> **定義｜What is User Interface in the AI Era**
>
> **本書とは**、山内怜史（Satoshi Yamauchi）による、2026年にAIが人に頼まれる
> 前に動き始めたことを起点に、人とAIの関係が「人が操作し、AIが応える」から
> 「人が任せ、AIが動き、人が確かめる」へ変わり始めた構造を分析し、ユーザー
> インターフェースの仕事が「人に操作させること」から「人がどこで、どの単位で
> 判断するかを決めること」へ移ったことを論じた構造分析である。
>
> **This book** is a structural analysis by Satoshi Yamauchi examining how,
> as AI began to act before being asked in 2026, the relationship between
> humans and AI started shifting from "humans operate, AI responds" to
> "humans delegate, AI acts, humans verify" — arguing that the job of the
> user interface is moving from "making people operate" to "deciding where,
> and in what unit, people make judgments."
>
> *著者・全書籍一覧 / Author & full catalog: [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO)*

---

## 📖 概要

2026年、AIは人に頼まれる前に動き始めた。MetaはMuseを、OpenAIはdotsを、GoogleはGemini Tasksを、AppleはSiri AIを世に出した。大手各社が、人の代わりに動くAIを相次いで送り出したのである。人とAIの関係は、「人が操作し、AIが応える」から、**「人が任せ、AIが動き、人が確かめる」**へ変わり始めた。

この変化は、1つの矛盾を抱えている。AIが強くなるほど、人の確認は必要になる。しかし確認を増やすほど、人は読まずに押すようになる。Anthropicの公表によれば、Claude Codeの利用者は手動の承認の93%をそのまま承認していた。危険なコマンドを偽装して紛れ込ませた検証では、人が止めたのは13.6%で、自動の判定が止めたのは89%だった。だから製品は、確認そのものを減らす方向へ動いている。

本書はこの構造変化を、一文で捉える。**AIが強くなるほど、インターフェースの仕事は「人に操作させること」から「人がどこで、どの単位で判断するかを決めること」に変わる。** そのうえで、デザイナーが向き合う4つの問いを立てる。

1. どこでは人に戻さず、機械で止めるか
2. どの単位で人に戻すか（1つの操作／計画／結果）
3. 戻した瞬間に、判断できるだけの情報をどう見せるか
4. 戻せないことを、どう扱うか

本書は「画面は消える」という予言をしない。承認画面のパターン集でもない。各社の製品の設計、研究の結果、規制と禁止の動き、そしてAIをつくる人々の言葉から、判断の置き場所がどこへ移ったのかを一本の線でつなぐOSS書籍である。主な読者は、ユーザーインターフェースを設計するデザイナーである。各章の末尾には「事業への示唆」を置き、事業の未来を考えるビジネスパーソンにも届くようにした。終章では、事実と構造を積み上げた後に、人とAIの理想の関係性についての著者の見解を示す。

---

## 📄 ドキュメント

| ファイル | 言語 | 内容 |
| --- | --- | --- |
| [user-interface-in-the-ai-era_JP.md](./docs/jp/user-interface-in-the-ai-era_JP.md) | 🇯🇵 日本語 | 本文（日本語版） |
| [user-interface-in-the-ai-era_EN.md](./docs/en/user-interface-in-the-ai-era_EN.md) | 🇺🇸 English | 本文（英語版） |

---

## 📑 目次

- **序章:** いま何が起きたか
- **第1章:** 画面は誰が開くのか
- **第2章:** 人の確認が効かなくなるとき、どの単位で人に戻すか
- **第3章:** 承認の画面では守れないものを、どう扱うか
- **第4章:** インターフェースの相手は、使う人だけなのか
- **第5章:** これから何が決まるのか
- **終章:** 人とAIの理想の関係性は、どこにあるのか

---

## 🔗 Related Projects

本書は、以下のOSSプロジェクトと相互に接続されている。

| プロジェクト | 概要 | リンク |
| --- | --- | --- |
| **The 10:80:10 Principle**            | 判断の両端を握る思考のOS。人とAIの共創黄金比「10:80:10」の法則 | [GitHub](https://github.com/Leading-AI-IO/the-10-80-10-principle)          |
| **The Redesign of Design Strategy**   | デザイン戦略の再定義。IDEO崩壊の構造分析を含む | [GitHub](https://github.com/Leading-AI-IO/design-strategy-in-the-ai-era)   |
| **The Attention Economy Is Over**     | アテンション・エコノミーの終わり。次世代SNSの設計条件 | [GitHub](https://github.com/Leading-AI-IO/the-attention-economy-is-over)   |
| **Enterprise Security in The AI Era** | パッチの向こう側 ── AI時代のエンタープライズ・セキュリティを、世界の提言から読む | [GitHub](https://github.com/Leading-AI-IO/enterprise-security-in-the-ai-era) |
| **The Agentic Commerce Economy**      | AIエージェントが購買を代行する時代、広告モデルの構造的変化 | [GitHub](https://github.com/Leading-AI-IO/agentic-commerce-economy)        |
| **Advertising, Redesigned**           | AI時代の広告の未来を、7社の戦略と構造分析から描くOSS書籍 | [GitHub](https://github.com/Leading-AI-IO/advertising-redesigned)          |
| **The Edge of Intelligence**          | AIがあなたのデバイスで動く時代：クラウドの終わりと、エッジの始まり | [GitHub](https://github.com/Leading-AI-IO/edge-ai-intelligence)            |
| **The AI Strategist**                 | AIストラテジストという職業を定義し、BTC交差点で戦うための実践的フレームワーク | [GitHub](https://github.com/Leading-AI-IO/the-ai-strategist)               |

その他の書籍は [github.com/Leading-AI-IO](https://github.com/Leading-AI-IO) を参照。

---

## 👤 著者

**Satoshi Yamauchi** (山内 怜史)

* **AI Strategist & Business Designer at Sun Asterisk Inc.**

* **Founder / AI Strategist at [Leading.AI](https://www.leading-ai.io/)**

* 15年以上にわたりBusiness・Technology・Creativeの3領域を越境。フューチャーアーキテクトでITコンサルタントとして40案件のPL/PMを推進後、リクルートで事業戦略・新規事業開発に従事。Sun Asteriskでビジネスデザイナー兼AIストラテジストとして、新規事業×生成AIの方法論「Depth & Velocity」を体系化。

* This project is part of the research by Leading.AI.

* [📒 Read my insights on Note](https://note.com/satoshi_yamauchi)

* [🌐 Visit Leading.AI Official Website](https://www.leading-ai.io/)

---

## 🤝 Contributing

Issues and Pull Requests are welcome. 本書の構造分析に対するフィードバック、AIエージェントの承認・通知・権限の設計に関する最新事例や研究の追加情報、誤字脱字の修正など、皆様からのContributeを歓迎します。

---

## 📝 License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).<br>
© 2026 Satoshi Yamauchi / [Leading AI](https://www.leading-ai.io/) — Licensed under CC BY 4.0
