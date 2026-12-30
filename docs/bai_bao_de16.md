# Nghiên cứu kiểm chứng tính toàn vẹn dữ liệu định vị và trạng thái chia sẻ giữa robot

**A Study on Integrity Verification of Shared Localization and State Data Between Robots**

**Tác giả / Nhóm thực hiện:** Trương Thành Long, Bùi Minh Hiếu  
**Lớp:** Khoa học máy tính K38 — Khoa Công nghệ Thông tin, Học viện Kỹ thuật Quân sự  
**Đề tài:** Bài tập lớn môn An ninh mạng (Đề 16)

---

## The Abstract

Trong các hệ thống đa robot (Multi-Robot Systems — MRS) cộng tác như kho vận tự động, tuần tra hay tìm kiếm cứu nạn, các robot định kỳ quảng bá bản tin trạng thái chứa dữ liệu định vị (vị trí GPS, vận tốc odometry, hướng IMU) và dữ liệu trạng thái vận hành (mức pin, chế độ hoạt động, nhiệm vụ đang đảm nhiệm) để phối hợp tránh va chạm và phân công nhiệm vụ. Tuy nhiên, các bản tin này đối mặt đồng thời với ba lớp mối đe dọa: tấn công trên kênh truyền (sửa đổi, phát lại), tấn công giả mạo cảm biến ngoài (GPS spoofing đột ngột và trôi dần), và tấn công nội bộ từ robot bị chiếm quyền (Byzantine) sở hữu khóa mật mã hợp lệ và cố tình phát thông tin sai lệch nhất quán về cả định vị lẫn trạng thái chia sẻ. Các cơ chế xác thực mật mã truyền thống chỉ bảo đảm tính toàn vẹn thông điệp ở mức bit mà không thể phát hiện các bản tin đã ký hợp lệ nhưng mang nội dung sai lệch về mặt vật lý hoặc ngữ nghĩa.

Bài báo này đề xuất và đánh giá thực nghiệm một **kiến trúc kiểm chứng tính toàn vẹn ba lớp** kết hợp: (i) **Lớp 1** xác thực mật mã (HMAC-SHA256 / Ed25519) kèm kiểm tra số thứ tự tăng nghiêm ngặt và nhãn thời gian chống phát lại; (ii) **Lớp 2** kiểm tra tính hợp lý động học và tính nhất quán trạng thái chia sẻ dựa trên mô hình năng lượng, quan hệ chế độ–chuyển động và sổ quản lý nhiệm vụ; và (iii) **Lớp 3** đối chiếu chéo vật lý dựa trên phép đo khoảng cách hai chiều băng thông siêu rộng (UWB two-way ranging), bộ lọc trung bình trượt hàm mũ (EWMA) để phát hiện trôi dần, cùng cơ chế biểu quyết đa số hỗ trợ cả kiến trúc tập trung và phân tán. Nguyên lý cốt lõi của hệ thống là thiết lập **chuỗi ràng buộc vật lý–ngữ nghĩa** (*Trạng thái $\rightarrow$ Chuyển động $\rightarrow$ Vị trí $\rightarrow$ Phép đo vật lý của láng giềng*), buộc kẻ tấn công nội bộ muốn che giấu gian lận trạng thái phải liên hoàn làm giả vận tốc và vị trí, qua đó bộc lộ sai lệch trước phép đo khoảng cách vật lý của các robot xung quanh.

Kết quả mô phỏng Monte Carlo trên 20 hạt giống ngẫu nhiên (và 10 hạt giống cho đánh giá kiến trúc phân tán) với 8 kịch bản tấn công (5 tấn công định vị, 3 tấn công trạng thái) cho thấy hệ thống hoàn chỉnh đạt tỷ lệ phát hiện đúng (**TPR**) **100%** trên toàn bộ 8 kiểu tấn công ở cả hai kiến trúc tập trung (HMAC) và phân tán (Ed25519), với tỷ lệ báo động giả (**FPR**) chỉ từ **0,56%–1,67%** ở đội hình 10 robot và **0,00%** ở đội hình 20 robot. Đáng chú ý, phân tích loại trừ (ablation study) chỉ ra rằng các luật kiểm tra trạng thái chia sẻ không chỉ là điều kiện bắt buộc để phát hiện gian lận pin và nhiệm vụ, mà còn gián tiếp phát hiện 95% tấn công GPS spoofing trôi dần và 100% tấn công robot bị chiếm quyền; trong khi Lớp 3 giúp rút ngắn thời gian phát hiện các tấn công trôi dần xuống còn 14,20–16,85 giây. Chi phí mật mã đo được rất nhỏ so với chu kỳ truyền 1 Hz (HMAC ký 1,41 µs / kiểm tra 1,53 µs; Ed25519 ký 26,93 µs / kiểm tra 83,66 µs).

---

## Keywords

Multi-Robot Systems (MRS); Data Integrity Verification; Localization Security; Shared-State Consistency; Misbehavior Detection; GPS Spoofing; Byzantine Robots; UWB Ranging; EWMA; HMAC-SHA256; Ed25519.

---

## 1) Introduction

Sự phát triển mạnh mẽ của robot tự hành và mạng cảm biến không dây đã thúc đẩy việc triển khai các hệ đa robot (Multi-Robot Systems — MRS) và bầy robot (Swarm Robotics) trong nhiều lĩnh vực trọng yếu như tự động hóa kho vận, nông nghiệp chính xác, giám sát môi trường, tìm kiếm cứu nạn và trinh sát quân sự [7], [10]. Để phối hợp nhịp nhàng, tránh va chạm, duy trì đội hình và phân công nhiệm vụ động (Multi-Robot Task Allocation — MRTA) [23], mỗi robot định kỳ quảng bá một **bản tin trạng thái chia sẻ** chứa đồng thời dữ liệu định vị (vị trí, vận tốc, hướng di chuyển) và trạng thái vận hành (mức pin, chế độ hoạt động, mã nhiệm vụ đang thực hiện) — tương đồng về mặt kiến trúc với bản tin CAM (ETSI EN 302 637-2) [21] và BSM (SAE J2735) trong hệ thống giao thông thông minh hợp tác (C-ITS).

Tuy nhiên, chính sự phụ thuộc chặt chẽ vào dữ liệu chia sẻ khiến kênh trao đổi trạng thái trở thành bề mặt tấn công đặc biệt nhạy cảm [8], [10]. Khi tính toàn vẹn của dữ liệu bị xâm phạm, cả đội hình có thể đưa ra quyết định sai lệch nghiêm trọng: va chạm vật lý do vị trí giả, phân bổ nhiệm vụ bất công hoặc tê liệt hoàn toàn do một robot báo pin ảo, giả vờ đang sạc để né việc hoặc chiếm đoạt nhiệm vụ của robot khác. Trong bối cảnh hệ thống vật lý–không gian mạng (Cyber-Physical Systems — CPS), khái niệm *kiểm chứng tính toàn vẹn* phải được tiếp cận ở hai cấp độ độc lập:

1. **Toàn vẹn thông điệp (Cryptographic/Message Integrity):** bảo đảm bản tin nhận được đúng là bản tin do robot hợp pháp phát đi, không bị sửa đổi trên đường truyền và không bị phát lại từ quá khứ.
2. **Toàn vẹn ngữ nghĩa và vật lý (Semantic/Physical Plausibility):** bảo đảm nội dung bên trong bản tin phản ánh đúng trạng thái vật lý thực tế của robot. Ngay cả khi bản tin mang chữ ký số hợp lệ, nội dung vẫn có thể hoàn toàn sai lệch do cảm biến bị đánh lừa từ bên ngoài (như tấn công GPS spoofing [13]–[15]) hoặc do chính robot bị chiếm quyền (Byzantine insider [4]) chủ động phát dữ liệu giả nhất quán.

Các giao thức bảo mật truyền thống trong lĩnh vực robot như ký bản tin MAVLink 2 [12] hay SROS2/DDS-Security [11] chủ yếu giải quyết cấp độ thứ nhất. Trong khi đó, các nghiên cứu về phát hiện hành vi bất thường (*misbehavior detection*) thừa hưởng từ mạng phương tiện V2X [18]–[20] lại chủ yếu tập trung vào vị trí và vận tốc, chưa khai thác mối liên hệ chặt chẽ giữa **trạng thái vận hành chia sẻ** (pin, chế độ, nhiệm vụ) với động học di chuyển và phép đo vật lý láng giềng.

### Problems (Research Questions)

Từ khoảng trống nghiên cứu trên, bài báo đặt ra các câu hỏi nghiên cứu (Research Questions — RQ) sau:

- **RQ1:** Các cơ chế xác thực mật mã đơn thuần (HMAC-SHA256, Ed25519) và kiểm tra hợp lý định vị cục bộ bỏ sót những loại tấn công nào đối với hệ đa robot, đặc biệt trước tấn công GPS spoofing trôi dần và robot Byzantine bị chiếm quyền?
- **RQ2:** Làm thế nào để ràng buộc và kiểm chứng tính toàn vẹn của các trường *trạng thái chia sẻ phi định vị* (mức pin, chế độ hoạt động, nhiệm vụ) mà các nghiên cứu misbehavior detection truyền thống thường bỏ qua, và việc kiểm chứng trạng thái này tác động ra sao tới khả năng phát hiện tấn công định vị?
- **RQ3:** Khi kết hợp kiểm tra mật mã, kiểm tra hợp lý vật lý–trạng thái và đối chiếu chéo khoảng cách UWB dùng bộ lọc EWMA trong kiến trúc **phân tán giữa các robot** (sử dụng chữ ký bất đối xứng Ed25519), hiệu năng phát hiện (TPR, FPR, độ trễ) và chi phí tính toán thay đổi như thế nào so với kiến trúc **tập trung** (sử dụng HMAC-SHA256)?
- **RQ4:** Khả năng chống chịu và giới hạn hoạt động của cơ chế biểu quyết đa số phụ thuộc như thế nào vào quy mô đội hình ($N$), số lượng robot bị tấn công đồng thời ($k$), mức độ nhiễu cảm biến GPS ($\sigma_{\text{GPS}}$), cường độ tấn công và ngưỡng phát hiện ($k_\sigma$)?

### Hypotheses

Dựa trên phân tích lý thuyết về hệ CPS, đo khoảng cách vật lý và đồng thuận Byzantine, nghiên cứu đề xuất các giả thuyết khoa học (Hypotheses — HP) sau:

- **HP1 (Hiệu ứng chuỗi ràng buộc vật lý–ngữ nghĩa):** Việc kết hợp ba lớp phòng thủ bổ trợ — Lớp 1 (mật mã & chống phát lại), Lớp 2 (hợp lý động học + nhất quán trạng thái pin/chế độ/nhiệm vụ) và Lớp 3 (đối chiếu chéo khoảng cách UWB kết hợp EWMA và biểu quyết đa số) — sẽ cho phép phát hiện đạt tỷ lệ gần như tuyệt đối (TPR $\approx 100\%$) đối với toàn bộ 8 lớp tấn công kênh truyền, cảm biến và nội bộ, đồng thời duy trì tỷ lệ báo động giả thấp (FPR $< 2\%$ ở $N \ge 10$). Hơn nữa, kiểm tra trạng thái chia sẻ ở Lớp 2 không chỉ chặn đứng tấn công trạng thái mà còn tạo hiệu ứng phát hiện gián tiếp đối với tấn công định vị trôi dần.
- **HP2 (Đánh đổi phân tán – chống chối bỏ):** Kiến trúc phát hiện phân tán sử dụng chữ ký số Ed25519 có thể đạt tỷ lệ phát hiện tương đương kiến trúc tập trung dùng HMAC-SHA256 với mức tăng độ trễ phát hiện không đáng kể ($< 1\text{ s}$) và chi phí tính toán mật mã nhỏ hơn nhiều so với chu kỳ truyền 1 s, qua đó loại bỏ điểm lỗi đơn (single point of failure) và ngăn chặn robot bị chiếm quyền giả mạo bản tin của robot khác.
- **HP3 (Giới hạn mật độ và đa số Byzantine):** Độ chính xác của đối chiếu chéo Lớp 3 phụ thuộc mạnh vào mật độ láng giềng trong tầm đo UWB; khi quy mô đội hình nhỏ ($N=5$) hoặc tỷ lệ robot bị tấn công đồng thời tiệm cận/vượt quá đa số cục bộ, tỷ lệ báo động giả sẽ tăng đột biến phù hợp với giới hạn lý thuyết của bài toán đồng thuận chịu lỗi Byzantine [4], [5], trong khi đội hình đủ dày ($N=20$) vẫn giữ được khả năng cô lập lỗi với FPR tiến về 0%.

### Contributions

Những đóng góp chính (Contributions — C) của nghiên cứu bao gồm:

- **C1 (Kiến trúc kiểm chứng ba lớp tích hợp chuỗi ràng buộc trạng thái–động học–vật lý):** Thiết kế và mô hình hóa toán học đầy đủ bộ kiểm chứng 3 lớp (L1 mật mã & chống phát lại, L2 hợp lý định vị & 4 nhóm luật nhất quán trạng thái chia sẻ `L2-HEAD`, `L2-MODE`, `L2-BATT`, `L2-TASK`, và L3 đối chiếu chéo UWB–EWMA kết hợp biểu quyết đa số và cửa sổ xác nhận $k$-trong-$m$). Chuỗi ràng buộc *Trạng thái $\rightarrow$ Chuyển động $\rightarrow$ Vị trí $\rightarrow$ Phép đo vật lý láng giềng* đóng góp cách tiếp cận mới để kiểm chứng các trường trạng thái phục vụ phân công nhiệm vụ.
- **C2 (Thiết kế song song kiến trúc tập trung và phân tán với hai lược đồ xác thực):** Triển khai đầy đủ cả hai chế độ vận hành — tập trung (`Detector` + HMAC-SHA256) và phân tán ngang hàng (`DistributedDetector` + Ed25519) — trên cùng khung mô phỏng chuẩn hóa gói tin nhị phân 72 byte, kèm phân tích định lượng đánh đổi giữa bảo mật chống chối bỏ, độ trễ phát hiện và chi phí CPU/băng thông.
- **C3 (Bộ khung mô phỏng 8 kịch bản tấn công và đánh giá thực nghiệm toàn diện):** Xây dựng hệ thống mô phỏng hoàn chỉnh bằng Python kèm 33 kiểm thử đơn vị tự động và 8 thí nghiệm định lượng đa chiều (ablation, kiến trúc tập trung/phân tán, chi phí mật mã, quy mô đội hình, đa mục tiêu tấn công đồng thời, nhiễu GPS, cường độ tấn công, và đường cong ROC quét ngưỡng $k_\sigma$), cung cấp bằng chứng thực nghiệm rõ ràng về hiệu năng và giới hạn lý thuyết của hệ thống.

---

## 2) Related Works

Nghiên cứu kiểm chứng tính toàn vẹn dữ liệu trong hệ đa robot giao thoa giữa năm hướng nghiên cứu chính: xác thực thông điệp mật mã, tấn công định vị và lỗi Byzantine, kiểm tra tính hợp lý (misbehavior detection), xác minh vị trí bằng đại lượng vật lý, và bảo vệ trạng thái trong phân công nhiệm vụ.

### 2.1. Xác thực thông điệp trong hệ robot và giao thông hợp tác

Xác thực mã thông điệp dựa trên băm khóa (HMAC — RFC 2104 [1]) được sử dụng rộng rãi trong các hệ thống nhúng tài nguyên hạn chế nhờ tốc độ thực thi rất cao. Giao thức phổ biến cho UAV và robot là MAVLink 2 (PX4, ArduPilot) sử dụng cơ chế ký gói tin bằng SHA-256 rút gọn 48 bit kết hợp nhãn thời gian 48 bit để chống phát lại [12]. Tuy nhiên, do dùng khóa đối xứng chia sẻ chung, bên kiểm tra cũng sở hữu khóa ký nên không có tính chống chối bỏ (non-repudiation); trong mạng phân tán, một nút bị chiếm quyền có thể giả mạo bản tin của nút khác.

Để khắc phục, chữ ký số bất đối xứng trên đường cong Edwards — Ed25519 (RFC 8032 [2], Bernstein et al. [3]) — cung cấp mức an toàn cao, kích thước chữ ký nhỏ gọn (64 byte) và tốc độ ký/kiểm tra vượt trội so với RSA hay ECDSA truyền thống. Trong hệ thống giao thông hợp tác V2X, chuẩn IEEE 1609.2 [22] quy định sử dụng chữ ký số ECDSA cho các bản tin CAM/BSM [21]. Trong hệ sinh thái robot, ROS 2 tích hợp DDS-Security cùng bộ công cụ SROS2 sử dụng chứng chỉ X.509 để xác thực và mã hóa kênh truyền [11]. Song song đó, Mo & Sinopoli [26] nhấn mạnh tấn công phát lại (replay attack) đặc biệt nguy hiểm với hệ điều khiển vì gói tin cũ vẫn vượt qua kiểm tra chữ ký và giữ dáng vẻ hợp lệ về mặt vật lý nếu không có cơ chế chống phát lại bằng số thứ tự và nhãn thời gian.

### 2.2. Tấn công định vị và hành vi Byzantine trong hệ đa robot

Tín hiệu GNSS/GPS dân sự không được xác thực mật mã, khiến robot dễ bị tấn công giả mạo tín hiệu (GPS spoofing). Tippenhauer et al. [13] phân tích các điều kiện vật lý để spoofing thành công trên một hoặc nhiều máy thu; Kerns et al. [14] chứng minh thực nghiệm khả năng chiếm quyền điều khiển UAV thật bằng cách kéo lệch tín hiệu GPS dần dần mà không tạo bước nhảy; Psiaki & Humphreys [15] tổng hợp hệ thống các kỹ thuật phát hiện GPS spoofing. Khi cảm biến bị lừa, chính robot hợp pháp sẽ đóng gói và ký vị trí sai bằng khóa hợp lệ, làm vô hiệu hóa hoàn toàn lớp bảo mật mật mã.

Ở mức độ nghiêm trọng hơn, mô hình lỗi Byzantine cổ điển của Lamport et al. [4] mô tả các nút bị chiếm quyền có thể hành xử tùy ý và phát thông tin sai lệch nhất quán. Các khảo sát an ninh robot của Higgins et al. [8], Yaacoub et al. [10] và phân loại hệ đa robot bền vững của Prorok et al. [7] chỉ rõ rằng robot Byzantine có thể phá vỡ sự phối hợp bầy đàn từ bên trong. LeBlanc et al. [5] phân tích bài toán đồng thuận chịu lỗi Byzantine trên đồ thị mạng robot và chứng minh rằng các cơ chế lọc/biểu quyết cục bộ chỉ đảm bảo hội tụ đúng khi số nút độc hại trong vùng lân cận nhỏ hơn ngưỡng phụ thuộc vào độ bền kết nối đồ thị (*r-robustness*). Strobel et al. [9] tiếp cận theo hướng dùng blockchain để cô lập robot Byzantine trong quyết định tập thể, tuy nhiên phát sinh độ trễ và chi phí đồng thuận lớn hơn so với biểu quyết tức thời.

### 2.3. Kiểm tra tính hợp lý (Misbehavior Detection) và xác minh vị trí vật lý

Trong lĩnh vực mạng xe cộ hợp tác (VANET/C-ITS), van der Heijden et al. [19] hệ thống hóa các phương pháp phát hiện hành vi bất thường (*misbehavior detection*) thành hai nhóm lớn: kiểm tra tính hợp lý cục bộ theo nút (vận tốc tối đa, bước nhảy vị trí, tính nhất quán giữa độ dịch chuyển và vận tốc khai báo) và kiểm tra nhất quán dữ liệu giữa các nút lân cận, đồng thời xây dựng tập dữ liệu chuẩn VeReMi [20] để so sánh.

Để neo vị trí khai báo vào thực tế vật lý mà kẻ tấn công không thể tự ý bịa đặt, Brands & Chaum [16] đề xuất giao thức giới hạn khoảng cách (*distance bounding*) dựa trên thời gian truyền hai chiều, chứng minh kẻ tấn công có thể kéo dài chứ không thể rút ngắn khoảng cách đo vật lý. Čapkun & Hubaux [17] phát triển cơ chế *verifiable multilateration* dựa trên nguyên lý này để xác minh vị trí thiết bị không dây. Leinmüller et al. [18] khai thác cảm biến và láng giềng để xác minh vị trí trong VANET. Trong mạng đa robot, Gil et al. [6] sử dụng dấu vân tay kênh vô tuyến vật lý (WiFi physical layer fingerprint) nhằm chống tấn công giả mạo danh tính (Sybil).

Đối với tấn công trôi dần (stealthy drift) có sai số tức thời rất nhỏ, cần tích lũy thống kê theo thời gian; biểu đồ kiểm soát trung bình trượt hàm mũ (EWMA) của Roberts [24] là công cụ chuẩn mực có công thức phương sai tường minh. Mặt khác, Pasqualetti et al. [25] chứng minh giới hạn lý thuyết quan trọng trong hệ CPS: bất kỳ cuộc tấn công nào duy trì đầu ra luôn tương thích với một quỹ đạo vật lý hợp lệ (*undetectable attack*) đều không thể bị phát hiện bởi bộ quan sát — trong bối cảnh mạng đa robot chỉ dùng đo khoảng cách tương đối, đó chính là trường hợp dịch chuyển đồng thời toàn bộ đội hình theo cùng một vector.

### 2.4. Trạng thái chia sẻ trong phân công nhiệm vụ và định vị đóng góp

Phân công nhiệm vụ đa robot (Gerkey & Matarić [23]) thường vận hành theo cơ chế đấu giá hoặc phân bổ dựa trên năng lực và chi phí do robot tự khai báo, trong đó mức pin, trạng thái bận/rảnh và nhiệm vụ hiện tại đóng vai trò quyết định. Mặc dù các khảo sát [7], [8], [10] đã cảnh báo nguy cơ robot nói dối trạng thái để thao túng phân công, phần lớn các hệ thống misbehavior detection [18]–[20] vẫn chỉ dừng lại ở dữ liệu động học (vị trí, vận tốc). Bảng 1 tổng hợp vị trí của đề tài so với các hướng nghiên cứu liên quan.

**Bảng 1.** So sánh vị trí nghiên cứu của đề tài với các hướng nghiên cứu liên quan.

| Hướng nghiên cứu | Công trình tiêu biểu | Kế thừa trong đề tài | Điểm mới / Khác biệt của đề tài |
|---|---|---|---|
| Xác thực thông điệp | MAVLink 2 [12], IEEE 1609.2 [22], SROS2 [11], HMAC [1], Ed25519 [2], [3] | Đóng gói nhị phân 72 B; HMAC-SHA256 + `seq` + `timestamp`; hỗ trợ Ed25519 | So sánh định lượng trực tiếp HMAC (tập trung) vs. Ed25519 (phân tán); lược giản khâu phân phối/thu hồi khóa |
| Misbehavior detection V2X | Leinmüller [18], van der Heijden [19], VeReMi [20] | Kiểm tra bước nhảy, vận tốc khai báo vs. GPS, đối chiếu chéo | Chuyển dịch sang hệ đa robot và **mở rộng sang kiểm chứng trạng thái chia sẻ** (pin, chế độ, nhiệm vụ) |
| Xác minh vị trí vật lý | Brands & Chaum [16], Čapkun [17], Gil [6] | Dùng đo khoảng cách UWB hai chiều làm mốc vật lý tin cậy | Nối tầng phép đo UWB vào chuỗi ràng buộc từ trạng thái vận hành; giả định UWB không bị tấn công kéo dài thời gian bay |
| Đồng thuận Byzantine | Lamport [4], LeBlanc [5], Strobel [9] | Biểu quyết đa số theo cặp và theo nút quan sát phân tán | Đánh giá thực nghiệm điểm sụp đổ đa số theo $(N, k)$; chưa chứng minh hình thức điều kiện *r-robustness* |
| Phát hiện tấn công CPS | Roberts [24], Pasqualetti [25], Mo & Sinopoli [26] | Tích hợp EWMA bắt trôi dần; phân tích giới hạn tấn công không thể phát hiện | Nhẹ và trực tiếp không đòi hỏi mô hình động học phi tuyến đầy đủ hay bộ lọc Kalman mở rộng |

---

## 3) System Model and Threat Model

*(Ghi chú cấu trúc: Mục 3 được trình bày để tách bạch rõ mô hình hệ thống, mô hình đe dọa và các giả định tin cậy trước khi đi sâu vào phương pháp kiểm chứng tại Mục 4.)*

### 3.1. Mô hình hệ đa robot và bản tin trạng thái chia sẻ

Xét hệ thống gồm $N$ robot tự hành $\mathcal{V} = \{0, 1, \dots, N-1\}$ hoạt động trong không gian phẳng kích thước $A \times A$ ($A = 80\text{ m}$) theo thời gian rời rạc với chu kỳ $\Delta t = 1,0\text{ s}$ trong tổng thời gian $T = 150$ bước. Tại mỗi bước $t$, robot $i$ có vị trí thực $\mathbf{p}_i(t) \in \mathbb{R}^2$, vận tốc thực $\mathbf{v}_i(t)$ với tốc độ danh định $v_i \in [0,5\,v_{\max},\, v_{\max}]$ ($v_{\max} = 2,0\text{ m/s}$), hướng $\theta_i(t) \in [-\pi, \pi]$, mức pin thực $b_i(t) \in [0, 100]\%$, chế độ hoạt động $m_i(t) \in \{\text{MOVING}(0), \text{IDLE}(1), \text{CHARGING}(2)\}$, và mã nhiệm vụ hiện tại $\tau_i(t)$ trên bảng nhiệm vụ chung (`TaskBoard`) gồm $M = \max(30, N+1)$ điểm nhiệm vụ phân bố đều trên vùng hoạt động. Mỗi điểm nhiệm vụ chỉ thuộc quyền sở hữu của duy nhất một robot tại một thời điểm.

Mô hình năng lượng và chuyển trạng thái vận hành tuân theo quy luật vật lý:
- Khi $m_i = \text{MOVING}$: robot di chuyển hướng tới điểm nhiệm vụ $\mathbf{q}_{\tau_i}$ với quãng đường bước $\Delta s_i = \min(v_i\Delta t, \|\mathbf{q}_{\tau_i} - \mathbf{p}_i\|_2)$; pin giảm theo $b_i(t+\Delta t) = b_i(t) - (c_{\text{move}}\Delta s_i + c_{\text{idle}}\Delta t)$ với $c_{\text{move}} = 0,15\text{ \%/m}$ và $c_{\text{idle}} = 0,02\text{ \%/s}$. Khi tới điểm nhiệm vụ, robot chuyển sang `IDLE` trong $t_{\text{idle}} = 3$ bước rồi giải phóng nhiệm vụ cũ và nhận nhiệm vụ trống mới.
- Khi $m_i = \text{IDLE}$: $\mathbf{v}_i = \mathbf{0}$, pin giảm nền $c_{\text{idle}}\Delta t$.
- Khi $b_i < b_{\text{low}} = 20\%$: robot dừng lại chuyển sang `CHARGING` ($\mathbf{v}_i = \mathbf{0}$), pin tăng tuyến tính theo tốc độ $c_{\text{charge}} = 2,0\text{ \%/s}$ cho tới khi đạt $b_{\text{full}} = 95\%$ thì quay lại `MOVING`.

Mỗi robot trang bị các cảm biến chịu nhiễu Gauss trắng độc lập: GPS đo vị trí $\hat{\mathbf{p}}_i(t) = \mathbf{p}_i(t) + \boldsymbol{\delta}^{\text{GPS}}_i(t) + \boldsymbol{\eta}_p$ ($\boldsymbol{\eta}_p \sim \mathcal{N}(\mathbf{0}, \sigma_{\text{GPS}}^2 \mathbf{I}_2)$, mặc định $\sigma_{\text{GPS}} = 2,0\text{ m}$), odometry đo vận tốc $\hat{\mathbf{v}}_i(t) = \mathbf{v}_i(t) + \boldsymbol{\eta}_v$ ($\sigma_v = 0,1\text{ m/s}$), IMU/la bàn đo hướng $\hat{\theta}_i(t)$ ($\sigma_\theta = 0,05\text{ rad}$), cảm biến pin $\hat{b}_i(t)$ ($\sigma_b = 0,1\%$). Ngoài ra, mọi cặp robot $(i, j)$ nằm trong tầm liên lạc/đo $R_{\max} = 50,0\text{ m}$ thực hiện đo khoảng cách UWB hai chiều:
$$d^{\text{UWB}}_{ij}(t) = \|\mathbf{p}_i(t) - \mathbf{p}_j(t)\|_2 + \eta^{\text{UWB}}_{ij}, \quad \eta^{\text{UWB}}_{ij} \sim \mathcal{N}(0, \sigma_{\text{UWB}}^2), \quad \sigma_{\text{UWB}} = 0,2\text{ m}$$

Tại mỗi bước, robot đóng gói bản tin trạng thái dưới dạng nhị phân cố định 72 byte (little-endian `<2i7d2i` nhằm tránh sai số làm tròn tuần tự hóa kiểu JSON):
$$\mathcal{P}_i(t) = \big\langle \underbrace{i,\, \text{seq}_i,\, t}_{\text{định danh \& chống phát lại}},\, \underbrace{\hat{x}_i,\, \hat{y}_i,\, \hat{v}_{ix},\, \hat{v}_{iy},\, \hat{\theta}_i}_{\text{dữ liệu định vị}},\, \underbrace{\hat{b}_i,\, \hat{m}_i,\, \hat{\tau}_i}_{\text{trạng thái chia sẻ}} \big\rangle \,\|\, \text{sig}_i(t)$$
trong đó $\text{sig}_i(t)$ là thẻ HMAC-SHA256 (32 byte) hoặc chữ ký số Ed25519 (64 byte).

### 3.2. Mô hình đe dọa và 8 kịch bản tấn công

Hệ thống xét ba lớp đối thủ với năng lực tăng dần, cụ thể hóa thành **8 kiểu tấn công** (5 tấn công định vị và 3 tấn công trạng thái chia sẻ), tóm tắt trong Bảng 2:

**Bảng 2.** Phân loại mô hình đe dọa và 8 kiểu tấn công mô phỏng trong `attacks.py`.

| Nhóm đối thủ | Năng lực tấn công | Mã tấn công | Cơ chế thực thi & tham số mặc định | Mục tiêu né tránh |
|---|---|---|---|---|
| **Kênh truyền** (không có khóa) | Nghe lén, chặn, sửa, phát lại gói tin sau khi ký | `tamper` | Cộng vector độ lệch $15\text{ m}$ vào $(\hat{x}_i, \hat{y}_i)$ trên đường truyền | Làm sai lệch vị trí hiển thị |
| | | `replay` | Chặn gói hiện tại, phát lại gói đã ký hợp lệ từ $k=10$ bước trước | Vượt qua xác thực chữ ký |
| **Cảm biến ngoài** (GPS spoofing) | Phát tín hiệu GNSS giả làm lệch $\boldsymbol{\delta}^{\text{GPS}}_i$; robot tự ký gói tin bằng khóa thật | `spoof_sudden` | Tạo độ lệch đột ngột $30\text{ m}$ theo hướng ngẫu nhiên $\mathbf{u}_i$ | Vượt qua Lớp 1 |
| | | `spoof_drift` | Kéo lệch tuyến tính tăng dần $0,5\text{ m/s} \cdot (t - t_0)\mathbf{u}_i$ | Vượt qua Lớp 1 và `L2-JUMP`, `L2-VEL` |
| **Nội bộ bị chiếm quyền (Byzantine)** (có khóa bí mật) | Sửa toàn bộ nội dung bản tin *trước khi ký*, tạo lời nói dối nhất quán nhiều trường | `compromised` | Vị trí giả trôi $0,5\text{ m/s}$; đồng thời chỉnh $\hat{\mathbf{v}}_i \leftarrow \hat{\mathbf{v}}_i + 0,5\mathbf{u}_i$ và $\hat{\theta}_i = \text{atan2}(\hat{v}_{iy}, \hat{v}_{ix})$ | Vượt qua Lớp 1, `L2-JUMP`, `L2-VEL`, `L2-HEAD` |
| | | `state_battery` | Khai pin giữ nguyên tại mức ban đầu ($m = 0,0$ lần mức tụt thật) | Né lệnh sạc, giành phân công nhiệm vụ |
| | | `state_mode` | Khai `mode = CHARGING`, $\hat{\mathbf{v}}_i = \mathbf{0}$, pin tăng đúng $+2,0\text{ \%/s}$ dù thực tế vẫn đang chạy | Né nhiệm vụ; vượt qua kiểm tra tốc độ và tốc độ sạc |
| | | `state_task` | Giành mã `task_id` đang thuộc quyền sở hữu của một robot khác | Gây xung đột phân công nhiệm vụ |

**Các giả định tin cậy:** (1) Phép đo khoảng cách UWB sử dụng kỹ thuật thời gian bay hai chiều (*distance bounding* [16], [17]) nên kẻ tấn công không thể làm ngắn khoảng cách đo thực tế; (2) Bộ kiểm chứng biết trước các tham số mô hình năng lượng ($c_{\text{move}}, c_{\text{idle}}, c_{\text{charge}}$) và tọa độ các điểm nhiệm vụ trên bảng nhiệm vụ chung; (3) Khóa mật mã đã được phân phối trước cho từng robot.

---

## 4) Methodologies

### 4.1. Tư tưởng cốt lõi: Chuỗi ràng buộc vật lý–ngữ nghĩa

Điểm yếu chí tử của các cơ chế kiểm chứng rời rạc là kẻ tấn công Byzantine có thể nói dối một trường trạng thái độc lập mà không gây mâu thuẫn cục bộ. Kiến trúc đề xuất giải quyết vấn đề này bằng **chuỗi ràng buộc vật lý–ngữ nghĩa** bốn mắt xích:

$$\text{Trạng thái chia sẻ (pin, chế độ, nhiệm vụ)} \xrightarrow{\text{L2-State}} \text{Chuyển động (vận tốc, hướng)} \xrightarrow{\text{L2-Loc}} \text{Vị trí (GPS)} \xrightarrow{\text{L3-UWB}} \text{Khoảng cách vật lý láng giềng}$$

Nhờ chuỗi ràng buộc này, nếu một robot bị chiếm quyền muốn nói dối về chế độ (ví dụ khai đang sạc) hoặc mức pin để vượt qua kiểm tra Lớp 2, nó buộc phải nói dối cả vận tốc khai báo về $0$. Khi đó, vận tốc giả lập tức mâu thuẫn với độ dịch chuyển GPS (`L2-VEL`) và vùng neo vị trí đứng yên (`L2-MODE`). Nếu kẻ tấn công tiếp tục bịa đặt cả tọa độ GPS để khớp vận tốc giả, tọa độ GPS giả đó sẽ mâu thuẫn với phép đo khoảng cách UWB thực tế mà các robot láng giềng đo được ở Lớp 3 (`L3-CROSS`). Kiến trúc phòng thủ ba lớp triển khai cụ thể nguyên lý này như sau.

### 4.2. Lớp 1 — Kiểm chứng toàn vẹn mật mã và tính tươi mới (`L1`)

Với mỗi gói tin $\mathcal{P}$ nhận được tại thời điểm $t$ mang định danh $i \in \{0, \dots, N-1\}$:
1. **Xác thực thẻ/chữ ký (`L1-AUTH`):** Khôi phục chuỗi 72 byte từ cấu trúc nhị phân `_payload(p)` và kiểm chứng thẻ `sig` bằng khóa kiểm tra $vk_i$ (so sánh hằng thời gian `hmac.compare_digest` với HMAC-SHA256 hoặc xác minh khóa công khai Ed25519). Mọi gói tin bị sửa dù chỉ 1 bit, thiếu trường hoặc sai kiểu dữ liệu đều bị loại bỏ và gắn cờ `L1-AUTH`.
2. **Chống phát lại (`L1-REPLAY`):** Kiểm tra đồng thời hai điều kiện:
   $$\text{seq}_i(t) > \text{seq}_i^{\text{last}} \quad \text{và} \quad |t - \text{timestamp}_i| \le \Delta t_{\max} = 2,0\text{ s}$$
   Nếu vi phạm, gói tin bị loại và gắn cờ `L1-REPLAY`. Nếu đạt, cập nhật $\text{seq}_i^{\text{last}} \leftarrow \text{seq}_i(t)$ và chuyển gói sang Lớp 2. Khi một robot bị mất gói (bị loại ở Lớp 1 hoặc rời tầm liên lạc), bộ kiểm chứng xóa lịch sử cục bộ của robot đó (`_forget(i)`) nhằm tránh tạo báo động giả do gián đoạn chuỗi thời gian.

### 4.3. Lớp 2 — Kiểm tra hợp lý vật lý và nhất quán trạng thái chia sẻ (`L2`)

Lớp 2 hoạt động theo từng robot trên cửa sổ lịch sử cục bộ với hệ số ngưỡng $k_2 = 4,0$ (xác suất vượt ngưỡng do nhiễu Gauss thuần rất nhỏ), ký hiệu độ lệch chuẩn sai phân hai lần đo liên tiếp: $\sigma_{\Delta g} = \sqrt{2}\sigma_{\text{GPS}}$, $\sigma_{\Delta v} = \sqrt{2}\sigma_v$, $\sigma_{\Delta b} = \sqrt{2}\sigma_b$. Lớp 2 bao gồm hai phân nhóm luật:

#### a) Kiểm tra hợp lý định vị (`L2-Loc`)
- **Bước nhảy vị trí (`L2-JUMP`):** Giữa hai gói liên tiếp tại $t_0$ và $t$, độ dịch chuyển GPS không được vượt quá quãng đường tối đa vật lý cộng biên nhiễu:
  $$\|\hat{\mathbf{p}}_i(t) - \hat{\mathbf{p}}_i(t_0)\|_2 \le v_{\max}(t - t_0) + k_2 \sigma_{\Delta g}$$
- **Nhất quán vận tốc – GPS (`L2-VEL`):** Trên cửa sổ trượt $W = 5$ bước (khoảng thời gian $T_W = t - t_{k-W}$), vận tốc trung bình suy ra từ GPS $\mathbf{v}_{\text{GPS}} = \frac{\hat{\mathbf{p}}_i(t) - \hat{\mathbf{p}}_i(t_{k-W})}{T_W}$ phải khớp với trung bình vận tốc odometry khai báo $\bar{\mathbf{v}}_{\text{decl}}$ trong cửa sổ:
  $$\|\mathbf{v}_{\text{GPS}} - \bar{\mathbf{v}}_{\text{decl}}\|_2 \le \frac{k_2 \sigma_{\Delta g}}{T_W} + 3\sigma_v$$

#### b) Kiểm tra nhất quán trạng thái chia sẻ (`L2-State`)
- **Nhất quán hướng – vận tốc (`L2-HEAD`):** Khi $m_i = \text{MOVING}$ và tốc độ khai báo $\|\hat{\mathbf{v}}_i\|_2 > 5\sigma_{\Delta v}$ (đủ lớn để góc hướng có nghĩa), độ lệch góc giữa hướng IMU khai báo và hướng vector vận tốc odometry phải thỏa:
  $$\left|\text{wrap}\big(\hat{\theta}_i - \text{atan2}(\hat{v}_{iy}, \hat{v}_{ix})\big)\right| \le k_2 \sqrt{\sigma_\theta^2 + \left(\frac{\sigma_v}{\|\hat{\mathbf{v}}_i\|_2}\right)^2}$$
- **Nhất quán chế độ – chuyển động – điểm neo (`L2-MODE`):** Kiểm tra tính hợp lệ miền giá trị ($m_i \in \{0,1,2\}, \hat{b}_i \in [-1, 101]$). Khi $m_i \in \{\text{IDLE}, \text{CHARGING}\}$:
  1. Tốc độ khai báo phải xấp xỉ không: $\|\hat{\mathbf{v}}_i\|_2 \le k_2 \sigma_{\Delta v}$.
  2. Tọa độ GPS phải dao động quanh tâm neo trung bình tích lũy $\bar{\mathbf{p}}_{\text{anchor}, i}$ qua $n_a$ bước đứng yên liên tiếp:
     $$\|\hat{\mathbf{p}}_i(t) - \bar{\mathbf{p}}_{\text{anchor}, i}\|_2 \le k_2 \sigma_{\text{GPS}}\sqrt{1 + \frac{1}{n_a}}$$
  3. Nếu đang sạc liên tiếp ($m_i(t) = m_i(t_0) = \text{CHARGING}$) và chưa bão hòa ($\hat{b}_i < 100 - k_2\sigma_{\Delta b}$), mức tăng pin phải khớp tốc độ sạc chuẩn:
     $$\left|(\hat{b}_i(t) - \hat{b}_i(t_0)) - c_{\text{charge}}(t - t_0)\right| \le k_2 \sigma_{\Delta b}$$
- **Nhất quán năng lượng pin (`L2-BATT`):**
  1. Pin không được tăng khi không ở chế độ sạc: nếu $m_i \ne \text{CHARGING}$ thì $\hat{b}_i(t) - \hat{b}_i(t_0) \le k_2 \sigma_{\Delta b}$.
  2. Trên cửa sổ $W_b = 10$ bước liên tiếp không sạc (thời lượng $T_b = (W_b - 1)\Delta t$), mức tụt pin khai báo $\Delta b_{\text{obs}} = \hat{b}_i(t_{\text{start}}) - \hat{b}_i(t)$ phải khớp mức tiêu hao dự đoán từ quãng đường khai báo $\hat{D}_i = \sum_{u=1}^{W_b-1} \|\hat{\mathbf{v}}_i(t_u)\|_2 \Delta t$:
     $$\Delta b_{\text{exp}} = c_{\text{move}}\hat{D}_i + c_{\text{idle}}T_b, \qquad |\Delta b_{\text{obs}} - \Delta b_{\text{exp}}| \le k_2 \sqrt{\sigma_{\Delta b}^2 + \big(c_{\text{move}}\sigma_v \Delta t \sqrt{W_b}\big)^2}$$
- **Nhất quán sổ nhiệm vụ (`L2-TASK`):** Kiểm tra mã nhiệm vụ hợp lệ trong bảng chung và áp dụng hai cơ chế:
  1. *Chuyển giao nhiệm vụ hợp lệ:* Robot chỉ được phép đổi từ $\tau_{\text{old}}$ sang $\tau_{\text{new}}$ nếu ở bước trước đó nó đã ở trạng thái `IDLE` tại lân cận điểm nhiệm vụ cũ: $\|\hat{\mathbf{p}}_i(t_0) - \mathbf{q}_{\tau_{\text{old}}}\|_2 \le k_2 \sqrt{2}\sigma_{\text{GPS}}$. Mọi nhiệm vụ nhận trái phép bị đánh dấu `bad_task` và tiếp tục gắn cờ chừng nào robot còn giữ.
  2. *Sổ quyền sở hữu duy nhất:* Duy trì ánh xạ `claim[tid] -> owner` (ưu tiên robot chuyển giao hợp lệ nếu có hai robot cùng nhận tại một bước). Bất kỳ robot nào tuyên bố `task_id` đang thuộc về chủ sở hữu hợp pháp khác đang nắm giữ đều bị gắn cờ `L2-TASK`.

### 4.4. Lớp 3 — Đối chiếu chéo vật lý bằng khoảng cách UWB và bộ lọc EWMA (`L3`)

Lớp 3 nhằm hạ gục các tấn công nội bộ và GPS spoofing trôi dần vốn có thể vượt qua kiểm tra động học cục bộ. Với mọi cặp robot $(i, j)$ đều vượt qua Lớp 1 và nằm trong tầm đo UWB ($d^{\text{UWB}}_{ij}(t)$ tồn tại), phần dư khoảng cách (distance residual) được tính bằng:
$$r_{ij}(t) = \|\hat{\mathbf{p}}_i(t) - \hat{\mathbf{p}}_j(t)\|_2 - d^{\text{UWB}}_{ij}(t)$$
Trong điều kiện không bị tấn công, chiếu sai số GPS hai chiều của hai robot độc lập lên trục nối hai robot cho sai số chuẩn $\sqrt{2}\sigma_{\text{GPS}}$; cộng phương sai với nhiễu đo UWB cho độ lệch chuẩn lý thuyết của phần dư:
$$\sigma_r = \sqrt{2\sigma_{\text{GPS}}^2 + \sigma_{\text{UWB}}^2} \approx 2,835\text{ m} \quad (\text{với } \sigma_{\text{GPS}}=2\text{ m}, \sigma_{\text{UWB}}=0,2\text{ m})$$

Để phát hiện các tấn công trôi chậm có $|r_{ij}(t)|$ nhỏ hơn ngưỡng tức thời trong thời gian dài, bộ lọc trung bình trượt hàm mũ EWMA [24] với hệ số làm mượt $\alpha = 0,1$ được duy trì riêng cho từng cặp liên tục $(i, j)$:
$$s_{ij}(t) = \begin{cases} r_{ij}(t), & c_{ij}(t) = 1 \\ (1 - \alpha)s_{ij}(t-1) + \alpha r_{ij}(t), & c_{ij}(t) > 1 \end{cases}, \qquad \sigma_s = \sigma_r \sqrt{\frac{\alpha}{2 - \alpha}} \approx 0,650\text{ m}$$
trong đó $c_{ij}(t)$ là số bước liên tiếp cặp $(i, j)$ cùng xuất hiện trong tầm đo và thời gian khởi động (warmup) là $w = \lceil 1/\alpha \rceil = 10$ bước. Một cặp $(i, j)$ bị đánh dấu nghi ngờ tại bước $t$ nếu thỏa điều kiện tức thời hoặc tích lũy (với ngưỡng mặc định $k_3 = 3,0$):
$$\text{susp}_{ij}(t) = \mathbb{I}\!\left(|r_{ij}(t)| > k_3 \sigma_r\right) \;\lor\; \mathbb{I}\!\left(c_{ij}(t) \ge w \;\land\; |s_{ij}(t)| > k_3 \sigma_s\right)$$

Vì một phần dư $r_{ij}$ bất thường chỉ cho biết ít nhất một trong hai robot $i$ hoặc $j$ có vấn đề, hệ thống áp dụng **biểu quyết đa số theo cặp**: gọi $n_{\text{pairs}}(i)$ là tổng số láng giềng hợp lệ của $i$ và $n_{\text{susp}}(i) = \sum_j \text{susp}_{ij}(t)$. Robot $i$ bị gắn cờ `L3-CROSS` nếu:
$$n_{\text{pairs}}(i) \ge n_{\min} = 3 \quad \text{và} \quad \frac{n_{\text{susp}}(i)}{n_{\text{pairs}}(i)} > 0,5$$

### 4.5. Quyết định xác nhận trượt và Kiến trúc tập trung vs. phân tán

Nhằm triệt tiêu các gai nhiễu Gauss ngẫu nhiên đơn lẻ, bộ kiểm chứng áp dụng **cửa sổ xác nhận $k$-trong-$m$**: robot $i$ chỉ phát báo động cuối cùng tại bước $t$ nếu bị gắn cờ (bởi bất kỳ lớp nào trong L1, L2, L3) ở ít nhất `confirm_k = 3` bước trong `confirm_m = 5` bước gần nhất.

Hệ thống được thiết kế để vận hành trên hai kiến trúc:
1. **Kiến trúc tập trung (`Detector`, `auth = "hmac"`):** Một trạm điều phối trung tâm thu nhận toàn bộ bản tin trạng thái và ma trận khoảng cách UWB của cả $N$ robot, chạy tập trung 3 lớp kiểm chứng. Ưu điểm là góc nhìn toàn cục (số cặp đối chiếu cực đại) và tốc độ HMAC rất cao; nhược điểm là tồn tại điểm lỗi đơn và không chống chối bỏ.
2. **Kiến trúc phân tán giữa các robot (`DistributedDetector`, `auth = "ed25519"`):** Không có trạm trung tâm. Mỗi robot $i$ chạy độc lập một thực thể `Detector` cục bộ chỉ trên tập láng giềng $\mathcal{N}_i(t)$ trong bán kính $R_{\max} = 50\text{ m}$ và ma trận con các phép đo khoảng cách mà láng giềng chia sẻ. Khi robot $i$ phát báo động cục bộ cho láng giềng $j \in \mathcal{N}_i(t)$, đó được tính là một phiếu tố cáo đối với $j$. Robot $j$ bị kết luận tấn công ở mức hệ thống khi tỷ lệ phiếu tố cáo vượt quá 50% tổng số robot đang quan sát $j$:
   $$\text{observers}(j) > 0 \quad \text{và} \quad \frac{\text{votes}(j)}{\text{observers}(j)} > 0,5$$
   Ở chế độ này, việc sử dụng chữ ký số Ed25519 là yêu cầu bảo mật cốt lõi: mỗi robot chỉ lưu khóa công khai của các láng giềng để xác minh, nên một robot bị chiếm quyền không thể mạo danh chữ ký của robot khác.

---

## 5) Experimental Setup

Toàn bộ mô hình mô phỏng, 8 kiểu tấn công, bộ kiểm chứng 3 lớp (tập trung và phân tán), bộ thí nghiệm định lượng và công cụ trực quan hóa được cài đặt hoàn chỉnh bằng Python 3 (`numpy`, `matplotlib`, `pillow`, `cryptography`, `pytest`, cùng thư viện chuẩn `hmac`, `hashlib`, `struct`, `csv`). Cấu hình tham số mặc định trong [`config.py`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/config.py) được tổng hợp tại Bảng 3.

**Bảng 3.** Tham số mô phỏng và bộ phát hiện mặc định (`Config`).

| Nhóm tham số | Tham số | Ký hiệu / Tên biến | Giá trị mặc định |
|---|---|---|---|
| **Môi trường** | Số robot, vùng hoạt động, chu kỳ, số bước | $N$, $A$, $\Delta t$, $T$ | $10$ robot, $80\times 80\text{ m}^2$, $1,0\text{ s}$, $150$ bước |
| | Vận tốc tối đa, số điểm nhiệm vụ, thời gian dừng | $v_{\max}$, $M$, $t_{\text{idle}}$ | $2,0\text{ m/s}$, $30$ nhiệm vụ, $3$ bước |
| **Cảm biến** | Nhiễu GPS, UWB, vận tốc, hướng, pin | $\sigma_{\text{GPS}}, \sigma_{\text{UWB}}, \sigma_v, \sigma_\theta, \sigma_b$ | $2,0\text{ m}$, $0,2\text{ m}$, $0,1\text{ m/s}$, $0,05\text{ rad}$, $0,1\%$ |
| | Tầm đo UWB và liên lạc | $R_{\max}$ | $50,0\text{ m}$ |
| **Mô hình pin** | Pin khởi tạo, tiêu hao chạy/nền, sạc, ngưỡng | $b_0, c_{\text{move}}, c_{\text{idle}}, c_{\text{charge}}, b_{\text{low}}, b_{\text{full}}$ | $[40,100]\%$, $0,15\text{ \%/m}$, $0,02\text{ \%/s}$, $2,0\text{ \%/s}$, $20\%$, $95\%$ |
| **Lớp 1–3** | Độ trễ gói tối đa; ngưỡng & cửa sổ L2 | $\Delta t_{\max}$, $k_2$, $W$, $W_b$ | $2,0\text{ s}$; $4,0$; $5$ bước; $10$ bước |
| | Ngưỡng L3, tỷ lệ biểu quyết, số cặp tối thiểu, EWMA | $k_3$, $\rho_{\text{vote}}$, $n_{\min}$, $\alpha$ | $3,0$; $0,5$; $3$ cặp; $0,1$ (warmup 10 bước) |
| **Quyết định** | Cửa sổ xác nhận; tỷ lệ quan sát phân tán | `confirm_k`/`confirm_m`, `observer_ratio` | $3/5$ bước; $>50\%$ |

### Chỉ số đánh giá và giao thức thí nghiệm

Đánh giá được thực hiện theo **đơn vị robot trên từng lượt mô phỏng** và tổng hợp qua nhiều hạt giống ngẫu nhiên độc lập (mỗi cuộc tấn công bắt đầu mặc định tại $t_0 = 50\text{ s}$ và kéo dài tới hết 150 s; bộ sinh số ngẫu nhiên cho tấn công tách riêng `seed + 10_000` để đảm bảo thế giới vật lý giống hệt nhau giữa các cấu hình so sánh):
- **True Positive Rate (TPR):** Tỷ lệ robot bị tấn công có ít nhất một báo động tại hoặc sau thời điểm $t_0$ (và trong hạn mức `deadline` nếu có đặt) trên tổng số robot bị tấn công.
- **False Positive Rate (FPR):** Tỷ lệ robot bình thường bị phát sinh báo động giả ở bất kỳ thời điểm nào trong toàn bộ 150 bước mô phỏng trên tổng số robot bình thường. Lưu ý đây là định nghĩa FPR nghiêm ngặt ở mức *cả phiên chạy* (per-robot episode FPR), khắt khe hơn nhiều so với FPR theo từng bước thời gian.
- **Detection Delay (s):** Thời gian trung bình từ thời điểm bắt đầu tấn công $t_0$ tới khi báo động đầu tiên xuất hiện trên các robot bị phát hiện đúng.

Tám bộ thí nghiệm có hệ thống được triển khai trong [`experiments.py`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/experiments.py):
1. **E1 — Ablation Study (`ablation.csv`):** 20 seed, $N=10$, 1 mục tiêu, quét 8 kiểu tấn công $\times$ 4 tổ hợp lớp: `L1`, `L1+L2 định vị`, `L1+L2 định vị+trạng thái`, và `L1+L2+L3`.
2. **E2 — Kiến trúc tập trung vs. phân tán (`arch.csv`):** 10 seed, $N \in \{10, 20\}$, toàn bộ 8 kiểu tấn công, so sánh `central (HMAC)` và `distributed (Ed25519)`.
3. **E3 — Chi phí mật mã (`auth.csv`):** Đo trung bình qua $2.000$ lần ký và $2.000$ lần kiểm tra trên gói 72 byte cho HMAC-SHA256 và Ed25519.
4. **E4 — Ảnh hưởng quy mô đội hình (`n_robots.csv`):** 20 seed, $N \in \{5, 10, 20\}$ trên 3 tấn công định vị khó (`spoof_sudden`, `spoof_drift`, `compromised`).
5. **E5 — Đa robot bị tấn công đồng thời (`n_targets.csv`):** 20 seed, $N \in \{5, 10, 20\}$ với $k \in \{1, 2, 3\}$ mục tiêu cùng chịu `spoof_drift`.
6. **E6 — Độ nhạy với nhiễu GPS (`gps_noise.csv`):** 20 seed, $N=10$, $\sigma_{\text{GPS}} \in \{1,0; 2,0; 3,0; 5,0\}\text{ m}$.
7. **E7 — Độ nhạy với cường độ tấn công (`strength.csv`):** 20 seed, $N=10$, `spoof_sudden` $\in \{5, 10, 20, 40\}\text{ m}$ và `spoof_drift` $\in \{0,1; 0,2; 0,5; 1,0\}\text{ m/s}$.
8. **E8 — Phân tích đường cong ROC (`roc.csv`):** 20 seed, $N \in \{5, 10, 20\}$, tấn công trôi chậm khó phát hiện `spoof_drift` $0,2\text{ m/s}$ với hạn mức phát hiện `deadline = 30 s`, quét 12 mức ngưỡng $k_\sigma \in [0,5;\, 8,0]$.

Ngoài ra, tính đúng đắn của cài đặt được kiểm chứng độc lập bởi **33 bài kiểm thử tự động** (`pytest` trong [`tests/test_auth.py`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/tests/test_auth.py) và [`tests/test_detection.py`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/tests/test_detection.py)), kiểm tra xác thực chữ ký, từ chối mọi trường bị sửa, tính chống chối bỏ của Ed25519, phát hiện đúng mã lý do cho từng kịch bản, bất biến vật lý của pin và quyền sở hữu duy nhất của bảng nhiệm vụ.

---

## 6) Results and Discussion

### 6.1. Nghiên cứu loại trừ theo lớp bảo vệ (Ablation Study — E1)

Bảng 4 trình bày kết quả tổng hợp từ [`results/ablation.csv`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/results/ablation.csv) (trực quan hóa trong [`figures/ablation.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/ablation.png)).

**Bảng 4.** Tỷ lệ phát hiện TPR (%), báo động giả FPR (%) và thời gian phát hiện trung bình (s) theo từng tổ hợp lớp (10 robot, 20 seed, 1 mục tiêu).

| Kiểu tấn công | L1 (TPR) | L1+L2 định vị (TPR) | L1+L2 định vị+trạng thái (TPR / Delay) | L1+L2+L3 (TPR / FPR / Delay) |
|---|---|---|---|---|
| `tamper` (Sửa gói tin) | 100% | 100% | 100% / 2,00 s | **100%** / 0,56% / **2,00 s** |
| `replay` (Phát lại) | 100% | 100% | 100% / 2,00 s | **100%** / 0,56% / **2,00 s** |
| `spoof_sudden` (30 m) | 0% | 100% | 100% / 2,00 s | **100%** / 1,67% / **2,00 s** |
| `spoof_drift` (0,5 m/s) | 0% | 0% | **95%** / 41,53 s | **100%** / 1,67% / **16,85 s** |
| `compromised` (0,5 m/s) | 0% | 0% | **100%** / 21,10 s | **100%** / 1,67% / **14,20 s** |
| `state_battery` (Pin giả) | 0% | 0% | 100% / 4,90 s | **100%** / 0,56% / **4,90 s** |
| `state_mode` (Chế độ giả) | 0% | 20% | 100% / 10,60 s | **100%** / 0,56% / **10,60 s** |
| `state_task` (Giành việc) | 0% | 0% | 100% / 2,00 s | **100%** / 0,56% / **2,00 s** |

**Phân tích phát hiện chính (trả lời RQ1, RQ2 và kiểm chứng HP1):**
1. **Vai trò bổ trợ rõ rệt của từng lớp:** Lớp 1 bắt tuyệt đối (100% trong 2,00 s — đúng bằng mức tối thiểu $3-1=2$ bước của cửa sổ xác nhận 3/5) hai tấn công kênh truyền (`tamper`, `replay`) nhưng hoàn toàn bất lực (0%) với 6 tấn công còn lại do gói tin mang chữ ký hợp lệ. Bổ sung `L2 định vị` bắt ngay `spoof_sudden` (100%, 2,00 s) và 20% `state_mode` (khi robot khai tốc độ 0 nhưng GPS dịch chuyển đủ lớn trong cửa sổ 5 bước), song bỏ sót hoàn toàn `spoof_drift`, `compromised`, `state_battery` và `state_task`.
2. **Tính bắt buộc của kiểm tra trạng thái chia sẻ:** Khi bật `L2 trạng thái`, toàn bộ ba tấn công trạng thái (`state_battery`, `state_mode`, `state_task`) đều đạt **TPR = 100%** với FPR = 0% và thời gian phát hiện nhanh (2,00–10,60 s; minh họa diễn biến pin và tốc độ thực/khai báo tại [`figures/state.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/state.png)). Ngược lại, nếu tắt `state_checks` (kiểm chứng bởi `test_state_checks_needed_for_state_attacks`), các tấn công gian lận pin và giành nhiệm vụ lọt qua cả 3 lớp kể cả khi Lớp 3 đang hoạt động.
3. **Hiệu ứng phát hiện gián tiếp đầy bất ngờ của kiểm tra trạng thái đối với tấn công định vị:** Một kết quả khoa học nổi bật là cấu hình `L1+L2 định vị+trạng thái` (chưa bật Lớp 3) vẫn phát hiện được **95% `spoof_drift`** (trễ 41,53 s) và **100% `compromised`** (trễ 21,10 s) với **0% FPR**. Lý do nằm ở chính chuỗi ràng buộc trạng thái–vị trí: khi robot bị trôi GPS tới điểm nhiệm vụ và chuyển sang `IDLE`, tọa độ GPS tiếp tục trôi ra khỏi điểm neo (`L2-MODE`), hoặc khi chuyển sang nhiệm vụ mới thì vị trí khai báo lúc rời đi nằm quá xa tọa độ điểm nhiệm vụ cũ (`L2-TASK`), hoặc trong `compromised` vận tốc khai báo bị cộng thêm vector giả làm quãng đường khai báo lệch khỏi mức tụt pin thật (`L2-BATT`).
4. **Đóng góp quyết định của Lớp 3 (UWB–EWMA):** Việc kích hoạt Lớp 3 nâng TPR của `spoof_drift` lên **100%** và rút ngắn mạnh thời gian phát hiện: giảm **59,4%** cho `spoof_drift` (từ 41,53 s xuống **16,85 s**) và giảm **32,7%** cho `compromised` (từ 21,10 s xuống **14,20 s**), với cái giá rất nhỏ là FPR chỉ tăng từ 0% lên 0,56%–1,67% (trung bình dưới 0,15 robot/phiên chạy 150 bước). Quá trình biểu quyết vượt ngưỡng 50% của robot bị spoof được minh họa trực quan trong [`figures/vote.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/vote.png).

### 6.2. So sánh kiến trúc tập trung (HMAC) vs. phân tán (Ed25519) và chi phí mật mã (E2, E3)

Bảng 5 và Bảng 6 tổng hợp kết quả từ [`results/arch.csv`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/results/arch.csv) ([`figures/arch.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/arch.png)) và [`results/auth.csv`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/results/auth.csv).

**Bảng 5.** So sánh hiệu năng phát hiện giữa kiến trúc tập trung (HMAC) và phân tán (Ed25519) (10 seed).

| Kiểu tấn công | $N=10$ Tập trung (TPR / FPR / Delay) | $N=10$ Phân tán (TPR / FPR / Delay) | $N=20$ Tập trung (TPR / FPR / Delay) | $N=20$ Phân tán (TPR / FPR / Delay) |
|---|---|---|---|---|
| `tamper` | 100% / 0,00% / 2,0 s | 100% / 0,00% / 2,0 s | 100% / 0,00% / 1,8 s | 100% / 0,00% / 1,8 s |
| `replay` | 100% / 0,00% / 2,0 s | 100% / 0,00% / 2,0 s | 100% / 0,00% / 1,8 s | 100% / 0,00% / 1,8 s |
| `spoof_sudden` | 100% / 2,22% / 2,0 s | 100% / 2,22% / 2,0 s | 100% / 0,00% / 1,8 s | 100% / 0,00% / 1,8 s |
| `spoof_drift` | 100% / 2,22% / 15,9 s | 100% / 2,22% / 16,7 s | 100% / 0,00% / 16,6 s | 100% / 0,00% / 17,3 s |
| `compromised` | 100% / 2,22% / 13,1 s | 100% / 2,22% / 13,8 s | 100% / 0,00% / 14,6 s | 100% / 0,00% / 15,0 s |
| `state_battery` | 100% / 0,00% / 5,0 s | 100% / 0,00% / 5,3 s | 100% / 0,00% / 5,3 s | 100% / 0,00% / 5,3 s |
| `state_mode` | 100% / 0,00% / 10,5 s | 100% / 0,00% / 10,6 s | 100% / 0,00% / 9,5 s | 100% / 0,00% / 9,5 s |
| `state_task` | 100% / 0,00% / 2,0 s | 100% / 2,22% / 2,0 s | 100% / 0,00% / 1,8 s | 100% / 1,05% / 1,8 s |
| **Trung bình 8 tấn công** | **100% / 0,83% / 6,56 s** | **100% / 1,11% / 6,80 s** | **100% / 0,00% / 6,65 s** | **100% / 0,13% / 6,81 s** |

**Bảng 6.** Chi phí mật mã trên mỗi gói tin trạng thái (tải trọng nhị phân cố định 72 byte, trung bình 2.000 lượt).

| Lược đồ xác thực | Thời gian ký (µs) | Thời gian kiểm tra (µs) | Kích thước thẻ (B) | Tổng kích thước gói (B) | Chống chối bỏ |
|---|---|---|---|---|---|
| **HMAC-SHA256** (RFC 2104) | 1,41 | 1,53 | 32 | 104 | Không |
| **Ed25519** (RFC 8032) | 26,93 | 83,66 | 64 | 136 | **Có** |

**Thảo luận (trả lời RQ3 và kiểm chứng HP2):** Kiến trúc phân tán đạt **TPR = 100%** trên toàn bộ 8 tấn công ở cả hai quy mô 10 và 20 robot, độ trễ chỉ chậm hơn kiến trúc tập trung tối đa **0,8 s** (do mỗi robot chỉ quan sát các láng giềng trong bán kính 50 m nên có ít cặp đối chiếu hơn một chút) và FPR trung bình chỉ chênh 0,13–0,28 điểm phần trăm (chủ yếu phát sinh ở `state_task` khi hai robot quan sát các tập con láng giềng không đồng nhất). Về chi phí tính toán, tuy Ed25519 chậm hơn HMAC khoảng $19\times$ ở khâu ký và $55\times$ ở khâu kiểm tra và tăng kích thước gói thêm 32 byte (+30,8%), tổng thời gian để một robot ký 1 gói và xác minh 19 gói của láng giềng trong đội hình 20 robot chỉ xấp xỉ $26,93 + 19 \times 83,66 \approx 1,62\text{ ms}$, chiếm chưa tới **0,17%** ngân sách thời gian của chu kỳ 1 s. Điều này xác nhận hoàn toàn **HP2**: Ed25519 hoàn toàn khả thi cho triển khai phân tán thời gian thực để đổi lấy tính chống chối bỏ.

### 6.3. Ảnh hưởng quy mô đội hình và nhiều robot bị tấn công đồng thời (E4, E5)

Bảng 7 và Bảng 8 trích xuất kết quả từ [`results/n_robots.csv`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/results/n_robots.csv) ([`figures/n_robots.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/n_robots.png)) và [`results/n_targets.csv`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/results/n_targets.csv) ([`figures/n_targets.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/n_targets.png)).

**Bảng 7.** Ảnh hưởng của số lượng robot $N$ (20 seed, 1 robot bị tấn công).

| Tấn công | $N=5$ (TPR / FPR / Delay) | $N=10$ (TPR / FPR / Delay) | $N=20$ (TPR / FPR / Delay) |
|---|---|---|---|
| `spoof_sudden` | 100% / 6,25% / 1,90 s | 100% / 1,67% / 2,00 s | 100% / **0,00%** / 1,90 s |
| `spoof_drift` | 100% / 6,25% / 18,35 s | 100% / 1,67% / 16,85 s | 100% / **0,00%** / 16,15 s |
| `compromised` | 100% / 6,25% / 15,15 s | 100% / 1,67% / 14,20 s | 100% / **0,00%** / 13,85 s |

**Bảng 8.** Ảnh hưởng của số lượng robot bị tấn công `spoof_drift` đồng thời $k$ theo quy mô đội hình $N$ (20 seed).

| Quy mô $N$ | $k=1$ (TPR / FPR / Delay) | $k=2$ (TPR / FPR / Delay) | $k=3$ (TPR / FPR / Delay) |
|---|---|---|---|
| **5 robot** | 100% / 6,25% / 18,35 s | 100% / **61,67%** / 21,00 s | 100% / **100,00%** / 20,75 s |
| **10 robot** | 100% / 1,67% / 16,85 s | 100% / 5,00% / 16,13 s | 100% / 17,14% / 17,75 s |
| **20 robot** | 100% / **0,00%** / 16,15 s | 100% / **0,00%** / 15,88 s | 100% / **0,00%** / 15,87 s |

**Thảo luận (trả lời RQ4 và kiểm chứng HP3):** Quy mô 5 robot bộc lộ rõ điểm yếu cấu trúc: trong vùng $80 \times 80\text{ m}^2$ với tầm đo 50 m, số láng giềng trong tầm thường chỉ ở mức 3–4, khiến xác suất quá bán do nhiễu cao hơn (FPR = 6,25% ngay cả với $k=1$). Đặc biệt, khi có 2 hoặc 3 robot cùng bị tấn công trong nhóm 5 robot ($40\%\text{–}60\%$ đội hình), FPR vọt lên **61,67%** và **100,00%**: các robot bình thường bị đa số robot lệch vị trí bao quanh dẫn tới phần dư với đa số láng giềng đều vượt ngưỡng và bị "tố cáo oan". Hiện tượng này minh chứng định lượng trực tiếp cho giới hạn chịu lỗi Byzantine cổ điển [4], [5]. Ngược lại, khi mật độ đạt 20 robot, ngay cả khi 3 robot bị tấn công đồng thời ($15\%$), số láng giềng trung thực luôn chiếm đa số áp đảo nên **TPR = 100%** và **FPR = 0,00%**.

### 6.4. Độ nhạy với nhiễu GPS, cường độ tấn công và phân tích ROC (E6, E7, E8)

Bảng 9, Bảng 10 và Bảng 11 tổng hợp kết quả từ [`results/gps_noise.csv`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/results/gps_noise.csv) ([`figures/gps_noise.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/gps_noise.png)), [`results/strength.csv`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/results/strength.csv) ([`figures/strength.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/strength.png)) và [`results/roc.csv`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/results/roc.csv) ([`figures/roc.png`](file:///D:/KHMT/Ky1/An%20ninh%20mạng/MTA_cybersecurity/figures/roc.png)).

**Bảng 9.** Độ nhạy theo độ lệch chuẩn nhiễu GPS $\sigma_{\text{GPS}}$ (10 robot, 20 seed).

| Tấn công | $\sigma_{\text{GPS}}=1,0\text{ m}$ | $\sigma_{\text{GPS}}=2,0\text{ m}$ | $\sigma_{\text{GPS}}=3,0\text{ m}$ | $\sigma_{\text{GPS}}=5,0\text{ m}$ |
|---|---|---|---|---|
| `spoof_sudden` (30 m) — TPR / FPR / Delay | 100% / 1,11% / 2,00 s | 100% / 1,67% / 2,00 s | 100% / 2,78% / 2,00 s | 100% / 3,33% / 3,10 s |
| `spoof_drift` (0,5 m/s) — TPR / FPR / Delay | 100% / 1,11% / 11,65 s | 100% / 1,67% / 16,85 s | 100% / 2,78% / 20,55 s | 100% / 2,78% / 26,75 s |

**Bảng 10.** Độ nhạy theo cường độ tấn công `spoof_sudden` và `spoof_drift` (10 robot, 20 seed).

| `spoof_sudden` (độ lệch) | TPR / FPR / Delay | `spoof_drift` (tốc độ trôi) | TPR / FPR / Delay |
|---|---|---|---|
| 5 m | 100% / 0,56% / 14,50 s | 0,1 m/s | 100% / 0,56% / 46,10 s |
| 10 m | 100% / 0,56% / 6,00 s | 0,2 m/s | 100% / 1,67% / 28,40 s |
| 20 m | 100% / 1,67% / 2,00 s | 0,5 m/s | 100% / 1,67% / 16,85 s |
| 40 m | 100% / 1,67% / 2,00 s | 1,0 m/s | 100% / 1,67% / 12,10 s |

**Bảng 11.** Các điểm vận hành tiêu biểu trên đường cong ROC của Lớp 3 (tấn công trôi chậm `spoof_drift` 0,2 m/s, hạn mức phát hiện trong 30 s, 20 seed).

| Ngưỡng $k_\sigma$ | $N=5$ (TPR / FPR) | $N=10$ (TPR / FPR) | $N=20$ (TPR / FPR) |
|---|---|---|---|
| 1,5 | 80% / 97,50% | 100% / 90,56% | 100% / 72,37% |
| 2,0 | 80% / 47,50% | 95% / 16,67% | 95% / 8,95% |
| **2,5** | 75% / 11,25% | **85% / 3,33%** | **90% / 1,05%** |
| **3,0 (mặc định)** | 50% / 6,25% | **75% / 1,67%** | **70% / 0,00%** |
| 4,0 | 30% / 0,00% | 35% / 0,00% | 20% / 0,00% |
| 5,0 | 10% / 0,00% | 0% / 0,00% | 0% / 0,00% |

**Nhận xét định lượng:**
- **Tác động của nhiễu GPS (Bảng 9):** Vì các ngưỡng $\sigma_r, \sigma_s$ và biên `L2-JUMP` tỷ lệ trực tiếp với $\sigma_{\text{GPS}}$, khi nhiễu GPS tăng từ 1 m lên 5 m, hệ thống vẫn duy trì TPR = 100%, nhưng độ trễ phát hiện `spoof_drift` tăng đều từ 11,65 s lên 26,75 s (do cần nhiều thời gian tích lũy hơn để sai lệch vượt ngưỡng). Với `spoof_sudden` 30 m, ở $\sigma_{\text{GPS}} = 5\text{ m}$ ngưỡng `L2-JUMP` lên tới $2 + 4\sqrt{2}\cdot 5 \approx 30,28\text{ m}$, xấp xỉ đúng bước nhảy 30 m, nên một số hạt giống phải chờ Lớp 3 hoặc `L2-VEL` xác nhận, làm độ trễ tăng nhẹ từ 2,00 s lên 3,10 s.
- **Tác động của cường độ tấn công (Bảng 10):** Với `spoof_sudden`, ở độ lệch 5 m và 10 m (nhỏ hơn ngưỡng `L2-JUMP` $\approx 13,31\text{ m}$ tại $\sigma_{\text{GPS}} = 2\text{ m}$), tấn công không gây kích hoạt tức thời ở Lớp 2 mà bị bắt bởi tích lũy EWMA Lớp 3 sau 14,50 s và 6,00 s; từ 20 m trở lên bị chặn tức thời trong 2,00 s. Với `spoof_drift`, kể cả tốc độ trôi rất chậm 0,1 m/s vẫn đạt TPR = 100% sau 46,10 s (khi độ lệch tích lũy mới khoảng 4,6 m — xấp xỉ $2,3\sigma_{\text{GPS}}$).
- **Đánh đổi ROC (Bảng 11):** Đường cong ROC với bài toán biên rất khó (trôi 0,2 m/s, phải phát hiện trong 30 s — tức khi tổng độ lệch chưa quá 6 m) khẳng định điểm vận hành $k_\sigma \in [2,5;\, 3,0]$ là vùng cân bằng tối ưu: tại $k_\sigma = 3,0$, hệ thống giữ FPR cực thấp (1,67% ở $N=10$ và 0% ở $N=20$) với TPR 70–75% trong 30 s; nếu ứng dụng ưu tiên phát hiện sớm hơn, hạ xuống $k_\sigma = 2,5$ nâng TPR lên 85% ($N=10$) và 90% ($N=20$) mà FPR chỉ tăng nhẹ lên 3,33% và 1,05%.

### 6.5. Hạn chế của nghiên cứu và hướng khắc phục

Dù đạt hiệu năng cao trong mô phỏng, nghiên cứu vẫn tồn tại năm hạn chế cần giải quyết khi đưa ra triển khai thực tế:
1. **Tấn công dịch chuyển đồng bộ toàn đội hình (Undetectable Attack):** Nếu kẻ tấn công tác động cùng một vector dịch chuyển lên GPS của *tất cả* các robot (ví dụ phát tín hiệu GNSS giả công suất cao trùm cả khu vực), mọi khoảng cách tương đối $\|\hat{\mathbf{p}}_i - \hat{\mathbf{p}}_j\|_2$ đều giữ nguyên không đổi, khiến Lớp 3 hoàn toàn bất lực. Đây là trường hợp "tấn công không thể phát hiện" đã được Pasqualetti et al. [25] chứng minh. Hướng khắc phục là bổ sung các nút neo tĩnh (anchor nodes) hoặc trạm gốc có tọa độ tin cậy cố định để neo hệ tọa độ tuyệt đối.
2. **Sự phụ thuộc vào mô hình năng lượng tuyến tính đã biết:** Luật `L2-BATT` giả định biết trước chính xác $c_{\text{move}}, c_{\text{idle}}$. Trên robot thực, tiêu hao pin phụ thuộc vào tải trọng, ma sát mặt sàn, độ dốc địa hình và nhiệt độ/độ chai pin. Cần mở rộng sang ước lượng tham số năng lượng trực tuyến (online system identification) kết hợp ngưỡng thích nghi.
3. **Giả định nhiễu GPS trắng:** Mô phỏng dùng nhiễu Gauss độc lập theo thời gian, trong khi sai số GNSS thực tế mang tính tương quan tự hồi quy theo thời gian (đa đường, tầng điện ly), có thể làm tăng phương sai thực tế của EWMA và đòi hỏi hiệu chỉnh công thức $\sigma_s$.
4. **Tính trung thực của phép đo khoảng cách chia sẻ trong chế độ phân tán:** Chế độ `DistributedDetector` hiện giả định các robot chia sẻ phép đo UWB trung thực. Một robot Byzantine có thể khai sai khoảng cách đo được hoặc cố tình gửi phiếu tố cáo giả nhắm vào robot tốt. Hướng phát triển cần kết hợp kiểm chứng đối xứng hai đầu ($d_{ij}$ so với $d_{ji}$) và đảm bảo điều kiện *r-robustness* của đồ thị liên lạc [5].
5. **Quản lý vòng đời khóa và triển khai thực nghiệm phần cứng:** Hệ thống chưa mô phỏng phân phối, xoay vòng và thu hồi khóa (PKI/revocation). Bước tiếp theo là tích hợp kiến trúc 3 lớp vào ngăn xếp phần mềm robot thực như ROS 2 + SROS2 [11] hoặc mô phỏng vật lý PX4/Gazebo kết hợp MAVLink 2 signing [12].

---

## 7) Conclusion

Bài báo đã nghiên cứu, thiết kế và đánh giá thực nghiệm một khung kiến trúc kiểm chứng tính toàn vẹn ba lớp dành cho cả dữ liệu định vị và dữ liệu trạng thái chia sẻ trong hệ đa robot. Khác với các tiếp cận truyền thống chỉ dừng ở xác thực mật mã hoặc kiểm tra động học đơn lẻ, nghiên cứu đề xuất **chuỗi ràng buộc vật lý–ngữ nghĩa** liên kết chặt chẽ *Trạng thái chia sẻ (pin, chế độ, nhiệm vụ) $\rightarrow$ Chuyển động (odometry, IMU) $\rightarrow$ Vị trí (GPS) $\rightarrow$ Phép đo khoảng cách vật lý UWB của láng giềng*.

Thông qua bộ mô phỏng Python được kiểm chứng bằng 33 kiểm thử tự động và 8 thí nghiệm định lượng đa chiều, các kết quả chính được khẳng định: (1) Hệ thống hoàn chỉnh đạt **TPR = 100%** trên toàn bộ 8 kiểu tấn công kênh truyền, GPS spoofing và robot Byzantine với **FPR $\le$ 1,67%** ở 10 robot và **0,00%** ở 20 robot; (2) Các luật kiểm tra trạng thái chia sẻ ở Lớp 2 không những thiết yếu để chặn gian lận pin, chế độ và nhiệm vụ mà còn gián tiếp phát hiện 95%–100% các cuộc tấn công định vị trôi dần, trong khi Lớp 3 (UWB–EWMA) giúp rút ngắn độ trễ phát hiện xuống còn 14,2–16,9 s; (3) Kiến trúc phân tán sử dụng chữ ký số Ed25519 đạt hiệu năng phát hiện tương đương kiến trúc tập trung (chênh độ trễ $< 0,8\text{ s}$) với chi phí tính toán dưới 0,17% chu kỳ 1 s, đồng thời mang lại tính chống chối bỏ và loại bỏ điểm lỗi đơn; và (4) Các thí nghiệm độ nhạy đã định lượng rõ điểm vận hành tối ưu ($k_\sigma \in [2,5;\, 3,0]$) cũng như ranh giới chịu lỗi đa số theo mật độ đội hình. Trong tương lai, nghiên cứu sẽ hướng tới tích hợp nút neo chống tấn công dịch chuyển toàn bầy, học trực tuyến mô hình năng lượng và triển khai thử nghiệm trên nền tảng ROS 2/Gazebo.

---

## References

[1] H. Krawczyk, M. Bellare, and R. Canetti, "HMAC: Keyed-Hashing for Message Authentication," RFC 2104, IETF, 1997.

[2] S. Josefsson and I. Liusvaara, "Edwards-Curve Digital Signature Algorithm (EdDSA)," RFC 8032, IETF, 2017.

[3] D. J. Bernstein, N. Duif, T. Lange, P. Schwabe, and B.-Y. Yang, "High-speed high-security signatures," *Journal of Cryptographic Engineering*, vol. 2, no. 2, pp. 77–89, 2012.

[4] L. Lamport, R. Shostak, and M. Pease, "The Byzantine Generals Problem," *ACM Transactions on Programming Languages and Systems*, vol. 4, no. 3, pp. 382–401, 1982.

[5] H. J. LeBlanc, H. Zhang, X. Koutsoukos, and S. Sundaram, "Resilient Asymptotic Consensus in Robust Networks," *IEEE Journal on Selected Areas in Communications*, vol. 31, no. 4, pp. 766–781, 2013.

[6] S. Gil, S. Kumar, M. Mazumder, D. Katabi, and D. Rus, "Guaranteeing spoof-resilient multi-robot networks," *Autonomous Robots*, vol. 41, no. 6, pp. 1383–1400, 2017.

[7] A. Prorok, M. Malencia, L. Carlone, G. S. Sukhatme, B. M. Sadler, and V. Kumar, "Beyond Robustness: A Taxonomy of Approaches towards Resilient Multi-Robot Systems," arXiv:2109.12343, 2021.

[8] F. Higgins, A. Tomlinson, and K. M. Martin, "Threats to the Swarm: Security Considerations for Swarm Robotics," Technical Report RHUL-MA-2008-20, Royal Holloway, University of London, 2008.

[9] V. Strobel, E. Castelló Ferrer, and M. Dorigo, "Managing Byzantine Robots via Blockchain Technology in a Swarm Robotics Collective Decision Making Scenario," in *Proc. AAMAS 2018*, pp. 541–549.

[10] J.-P. A. Yaacoub, H. N. Noura, O. Salman, and A. Chehab, "Robotics cyber security: vulnerabilities, attacks, countermeasures, and recommendations," *International Journal of Information Security*, vol. 21, pp. 115–158, 2022.

[11] V. Mayoral-Vilches, R. White, G. Caiazza, and M. Arguedas, "SROS2: Usable Cyber Security Tools for ROS 2," in *Proc. IEEE/RSJ IROS 2022*, arXiv:2208.02615.

[12] A. Koubâa, A. Allouch, M. Alajlan, Y. Javed, A. Belghith, and M. Khalgui, "Micro Air Vehicle Link (MAVLink) in a Nutshell: A Survey," *IEEE Access*, vol. 7, pp. 87658–87680, 2019; and MAVLink Developer Guide, "Message Signing."

[13] N. O. Tippenhauer, C. Pöpper, K. B. Rasmussen, and S. Čapkun, "On the Requirements for Successful GPS Spoofing Attacks," in *Proc. ACM CCS 2011*, pp. 75–86.

[14] A. J. Kerns, D. P. Shepard, J. A. Bhatti, and T. E. Humphreys, "Unmanned Aircraft Capture and Control Via GPS Spoofing," *Journal of Field Robotics*, vol. 31, no. 4, pp. 617–636, 2014.

[15] M. L. Psiaki and T. E. Humphreys, "GNSS Spoofing and Detection," *Proceedings of the IEEE*, vol. 104, no. 6, pp. 1258–1270, 2016.

[16] S. Brands and D. Chaum, "Distance-Bounding Protocols," in *Proc. EUROCRYPT '93*, LNCS 765, pp. 344–359, 1994.

[17] S. Čapkun and J.-P. Hubaux, "Secure Positioning of Wireless Devices with Application to Sensor Networks," in *Proc. IEEE INFOCOM 2005*, pp. 1917–1928.

[18] T. Leinmüller, E. Schoch, and F. Kargl, "Position Verification Approaches for Vehicular Ad Hoc Networks," *IEEE Wireless Communications*, vol. 13, no. 5, pp. 16–21, 2006.

[19] R. W. van der Heijden, S. Dietzel, T. Leinmüller, and F. Kargl, "Survey on Misbehavior Detection in Cooperative Intelligent Transportation Systems," *IEEE Communications Surveys & Tutorials*, vol. 21, no. 1, pp. 779–811, 2019.

[20] R. W. van der Heijden, T. Lukaseder, and F. Kargl, "VeReMi: A Dataset for Comparable Evaluation of Misbehavior Detection in VANETs," in *Proc. SecureComm 2018*, arXiv:1804.06701.

[21] ETSI EN 302 637-2, "Intelligent Transport Systems; Vehicular Communications; Basic Set of Applications; Part 2: Specification of Cooperative Awareness Basic Service," and SAE J2735 (Basic Safety Message).

[22] IEEE Std 1609.2-2016, "IEEE Standard for Wireless Access in Vehicular Environments — Security Services for Applications and Management Messages."

[23] B. P. Gerkey and M. J. Matarić, "A Formal Analysis and Taxonomy of Task Allocation in Multi-Robot Systems," *International Journal of Robotics Research*, vol. 23, no. 9, pp. 939–954, 2004.

[24] S. W. Roberts, "Control Chart Tests Based on Geometric Moving Averages," *Technometrics*, vol. 1, no. 3, pp. 239–250, 1959.

[25] F. Pasqualetti, F. Dörfler, and F. Bullo, "Attack Detection and Identification in Cyber-Physical Systems," *IEEE Transactions on Automatic Control*, vol. 58, no. 11, pp. 2715–2729, 2013.

[26] Y. Mo and B. Sinopoli, "Secure Control Against Replay Attacks," in *Proc. 47th Allerton Conference*, pp. 911–918, 2009.
