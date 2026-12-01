# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh đường nhiều làn có vạch vàng kép trước tòa nhà gạch đỏ bên trái, trời tối (chập tối) nhưng mặt đường vẫn khá sáng do đèn xe/đèn đường, chỉ hơi bóng nhẹ chứ không thấy giọt mưa hay sương mù như S-01 (mưa 42, sương 12). Xe buýt Mitsubishi Fuso Rosa đỗ chắn ngang vuông góc qua cả vạch vàng kép (không tự nhiên ngoài đời); người đi bộ `person #3` mặc đồ kaki đi bộ ngay phía trước thân xe buýt ở giữa đường, lộ rõ 100%, không có ô tô hay người đi bộ nào khác xuất hiện trong khung hình (trái với mục tiêu mật độ 40 xe / 20 người và xe con phía trước).
- Nhận xét nhãn: Mask và box của `bus #1` (579×242 px, vis=0.99) và `person #3` (42×128 px, vis=1.00) bám sát đường viền đối tượng, không thiếu nhãn vật thể nhìn thấy. Tuy nhiên box của `bus #1` phải kéo rộng sang phải để bao cụm gương chiếu hậu nhô ra nên góc trên-phải box có nhiều nền trống; 14 đối tượng còn lại trong `objects.json` đều có `vis=0.0` (khuất sau xe buýt hoặc ngoài vùng nhìn) nên không sinh box rác.
- Cần cải thiện kịch bản: Đổi góc đặt xe buýt từ gần vuông góc (~90°) sang đỗ dọc lề đường hoặc chếch nhẹ 10°–25° đang nhập làn/rẽ ở giao lộ; cho người đi bộ bắt đầu xuất hiện từ sau đầu/đuôi xe buýt thay vì luôn đứng hẳn phía trước; tăng `precipitation` lên 65–80 và thêm vệt mưa/giọt nước để đúng "đêm mưa".

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi vật lý nghiêm trọng (clipping): một thân cây và tán lá ở giải phân cách đâm xuyên thẳng qua phần thân sau bên trái của xe buýt ngay cạnh bánh sau, làm cảnh hoàn toàn phi thực tế. Đường nằm cạnh tường chắn bê tông cao bên phải, mặt đường ướt phản chiếu đèn đường nhưng vẫn không có hạt mưa rơi; vẫn chỉ có duy nhất `person #3` (cùng mẫu người áo kaki) đi sát bánh trước xe buýt, không có xe con nào hiển thị dù S-01 yêu cầu mật độ cao.
- Nhận xét nhãn: `person #3` (48×145 px, vis=1.00) có mask và box rất chuẩn. `bus #1` (659×271 px, vis=0.94) có mask tự động khoét đúng phần tán và thân cây đâm xuyên, nên nhãn kỹ thuật không sai nhưng toàn bộ frame nên bị loại khỏi tập train vì lỗi xuyên vật thể; 39 đối tượng `null` không hiện trong ảnh.
- Cần cải thiện kịch bản: Bật kiểm tra va chạm (collision check) và kiểm tra khoảng trống hành lang trước khi spawn xe buýt, không spawn trên đoạn đường hẹp sát tường chắn và hàng cây dải phân cách; lọc bỏ tự động các frame có giao cắt hình học giữa xe và vật tĩnh.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh nút giao rộng có cột đèn giao thông và tòa nhà trắng phía xa, ánh sáng khá sáng và phẳng (độ sáng trung bình cao ~96) chưa tạo cảm giác đêm mưa tối như S-01; mặt đường chỉ hơi bóng mờ, không thấy hạt mưa hay vũng nước rõ. Xe buýt nằm ngang chặn giữa đường đè lên vạch vàng kép; vẫn đúng một mẫu nhân vật kaki `person #3` đi ngang giữa hông xe, hoàn toàn không bị che khuất; toàn bộ nút giao vắng tanh không có bất kỳ xe cộ nào khác.
- Nhận xét nhãn: Mask và box cho `bus #1` (569×240 px, vis=0.99) và `person #3` (40×120 px, vis=1.00) khít sát, đúng lớp, không bỏ sót vật thể nào nhìn thấy. Cả hai đối tượng đều rõ và kích thước tốt để giữ nếu chất lượng cảnh đạt yêu cầu, nhưng thiếu hoàn toàn nhãn lớp `car` và các ca che khuất.
- Cần cải thiện kịch bản: Bổ sung luồng xe con (`car`) lưu thông ở làn đối diện và làn rẽ tại nút giao (đảm bảo ít nhất 2–4 xe xuất hiện trong FOV); giảm độ sáng môi trường (`sun_altitude_angle` xuống −15° đến −25°, giảm đèn môi trường) và bật `precipitation_deposits` cao hơn để tạo vũng nước phản chiếu đèn giao thông.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Ánh sáng tối hơn các frame trước (độ sáng trung bình ~70), hợp không khí đêm hơn nhưng vẫn không thấy mưa rơi và sương mù. Đuôi xe buýt trùm lên vỉa hè/dải phân cách bên trái sát một thân cây (cành lá che nhẹ góc trên-trái xe buýt), còn `person #3` lại đứng sát bánh sau trên phần vỉa hè bên trái thay vì đang băng qua trước đầu xe; bù lại bên phải phía xa có một chiếc xe con thể thao màu đỏ sẫm (`car #16`) đang chạy, phần nào đúng ý có xe khác của S-01.
- Nhận xét nhãn: Nhãn cho `bus #1` (533×230 px, vis=0.93), `person #3` (44×123 px, vis=1.00) và `car #16` (129×39 px, vis=1.00) đều bám rất sát mask, không bị sót vật thể. `car #16` đủ lớn và rõ dù tối màu nên rất đáng giữ làm mẫu xe ban đêm; phần tán lá che góc trên-trái `bus #1` được trừ khỏi mask chính xác.
- Cần cải thiện kịch bản: Điều chỉnh vị trí spawn xe buýt ra đúng lòng đường (không để đuôi đè lên dải phân cách/sát gốc cây) và đặt quỹ đạo người đi bộ băng từ lề đường hoặc từ sau xe buýt vào làn chạy của ego-car; đa dạng hóa màu sắc/mẫu mã xe con và người đi bộ.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Camera rất gần xe buýt (xe chiếm tới 713×316 px), đầu xe buýt leo hẳn bánh trước lên phần vỉa hè quảng trường lát gạch có chậu hoa bên phải, trông phi thực tế. Mặt đường chỉ hơi ướt mờ, không có vệt mưa; `person #3` vẫn là mẫu nhân vật cũ đi lộ thiên 100% trước hông xe (không bị che khuất). Dưới gầm xe buýt có một khe cực nhỏ lộ ra chút gầm của một xe con phía sau (`car #4`), mắt thường gần như không thể nhận ra là ô tô. (Vật màu đỏ phía xa bên phải cạnh chậu hoa là ki-ốt/bốt tĩnh trên quảng trường, không phải xe).
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có mask/box sát. Tuy nhiên **`car #4` là nhãn nhiễu điển hình**: box chỉ có `77×5 px` (diện tích 385 px², 55 pixel nhìn thấy, `vis=0.012`), chỉ là một vệt mảnh 5 pixel dưới gầm xe buýt; bắt buộc phải **lọc bỏ** (theo cả ngưỡng `min_visible` và `min_area` / chiều cao tối thiểu) để không làm mô hình học nhầm vệt bóng gầm xe là `car`.
- Cần cải thiện kịch bản: Giữ khoảng cách tối thiểu từ ego-car tới xe buýt trong dải 10–20 m và ràng buộc tất cả bánh xe buýt nằm trên làn đường (`road`), không leo lên vỉa hè; áp dụng bộ lọc nhãn sau xuất (`visibility >= 0.15–0.20`, `min_area >= 400 px²`, chiều cạnh ≥ 15–20 px) để loại bỏ các dải xe hở gầm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bối cảnh khu dân cư có hàng rào và nhà mái dốc bên phải, nền trời khá tối (độ sáng ~72) hợp bối cảnh đêm hơn nhưng hoàn toàn thiếu vệt mưa rơi và sương mù (trái S-01). Xe buýt vẫn đỗ ngang chặn kín đường 2 làn, mũi xe gần như đâm sát hàng rào nhà dân; `person #3` lặp lại cùng trang phục kaki đi ngang ngay phía trước thân xe, không bị che khuất; đường vắng hoàn toàn không có xe cộ hay người đi bộ khác.
- Nhận xét nhãn: `bus #1` (628×255 px, vis=0.98) và `person #3` (44×138 px, vis=1.00) được gán box và mask chính xác, không bỏ sót vật thể nào hiện diện. Toàn khung hình chỉ có đúng 2 đối tượng quá đơn giản, thiếu hẳn lớp `car` và ca che khuất.
- Cần cải thiện kịch bản: Đổi mẫu 3D xe buýt và người đi bộ theo tập ngẫu nhiên (nhiều trang phục, độ tuổi, tư thế cầm ô/áo mưa); đặt xe buýt đỗ song song sát lề phải thay vì chắn ngang đâm đầu vào hàng rào, và sinh thêm 1–2 xe đang di chuyển ở làn đối diện.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường lớn có dải phân cách cứng màu xám bên trái; đuôi xe buýt đè thẳng lên mép dải phân cách, còn một sedan xanh đen (`car #12`) đang tiến lại ở làn bên trái. Dưới gầm xe buýt ngay gần bánh sau lộ ra đèn hậu đỏ phản xuống mặt đường ướt và một phần rất thấp của gầm xe `car #7` nằm khuất phía sau xe buýt; vẫn thiếu vệt mưa rơi và sương mù, `person #3` vẫn đi lộ thiên trước xe buýt.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (vis=1.00) và `car #12` (207×71 px, vis=0.94, bị cắt mép trái) đều có box/mask chuẩn, rất nên giữ `car #12` (đánh dấu `truncated`). Riêng **`car #7`** có kích thước `82×18 px` (885 pixel, `vis=0.183`), chỉ lộ phần đáy cản và lốp xe dưới gầm xe buýt nên rất khó nhận diện bằng thị giác thuần túy — nên **lọc bỏ** (hoặc xếp vào vùng `ignore`/cần rà soát nếu giữ ngưỡng visibility ≥ 0.25).
- Cần cải thiện kịch bản: Đặt xe buýt gọn trong làn đường không leo lên dải phân cách; thay vì để `car #7` bị che tới 82% ngay sau bụng xe buýt, cho xe con ló đầu/đuôi ở biên xe buýt (visibility 0.35–0.70) để tạo mẫu che khuất hữu ích hơn cho huấn luyện.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Sai hoàn toàn bối cảnh thời tiết của S-01 vì cảnh được chụp **bên trong đường hầm** sáng rực đèn trần (tường gạch trắng, cột bê tông trái, độ sáng ~98), không thể có trời mưa hay sương ngoài trời; mặt sàn hầm lại bóng loáng phản chiếu như ngập nước khá phi lý. Xe buýt nằm xoay ngang 90° bịt kín hai làn hầm — tình huống bất khả thi về mặt hình học/giao thông. `person #3` đứng sát bánh sau bên trái; phía sau đuôi xe buýt hắt ra ánh đèn phanh đỏ của `car #2` nhưng chỉ hở một khe tí hon dưới gầm.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) có mask và box khớp tốt. Tuy nhiên **`car #2`** chỉ có box `38×9 px` (185 pixel, `vis=0.031`), là một vệt gầm xe 9 pixel không thể nhận dạng, cần **lọc bỏ** triệt để. Nên loại hoặc tách riêng cảnh trong hầm khỏi lô S-01 "đêm mưa ngoài trời".
- Cần cải thiện kịch bản: Loại bỏ các waypoint nằm trong hầm (`tunnel`) khỏi danh sách điểm spawn của kịch bản S-01; nếu muốn có tập dữ liệu đường hầm thì tách thành kịch bản riêng với xe buýt chạy dọc đúng hướng làn đường.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Ảnh quá sáng so với yêu cầu "đêm mưa" (độ sáng trung bình ~100.3, mặt đường và tòa nhà trắng bên phải sáng rõ như chiều muộn có mây), hoàn toàn không thấy hạt mưa hay sương mù. Xe buýt tiếp tục chắn ngang toàn bộ chiều rộng làn đường ngay sát vỉa hè tòa nhà, `person #3` lặp lại y hệt dáng đi bộ ngang trước xe không hề bị che khuất; không có thêm ô tô hay người nào khác.
- Nhận xét nhãn: `bus #1` (614×275 px, vis=0.99) và `person #3` (43×133 px, vis=1.00) có mask và box sát vật, không sót nhãn đối tượng nhìn thấy. Tuy vậy dữ liệu lặp cấu trúc gần như y hệt các frame 01, 03, 06 (chỉ gồm 1 bus + 1 person lộ 100%).
- Cần cải thiện kịch bản: Giảm cường độ ánh sáng môi trường/đèn pha chiếu phẳng, đặt `sun_altitude_angle` âm sâu hơn (−15° đến −20°), tăng `fog_density` lên 25–35 và `precipitation` lên 70+; đổi góc camera và vị trí tương đối giữa xe buýt và ego-car để tránh lặp bố cục.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khúc cua đường ngoại ô có nhà gạch và hàng cây, ánh sáng dịu tối hơn (~68) gần với chập tối của S-01 nhưng vẫn không thấy mưa rơi rõ rệt. Xe buýt đặt ngang đường tại khúc cua khiến bánh trước lao hẳn lên thảm cỏ vỉa hè bên phải (sai vị trí đỗ/lưu thông); `person #3` đi sát bánh sau trong bóng tối, vẫn là mẫu nhân vật cũ lộ 100%, không có phương tiện nào khác xung quanh.
- Nhận xét nhãn: Mask và box của `bus #1` (604×255 px, vis=0.98) và `person #3` (45×129 px, vis=1.00) chính xác, khít đường viền, không bỏ sót nhãn. Phần chân và quần áo `person #3` hơi tối so với lốp xe buýt phía sau, là điểm tốt về độ tương phản thấp ban đêm nhưng cảnh vẫn quá thưa đối tượng.
- Cần cải thiện kịch bản: Cấm spawn xe buýt cắt ngang làn ở khúc cua có dải cỏ/vỉa hè hẹp (ràng buộc bounding box 3D của xe buýt nằm gọn trong mặt đường); thêm xe đi ngược chiều bật đèn pha tại khúc cua để tạo hiệu ứng chói đèn ban đêm thực tế.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường hai làn cạnh tường gạch đỏ và hàng cây bên phải, ánh sáng mặt đường khá đều và hơi sáng (~85) với độ bóng nhẹ nhưng không có hạt mưa, không có sương mù rõ. Xe buýt chắn ngang làn đường hướng mũi chạm mép vỉa hè; `person #3` tiếp tục là cùng nhân vật kaki đi ngang ngay phía trước khoảng giữa xe buýt (`vis=1.00`), hoàn toàn vắng bóng các xe khác và người đi bộ thứ hai.
- Nhận xét nhãn: Box và mask của `bus #1` (544×239 px, vis=0.99) và `person #3` (38×115 px, vis=1.00) sạch, sát vật, không sót nhãn (chỉ có 1 đối tượng `null` trong JSON). Tuy nhiên cấu hình chỉ 2 đối tượng tĩnh lặp lại khiến giá trị thông tin bổ sung cho tập train rất thấp.
- Cần cải thiện kịch bản: Thay đổi khoảng cách xe buýt rộng hơn (từ 8 m đến 30 m thay vì cố định 10–12 m), thêm người đi bộ thứ hai đang ló nửa người từ phía sau đuôi/đầu xe buýt và tăng mật độ xe nền xung quanh vị trí ego-car thay vì rải loãng khắp bản đồ Town03.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bối cảnh phố có dãy chung cư màu be bên phải, độ sáng ảnh rất cao (~100.1) không giống đêm mưa; không thấy hạt mưa hay vũng nước đọng rõ. Xe buýt ở rất gần (rộng 680 px) chiếm phần lớn khung hình, chắn ngang vạch vàng kép; `person #3` đi ngay trước bánh sau bên trái (`vis=1.00`). Dù có tới 34 đối tượng `null` trong metadata (cho thấy có nhiều xe/người tồn tại trên bản đồ), xe buýt chắn gần hết tầm nhìn khiến không một xe nào khác xuất hiện trong ảnh.
- Nhận xét nhãn: `bus #1` (680×302 px, vis=0.98) và `person #3` (52×146 px, vis=1.00) được gán nhãn chính xác, mask khớp viền. Box `bus #1` hơi dư khoảng trống ở bên phải do gương chiếu hậu, không có lỗi sót nhãn hay nhãn rác dưới gầm ở frame này.
- Cần cải thiện kịch bản: Không đặt xe buýt quá gần và chắn ngang toàn bộ FOV vì làm khuất sạch traffic phía sau; đổi góc xe buýt sang chạy/đỗ dọc làn phải (chiếm 30–50% chiều rộng ảnh) để vừa tạo vùng khuất tự nhiên phía sau xe buýt vừa thấy được dòng xe ở làn bên cạnh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh lặp lại đoạn đường có tường chắn đá lớn bên phải (giống ảnh 02 và 15), ánh sáng tối hơn (~72) nhưng đèn pha xe buýt chiếu thẳng một quầng trắng chói sát tường đá bên phải do xe đỗ vuông góc mũi đâm sát tường — rất bất hợp lý. `person #3` đi ngay phía trước trên mũi tên rẽ trái; phía sau đuôi xe buýt bên trái lấp ló một góc đèn pha của `car #17` và một khe cực mỏng dưới gầm của `car #2`; vẫn không có hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (vis=1.00) chuẩn. Hai nhãn ô tô đều có vấn đề: **`car #2`** chỉ có `80×6 px` (144 pixel, `vis=0.028`) là khe 6 pixel dưới gầm xe buýt nên chắc chắn phải **lọc bỏ**; **`car #17`** chỉ có `23×29 px` (`vis=0.265`), thực tế chỉ nhìn thấy đúng một chấm đèn pha và góc cản đen kịt sau đuôi xe buýt — rất mơ hồ, nên **lọc bỏ** hoặc chỉ giữ nếu cần bài toán phát hiện cực khó có gắn cờ `occluded`.
- Cần cải thiện kịch bản: Ràng buộc khoảng trống phía trước mũi xe buýt ≥ 5 m để không đỗ đâm đèn vào tường chắn; thay đổi tuyến đường spawn để không lặp lại đoạn tường chắn Town03 nhiều lần; áp dụng ngưỡng lọc `min_area` và `min_visible` chặt cho nhãn tự động.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Khung cảnh lặp lại gần như cùng vị trí và cùng chiếc sedan thể thao đỏ (`car #14`) với ảnh 04 (`1ec8b76a.png`), chỉ dịch camera tiến lên một đoạn nhỏ nên không còn thân cây bên trái. Ánh sáng tối vừa (~72), mặt đường có vệt phản chiếu đèn đường nhưng vẫn thiếu hạt mưa và sương mù; xe buýt vẫn nằm ngang chặn làn, `person #3` đi ngang gần bánh sau hoàn toàn không bị che khuất.
- Nhận xét nhãn: Cả 3 đối tượng `bus #1` (615×263 px, vis=0.99), `person #3` (48×140 px, vis=1.00) và `car #14` (181×59 px, vis=0.97, bị cắt nhẹ mép phải) đều có mask và box rất khít, rõ nét, đáng giữ lại để huấn luyện — tuy nhiên cần lưu ý sự trùng lặp gần như trực tiếp với ảnh 04 dễ gây rò rỉ dữ liệu (data leakage) nếu chia train/val ngẫu nhiên.
- Cần cải thiện kịch bản: Giãn khoảng cách không gian/thời gian khi lấy mẫu frame (ví dụ tối thiểu 30–50 m hoặc khác tuyến đường/seed) để tránh trùng cảnh và trùng xe nền; chia train/val theo tuyến đường/run thay vì chia ngẫu nhiên theo ảnh.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục lặp lại đúng đoạn đường dốc có tường chắn bê tông bên phải và tường gạch/dải phân cách bên trái giống ảnh 02 (`097fbf54.png`) và 13 (`659549ba.png`), lần này dịch vị trí nên không bị cây đâm xuyên xe buýt nhưng đuôi xe buýt vẫn đè sang mép dải phân cách bên trái. Mặt đường bóng nước nhưng hoàn toàn không thấy hạt mưa rơi; `person #3` đi sát bánh trước bên phải (`vis=1.00`); dù JSON ghi nhận tới 41 đối tượng `null`, khung hình không thấy bất kỳ ô tô hay người nào khác.
- Nhận xét nhãn: `bus #1` (564×230 px, vis=0.98) và `person #3` (38×122 px, vis=1.00) có mask và box chính xác, không sót vật thể nhìn thấy và không có box nhiễu. Điểm yếu là tính đa dạng thấp do lặp bối cảnh tường chắn và thiếu hoàn toàn đối tượng `car` hay người bị che khuất.
- Cần cải thiện kịch bản: Phân bổ đều vị trí spawn trên nhiều bản đồ CARLA (Town01, Town02, Town05, Town10HD) thay vì dồn nhiều frame vào cùng một con đường của Town03; sinh traffic cục bộ trong bán kính 15–40 m quanh camera để mật độ xe thực sự hiển thị đúng kịch bản.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Một trong số rất ít ảnh (chỉ 2/30 ảnh) có thêm người đi bộ thứ hai: một phụ nữ mặc áo xanh quần tối (`person #7`) đứng trên vỉa hè bên phải cạnh ghế đá và thùng rác. Tuy nhiên người này đứng thẳng đơ quay mặt ra đường, trông khá cứng kiểu NPC mô phỏng; cả hai người đều lộ 100%, không có ai bị che sau xe buýt như S-01 mô tả. Ánh sáng hơi sáng (~93), không thấy vệt mưa rơi, xe buýt vẫn chắn ngang 2 làn sát vỉa hè, không có ô tô nào khác.
- Nhận xét nhãn: Mask và box của `bus #1` (vis=0.98), `person #3` (48×145 px, vis=1.00) và `person #7` (53×187 px, vis=1.00) đều rất sát và chính xác, không sót nhãn. Box `person #7` có giao nhẹ với mép phải box `bus #1` (do gương xe buýt nhô ra) nhưng không chồng lấn mask — cả 3 đối tượng đều chất lượng tốt để giữ.
- Cần cải thiện kịch bản: Thêm nhiều người đi bộ đa dạng (trẻ em, người cao tuổi, người cầm ô/mặc áo mưa) đang thực sự di chuyển băng qua đường hoặc bước ra từ phía sau xe buýt (tạo dải `visibility` từ 0.3–0.8) thay vì chỉ đứng yên trên vỉa hè.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt ở rất gần (656×298 px) đỗ vuông góc qua vạch vàng kép trên đoạn đường cạnh tường gạch và cầu thép màu đỏ phía xa bên trái. Ánh sáng mặt đường khá đều (~86), có phản chiếu nhẹ nhưng không thấy giọt mưa hay sương mù; `person #3` lặp lại cùng trang phục kaki đi ngay trước bánh sau bên trái (`vis=1.00`); không có bất kỳ xe con hay người đi bộ nào khác (`null=1`).
- Nhận xét nhãn: `bus #1` (vis=0.98) và `person #3` (53×148 px, vis=1.00) có mask và box khít hoàn toàn, không lỗi bỏ sót hay nhiễu gầm xe. Tuy nhiên đây lại là một frame tối giản chỉ có 2 đối tượng lộ thiên quen thuộc.
- Cần cải thiện kịch bản: Đưa thêm xe con đi trước hoặc chạy song song đúng mô tả "một xe con phía trước và xe chạy tự do" của S-01; ngẫu nhiên hóa khoảng cách ego–bus (10–25 m) và vị trí ngang/dọc của người đi bộ so với thân xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt nằm rất gần camera (726×292 px — rộng nhất lô), chắn gần hết chiều ngang khung hình ngang qua làn có mũi tên rẽ phải sát hàng rào gỗ trắng và bụi cây. Ánh sáng khá sáng (~94) chưa ra chất đêm tối, mặt đường chỉ hơi phản bóng mà không có hạt mưa rơi; vẫn chỉ có `person #3` mặc đồ kaki đi bộ hoàn toàn lộ thiên trước đầu xe buýt, không có xe cộ nào khác dù metadata có 26 đối tượng `null`.
- Nhận xét nhãn: `bus #1` (vis=0.99) và `person #3` (52×163 px, vis=1.00) có mask và box bám sát viền, không bỏ sót vật thể hiện hữu. Gương chiếu hậu bên phải của xe buýt kéo dài chiều rộng box thêm một đoạn khá lớn chứa toàn nền cây.
- Cần cải thiện kịch bản: Đặt giới hạn diện tích chiếm chỗ tối đa của xe buýt (ví dụ < 40% chiều rộng ảnh ở đa số frame) để mở rộng tầm nhìn ra dòng giao thông phía sau; chuyển hướng xe buýt chạy/đỗ theo làn thực tế và thêm hiệu ứng mưa rơi rõ hơn.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bối cảnh ngã tư đô thị lớn có nhiều cột đèn tín hiệu đỏ/xanh và dãy nhà gạch hai bên, ánh sáng tối hợp lý hơn (~71) nhưng vẫn không thấy mưa rơi rõ rệt và hoàn toàn vắng xe cộ giữa một giao lộ lớn (khá giả tạo). Xe buýt đỗ chắn ngang ngay giữa tâm giao lộ (nhìn xuyên qua cửa kính xe buýt còn thấy đèn xanh); `person #3` quay thân ngang/hơi chéo đi ngay giữa hông xe (`vis=1.00`), tạo dáng đứng khá hẹp.
- Nhận xét nhãn: `bus #1` (582×237 px, vis=0.99) và `person #3` (27×126 px, vis=1.00) có mask và box chuẩn xác, không sót nhãn. Lưu ý dáng đi quay nghiêng của `person #3` làm chiều rộng box chỉ còn 27 px — là biến thể góc nhìn tốt cho người đi bộ, nhưng khung hình vẫn thiếu xe khác tại ngã tư.
- Cần cải thiện kịch bản: Với bối cảnh ngã tư lớn, bắt buộc sinh thêm xe đang dừng chờ đèn đỏ ở các nhánh giao lộ và dòng người đi bộ trên vạch qua đường để mật độ giao thông khớp thực tế (và đúng mục tiêu 40 xe / 20 người của S-01).

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh dưới gầm cầu vượt bê tông lớn có dầm trần và trụ cầu khổng lồ nằm ngay sát mũi xe buýt bên phải. Vì đứng dưới mái cầu vượt nên điều kiện "đêm mưa" càng thiếu thuyết phục (không có mưa rơi, ánh đèn vàng dưới gầm cầu sáng ~88); xe buýt lại đỗ vuông góc qua vạch vàng kép sát trụ cầu rất phi thực tế. `person #3` tiếp tục là mẫu nhân vật cũ đi lộ thiên trước bánh trước (`vis=1.00`), không có xe cộ hay người nào khác.
- Nhận xét nhãn: `bus #1` (594×258 px, vis=0.99) và `person #3` (41×128 px, vis=1.00) có mask và box khít sát, không lỗi sót nhãn hay box nhiễu. Bối cảnh này sau đó còn lặp lại rất gần ở ảnh 26 (`d5f2d73a.png`).
- Cần cải thiện kịch bản: Hạn chế hoặc tách riêng các vị trí dưới gầm cầu vượt khỏi kịch bản mưa ngoài trời; tránh spawn xe buýt chắn ngang ngay sát trụ cầu và bổ sung xe chạy ở các làn dưới gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường rộng có vạch vàng kép gần cầu vượt thép và đèn tín hiệu đỏ phía xa; ánh sáng hơi sáng (~92), vẫn không thấy mưa rơi. Bên trái phía sau đuôi xe buýt có một chiếc sedan tối màu bật đèn pha (`car #4`) bị xe buýt che mất gần một nửa phần thân sau — đây là một ca che khuất tự nhiên và rất giá trị cho bài toán nhận diện! Tuy nhiên `person #3` vẫn đi lộ thiên trước xe buýt (`vis=1.00`), còn dưới gầm xe buýt gần bánh sau tồn tại một chấm cực nhỏ của `car #2` không thể nhìn thấy bằng mắt thường.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (vis=1.00) và `car #4` (129×77 px, vis=0.58) có mask và box rất tốt; `car #4` là mẫu che khuất một phần rất nên **giữ lại**. Ngược lại, **`car #2`** chỉ có box `6×2 px` (diện tích 12 px², chỉ 9 pixel nhìn thấy, `vis=0.001`) — hoàn toàn là nhiễu điểm ảnh dưới gầm xe, bắt buộc phải **lọc bỏ**.
- Cần cải thiện kịch bản: Mở rộng ý tưởng che khuất như `car #4` áp dụng cho cả lớp `person` (cho người đi bộ ló ra một phần từ sau đầu/đuôi xe buýt với `vis` 0.3–0.7); thiết lập pipeline lọc tự động loại mọi box có diện tích < 400 px² hoặc `visibility < 0.15`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại rơi vào **bên trong đường hầm** (giống ảnh 08 và 24), không có trời mưa ngoài trời theo S-01. Nghiêm trọng hơn, phần đuôi bên trái của xe buýt đâm xuyên / bị che khuất sát vách tường bê tông hầm đang thu hẹp, khiến xe buýt bị kẹt cứng chắn ngang từ tường này sang tường kia cực kỳ phi lý. `person #3` đi sát bánh trước bên phải trong điều kiện ánh sáng hầm trung bình (~68), không có xe con nào hiển thị dù có 19 đối tượng `null`.
- Nhận xét nhãn: `bus #1` (552×249 px, vis=0.86) bị cắt đuôi bởi vách hầm (mask khoét theo cạnh tường khá chuẩn) và `person #3` (44×137 px, vis=1.00) khớp sát. Tuy nhãn kỹ thuật đúng với ảnh render, nhưng do lỗi bối cảnh hầm và xe buýt kẹt tường nên frame này nên bị loại khỏi tập S-01 đêm mưa.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ các đoạn đường thuộc `tunnel` / `underpass` khi chọn điểm spawn cho S-01; kiểm tra khoảng hở hai đầu xe buýt so với tường/lề đường trước khi ghi nhận frame.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất toàn bộ lô (độ sáng trung bình ~110.4), nhìn hoàn toàn giống buổi chiều nhiều mây hoặc ban ngày thay vì "đêm mưa / mặt trời −8°" của S-01; không thấy mưa, không thấy sương, không thấy bóng tối ban đêm. Xe buýt nằm chắn ngang vạch vàng kép sát cửa hàng kính bên phải và ghế gỗ bên trái; `person #3` vẫn là nhân vật áo kaki quen thuộc đi giữa hông xe (`vis=1.00`), không có phương tiện hay người nào khác.
- Nhận xét nhãn: `bus #1` (683×282 px, vis=0.98) và `person #3` (49×153 px, vis=1.00) có mask và box bám sát, không sót vật thể hiện hữu và không có nhãn nhiễu. Dù nhãn sạch, phân phối ánh sáng lệch hoàn toàn khỏi mục tiêu S-01.
- Cần cải thiện kịch bản: Kiểm tra lại cấu hình ánh sáng/auto-exposure của camera RGB trong CARLA (tắt hoặc giới hạn `enable_postprocess_effects` / `exposure_compensation` để camera không tự kéo sáng ảnh đêm lên thành ảnh ban ngày) và hạ `sun_altitude_angle` ổn định hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi mô phỏng nghiêm trọng nhất lô**: bên trong đường hầm cong khá tối (~49), một **trụ bê tông khổng lồ xuyên thẳng cắt đôi thân xe buýt làm hai mảnh rời nhau**, trông hoàn toàn hỏng về vật lý. Đồng thời `person #3` đứng áp sát ngay bóng tối đặc của trụ bê tông đó nên gần như hòa tan vào nền đen, mắt người nhìn ảnh gốc rất khó nhận ra; vẫn hoàn toàn sai bối cảnh đêm mưa ngoài trời và không có xe khác.
- Nhận xét nhãn: Mask của `bus #1` (vis=0.66) tách làm hai mảng hai bên trụ, nhưng **box 2D (628×274 px) lại kéo liền một khung khổng lồ trùm qua cả trụ bê tông lớn ở giữa**, chứa phần diện tích lớn là tường trụ chứ không phải xe buýt. `person #3` (53×150 px, vis=1.00) có box đúng vị trí nhưng quá tối. Toàn bộ frame này phải **loại bỏ** do lỗi xuyên vật thể.
- Cần cải thiện kịch bản: Cấm spawn trong đường hầm có trụ giữa; bật kiểm tra va chạm 3D bounding box của xe buýt với toàn bộ static mesh (cột, tường, cây) trước khi chụp, và kiểm tra độ tương phản cục bộ của người đi bộ so với nền.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Khung cảnh khá gần với tinh thần "đêm" của S-01 nhất: ngã tư tối (độ sáng ~40), có **vạch kẻ sang đường cho người đi bộ (zebra crosswalk)** rõ ràng và phía sau đầu xe buýt bên phải có một ô tô màu đỏ bật đèn pha sáng (`car #6`). Tuy vậy vẫn không có hạt mưa rơi hay sương mù, `person #3` mặc đồ tối đứng ngay nền bánh trước đen của xe buýt nên hơi chìm (nhưng đây lại là ca tương phản thấp thực tế vào ban đêm), còn xe buýt vẫn nằm chắn ngang ngay sát vạch sang đường.
- Nhận xét nhãn: `bus #1` (vis=0.99), `person #3` (33×117 px, vis=1.00) và `car #6` (57×36 px, vis=0.46 — lộ nửa đầu và đèn pha sau mũi xe buýt) đều có nhãn chuẩn và đáng **giữ lại** (đặc biệt `car #6` là ca che khuất tốt). Ngược lại, **`car #2`** chỉ có box `3×3 px` (9 px², 7 pixel nhìn thấy, `vis=0.002`) là một chấm vi mô không nhìn nổi dưới bánh sau xe buýt, bắt buộc phải **lọc bỏ**.
- Cần cải thiện kịch bản: Tận dụng các vị trí có vạch sang đường (`crosswalk`) và độ tối tương đương frame này làm chuẩn cho S-01, nhưng bổ sung thêm vệt mưa rơi, đa dạng hóa người đi bộ (áo sáng/tối, có ô) đang thực sự bước qua vạch sang đường từ phía bị xe buýt che khuất, và lọc bỏ box < 20×20 px / `vis < 0.15`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại gần như cùng góc cảnh dưới gầm cầu vượt bê tông ánh sáng vàng (độ sáng ~95) như ảnh 20 (`a126bc19.png`), chỉ khác một chút góc nhìn dọc hành lang cầu. Không có mưa rơi vì ở dưới mái cầu vượt; xe buýt vẫn đỗ ngang vạch vàng kép; `person #3` đi lộ thiên ở giữa thân xe (`vis=1.00`). Tít phía xa dưới gầm cầu bên trái có một chấm siêu nhỏ là xe con `car #4`.
- Nhận xét nhãn: `bus #1` (654×279 px, vis=0.99) và `person #3` (48×146 px, vis=1.00) bám sát vật. Tuy nhiên **`car #4`** tuy có `vis=1.000` (không bị che) nhưng kích thước quá nhỏ — chỉ `9×4 px` (diện tích 36 px², 27 pixel), hoàn toàn là một vệt mờ không thể nhận dạng là ô tô! Điều này chứng minh chỉ lọc theo `visibility` là chưa đủ, bắt buộc phải **lọc bỏ** theo ngưỡng diện tích/kích thước tối thiểu (ví dụ ≥ 20×20 px hoặc `area >= 400 px²`).
- Cần cải thiện kịch bản: Loại bỏ các khung hình lặp lại dưới cùng một gầm cầu vượt; áp dụng đồng thời hai ngưỡng lọc (`min_area_px2` và `min_visible`) khi xuất nhãn COCO/YOLO để loại các đối tượng siêu nhỏ ở quá xa (> 80–100 m).

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất toàn lô (độ sáng ~30.7), chụp tại cửa vào hầm/đường chui hẹp có tường cao tối đen bên trái và tường gạch bê tông bên phải. Đuôi xe buýt bị vách tường đen bên trái che/cắt mất khoảng 20% thân xe (kẹt ngang giữa hai bức tường rất phi lý); `person #3` đứng sát góc tối đen giữa tường và bánh sau xe buýt, gần như không nhìn rõ dáng người trên ảnh RGB gốc; không có mưa rơi và không có xe nào khác.
- Nhận xét nhãn: `bus #1` (492×243 px, vis=0.80) có box/mask bám đúng phần lộ ra khỏi vách tường, `person #3` (29×131 px, vis=1.00) khớp vị trí nhưng cực kỳ tối khó phân biệt với nền. Vì lỗi bố trí xe buýt kẹt ngang trong đường chui hẹp và thiếu bối cảnh mưa ngoài trời, frame này không phù hợp tập S-01.
- Cần cải thiện kịch bản: Cấm spawn trong đoạn đường chui/cửa hầm hẹp; bật đèn pha ego-car và đèn đường hợp lý để người đi bộ trong cảnh đêm có tín hiệu thị giác thực tế (ánh sáng hắt vào quần áo/chân) thay vì tối bệt toàn khung.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Bối cảnh phố có tòa nhà màu be lặp lại gần giống ảnh 12 (`6274601d.png`), độ sáng khá cao (~93.5) không giống đêm mưa và hoàn toàn không thấy hạt mưa rơi. Điểm tích cực nhỏ là có thêm người đi bộ thứ hai (`person #29`, mặc áo sơ mi ca-rô quần xanh) ở vỉa hè xa bên phải, nhưng người này cũng lộ 100% và đứng khá cứng; `person #3` vẫn là mẫu kaki cũ đi sát bánh trước xe buýt, còn 35 đối tượng khác trong JSON đều bị khuất hoặc ngoài khung nên không thấy xe con nào.
- Nhận xét nhãn: `bus #1` (vis=0.98), `person #3` (53×152 px, vis=1.00) và `person #29` (40×92 px, vis=1.00) đều có mask và box rất chuẩn, kích thước rõ ràng, không sót nhãn và không có box nhiễu. Đây là một trong số ít ảnh có ≥ 2 người đi bộ với trang phục khác nhau đáng giữ nếu chỉnh lại được bối cảnh mưa/ánh sáng.
- Cần cải thiện kịch bản: Đưa `person #29` hoặc thêm người đi bộ sang vùng có tương tác nguy hiểm thực sự (chuẩn bị băng qua đường hoặc ló ra sau xe buýt) thay vì đứng ở mép vỉa hè xa; hạ độ sáng chung và thêm hiệu ứng mưa rơi thực tế.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư đô thị có dải phân cách cứng bên trái và cột đèn trắng ngay sát đầu xe buýt bên phải; ánh sáng trung bình (~84) chỉ có mặt đường bóng mờ mà không thấy giọt mưa hay sương mù. Đuôi xe buýt nhô đè qua mép dải phân cách bên trái, đầu xe sát cột đèn; `person #3` vẫn là nhân vật kaki duy nhất đi ngay trước bánh sau (`vis=1.00`); toàn bộ ngã tư lớn hoàn toàn không thấy ô tô hay người nào khác (`null=10`).
- Nhận xét nhãn: Mask và box của `bus #1` (598×245 px, vis=0.98) và `person #3` (40×131 px, vis=1.00) chính xác, khít viền, không bỏ sót nhãn vật thể nào trong khung hình. Tuy vậy ảnh thiếu đa dạng đối tượng và lặp lại đúng công thức 1 bus + 1 person như quá nửa lô ảnh.
- Cần cải thiện kịch bản: Kiểm tra vị trí xe buýt không đè dải phân cách/sát cột đèn; thêm mật độ giao thông thực tế ở các làn xung quanh ngã tư (xe rẽ, xe chờ đèn đỏ) và thay đổi tư thế/ngoại hình người đi bộ.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường có tường chắn bê tông cao bên phải giống ảnh 02, 13 và 15; mũi xe buýt đỗ sát tường làm đèn pha chiếu lóa một mảng trắng lớn vào tường đá rất phi tự nhiên. Mặt đường bóng nước nhẹ nhưng vẫn không có vệt mưa rơi hay sương mù; `person #3` đi gần bánh trước (`vis=1.00`); phía sau đuôi xe buýt có một xe con (`car #2`) bị che gần như toàn bộ, chỉ lộ vệt gầm hẹp dưới đuôi xe buýt.
- Nhận xét nhãn: `bus #1` (539×226 px, vis=0.98) và `person #3` (38×117 px, vis=1.00) có nhãn chính xác. Riêng **`car #2`** chỉ có box `81×11 px` (428 pixel nhìn thấy, `vis=0.094`), là một dải gầm xe mảnh cao 11 pixel dưới đuôi xe buýt không đủ đặc trưng thị giác để nhận dạng ô tô — cần **lọc bỏ** theo ngưỡng `min_visible` (ví dụ ≥ 0.15–0.20) và chiều cao tối thiểu.
- Cần cải thiện kịch bản: Bỏ lặp lại tuyến đường tường chắn này, đặt xe buýt chạy/đỗ dọc làn đường thay vì đâm đèn vào tường; điều chỉnh vị trí xe con phía sau lệch làn để nhìn thấy rõ phần thân/đầu xe thay vì chỉ hở khe gầm 11 pixel.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố cục xe buýt và người đi bộ quá cứng nhắc, lặp lại và nhiều lỗi vật lý:** Cả 30/30 ảnh đều chỉ dùng đúng 1 mẫu xe buýt `Mitsubishi Fuso Rosa` đặt gần như vuông góc 90° chặn ngang giữa đường ở khoảng cách gần cố định (~10–12 m), gây ra hàng loạt lỗi phi thực tế: xe xuyên qua trụ bê tông trong hầm (`ba18d40f.png`), cây đâm xuyên thân xe (`097fbf54.png`), kẹt ngang trong đường hầm/cửa hầm (`40394169.png`, `aa16401a.png`, `dc597ecd.png`), leo lên vỉa hè/dải phân cách (`2b359456.png`, `3c3a5540.png`, `506e3c94.png`, `e2d4c819.png`), hoặc chiếu đèn pha sát tường đá (`659549ba.png`, `f49a4e3a.png`). Cùng lúc đó, `person #3` trong cả 30/30 ảnh là **duy nhất 1 mẫu nhân vật áo kaki**, luôn đi lộ thiên 100% (`vis=1.00`) ngay trước thân xe buýt — **0/30 ảnh có người đi bộ bị che khuất một phần** dù S-01 yêu cầu ca khuất sau xe buýt.
  2. **Thời tiết và ánh sáng không đạt kịch bản "đêm mưa" (S-01):** Dù kịch bản đặt mưa 42, mây 66, sương 12, mặt trời −8°, **không có ảnh nào trong 30 ảnh nhìn thấy hạt mưa, vệt mưa hay sương mù rõ rệt** (mặt đường chỉ hơi bóng mờ). Nhiều ảnh bị tự động tăng sáng thành gần như ban ngày/chiều âm u (`b5167bd2.png`, `4cdef839.png`, `6274601d.png`, `e04b23dc.png`), và có tới 4 ảnh rơi vào trong đường hầm và 2 ảnh dưới gầm cầu vượt nơi thời tiết mưa ngoài trời không có ý nghĩa.
  3. **Mật độ giao thông hiển thị cực thấp và nhãn mô phỏng thô chứa nhiều box nhiễu siêu nhỏ/khuất gầm:** Dù S-01 đặt tối đa 40 xe và 20 người, có tới **18/30 ảnh chỉ thấy duy nhất 1 xe buýt + 1 người đi bộ** (nhiều xe/người bị xe buýt khổng lồ chắn ngang che sạch thành `visibility=0.0`, lên tới 41 đối tượng `null` ở `72f550e0.png`). Chỉ 5/30 ảnh có ô tô đủ rõ để huấn luyện (`1ec8b76a`, `3c3a5540`, `6b3f55f3`, `a3cc7d29`, `cac46a37`) và chỉ 2/30 ảnh có người thứ hai (`8a6f0943`, `e04b23dc`). Trong khi đó, nhãn tự động giữ lại nhiều box rác không nhận diện được: 7 ảnh có vệt gầm xe dưới bụng xe buýt (`vis` chỉ 0.001–0.183, cao 2–18 px ở `2b359456`, `3c3a5540`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `f49a4e3a`), 1 ảnh có xe xa `9×4 px` (`d5f2d73a`) và 1 ảnh chỉ lộ góc đèn pha `23×29 px` (`659549ba`). Ngoài ra bối cảnh đường phố Town03 bị lặp nhiều (tường chắn, hầm, gầm cầu, chung cư be).

- Tình huống còn thiếu:
  - **Người đi bộ thực sự bị che khuất một phần** (`vis` từ 0.25–0.75) đang bước/chạy ra từ phía sau xe buýt đang đỗ hoặc dừng đón khách — đặc biệt là **trẻ em** (vóc dáng thấp, dễ bị che khuất hoàn toàn đến sát lúc băng ra).
  - **Bối cảnh giao thông Việt Nam và đô thị phức tạp:** ngõ hẹp có ô tô đỗ hai bên và người đi bộ luồn lách, giờ tan tầm đông đúc nhiều lớp phương tiện đan xen (xe buýt, ô tô con, người đi xe máy/xe đạp và người đi bộ).
  - **Đa dạng nhân khẩu học & trang phục người đi bộ:** trẻ em, người già, người cầm ô/mặc áo mưa trong mưa, quần áo màu tối lẫn màu phản quang, nhiều tư thế (chạy, bước từ vỉa hè, dắt xe).
  - **Điều kiện thời tiết & quang học khó thực sự:** mưa to có vệt mưa, nước hắt trên kính lái và ánh đèn phản chiếu mạnh trên mặt đường ướt ban đêm; sương mù dày làm giảm tầm nhìn xa; ngược sáng mặt trời thấp hoặc chói đèn pha xe ngược chiều.
  - **Đa dạng phương tiện & góc nhìn:** nhiều loại xe buýt/xe khách, xe tải/van/ô tô con ở nhiều góc nghiêng (đỗ dọc lề đường, đi cùng chiều, đi ngược chiều, rẽ tại giao lộ) và đa dạng khoảng cách (5–50 m).

- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa vị trí & hình học xe buýt (quan trọng nhất):** Đặt xe buýt đỗ/chạy **dọc theo làn bên phải hoặc góc chếch tự nhiên (0°–25°)** tại trạm xe buýt hoặc nút giao (cách ego-car biến thiên 8–28 m); bật **collision check** với toàn bộ static mesh (cây, cột, tường, dải phân cách) và **cấm spawn trong đường hầm/gầm cầu** đối với kịch bản mưa ngoài trời.
  - **Thiết kế đúng tương tác người đi bộ bị che khuất:** Spawn người đi bộ theo chuỗi thời gian (multi-frame sequence) bắt đầu từ sau đầu/đuôi xe buýt bước dần sang làn ego-car để thu đủ các mức `visibility` 0.25 → 0.5 → 0.75 → 1.0; ngẫu nhiên hóa blueprint người đi bộ (ít nhất 15–20 mẫu gồm cả trẻ em, đa dạng trang phục và tốc độ di chuyển).
  - **Nâng cấp thời tiết, ánh sáng & camera:** Với S-01 đêm mưa, hạ `sun_altitude_angle` xuống −12° đến −20°, tăng `precipitation` lên 70–90, `precipitation_deposits` lên 70–90, `wetness` lên 80–100, `fog_density` lên 20–40 (tách riêng kịch bản sương dày `fog_density` 60–85 và kịch bản ngược sáng `sun_altitude_angle` +3° đến +10°); khóa/giới hạn auto-exposure của camera RGB để không kéo sáng cảnh đêm, đồng thời thêm hiệu ứng mưa/chói đèn pha (lens flare, motion blur nhẹ).
  - **Tăng mật độ & đa dạng bối cảnh:** Chạy trên nhiều bản đồ (`Town01`, `Town02`, `Town03`, `Town05`, `Town10HD`), giãn khoảng cách lấy mẫu ≥ 40 m giữa các frame để tránh trùng bối cảnh; spawn traffic cục bộ trong bán kính 15–50 m quanh ego-car (đảm bảo tối thiểu 2–5 `car` và 2–4 `person` xuất hiện trong khung hình ở phần lớn ảnh).
  - **Hậu xử lý lọc nhãn tự động trước khi huấn luyện:** Áp dụng quy tắc lọc chặt trên nhãn xuất từ CARLA — loại mọi đối tượng có diện tích box `< 400 px²` (hoặc cạnh `< 16–20 px`) và `visibility < 0.15–0.20` (loại sạch các vệt gầm xe dưới xe buýt và xe siêu xa), đồng thời tự động loại hoặc đánh cờ rà soát các frame có box đối tượng bị vật tĩnh cắt đôi như trường hợp trụ hầm `ba18d40f.png`.
