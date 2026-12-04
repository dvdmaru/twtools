---
title_zh: '海外網購英文地址怎麼分欄？台灣地址的 Address Line 1、Line 2、City 與郵遞區號'
title_en: 'How to Split a Taiwan Address at Overseas Checkout: Address Line 1, Line 2, City and Postal Code'
date: '2026-12-04'
category_zh: '海外購物'
category_en: 'Overseas Shopping'
readTime_zh: '約 11 分鐘'
readTime_en: '11 min read'
summary_zh: '已經把台灣住址翻成英文，卻卡在海外結帳的分欄？本文說明 Address Line 1、Line 2、City、District 與郵遞區號怎麼拆，並教你送出前怎麼倒讀核對。'
summary_en: 'Already have your Taiwan address in English but stuck on a split-field checkout form? This guide shows how to place Address Line 1, Line 2, City, District and postal code, and how to proofread before you submit.'
cover: '/blog-images/taiwan-address-line-1-line-2-checkout-cover.jpg'
image_credits:
  - src: '/blog-images/taiwan-address-line-1-line-2-checkout-cover.jpg'
    source: 'AI 生成主題示意插畫'
    license: 'self-owned'
keywords:
  - '海外網購地址'
  - 'Address Line 1'
  - 'Address Line 2'
  - '台灣地址英文分欄'
  - '郵遞區號'
  - 'City 與 District'
  - '結帳地址填寫'
tags:
  - '海外購物'
  - '英文地址'
  - '結帳欄位'
  - '郵遞區號'
author: 'TWTools 編輯部'
---

海外網購的地址欄，常見拆法是：Address Line 1 放門牌與路段，Address Line 2 放樓層與室號，City 與 District 依畫面放縣市或區，郵遞區號獨立一格，姓名則放在姓名欄（Name／Recipient）。不過每家商店的欄位設計不同，所以先選好 Country 為 Taiwan，再照畫面實際出現的欄位決定怎麼拆，最後把預覽畫面從大到小倒讀一遍。

本文假設你已經有一份翻好的英文地址，要處理的是「怎麼放進格子」。如果你還沒翻，可以先用 [TWTools 地址英文工具](/address/) 取得譯名與三碼區域郵遞區號，或讀站內的 [台灣地址英文翻譯入門教學](/blog/taiwan-address-english-translation-guide-2026/)。本文集中在拆格、預覽與修正。

## 先看畫面：你遇到的是分欄式還是單欄式

打開結帳頁，第一件事不是急著填地址，而是看畫面屬於哪一種。大致有三種常見樣子：第一種是分欄式，有 Country、Postal code、City、Address 1、Address 2，有時還有 State 或 Province；第二種是單欄式，只有一個叫 Address 或 Street address 的長格子；第三種是你選了國家之後，欄位才跟著重新排列。若連 City 與 Postal code 都沒有獨立欄位，就依表單示例把各層級依序放在同一欄，並在確認頁核對。

建議的第一個動作，是先把 Country/Region 選成 Taiwan，再看其餘欄位有沒有變動。HTML 標準把國家、郵遞區號、街道地址行與行政層級定義成不同的欄位類型，並說明行政層級的意義依國家而異（參考：[WHATWG HTML Standard 的表單自動填入規格](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill)）；而以 Shopify 為例，表單欄位也可能因地區設定與商店自訂而不同（參考：[Shopify 地址蒐集設定說明](https://help.shopify.com/en/manual/checkout-settings/address-collection-preferences)）。所以同一家店在你選美國和選台灣時，欄位名稱、順序甚至必填與否都可能不同。

另一個要提醒的是，不要拿朋友的結帳截圖當標準答案。同樣是 Shopify 架設的兩家店，畫面可能不完全一樣；而商家要求某欄必填，是商家自己的設定，不等於政府規定。

本文用中華郵政總公司的公務地址做示範，因為它是公開、可核實的機關地址，不是任何人的私人住址。英語官網列出的寫法是 No.55, Sec. 2, Jinshan S. Rd., Da-an District, Taipei City 106409, Taiwan (R.O.C.)（參考：[中華郵政英語官網](https://www.post.gov.tw/post/internet/U_english2/index.jsp?ID=35090101)）。下文所有拆法，都是編輯用這個例子做的示範，不是郵局對網購欄位的規定。

## Address Line 1 放什麼、Line 2 放什麼

Address Line 1 通常放街道地址，也就是門牌、段、路街這一串。Address Line 2 通常放補充資訊。Shopify 的開發文件描述的分工是：address1 通常是街道地址，address2 通常是 apartment、suite 或 unit，而 city、province、country、zip 則各自獨立（參考：[Shopify Storefront API 的 MailingAddress 物件](https://shopify.dev/docs/api/storefront/latest/objects/mailingaddress)）。台灣常見的樓層與室號，是本文比照 address2 的用途所做的延伸放法。

拿示範地址來看，Address Line 1 可以放 No. 55, Sec. 2, Jinshan S. Rd.。你可以倒讀驗證一次：No. 55 對回五十五號，Sec. 2 對回二段，Jinshan S. Rd. 對回金山南路。三個片段各對應中文地址的一個層級，沒有漏掉的，也沒有塞進不該放的東西。順序也符合英文習慣，從小單位往大單位排，也就是門牌在前、路名在後。

有一個很容易混淆的地方：中華郵政在國際郵件橫式信封的書寫說明裡，把收件資料分成姓名、街道門牌、鄉鎮縣市與郵遞區號、國名等幾行（參考：[中華郵政國際郵件橫式信封書寫方式](https://subservices.post.gov.tw/post/internet/Postal/index.jsp?ID=21003)）。那是一封實體信件上的行數安排，和網店表單的 Address Line 1、Line 2 沒有相同的定義。信封第一行是姓名，但網店表單裡姓名有專屬的 Name 或 Recipient 欄，不要因為郵局範例第一行是姓名，就把姓名塞進 Address Line 1。

實際操作時，可以用下面這張表快速檢查每個欄位該放什麼。

| 欄位 | 示範填法 | 判讀重點 |
| --- | --- | --- |
| Country | Taiwan | 先選，欄位可能因此重排 |
| Address Line 1 | No. 55, Sec. 2, Jinshan S. Rd. | 門牌與路段（無 District 欄時區名接行末） |
| Address Line 2 | 無樓室就留空 | 有樓層、室號才填 |
| City | Taipei City | 依畫面是自由輸入或下拉決定 |
| District | Da-an District | 有專欄就填，沒有則併入街道行 |
| Postal code | 106409 | 以門牌核對的完整碼為準 |

這張表的前提是畫面真的有這幾個欄位。如果畫面少了某一欄，後面的段落會說明該放去哪裡。另外，若欄位旁標示字數限制或格式提示，一律以畫面提示為準，本文不替任何商店設定限制。

## City 要填縣市還是區？依畫面的選單層級決定

City 是最容易被字面誤導的欄位。台灣的行政層級是縣市、區或鄉鎮市，而不少海外表單的 City 是為其他國家設計的，不一定剛好等於台灣的某一層。HTML 標準把行政層級定義成 address-level 1 到 4，並說明各層對應的行政單位依國家而異（參考：[WHATWG HTML Standard 的表單自動填入規格](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill)）。換句話說，不要只看到 City 就機械式地填「區」，也不要斷言全世界的 City 都是縣市，要看這個畫面給了你哪些層級。

下面用示範地址，列出四種常見畫面的處理方式。

| 畫面狀況 | 建議放法 | 要核對什麼 |
| --- | --- | --- |
| 有 City 與 District 兩欄 | City 填 Taipei City，District 填 Da-an District | 兩欄各自只放一個層級 |
| 只有 City，且是自由輸入 | City 填 Taipei City，區名接在街道行末 | 預覽畫面是否保留區名 |
| 縣市下拉加區下拉 | 依選單層級選縣市，再選區 | 選項拼法是否與你的譯名對應 |
| 另有 State 或 Province 且選填 | 無明示就不重複填 | 商家是否有文字指示 |

第二列值得多說一點。假設畫面沒有 District 欄，City 又是自由輸入，你把 City 填 Taipei City，這時 Da-an District 不能就此丟掉，因為少了區名，地址的層級就斷了一層。比較穩妥的做法，是把它放在自由地址欄的街道行末，變成 No. 55, Sec. 2, Jinshan S. Rd., Da-an District，然後在最終確認畫面核對標籤有沒有完整顯示。

第三列是下拉選單的情況。選單裡的縣市、區名拼法，可能和你手上的譯名略有出入，例如連字號或大小寫的差異。這時以選單為準去選，選到對應的那個項目，不要硬把你的拼法打進去。選不到對應項目時，先確認 Country 是不是 Taiwan，因為選錯國家，選單內容也會跟著錯。

第四列談的是 State 或 Province。台灣地址沒有美國那種州，所以如果這一欄是選填，又沒有商家的文字指示，不需要硬塞縣市進去，也不要把縣市同時填在 City 與 State 兩處。若這欄是必填，而下拉清單只有美國各州，就代表這個畫面可能不是為台灣收件設計的，這時請看下一節對郵遞區號的處理建議，同樣先查商家的台灣配送說明。

## 郵遞區號：三碼、六碼與表單限制

示範地址的郵遞區號是 106409。依中華郵政的說明，郵遞區號可以用門牌資料核對，結果是三碼加三碼的完整寫法（參考：[中華郵政郵遞區號查詢](https://www.post.gov.tw/post/internet/Postal/index.jsp?ID=208)）。六碼可以從中間切開來看：前三碼是區域碼，後三碼要用你的實際門牌到中華郵政查詢頁核對，不要自己湊。以這個例子來說，前三碼是 106，後三碼是 409。

兩個工具的分工要分清楚。TWTools 的 [地址英文工具](/address/) 附的是三碼區域郵遞區號，也就是只到前三碼，它不代填任何店家的結帳欄，也不是完整的三加三查詢。所以流程是：先用站內工具掌握譯名與區域三碼，等到要輸入完整郵遞區號時，再回中華郵政的查詢頁，用你的實際門牌核對。

有幾個常見的錯誤做法，值得直接點出來。第一，不要用自己區域的三碼後面補 000 湊成六碼，那只是一個你捏造出來的號碼，不是查出來的結果。第二，不要看到別人填的六碼就照抄，因為郵遞區號是以門牌資料核對的，你的門牌才是依據。第三，如果畫面只接受三碼或只給你一個短欄位，也不要擅自推論「只有三碼就一定投遞失敗」，這要看商家與實際承運的物流公司怎麼處理，本文無法替他們下結論。

最麻煩的是表單限制：郵遞區號欄只收五個數字，或是 State 只有美國各州。遇到這種畫面，建議的步驟是：先確認 Country 的下拉裡有沒有 Taiwan；沒有的話，查商家網站的運送說明或常見問題，看有沒有列出台灣；仍然不確定就聯絡客服，把你的需求用一句話問清楚，例如「請問是否配送到台灣，郵遞區號欄位該怎麼填」。不要為了讓表單通過驗證而亂填一組五碼，那不是查出來的號碼，也不代表商家真的能配送到台灣。

## 樓層、室號與附號：Line 2 怎麼用，什麼不要拆

台灣的地址常有樓層與室號，例如三樓的 A 室。以下用完全虛構的「3 樓 A 室」示範，它不屬於上面那個公務地址，只用來說明樓室怎麼放。英文可以寫成 3F., Unit A。

如果畫面有獨立的 Address Line 2，就把 3F., Unit A 放在那裡，Address Line 1 只留門牌與路段。如果畫面沒有第二行，就依表單的示例，把它保留在同一條街址欄裡，接在門牌與路段之後，變成「門牌與路段，3F., Unit A」的順序。重點是樓室資訊要留下來，不能因為少了一格就省略，否則收件的人或配送的人可能找不到正確的樓層。

另一個需要小心的是附號。台灣門牌常有像 12-1 這種「之」號，它是門牌本身的一部分。就算畫面有 Unit 欄，也不要把 12-1 拆成 No. 12 與 Room 1。門牌附號和房號是不同層次的資訊：前者是門牌編號本身，後者是門牌內的位置。所以 Address Line 1 的門牌寫成 No. 12-1，樓室另外放 Line 2 或同一行的尾端。

可以用一個簡單的反向檢查來判斷有沒有拆錯：把英文欄位的內容，一格一格讀回中文。Line 1 讀回來應該是「某路某段幾號」，Line 2 讀回來應該是「幾樓幾室」。如果 Line 2 讀回來出現了門牌號碼的一部分，就是拆過頭了；如果 Line 1 讀回來還帶著樓層，只要畫面有 Line 2，通常就可以把它移過去。

最後提醒，街址上的逗號與縮寫句點，例如 Sec. 與 Rd. 後面的句點，你的寫法和範例可能不完全相同。你的目標是讓層級清楚、順序正確，不必糾結每一個標點是否與範例一致，最終以確認頁顯示的樣子為準。

## 寄到公司、帳單留本人地址：運送與帳單要分開看

不少人會遇到這種情況：商品要寄到公司，因為白天比較容易收件，但付款用的信用卡，帳單地址是自己登記的住家。這時結帳畫面通常會把運送地址與帳單地址分開處理。以 Shopify 的結帳擴充文件為例，shippingAddress 與 billingAddress 是兩個分開的資料，不是同一份（參考：[Shopify Checkout UI Extensions 的 Addresses API](https://shopify.dev/docs/api/checkout-ui-extensions/latest/target-apis/checkout-apis/addresses-api)）。

實際使用上，畫面可能有一個勾選項，名稱類似 Same as shipping address 或 Billing address same as shipping。建議的原則很簡單：只有兩個地址確實完全相同，才勾選它。如果運送地址是公司，帳單地址是你的住家，就取消勾選，另外填一份帳單地址。

帳單地址要用什麼拼法，建議以你在付款資料上登記的地址為準，而不是你自己新翻的版本。這裡有一個容易誤會的點：中華郵政的中文址英譯服務，說明的是地名譯寫供交寄郵件參考（參考：[中華郵政中文址英譯](https://subservices.post.gov.tw/post/internet/Postal/index.jsp?ID=207)）。這並不代表銀行、發卡機構或各種申請文件一定接受同樣的拼法。所以帳單地址如果有疑問，應該向你的發卡機構確認登記的內容，而不是只靠翻譯工具的結果。至於商家與付款服務如何使用帳單地址、會不會拿它做比對，各家做法不同，本文不替它們判斷，也不能保證填對就一定能順利刷卡。

兩份地址各自核對時，用的是同一套方法：先看 Country，再看層級，最後倒讀。不同的是，運送地址要考慮實際能不能收到包裹，包括公司有沒有收發室、樓層是否正確、收件人姓名是否為能實際代收或簽收的人名；帳單地址則偏重與付款資料登記的內容一致。兩者的目的不同，所以不用硬把兩份地址寫成一模一樣。

## 送出前倒讀核對，以及下單後才發現錯了怎麼辦

不少分欄錯誤，要到最終確認頁看到欄位組合後的樣子才看得出來。所以建議在按下付款之前，做一次完整的倒讀。步驟如下。

第一步，找到最後的訂單預覽或確認畫面，不要只看你剛剛輸入的表單。確認頁比較能看出欄位組合後的結果，比你剛輸入的表單更接近實際會被使用的地址；有寄件標籤或出貨通知時，也再核對一次。

第二步，從大到小逐層讀回。先看國家是不是 Taiwan，接著縣市，再看區，然後路段與巷弄、門牌，最後樓層與室號。每讀一層，就對照你手上的中文住址，確認它存在、順序正確。

第三步，核對郵遞區號。把畫面上的六碼拿去和中華郵政查詢頁的結果比一次，確認沒有輸入錯誤或少一碼。若畫面只收三碼，就依商家的說明處理，不要自己補號碼。

第四步，核對收件人。姓名欄建議填能實際代收或簽收的人名，電話欄也確認有填。收件人不是地址欄的一部分，但配送時同樣需要。

第五步，如果渲染出來的畫面少了區名或樓層，先回去修正再送出。例如你把區名放在街道行末，但預覽只顯示前半段，代表那一欄可能有截斷或過濾。這時先看畫面對該欄的字數或格式提示，依提示調整；仍放不下就聯絡商家詢問，不要刪掉任何一個層級，也不要放進 State 等其他用途的欄位；改完再看一次確認頁。

萬一已經下單，才發現地址分欄放錯了，第一時間要做的，是去找商家提供的修改流程。通常會在訂單頁、確認信或客服說明裡。不是每家店都允許修改，也不是每個階段都能改，這取決於商家與物流的作業進度，所以不要預設一定可以。建議盡早聯絡，並準備好訂單編號與正確地址，用清楚的文字說明哪一欄需要更正。

最後說到資料的時間。本文的欄位與官方頁面內容，查證日是 2026-12-03，文章發表日是 2026-12-04，兩者不是同一天，發表日不代表查證日。結帳畫面會因商家改版而變動，中華郵政的頁面也可能更新。所以你在實際使用時，建議先把當下的結帳畫面截圖存檔，並記下日期；郵遞區號則以你查詢當天的結果為準，不要沿用舊的筆記。官方頁面如果與本文所述不同，一律以官方當下的內容為準。

## 常見問題

### Address Line 2 一定要填嗎？

不一定。Address Line 2 通常用來放樓層、室號或單位，沒有這類資訊時可以留空，除非商家的畫面明確標示為必填。如果你的地址有樓室，而畫面有這一欄，就建議填進去，讓配送資訊完整；如果畫面沒有這一欄，就把樓室接在同一條街址欄的後面。

### City 要填台北市，還是填大安區？

要看畫面給你的欄位。有 City 與 District 兩欄時，City 填縣市，例如 Taipei City，District 填區，例如 Da-an District。只有一個 City 欄且是自由輸入時，本文示範的做法是 City 填縣市，區名放在街道行末。如果是縣市與區的下拉選單，就依選單的層級選擇。City 這個詞在不同國家對應的行政層級不同，所以不要只靠字面套用。

### 郵遞區號欄只能填五碼，或沒有台灣可選，怎麼辦？

先確認 Country 的下拉選單有沒有 Taiwan，再查商家的運送說明，看有沒有列出台灣配送。如果畫面的限制讓你無法正確填入，建議聯絡客服詢問，不要自己編一組號碼讓表單通過。台灣的完整郵遞區號可以到中華郵政的查詢頁，用門牌核對得到。

### 姓名可以放在 Address Line 1 嗎？

姓名放在姓名欄（Name／Recipient），不要放進 Address Line 1。中華郵政信封範例的第一行是姓名，那是實體信件的排列方式，與網店表單的 Address Line 1 沒有相同的定義。Address Line 1 留給門牌與路段。

### 運送地址與帳單地址不一樣時，要不要勾 Same as shipping？

只有兩個地址確實相同時才勾。如果東西寄到公司，而帳單地址是你登記的住家，就不要勾選，另外填帳單地址。帳單地址的拼法，建議以你在付款資料上登記的內容為準，不確定時向發卡機構確認。

### 下單後才發現地址分欄放錯，還來得及改嗎？

不一定，要看商家與物流的進度。建議立刻到訂單頁或確認信，找商家提供的地址修改方式，並聯絡客服，附上訂單編號與正確地址。不要假設所有店家都能修改，也不要等到出貨後才處理。

## 資料來源

查證日：2026-12-03。

- [中華郵政：國際郵件橫式信封書寫方式](https://subservices.post.gov.tw/post/internet/Postal/index.jsp?ID=21003)
- [中華郵政英語官網：地址實例](https://www.post.gov.tw/post/internet/U_english2/index.jsp?ID=35090101)
- [中華郵政：中文址英譯](https://subservices.post.gov.tw/post/internet/Postal/index.jsp?ID=207)
- [中華郵政：郵遞區號查詢](https://www.post.gov.tw/post/internet/Postal/index.jsp?ID=208)
- [Shopify Storefront API：MailingAddress](https://shopify.dev/docs/api/storefront/latest/objects/mailingaddress)
- [Shopify 說明：地址蒐集設定](https://help.shopify.com/en/manual/checkout-settings/address-collection-preferences)
- [Shopify Checkout UI Extensions：Addresses API](https://shopify.dev/docs/api/checkout-ui-extensions/latest/target-apis/checkout-apis/addresses-api)
- [WHATWG HTML Standard：表單控制項與自動填入](https://html.spec.whatwg.org/multipage/form-control-infrastructure.html#autofill)
- [TWTools 地址英文工具](/address/)
- [TWTools：台灣地址英文翻譯入門教學](/blog/taiwan-address-english-translation-guide-2026/)
