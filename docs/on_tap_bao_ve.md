# Ôn tập bảo vệ – Đề 16

Tài liệu ôn riêng, không phải phần nộp. Số liệu lấy từ `results/*.csv`. Số nào đánh dấu **[đo thêm]**
là kết quả chạy thử riêng khi soạn tài liệu này (20 seed, 10 robot), **chưa có trong báo cáo**.

Nếu chỉ có 30 phút: đọc mục 1, 2, 5 và 6.

---

## 1. Trình bày trong 1 phút

> Trong một nhóm robot, mỗi robot liên tục báo cho nhau vị trí, pin, chế độ và nhiệm vụ. Chữ ký số
> chỉ chứng minh bản tin không bị sửa, không chứng minh nội dung đúng: robot bị lừa GPS hoặc bị chiếm
> quyền vẫn ký hợp lệ lên dữ liệu sai.
>
> Nhóm em xây dựng bộ kiểm chứng 3 lớp. Lớp 1 dùng mật mã để chống sửa và phát lại. Lớp 2 kiểm tra
> dữ liệu có hợp lý về vật lý và các trạng thái có khớp nhau không. Lớp 3 so vị trí khai báo với khoảng
> cách UWB mà các robot khác đo được, rồi biểu quyết.
>
> Trong mô phỏng 10 robot, 20 seed, đủ 3 lớp phát hiện được cả 8 kiểu tấn công ở cường độ mặc định,
> báo động giả 0,6–1,7%. Điểm mới là kiểm chứng cả pin, chế độ, nhiệm vụ bằng cách ràng buộc chúng
> vào chuyển động.

Nên nói "ở cường độ mặc định", đừng nói "phát hiện 100% mọi tấn công" (lý do ở mục 5).

---

## 2. Các con số cần thuộc

**Thiết lập:** 10 robot, vùng 80 × 80 m, chu kỳ 1 s, 150 bước, tấn công từ t = 50 s, 20 seed
(riêng so sánh kiến trúc là 10 seed).

**Nhiễu:** GPS 2 m, UWB 0,2 m, vận tốc 0,1 m/s, hướng 0,05 rad, pin 0,1%. Tầm UWB 50 m.

**Ngưỡng:**

| Luật | Ngưỡng | Cách tính |
|---|---|---|
| L2-JUMP | ≈ 13,3 m | 2 + 4 · √2 · 2 |
| L2-VEL | ≈ 2,56 m/s | 4 · √2 · 2 / 5 + 3 · 0,1 |
| L2-BATT (cửa sổ 10 bước) | ≈ 0,6% | 4 · √(0,141² + 0,047²) |
| L3 tức thời | ≈ 8,5 m | 3 · 2,835 |
| L3 EWMA | ≈ 1,95 m | 3 · 0,650 |
| Báo động | 3 trong 5 bước | nên nhanh nhất là 2 s |

**Kết quả (TPR và thời gian phát hiện):**

| Tấn công | L1 | + L2 định vị | + L2 trạng thái | Đủ 3 lớp | Luật bắt chính |
|---|---|---|---|---|---|
| Sửa gói tin | 100% | 100% | 100% | 100%, 2,0 s | L1-AUTH |
| Phát lại | 100% | 100% | 100% | 100%, 2,0 s | L1-REPLAY |
| GPS nhảy 30 m | 0% | 100% | 100% | 100%, 2,0 s | L2-JUMP, L2-VEL |
| GPS trôi 0,5 m/s | 0% | 0% | 95% (41,5 s) | 100%, 16,9 s | L3-CROSS |
| Chiếm quyền, vị trí giả | 0% | 0% | 100% (21,1 s) | 100%, 14,2 s | L3-CROSS |
| Khai pin giả | 0% | 0% | 100% | 100%, 4,9 s | L2-BATT |
| Khai đang sạc | 0% | 20% | 100% | 100%, 10,6 s | L2-MODE |
| Giành nhiệm vụ | 0% | 0% | 100% | 100%, 2,0 s | L2-TASK |

**Số khác hay bị hỏi:**
- Báo động giả khi có 1 robot bị spoof trôi: 5 robot 6,25%; 10 robot 1,67%; 20 robot 0%.
- Nhóm 5 robot, 2 robot bị tấn công: FPR 61,7%; 3 robot: 100%.
- HMAC: ký 1,41 µs, kiểm 1,53 µs, thẻ 32 B. Ed25519: ký 26,9 µs, kiểm 83,7 µs, chữ ký 64 B. Gói dữ liệu 72 B.
- Phân tán chậm hơn tập trung tối đa 0,8 s; TPR đều 100%.

---

## 3. Cơ chế hoạt động

```
gói tin ──> L1 mật mã ──> L2 vật lý + trạng thái ──> L3 so với UWB ──> 3/5 bước ──> báo động
            sửa, phát lại   nhảy GPS, pin, chế độ,     trôi dần,
                            nhiệm vụ                   vị trí giả
```

### Lớp 1: mật mã (`detector.py:58`)
- `L1-AUTH`: tính lại HMAC hoặc kiểm chữ ký Ed25519 trên 72 byte.
- `L1-REPLAY`: `seq` phải tăng và timestamp lệch không quá 2 s. Gói phát lại có chữ ký **đúng**, nên phải
  có luật này mới bắt được.

### Lớp 2: hợp lý vật lý và trạng thái (`detector.py:77`, `detector.py:102`)
- `L2-JUMP`: hai vị trí liên tiếp không cách nhau quá xa.
- `L2-VEL`: vận tốc khai báo khớp độ dịch chuyển GPS trong 5 bước.
- `L2-HEAD`: hướng khớp với vector vận tốc.
- `L2-MODE`: khai đứng yên hoặc đang sạc thì vận tốc ≈ 0, GPS quanh điểm neo; đang sạc thì pin tăng 2%/s.
- `L2-BATT`: pin tụt khớp quãng đường: `0,15 · quãng đường + 0,02 · thời gian`.
- `L2-TASK`: mỗi nhiệm vụ một chủ; chỉ đổi việc sau khi đã tới và dừng ở điểm cũ.

### Lớp 3: đối chiếu chéo (`detector.py:205`)
```
r_ij = (khoảng cách tính từ GPS của i và j) − (khoảng cách UWB đo được)

σ_r  = √(2 · σ_GPS² + σ_UWB²)       = √(2·4 + 0,04) ≈ 2,835 m
s_ij = 0,9 · s_ij(trước) + 0,1 · r_ij                              (EWMA)
σ_s  = σ_r · √(α / (2 − α))         = 2,835 · √(0,1/1,9) ≈ 0,650 m
```
- Cặp bị nghi ngờ nếu `|r| > 3σ_r`, hoặc `|s| > 3σ_s` sau 10 bước khởi động.
- Một cặp lệch chưa biết ai sai, nên phải biểu quyết: robot bị gắn cờ khi có ít nhất 3 cặp và **hơn 50%** số cặp nghi ngờ.

**Vì sao cần EWMA:** trôi dần tạo sai lệch nhỏ ở từng bước. Lấy trung bình làm nhiễu giảm từ 2,835 m xuống
0,650 m, nên ngưỡng hạ từ 8,5 m xuống 1,95 m mà vẫn giữ mức 3σ.

### Chuỗi ràng buộc (ý tưởng chính)
```
trạng thái ──> chuyển động ──> vị trí ──> khoảng cách UWB (kẻ tấn công không kiểm soát)
```
Ví dụ robot khai "đang sạc" khi vẫn chạy: phải khai vận tốc 0, thì GPS vẫn di chuyển nên lộ ở L2. Nếu giả
luôn vị trí đứng yên, vị trí đó lệch với khoảng cách UWB. **[đo thêm]** Tấn công này bị bắt 20/20 lần;
bật lớp 3 thì phát hiện nhanh hơn, 8,6 s so với 13,6 s.

### Tập trung và phân tán (`detector.py:257`)
- **Tập trung:** một trạm kiểm tra tất cả, dùng HMAC được vì chỉ trạm giữ khóa. Nhược điểm: điểm lỗi đơn.
- **Phân tán:** mỗi robot tự kiểm tra láng giềng; kết luận khi hơn 50% robot quan sát cùng báo động. Cần
  Ed25519, vì với HMAC mọi robot giữ khóa của nhau nên một robot bị chiếm có thể mạo danh robot khác.

---

## 4. Câu hỏi thường gặp

**Đã có chữ ký số, sao còn cần lớp 2 và 3?**
Chữ ký chứng minh ai gửi và dữ liệu không bị sửa. Robot bị lừa GPS tự ký lên vị trí sai, nên chữ ký vẫn đúng.
Thực nghiệm: chỉ có L1 thì 6/8 kiểu tấn công lọt hoàn toàn.

**HMAC khác Ed25519 thế nào?**
HMAC dùng khóa chung, nhanh, nhưng bên kiểm tra cũng tạo được thẻ nên không chống chối bỏ. Ed25519 ký bằng
khóa bí mật, kiểm bằng khóa công khai, nên chống chối bỏ được. Kiểm chậm hơn khoảng 55 lần, nhưng 19 láng giềng
chỉ mất khoảng 1,6 ms trong chu kỳ 1 s.

**Vì sao dùng `hmac.compare_digest` thay vì `==`?**
Để thời gian so sánh không phụ thuộc số byte đúng, tránh tấn công đo thời gian.

**Vì sao trôi 0,5 m/s lọt qua L2-VEL?**
Vì 0,5 m/s nhỏ hơn nhiều so với ngưỡng 2,56 m/s do nhiễu GPS. *Lưu ý:* báo cáo mục 6 giải thích là vị trí và
vận tốc "nhất quán". Điều đó đúng với `compromised`, còn `spoof_drift` không sửa vận tốc; nó lọt vì **độ lệch
nằm dưới ngưỡng**.

**Tại sao lớp 2 dùng k = 4, lớp 3 dùng k = 3?**
Lớp 2 không có biểu quyết nên cần ngưỡng chặt hơn để ít báo giả. Lớp 3 còn được lọc bởi biểu quyết quá bán. Giá trị 3
được đối chiếu bằng ROC: với trôi 0,2 m/s, hạn 30 s, k = 3 cho TPR 75%, FPR 1,7%; k = 2,5 cho TPR 85%, FPR 3,3%.

**Vì sao ROC chỉ 75% mà bảng chính lại 100%?**
ROC dùng tấn công yếu hơn (0,2 so với 0,5 m/s) và bắt buộc phát hiện trong 30 s. Không giới hạn thời gian thì vẫn đạt 100%,
trung bình 28,4 s.

**Vì sao thời gian phát hiện tối thiểu là 2 s?**
Cần 3 lần gắn cờ: ở giây 0, 1, 2 kể từ lúc tấn công.

**FPR được tính thế nào?**
Theo robot trong cả lần chạy: robot tốt bị báo động **dù chỉ một lần** trong 150 bước là tính báo giả. Mẫu số 20 · 9 = 180,
nên 1,67% tức là 3 robot.

**Tại sao 5 robot kém?**
Ít láng giềng nên 1–2 cặp nhiễu đã quá bán. Khi 2/5 robot bị tấn công, robot tốt có tới 2 trong tối đa 4 cặp bị lệch, chỉ cần
thêm chút nhiễu hoặc mất một láng giềng là bị gắn cờ oan.

**UWB có thể bị giả không?**
Đo thời gian bay hai chiều kiểu distance bounding thì không làm **ngắn** khoảng cách được, vì tín hiệu không nhanh hơn ánh sáng.
Nhưng có thể trì hoãn trả lời để làm **dài** ra. Đề tài giả định không có tấn công kéo dài, và đã ghi là hạn chế.

**Tại sao không dùng Kalman hay học máy?**
Ngưỡng dựa trên σ dễ giải thích, không cần dữ liệu huấn luyện, chạy nhẹ. Kalman kèm kiểm định χ² là hướng phát triển đã nêu.

**Điểm mới là gì?**
Từng kỹ thuật (HMAC, EWMA, biểu quyết) đều có sẵn. Đóng góp là kết hợp chúng, và mở rộng kiểm chứng sang pin, chế độ,
nhiệm vụ bằng chuỗi ràng buộc. Đừng nhận là phát minh ra các kỹ thuật đó.

**Báo động có nghĩa robot đó là kẻ xấu?**
Không. Nó chỉ nói **dữ liệu mang ID đó không đáng tin**. Robot bị spoof GPS là nạn nhân.

---

## 5. Điểm yếu cần chuẩn bị trước

Chủ động thừa nhận kèm hướng khắc phục sẽ tốt hơn để hội đồng tự tìm ra.

### 5.1. Con số "95% phát hiện gián tiếp" phụ thuộc cách mô phỏng — quan trọng nhất
Trong `robot.py:143`, robot bị spoof vẫn lái theo **vị trí thật**. GPS khai báo vì thế lệch khỏi điểm nhiệm vụ và lộ ở
L2-MODE/L2-TASK. Robot thật thường lái **theo GPS**: khi đó nó đi sai chỗ, nhưng GPS vẫn báo đã tới đúng điểm.

**[đo thêm]** Cho robot lái theo GPS bị lừa:

| Trường hợp (trôi 0,5 m/s) | Lái theo vị trí thật (hiện tại) | Lái theo GPS |
|---|---|---|
| L1 + L2, không có lớp 3 | 19/20 = 95% | **3/20 = 15%** |
| Đủ 3 lớp | 20/20, 16,9 s | 20/20, 16,9 s |

**Trả lời:** "Phát hiện gián tiếp ở lớp 2 phụ thuộc giả định robot không điều hướng bằng GPS. Kết luận chính không đổi, vì
lớp 3 vẫn bắt được 20/20. Điều này càng cho thấy lớp 3 là cần thiết."

Nên tránh nhấn mạnh con số 95%. Bài báo đang gọi đây là "kết quả khoa học nổi bật" (mục 6.1).

### 5.2. Nói dối pin ở mức nhỏ thì lọt
Thí nghiệm chính chỉ thử trường hợp dễ nhất: khai pin không tụt chút nào. **[đo thêm]**

| Mức tụt khai báo so với thật | Phát hiện |
|---|---|
| 0% (báo cáo) | 20/20 |
| 50% | 20/20 |
| 70% | 17/20 |
| 80% | 5/20 |
| 90% | **0/20** |

**Lý do:** ngưỡng 0,6% mỗi cửa sổ, còn robot chỉ tụt khoảng 1,5–2,9%. **Khắc phục:** cộng dồn sai lệch theo thời gian
(EWMA hoặc CUSUM cho pin), giống cách lớp 3 làm với vị trí.

### 5.3. Kẻ không có khóa vẫn vu oan được robot tốt
Gói rác mang ID của robot 3 khiến robot 3 bị gắn cờ `L1-AUTH` (`detector.py:66`), dù gói thật vẫn tới.
**[đo thêm]** Robot 3 bị báo động 20/20 lần.

**Trả lời:** "Báo động L1 nên hiểu là kênh của ID đó đang bị tấn công." **Khắc phục:** tách cảnh báo kênh khỏi cảnh báo robot,
và không gắn cờ robot nếu trong cùng bước vẫn nhận được gói hợp lệ.

### 5.4. Chặn gói để xóa bộ nhớ
Mất một gói là lịch sử L2 và EWMA bị xóa (`detector.py:174`, `detector.py:212`), và mất gói không sinh cảnh báo.
**[đo thêm]** Chặn 1 trong 9 gói: vẫn bắt 20/20, nhưng chậm từ 16,9 s lên 29,1 s.
**Khắc phục:** giữ EWMA khi mất ít gói, và theo dõi tỷ lệ mất gói.

### 5.5. Cả bầy bị lệch cùng một vector
Khoảng cách giữa các robot không đổi nên lớp 3 mù. **[đo thêm]** Chỉ L1, L2 định vị và L3: 0/200. Bật luật trạng thái: 198/200, nhờ tọa độ điểm nhiệm vụ
đóng vai trò mốc tuyệt đối; nhưng nếu robot lái theo GPS thì chỉ còn 20/200. **Khắc phục:** robot neo hoặc trạm gốc có vị trí tin cậy.

### 5.6. Chế độ phân tán còn lý tưởng hóa
- Láng giềng được giả định chia sẻ phép đo và phiếu bầu trung thực. Robot bị chiếm chưa được cho bỏ phiếu gian.
- Việc đếm phiếu do chương trình mô phỏng làm chung, chưa có giao thức trao đổi phiếu.

### 5.7. Các giả định khác
Nhiễu GPS là nhiễu trắng (GPS thật tương quan theo thời gian, dễ tăng báo giả); biết chính xác mô hình pin; đồng hồ các robot
đồng bộ; chưa có phân phối và thu hồi khóa; chưa chạy robot thật.

---

## 6. Việc nên sửa trước ngày bảo vệ

- [ ] **Trang bìa báo cáo Word còn chỗ trống** `[Họ tên giảng viên môn An ninh mạng]`.
- [ ] Báo cáo 7.1 và README ghi ba tấn công trạng thái "chỉ" bị bắt khi bật luật trạng thái. Bảng số liệu cho thấy
      khai chế độ giả vẫn bị bắt 20% nhờ L2-VEL. Sửa thành "chỉ được phát hiện đầy đủ khi…".
- [ ] Sửa câu giải thích `spoof_drift` là "nhất quán" (xem mục 4).
- [ ] Bổ sung giả định "robot không điều hướng bằng GPS" vào phần hạn chế (mục 5.1).
- [ ] Bài báo `.md` có đường dẫn `file:///D:/KHMT/...`, người khác không mở được. Đổi sang đường dẫn tương đối.

---

## 7. Kịch bản demo

Máy này chưa cài `pytest`; cần `pip install pytest`. Trong PowerShell, tại thư mục dự án:

```powershell
$env:PYTHONUTF8 = "1"              # tránh lỗi tiếng Việt khi chuyển hướng output
python simulation.py normal        # 1. bình thường
python simulation.py demo          # 2. sửa gói tin, rồi GPS trôi dần
python simulation.py demo_state    # 3. pin giả, chế độ giả, giành nhiệm vụ
python -m pytest                   # 4. 33 passed
```

Kết quả đã chạy lại, seed cố định nên lần nào cũng như nhau:

| Kịch bản | Robot | Bắt đầu | Báo động | Lý do |
|---|---|---|---|---|
| demo | 2 | 30 s | 32 s | L1-AUTH |
| demo | 5 | 80 s | 91 s | L3-CROSS |
| demo_state | 4 | 30 s | 34 s | L2-BATT |
| demo_state | 6 | 60 s | 67 s | L2-MODE, L2-VEL |
| demo_state | 1 | 90 s | 92 s | L2-TASK |

Nên nói khi demo: "Robot 2 bị bắt sau 2 giây nhờ mật mã. Robot 5 có chữ ký hoàn toàn hợp lệ nên lớp 1 không thấy gì;
11 giây sau lớp 3 mới phát hiện nhờ khoảng cách UWB."

Mở sẵn `figures/demo.gif` và `figures/ablation.png` để dự phòng. **Đừng chạy `experiments.py` khi bảo vệ:** README ghi
mất khoảng 10 phút, và nó ghi đè `results/`.

---

## 8. Tự kiểm tra

Che đáp án và trả lời thành tiếng.

1. Hai nghĩa của "toàn vẹn" trong đề tài?
2. Gói phát lại có chữ ký hợp lệ không? Bắt bằng gì?
3. Tính lại 8,5 m và 1,95 m từ σ_GPS = 2 m, α = 0,1.
4. Vì sao một cặp robot lệch thì chưa kết luận được ai sai?
5. Vì sao phân tán cần Ed25519?
6. Tấn công nào làm lớp 3 mù hoàn toàn, vì sao?
7. Nếu robot lái bằng GPS thì kết quả nào thay đổi, kết quả nào giữ nguyên?

<details>
<summary>Đáp án</summary>

1. Toàn vẹn thông điệp (không bị sửa, phát lại) và toàn vẹn ngữ nghĩa (khớp thực tế vật lý).
2. Có. Bắt bằng `seq` phải tăng và timestamp không lệch quá 2 s.
3. σ_r = √(8 + 0,04) ≈ 2,835, nhân 3 ≈ 8,5. σ_s = 2,835 · √(0,1/1,9) ≈ 0,650, nhân 3 ≈ 1,95.
4. Phần dư phụ thuộc GPS của cả hai. Phải xem robot nào lệch với đa số láng giềng.
5. Với HMAC mọi robot giữ khóa của nhau, nên một robot bị chiếm mạo danh được robot khác.
6. Cả bầy lệch cùng một vector: hiệu vị trí, và do đó mọi khoảng cách, không đổi.
7. Phát hiện gián tiếp của L1+L2 giảm từ 95% xuống 15%. Đủ 3 lớp vẫn 20/20, khoảng 16,9 s.

</details>
