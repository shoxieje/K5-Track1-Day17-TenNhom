# Lab Ngày 17 — Từ ý tưởng tính năng đến câu hỏi phỏng vấn

Danh sách thành viên: xem [TEAM.md](TEAM.md). Ghi chép và bản ghi từng buổi phỏng vấn: xem thư mục [interview/](interview/).

---

## 1. Case đã chọn

**Case 3 — Ví điện tử: Chuyển tiền bằng một câu.**

Ý tưởng được giao: trên ví điện tử có ô "Nói hoặc gõ". Người dùng gõ hoặc nói một câu, ví dụ *"chuyển 200 nghìn cho Lan tiền cơm hôm qua"*. AI dựa vào câu đó, danh bạ và lịch sử chuyển tiền để tìm đúng người nhận, điền sẵn số tiền và lời nhắn. Người dùng xem lại rồi xác nhận bằng mã PIN hoặc vân tay.

---

## 2. Giả thuyết ban đầu về vấn đề (kết quả Chặng 1)

> Đây là những gì nhóm **đoán** trước khi phỏng vấn, chưa phải sự thật về người dùng. Bản đầy đủ nằm ở [chang1-problem-hypothesis.md](chang1-problem-hypothesis.md).

**Bỏ tính năng ra, điều người dùng thật sự cần là gì?**
Chuyển đúng số tiền cho đúng người, tốn ít công hơn bây giờ, và vẫn được xem lại trước khi tiền rời tài khoản.
"Nói một câu để chuyển tiền" chỉ là một trong nhiều cách làm được điều đó. Các cách khác: danh sách người hay chuyển, mã QR, gửi yêu cầu trả tiền, chia hóa đơn trong nhóm…

**Nhóm đang ngầm tin chuỗi sau sẽ xảy ra:**
Có ô nói/gõ → người dùng thôi điền từng ô, chỉ nói ý mình muốn → chỉ cần xem lại và xác nhận → chuyển nhanh hơn, ít bỏ dở, không nhầm → người dùng chuyển tiền cho bạn bè qua ví thường xuyên hơn.
Chuỗi này chỉ đúng nếu: (1) cách chuyển hiện tại đủ phiền để người ta muốn đổi; (2) cái phiền nằm ở **bước nhập**, không nằm ở chỗ khác; (3) người dùng đủ tin máy để chỉ liếc qua rồi xác nhận.

**Ai liên quan?**
- **Người chuyển trả tiền**: dùng tính năng trực tiếp.
- **Người đã trả trước**: phải chờ, phải đi đòi.
- **Người lớn tuổi**: ít rành thao tác.
- **Ví/ngân hàng**: mất giao dịch khi người dùng bỏ dở, tốn chi phí khi có người chuyển nhầm.
- **Nhân viên chăm sóc khách hàng**: xử lý các ca chuyển nhầm.

Nhóm chọn tìm hiểu **người chuyển trả tiền** trước, vì đây là người phải đổi thói quen thì ý tưởng mới có tác dụng.

**Tình huống:** Đi ăn với bạn bè, một người trả hết hóa đơn. Sau đó mỗi người cần trả lại đúng phần mình, sớm, cho sòng phẳng. Hiện tại họ mở app, tìm người nhận hoặc nhắn xin số tài khoản, tự tính và gõ số tiền, gõ lời nhắn, rồi xác thực.

**Hai cách giải thích khác nhau cho cùng một chuyện "trả chậm":**
- **Giả thuyết A — phiền vì phải nhập tay:** phải tìm hoặc xin số tài khoản, chọn ngân hàng, gõ số tiền và lời nhắn, nên người ta để "lát chuyển", có lúc quên hẳn, hoặc gõ nhầm.
- **Giả thuyết B — khó ở chỗ nhớ và chốt số tiền:** thao tác chuyển đã đủ nhanh. Cái khó là không chắc phần mình bao nhiêu, và rời bàn ăn rồi thì không có gì nhắc. Kết quả là trả muộn, trả lệch số, và người đã trả trước phải ngại ngùng đi đòi.
- *(Để dành)* **C — sợ chuyển nhầm người, nhầm số.**

Nhóm chọn kiểm tra **A** trước, vì đây chính là điều ý tưởng được giao đang đặt cược, và cũng là điều dễ bị bác bỏ nhất: nếu người dùng kể rằng chuyển cho bạn chỉ mất vài giây thì A sai.

**Điều sẽ làm nhóm đổi ý:**
- Hầu hết người được hỏi chuyển cho bạn bè trong vài giây, không phải tự xoay xở gì, không có hậu quả gì → bỏ A.
- Lý do trả chậm là **chưa biết số tiền** hoặc **quên vì không có gì nhắc** → chuyển sang B.
- Người khổ nhất là **người đã trả trước** → đổi người cần tìm hiểu.

### Sau phỏng vấn: giả thuyết đứng ở đâu?

| | P1 | P2 | P3 |
|---|---|---|---|
| Chuyển cho người quen có phiền không? | Không, tài khoản đã lưu, bấm là xong | Không nhắc tới bước nào phiền | Không: tìm tên, gõ số, bấm chuyển |
| Có lần trả chậm/quên không? Vì sao? | Chỉ khi bạn hỏi vay, vì **chưa quyết có cho vay không** | Thường xuyên, **"cứ để đấy rồi quên"**, phải được nhắc | Có, chậm 2 ngày: **đang học, cất máy, rồi quên**, bạn nhắc mới trả |
| Có chuyển thiếu/nhầm không? Vì sao? | Không | Có chuyển thiếu (chưa rõ lý do) | Nhiều lần thiếu, vì **số tiền chỉ nói miệng, không ai ghi lại** |
| Ai phải đi nhắc? | — | Bạn bè; cả người trả tiền nhà trọ thay cả nhóm | Người bạn cho vay |

**Kết luận:**
- **Giả thuyết A yếu.** Cả ba người đều lưu sẵn tài khoản người quen và chuyển rất nhanh. Bước nhập chỉ phiền khi chuyển cho **người mới không gửi QR**, ví dụ nhà xe đọc số tài khoản qua điện thoại. Đây không phải tình huống trả tiền cho bạn bè.
- **Giả thuyết B mạnh hơn.** 2/3 người từng quên trả cho đến khi bị nhắc, và 2/3 người từng chuyển thiếu tiền. Ít nhất ở P3, lý do là số tiền không được ghi lại ở đâu.
- **Người đã trả trước** (bạn của P2, P3; người trả tiền nhà trọ) mới là người phải đi nhắc, đi đòi và theo dõi ai đã trả. Lần phỏng vấn sau nên nói chuyện với họ.
- Mới có 3 người, và có câu hỏi còn gợi sẵn câu trả lời (xem phần 4). Vì vậy đây là **tín hiệu**, chưa phải kết luận chắc chắn.

**Giả thuyết mang sang vòng phỏng vấn thật:**
Những người hay chia tiền ăn chơi với bạn bè thường không gặp khó ở bước chuyển. Cái khó là **nhớ phải trả** và **nhớ đúng số tiền**, vì số tiền thường chỉ chốt bằng miệng và không có gì nhắc lại. Hậu quả là trả muộn, trả thiếu, và người đã trả trước phải đi đòi.

---

## 3. Bộ câu hỏi phỏng vấn — bản cuối (đã sửa sau khi phỏng vấn)

> Bản trước khi phỏng vấn: [chang2-conversation-guide.md](chang2-conversation-guide.md). Những chỗ đã sửa và lý do được ghi ở cuối phần này.

### Ba điều quan trọng nhất cần học

| # | Điều cần học | Cần nghe được gì | Điều gì khiến nhóm phải nghĩ lại |
|---|---|---|---|
| 1 | **Lần gần nhất trả chậm hoặc quên trả, chuyện gì đã xảy ra?** | Lúc đó đang ở đâu, làm gì, vì sao không chuyển ngay, cái gì làm họ nhớ ra | Họ luôn chuyển ngay tại chỗ → chuyện quên không đáng giải quyết |
| 2 | ⚠️ **Số tiền phải trả được chốt thế nào?** *(câu có thể làm nhóm đổi hướng)* | Ai tính, chốt ở đâu (nói miệng, nhắn nhóm, ảnh hóa đơn), có lần nào trả lệch số không | Số tiền luôn rõ ràng và được ghi lại → B yếu, quay lại xem A hoặc C |
| 3 | **Người đã trả trước phải làm gì để lấy lại tiền?** | Họ nhắc ai, nhắc mấy lần, nhắc bằng cách nào, theo dõi ai đã trả bằng cách nào | Mọi người tự trả đủ, không ai phải nhắc → vấn đề nhỏ |

### Người cần tìm

Người **trong 7 ngày qua đã chuyển trả tiền cho bạn bè hoặc đồng nghiệp sau một lần chi chung** (ăn uống, đi chơi, tiền nhà), hoặc **là người đã trả trước cho cả nhóm**.

**Câu kiểm tra nhanh:** "Tuần vừa rồi bạn có đi ăn hay đi chơi chung mà một người trả trước cho cả nhóm không?"
→ Nếu không có, hoặc chỉ chuyển cho người nhà, hãy báo giảng viên để đổi người.
*(Sửa vì P1 chỉ chuyển cho mẹ, không rơi vào tình huống nhóm cần tìm hiểu.)*

### Lời mở đầu

> "Cảm ơn bạn dành cho mình 15 phút. Mình đang tìm hiểu cách mọi người xử lý chuyện tiền nong với bạn bè, người thân hằng ngày. Không có câu trả lời đúng hay sai, mình chỉ muốn nghe bạn kể lại những gì đã thực sự xảy ra. **Mình xin phép ghi âm để xem lại sau nhé? Bản ghi chỉ dùng trong lớp, không chia sẻ ra ngoài.**"

Không nhắc tới: app ngân hàng, AI, giọng nói, "dự án của mình", "tính năng mới", "xin góp ý".

### Câu mở chuyện

> "Kể mình nghe về **lần gần nhất** bạn đi ăn hay đi chơi chung mà phải chia tiền nhé. Hôm đó ai trả trước?"

### Ba câu hỏi chính

| # | Điều cần học | Câu hỏi |
|---|---|---|
| 1 | Lần trả chậm/quên | "Lần đó bạn chuyển trả lúc nào? Nếu không chuyển ngay thì lúc đó bạn đang làm gì? Sau đó điều gì làm bạn nhớ ra?" |
| 2 | Cách chốt số tiền | "Số tiền phần bạn hôm đó là bao nhiêu? Ai tính, và tính ở đâu? Có lần nào bạn trả lệch số không? Kể mình nghe lần đó." |
| 3 | Gánh nặng của người trả trước | "Lần gần nhất **bạn** là người trả trước cho cả nhóm là khi nào? Sau đó bạn làm gì để lấy lại tiền?" |

**Nếu người được hỏi kể có chuyển cho người lạ hoặc người mới** (nhà xe, chủ trọ…), hỏi thêm: "Lần đó bạn lấy số tài khoản từ đâu? Mất bao lâu?". Đây là chỗ duy nhất giả thuyết A còn có thể đúng.

### Câu hỏi đào sâu (dùng khi cần)

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo chuyện gì?"
- "Lần gần nhất trước đó là khi nào?"
- "Vì sao lần đó bị thiếu/chậm?" *(Hỏi mở. **Không** hỏi kiểu "do A chứ không phải do B đúng không?")*
- "Bạn có ghi số tiền ở đâu không? Cho mình xem được không?"
- "Người kia nhắc bạn thế nào? Nhắc mấy lần?"

### Khi câu chuyện bắt đầu lệch

| Người được hỏi nói | Cách xử lý | Câu đưa về chuyện thật |
|---|---|---|
| Lời khen ("app tiện lắm") | Cảm ơn ngắn rồi quay lại | "Cảm ơn bạn! Quay lại hôm đó, sau bước … bạn làm gì?" |
| Câu chung chung, "thường thì", "chắc sẽ" | Kéo về một lần cụ thể | "Lần gần nhất chuyện đó xảy ra là khi nào? Kể mình nghe lần đó." |
| Ý tưởng tính năng ("giá mà app có nhóm, có nhắc") | Hỏi ý tưởng đó để làm gì | "Điều đó giúp bạn làm được gì? Hiện tại bạn xử lý chuyện đó ra sao?" |

### Những điều người phỏng vấn **không** làm *(mới thêm sau buổi tập)*

- Không mô tả ý tưởng, không hỏi "bạn thấy ý tưởng này ok không", không hỏi "vì sao ngân hàng chưa làm".
- Không hỏi "bạn muốn cải thiện gì" hay "góp ý gì cho dự án". Những câu này mời người ta nghĩ ra tính năng thay vì kể chuyện.
- Không tự tóm tắt thay người được hỏi ("vậy là bạn thấy tốn thời gian đúng không?"). Hãy hỏi "rồi sao nữa?".
- Không bảo người ta ước lượng ("thử đoán một tuần mấy lần"). Hãy hỏi lại các lần cụ thể: "Hôm qua, hôm kia bạn chuyển cho ai?".

### Đã sửa gì so với bản trước phỏng vấn, và vì sao

| Chỗ sửa | Lý do (từ buổi phỏng vấn) |
|---|---|
| Đổi trọng tâm từ "bước nào tốn công" sang "vì sao trả chậm" và "số tiền chốt thế nào" | Cả 3 người đều chuyển cho người quen rất nhanh. Vấn đề thật là quên và nhớ sai số (P2, P3) |
| Thêm câu hỏi về **người đã trả trước** | P2 và P3 đều nhắc tới người phải đi nhắc, đi đòi, theo dõi ai đã trả |
| Tiêu chí tuyển nhắm vào **lần chi chung**, không chỉ "có chuyển tiền" | P1 chỉ chuyển cho mẹ, nên không nói được gì về tình huống chia tiền |
| Câu mở chuyện hỏi về một **lần chia tiền cụ thể** | P2 được hỏi "thường thì", nên chỉ trả lời chung chung |
| Đưa câu xin phép ghi âm vào lời mở đầu | Bản ghi của cả 3 buổi đều không có câu xin phép rõ ràng |
| Bỏ "ứng dụng ngân hàng", "dự án" khỏi lời mở đầu | Buổi P1 và P2 bị lộ chủ đề |
| Thêm mục "Những điều không làm" | Buổi P3 có kể ý tưởng và hỏi ý kiến. Buổi P2 và P3 có câu gợi sẵn đáp án |
| Thêm câu hỏi riêng cho trường hợp chuyển cho người mới | P3 cho thấy đây là chỗ duy nhất việc nhập tay còn phiền |

---

## 4. Tự nhìn lại sau buổi tập phỏng vấn

> Mỗi thành viên kiểm tra lại, sửa theo đúng trải nghiệm của mình, rồi điền họ tên và mã học viên.

### Nguyễn Ngọc Quang — 2A202603773 · phỏng vấn P1

1. **Câu hỏi nào giúp người được hỏi kể một chuyện cụ thể?**
   Câu mở đầu "Kể cho mình về lần gần nhất bạn chuyển tiền cho bạn bè hoặc người thân". P1 kể ngay chuyện hôm qua chuyển 200 nghìn cho mẹ. Câu "có lần nào định chuyển mà để sau hoặc quên không?" cũng mở ra chuyện bạn hỏi vay.
2. **Lần phỏng vấn thật cần làm tốt hơn ở đâu?**
   - Câu hỏi đầu tiên nên hỏi "đã làm những bước gì", không hỏi "kiểm tra thế nào".
   - Không bảo người ta "đoán" số lần trong tuần.
   - Khi nghe thấy chuyện mới (mẹ nhờ chuyển hộ, bạn hỏi vay) thì nên hỏi tiếp, đừng chuyển sang câu tiếp theo trong danh sách.
   - Không nhắc tới "dự án".
3. **Nhóm đã sửa bộ câu hỏi ở đâu và vì sao?**
   Siết lại tiêu chí tuyển để nhắm vào lần chia tiền chung. P1 chỉ chuyển cho mẹ, nên buổi phỏng vấn không chạm được tới tình huống nhóm cần tìm hiểu.

### *(Họ tên — Mã HV2)* · phỏng vấn P2

1. **Câu hỏi nào giúp người được hỏi kể một chuyện cụ thể?**
   "Bạn bè em có ai gặp vấn đề gì về chuyển khoản không?" giúp P2 kể chuyện nhà trọ: một người trả tiền cho chủ trọ rồi phải đi đòi từng người. "Đã thử cách nào để đỡ quên chưa?" cũng cho thấy P2 không có cách nào ngoài chờ bị nhắc.
2. **Lần phỏng vấn thật cần làm tốt hơn ở đâu?**
   - Mở đầu bằng "kể về lần gần nhất", không hỏi "bình thường chuyển bao nhiêu".
   - Xin phép ghi âm.
   - Không nói "phỏng vấn về ứng dụng ngân hàng".
   - Khi P2 nói từng chuyển thiếu, phải hỏi tiếp "thiếu bao nhiêu, vì sao".
   - Không hỏi "muốn cải thiện gì cho dự án".
3. **Nhóm đã sửa bộ câu hỏi ở đâu và vì sao?**
   - Thêm câu hỏi về người đã trả trước, vì chuyện nhà trọ cho thấy họ mới là người phải đi đòi và theo dõi.
   - Đưa câu xin phép ghi âm vào lời mở đầu.

### *(Họ tên — Mã HV3)* · phỏng vấn P3

1. **Câu hỏi nào giúp người được hỏi kể một chuyện cụ thể?**
   "Có lần nào bạn định chuyển cho ai mà quên, lâu sau mới nhớ không?" P3 kể chi tiết: có tiền từ hai ngày trước, đang học nên cất máy, rồi quên, bạn nhắc mới chuyển. Đây là câu chuyện rõ nhất trong ba buổi.
2. **Lần phỏng vấn thật cần làm tốt hơn ở đâu?**
   - Không kể ý tưởng "nói một câu để chuyển tiền" và không hỏi "bạn thấy ok không".
   - Không hỏi kiểu có sẵn đáp án ("do không ghi note chứ không phải do nhập đúng không?").
   - Không tự đưa ra ví dụ (QR, người lớn tuổi) thay người được hỏi.
   - Nên hỏi tiếp về lần chuyển thiếu và lần chuyển cho nhà xe.
3. **Nhóm đã sửa bộ câu hỏi ở đâu và vì sao?**
   - Thêm câu hỏi chính "số tiền được chốt thế nào", vì P3 chuyển thiếu do số tiền chỉ nói miệng.
   - Thêm mục "Những điều không làm" để tránh kể ý tưởng.

---

## 5. Nhật ký dùng AI

| Việc | Ai dùng | AI đã giúp gì | Chỗ sai hoặc hời hợt, và nhóm đã sửa thế nào |
|---|---|---|---|
| Chặng 1: viết giả thuyết | *(Họ tên)* | Gợi ý từng phần của chuỗi suy luận, đề xuất giả thuyết B và C, gợi ý các hướng giải pháp khác | Bản đầu tiên mô tả nhu cầu là "tạo lệnh chuyển tiền theo ý định", nghĩa là vẫn ngầm giả định cách làm là "nói ra rồi máy tạo lệnh". Nhóm sửa lại thành "chuyển đúng tiền cho đúng người, ít công hơn, vẫn được xem lại". *(Thêm các chỗ khác nhóm đã tự sửa)* |
| Chặng 2: soạn câu hỏi | *(Họ tên)* | Chuyển bảng bằng chứng thành ba câu hỏi chính, câu mở chuyện và các câu đào sâu | Bộ câu hỏi do AI soạn vẫn tập trung vào "bước nào tốn công" (giả thuyết A). Phỏng vấn xong mới thấy hướng này lệch, và nhóm phải sửa lại. *(Bổ sung)* |
| Chặng 3–4: tổng hợp ghi chép và sửa câu hỏi | *(Họ tên)* | Đọc bản gỡ băng 3 buổi phỏng vấn, viết nháp ghi chép từng buổi, tự nhận xét, bảng so sánh A/B và bản câu hỏi đã sửa | - AI **chưa nghe bản ghi gốc**, chỉ đọc bản gỡ băng nhóm cung cấp, và tự ghép bản gỡ băng với file ghi âm dựa vào độ dài. Nhóm cần nghe lại để xác nhận. <br>- Phần tự nhìn lại là bản nháp AI viết từ bản gỡ băng; mỗi thành viên cần sửa theo trải nghiệm thật của mình. <br>- *(Ghi thêm những chỗ nhóm đã tự sửa)* |

---

## Kiểm tra trước khi nộp

- [ ] Đổi tên repo thành `K5-Track1-Day17-TenNhom`
- [ ] Điền họ tên và mã học viên vào `TEAM.md`, mục 4 và mục 5
- [ ] Đổi tên file trong `interview/` từ `HV2`, `HV3` sang mã học viên thật, đúng người đã phỏng vấn
- [ ] Nghe lại từng bản ghi để chắc chắn đúng với ghi chép (2A202603773 ↔ P1 Nguyễn Hoàng Anh, chuyển cho mẹ 200k; HV2 ↔ P2 Đoàn Anh Hùng, chia tiền đi chơi; HV3 ↔ P3 Trương Anh Đức, trả nợ bạn trong giờ học)
- [ ] Xác nhận cả 3 người được phỏng vấn đã đồng ý ghi âm (trong bản gỡ băng không có câu xin phép ở cả 3 buổi)
- [ ] Nếu bản ghi để trên Drive thì thay bằng `interview/MaHV-recording-link.md`, link mở được cho giảng viên/TA nhưng không để công khai
