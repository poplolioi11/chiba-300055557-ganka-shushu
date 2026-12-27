# 《眼科守株》（1824 年寫本，千葉大學附屬圖書館亥鼻分館，國書 300055557） / Ganka shushu — An Edo-Period Japanese Manuscript on Eye Disorders (1824)

《眼科守株》是日本江戶時代的眼科寫本，千葉大學亥鼻分館藏本題記署文政七年（1824）春。全書以「風眼門」起筆，分列外障、虛眼、弱目等名目，記述眼部疼痛、腫脹與視物異常。文中穿插圓圈、三角記號與雙行小注，呈現抄者如何在同一欄裡區分病名、說明與方名。逐欄轉錄可供研究近世日本的眼科詞彙、漢字與片假名的混用及醫書傳抄。

一冊 18 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Ganka shushu is a Japanese manuscript on eye disorders dated to the spring of 1824 in a handwritten note in the Chiba University copy. It opens with a section on fūgan and records pain, swelling and changes in vision under a series of headings. Circles, triangles and smaller paired lines distinguish entries within the columns. The transcription supports research on the history of ophthalmology, medical vocabulary and the use of kanji and katakana in Edo-period manuscripts.

All 18 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300055557-ganka-shushu/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055557) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055557/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055557-ganka-shushu)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

正文在 003 至 017，共 325 欄。先讀右面 R，再讀左面 L，各面由右至左、每欄由上往下。003 右面留白並有朱色圓印，左面起書題。「003L03」即第 003 幅左面右起第三個有字欄。中縫題記見 003 幅註，眼形小圖見 015 幅註。封面、封底與攝影卡另見 [逐幅記錄](frames.tsv)。

手寫原欄由右至左，每欄另起一行。〔 〕標小字，〔右｜左〕標雙行小注。保留圈記、三角記號、假名及合字「ヿ」。〖 〗為暫讀，□ 為未辨。 分幅文字及 PDF 按幅排列，PDF 的頁邊列欄號，頁首連至原圖。無幅號文字依原序每欄一行。三種閱讀格式均照錄日文，不補現代標點。獨立版面記錄共 517 個區塊，其中 325 個有主欄編號。相鄰欄框可能因手寫筆勢而重疊。

本文は第 003 図から第 017 図までの計 325 行です。各見開きの右側から左側へ、各行は上から下へ読みます。原文の片仮名、合字「ヿ」、丸印、三角印を残し、現代の句読点は補っていません。小字を〔 〕で囲み、二行の割注は〔右｜左〕の順に示しました。〖 〗は仮の読み、□は判読できない字を示します。第 003 図の綴じ目の書き入れと第 015 図の目の形の図は、各図の注記に記載しています。

Frames 003–017 contain 325 handwritten columns. Read the right side first and each side from right to left. Frame 003 begins on the left. The gutter inscription in 003 and the eye-shaped drawing in 015 are described in the frame notes. The 517 layout regions include the 325 numbered columns. Their bounding boxes may overlap.

All reading formats keep the Japanese text, kana, the ligature ヿ, circles and triangles without adding modern punctuation. Each column starts on a new line. The PDF gives column identifiers and links to the source images. The plain continuous text omits frame headings. Small writing appears in 〔 〕, paired lines in 〔right｜left〕, tentative readings in 〖 〗 and unread characters as □.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 433 段小字與夾注。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 82 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 82 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300055557-ganka-shushu/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。依原圖由右至左分欄，保留片假名、原有圈記及三角記號。小字與雙行注另標，印章和透字見幅註。閱讀本分幅保留正文假名與句讀，原欄可循欄號回查。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Columns follow the manuscript from right to left. Katakana, circles and triangles are retained. Smaller writing and paired notes are marked separately. Frame notes distinguish seals and show-through. The reading edition keeps main-line kana and punctuation.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，DIG-CBUL-11168，83752。第 003 幅中縫題記為定年依據，館目未署作者，不據門下題記推定撰者。第 003 至 017 幅收正文，封面與攝影卡另記。未附館方影像。僅供歷史研究。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-11168, 83752. Source DOI 10.20730/300055557. A gutter inscription in frame 003 dates the copy. The catalogue names no author. Frames 003–017 contain the text. The covers and photographic identification card are described separately. No library images are included. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《眼科守株》（1824 年寫本，千葉大學附屬圖書館亥鼻分館，國書 300055557） / Ganka shushu — An Edo-Period Japanese Manuscript on Eye Disorders (1824)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300055557-ganka-shushu/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055557-ganka-shushu/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
