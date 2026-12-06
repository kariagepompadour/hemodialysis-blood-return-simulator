# 血液透析 返血・抜針・止血シミュレーター
**(Hemodialysis Blood Return & Termination Simulator)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser%20(PC%20%2F%20Smartphone)-green)
![Language](https://img.shields.io/badge/Language-日本語%20%2F%20English-orange)

<table>
<tr>
<td valign="top" width="480">

English: [README.md](README.md)

血液透析終了時の**「生食置換返血（手動・自動）・クランプ／ポンプ操作・抜針・止血（スリル確認）・穿刺針や回路の密閉廃棄・ベッド周囲と装置の清拭消毒・手袋脱衣と手指衛生」**をブラウザ上で体験できる教育用シミュレーターです。

日常業務では自動返血機能が普及していますが、停電・装置トラブル・災害時などの緊急対応や安全確認の基本を理解するため、**手動（生食置換返血）**を中心としつつ**自動返血**への切り替えにも対応しています。また、操作に迷ったときに次のクリック箇所を丸く点滅表示する**「💡 レクチャー」ボタン**を搭載しています。

**公開デモ:** https://kariagepompadour.github.io/hemodialysis-blood-return-simulator/

**不具合報告・ご意見:** アプリ上部の「📮 不具合報告」ボタン、または[こちらのフォーム](https://docs.google.com/forms/d/e/1FAIpQLSeFubPbCMs8x3hFxMKXE5KsN56Ke3uGzG4L-SAMbI5nE-nPog/viewform)から（個別のご返信はお約束できません）

</td>
<td valign="top" width="320">

<img src="poster_ja.png" width="320" alt="血液透析 返血・抜針・止血シミュレーター ポスター（日本語）">

</td>
</tr>
</table>

> **⚠️ 免責事項 / Medical Disclaimer**  
> 本ツールは教育・手順確認用の学習シミュレーターであり、実際の医療機器の操作や臨床診断・治療の代替となるものではありません。本教材は日本透析医会「透析施設における標準的な透析操作と感染予防に関するガイドライン（六訂版）」および日本透析医学会「透析専門研修指導マニュアル［第6版］」を参照して構成していますが、実際の回路仕様や返血・抜針・止血手順は施設・装置メーカーにより異なります。実臨床では必ず各施設のマニュアルおよび添付文書に従ってください。

---

## 主な特徴

1. **手動（生食置換返血）を中心としつつ自動返血にも対応**
   - **手動(生食置換)モード（既定）：** 補液ライン（生食バッグ、またはオンライン置換の透析液）による置換で、A側（動脈側）およびダイアライザ〜V側（静脈側）の血液が押し出されていく流れとクランプ・ポンプ連動を段階的に学習できます。返血の前には、装置の「■ 透析終了」で透析液の流れと除水を止めます。続いて、血流を下げてポンプは回したまま補液を開け、T字部（補液の合流部）の空気・血液をポンプ側へ移します（血栓を患者側へ押し込まないため。ダイアライザ添付文書の終了操作に準拠）。そのあとポンプを止めてA側を落差で返し、A側を閉じてポンプでV側を返します。
   - **自動返血モード：** 装置ボタン操作を想定した返血フローも体験でき、クランプ状態や置換液供給の確認ポイントを比較できます。「自動返血スタート」で装置が透析（透析液・除水）も終了し、A側は装置がポンプを止めたまま落差で返血し、A側クランプを閉じると装置がポンプを回してV側を返血します。
2. **「💡 レクチャー」ボタン（次の一手スポットライト機能）**
   - 初学者が手順に迷った際、ヘッダーの「💡 レクチャー」を押すと、現在の状態から次にクリック／タップすべきボタンやクランプを点滅する丸印で囲み、操作理由を表示します。
3. **日本透析医会ガイドライン（六訂版）・日本透析医学会指導マニュアル［第6版］に沿った終了・感染対策**
   - **手技前後の手指衛生・PPE：** 返血や抜針・止血などの処置前後の手指衛生と未使用ディスポーザブル手袋（および状況に応じた非透水性ガウン／エプロン、マスク、ゴーグル／フェイスシールド）の着用・廃棄を重視。
   - **抜針操作の安全確認：** ポンプ停止・クランプ閉鎖の確認と、返血・パネル操作後の抜針手順や汚染手袋でのパネル接触回避を意識した流れ。
   - **内シャントの圧迫止血：** スリルが確認できる圧迫から段階的減圧・止血確認までの基本手順をテンポよく確認可能。
   - **密閉廃棄・リキャップ禁止：** 使用済み穿刺針をリキャップせず耐貫通性専用容器へ廃棄し、ダイアライザ・血液回路は残液が漏出・飛散しないよう閉鎖回路として密閉し感染性廃棄物として処理。ベッド柵・オーバーテーブル・椅子と装置外装は透析終了ごとに0.05〜0.1％次亜塩素酸ナトリウムなどで清拭消毒し（感染予防GL 第3章Ⅲ、Level 1A。床・壁は消毒不要）、手袋を外した直後に手指衛生を実施。
   - **終了手順の順番：** ①抜針 → ②針を直ちに廃棄 → ③圧迫止血 → ④回路・ダイアライザ密閉廃棄 → ⑤ベッド周囲・装置の清拭消毒 → ⑥手袋廃棄・手指衛生 の順に行います。順番を飛ばすと、先に行うべき手順を案内します。
4. **日英バイリンガルUI (`JP / EN`) とレスポンシブ表示**
   - PC横画面・スマホ縦画面に対応し、ヘッダーから日本語・英語を切り替えられます。

---

## 参考・関連シミュレーター
- **回路組み・プライミング前作:** [hemodialysis-setup-simulator](https://github.com/kariagepompadour/hemodialysis-setup-simulator)（[公開デモ](https://kariagepompadour.github.io/hemodialysis-setup-simulator/)）
- **[Virtual Anesthesia Machine — B. Braun Diapact CRRT Simulation（フロリダ大学）](https://vam.anest.ufl.edu/simulations/dialysissimulation.php)**
- **[OPENPediatrics Peritoneal Dialysis Simulator](https://www.openpediatrics.org/assets/simulator/peritoneal-dialysis-simulator)**

---

## ライセンス・開発者
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Developed by:** KARIAGEPOMPADOUR