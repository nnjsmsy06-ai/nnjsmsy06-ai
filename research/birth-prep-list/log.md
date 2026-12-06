# log: birth-prep-list

## 0周目（2026-12-05）
- 依頼: ユーザーが貼った出産準備リスト改善案の医学・安全面の裏取り。論点8個を設定。

- 検索役A（公式・医学）と検索役B（体験談・産院）を Haiku で並列起動。両方戻った。検索の JSON は queries.jsonl に入れていない（親の手落ち）。
- 媒体の内訳: 公的（消費者庁・厚労省・国交省・自治体）、産院の患者向け PDF、MSD マニュアル、学会見解、民間（楽天ママ割・hugkum）。note・神戸新聞は検索に出なかった。

## 1周目
- 保存 OK 約25本。FAIL: CDC・AAP・allabout・kango-roo（403）、PubMed（確認画面）、鶴岡市の転載パンフ（OCR 不可）。
- 後ろへ: 日本医事新報の記事から日本小児科学会の見解へたどった。
- tesseract を入れて病院の画像 PDF を OCR。1頁の短い PDF 5本は ingest.py --short-ok で取り込んだ。

## 区切り
- 論点8個のうち5個に原文が付いた。3個は一部のみ（チャイルドシートの呼吸・骨盤ベルト・note/神戸新聞の元記事）。親の追加検索3回でも見つからず。飽和は数えていない。周の上限（4周）の前に区切った。
- 起動した検索役2本はどちらも終了済み。

## ユーザーの回答（「感覚と合った？」への答え・原文のまま）
小児の良性腫瘍の再発までの期間中央値
PubMedで確かめた小児の多施設研究（Knaus 2023, J Pediatr Adolesc Gynecol, DOI）が、いちばん直接の数字です。21歳以下の良性卵巣腫瘍426例で、病理で確認された再発は11例（2.6%）でした。そのうち半数が術後12.8か月までに、75%が23.3か月までに起きています。
• 成熟嚢胞性奇形腫では、10〜29歳で核出術後の5‐year cumulative recurrence rate after surgery in young women with ovarian MCT was 11.2% in the cystectomy groupという報告があります（Park 2022）。ただ抄録には、再発までの期間の中央値は書かれていません。 
• 若さそのものも再発のリスクです。The mean age of patients with cyst recurrence was significantly lower than that of patients without recurrence (p = 0.02). 
• 成熟奇形腫だけの「再発までの期間の中央値」は、今回の検索でははっきりした数字が見つかりませんでした。
