# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

Cách review: mở ảnh RGB (`data/class_pack/road/qc/rgb/`) cạnh ảnh overlay (`labels_carla/overlay/`) cho từng ID, đối chiếu box, lớp và visibility trong `labels_carla/objects.json`. Không dùng `v1.json`. Quy ước lọc: bỏ box có cạnh ngắn dưới khoảng 20 px (mốc trong GUIDE). Các chỗ ghi **[cần kiểm tra]** là chi tiết mình chưa xác nhận chắc được ở độ phân giải đã xem.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối xám, không có nguồn đèn đường rõ trong khung; mặt đường có vài mảng ẩm phản sáng nhẹ nhưng không thấy vệt mưa (đã kiểm tra: phóng 2× và tăng tương phản vùng trời, mặt toà nhà và mặt đường, không có vệt mưa; mặt đường gần như khô). Xe buýt nằm ngang hoàn toàn, chiếm khoảng 60% chiều rộng khung, đứng giữa đường hai chiều có vạch vàng. Người đi bộ (áo be, quần be) đang bước qua trước nửa phải xe buýt, đứng trọn trong khung, không bị che. Không có xe khác nhìn thấy dù metadata có 14 xe bị che hoàn toàn. Hai bên là tòa nhà gạch đỏ và nhà dân, đường hoàn toàn vắng. Đúng phần lõi S-01 (xe buýt ngang, người băng trước), nhưng thiếu "một xe con phía trước" và mưa không rõ.
- Nhận xét nhãn: Box `bus` #1 (vis 0.99) bao cả gương chiếu hậu bên phải nên rộng hơn thân xe khoảng 30 px; mask bám sát thân và bánh. Box `person` #3 (vis 1.0, 42×128 px) sát người từ đầu đến chân. Không thấy vật nào bị thiếu nhãn. 14 xe `car` có `bbox_xywh = null` là đúng vì không nhìn thấy.
- Cần cải thiện kịch bản: Thêm xe con dẫn đầu giữa camera và xe buýt (ví dụ cách ego 6–8 m, lệch làn) để đúng mô tả "một xe con phía trước"; tăng `precipitation` lên 70–80 và bật `precipitation_deposits` ≥ 60 để mưa và vũng nước hiện rõ hơn.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm, có đèn đường phía sau chiếu xuống tạo vệt phản sáng trên mặt đường ướt ngay trước bánh trước. Xe buýt đứng xéo nhẹ, đầu xe sát tường đá ốp lục giác bên phải. Một cây thông xuyên qua thân xe buýt (tán lá nằm đè lên cửa sổ, gốc cây lộ dưới gầm gần bánh sau): đây là lỗi spawn trùng vật cản, không có thật. Người chính là một người đàn ông lớn tuổi áo be đứng ngay trước bánh trước, sát thân xe. Không có xe khác nhìn thấy. Đúng S-01 về bố cục nhưng cảnh không hợp lệ vì cây xuyên xe.
- Nhận xét nhãn: Mask `bus` #1 đã khoét phần tán lá đè lên (vis 0.94), box vẫn bao toàn thân và gương. Box `person` #3 (48×145 px, vis 1.0) sát; chân người chồng lên bánh xe nhưng mask tách đúng. Nhãn đúng về kỹ thuật, nhưng nên **loại ảnh này** khỏi tập train vì cảnh vật lý sai (cây xuyên xe) sẽ dạy model một ngữ cảnh không tồn tại.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm khi spawn xe buýt (`try_spawn_actor` + kiểm tra bounding box với static mesh như cây, cột) và bỏ điểm spawn này; dịch xe buýt ra giữa làn ít nhất 2 m khỏi dải cây.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn tín hiệu (đèn đỏ ở xa bên phải) và nhiều cột đèn đường cong. Mặt đường xám sáng, có lớp ánh mờ như hơi nước, không thấy vũng hay vệt mưa rõ. Xe buýt nằm ngang chắn giữa ngã tư; nóc xe bị bloom sáng. Người đi bộ đi giữa thân xe, ngay trên vạch vàng giữa, trọn người. Không có xe khác nhìn thấy (5 xe trong metadata đều bị che). Đạt bố cục S-01, mưa yếu.
- Nhận xét nhãn: Box `bus` #1 sát thân, bao cả gương (vis 0.99). Box `person` #3 (40×120 px) sát; mask phủ đúng hình người. Không thấy thiếu nhãn. Các xe ẩn để null là đúng.
- Cần cải thiện kịch bản: Ngã tư là bối cảnh tốt, nên giữ và thêm biến thể có xe đang chờ đèn ở làn đối diện (2–3 xe con nhìn thấy một phần) để tăng mật độ thực tế; đồng thời tăng `wetness` để có vệt phản chiếu đèn tín hiệu trên đường.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm, đèn đường sáng chói phía trên; mặt đường ướt có vệt sáng phản chiếu. Thân cây lớn bên trái che đuôi xe buýt. Người đi bộ (nữ, áo nâu) đứng trên vỉa hè/lề trái cạnh đuôi xe buýt, chưa ở vị trí băng qua trước đầu xe như S-01. Bên phải có một xe con màu đỏ đang chạy trên làn xa, đèn pha bật. Tường chắn có đèn tường phía sau. Khớp một phần S-01: có xe buýt ngang và xe khác, nhưng người chưa ở giữa đường.
- Nhận xét nhãn: Mask `bus` #1 đã trừ thân cây (vis 0.93), box vẫn rộng tới gương. Box `person` #3 (44×123 px) sát người; nhãn chữ trên overlay bị đè lên thân xe khó đọc nhưng không ảnh hưởng dữ liệu. `car` #16 (129×39 px, vis 1.0) sát xe đỏ. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Giữ ảnh làm ca "người sắp bước xuống đường", nhưng cần thêm chuỗi frame sau đó khi người đã ra giữa làn. Ghi `walker` trigger theo khoảng cách (ví dụ bắt đầu băng khi ego cách xe buýt 15 m) để có cả pha trước và trong khi băng.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đêm, nền nhà cao tầng phía xa; mặt đường ẩm nhẹ. Xe buýt rất gần, chiếm gần 75% chiều rộng ảnh (box 713 px), đặt xéo, đầu xe leo lên vỉa hè lát gạch có chậu hoa bên phải, bánh trước nằm trên mép vỉa hè. Người đi bộ đứng giữa khung, ngay trước thân xe trên vạch vàng đôi. Sau đầu xe buýt có một vật màu đỏ (có thể là xe hoặc bốt điện thoại) không được gán nhãn. Vật đỏ chưa xác định, không thấy mục tương ứng trong `objects.json` (không có box nào ở vùng x 700–730, y 210–250); ở cỡ khoảng 30×30 px chưa phân biệt được là xe hay bốt **[cần kiểm tra]**. Không có xe con rõ ràng. Lệch S-01 ở khoảng cách (gần hơn các ảnh khác) và vị trí xe buýt (trên vỉa hè).
- Nhận xét nhãn: `bus` #1 box và mask sát (vis 0.99). `person` #3 (46×156 px) sát. `car` #4 chỉ lộ 77×5 px dưới gầm xe buýt (vis 0.012): **nên lọc** vì cao 5 px, không học được gì. Nếu vật đỏ là xe thì đang thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm hoàn toàn trên làn đường (kiểm tra `lane_type == Driving` cho cả 4 góc bbox) và đặt yaw gần 90° so với hướng làn; tăng khoảng cách tối thiểu để thân xe không vượt ~65% chiều rộng khung.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đêm, đèn đường ở xa bên trái; mặt đường trơn bóng, có vài vũng nhỏ phản sáng ở góc trái. Xe buýt ngang đường, đầu xe trước một căn nhà trắng mái đỏ. Người đi bộ đang bước ngang trước nửa phía đầu xe, giữa hai bánh. Không có xe khác. Mép đường khu dân cư thưa, cảnh trống. Đúng S-01 phần lõi; thiếu xe dẫn đầu và mưa rơi.
- Nhận xét nhãn: Box `bus` #1 (vis 0.98) bao gương bên phải; mask sát. Box `person` #3 (44×138 px) sát người. 10 xe ẩn null đúng. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Thêm một người thứ hai đi ngược chiều hoặc đứng chờ trên vỉa hè phải để tăng số người (lô hiện tại phần lớn chỉ có 1 người); đổi mẫu `walker` sang trang phục tối màu cho ca khó.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm, đèn tín hiệu đỏ và đèn đường ở nền trái; mặt đường ướt có vệt phản chiếu đỏ từ đèn hậu của một xe nằm sau xe buýt. Xe buýt ngang đường, đầu xe sát tòa nhà gạch đỏ bên phải. Người đi bộ bước trước giữa thân xe. Bên trái có một sedan xanh đen đang ở đường cắt ngang, nhìn thấy gần trọn. Đây là ảnh gần với S-01 nhất trong lô: có xe buýt, người băng qua, xe khác và dấu hiệu đường ướt.
- Nhận xét nhãn: `bus` #1 (vis 0.99) và `person` #3 (38×119 px) sát. `car` #12 (207×71 px, vis 0.94) sát sedan bên trái. `car` #7 chỉ lộ dưới gầm xe buýt, box 82×18 px, vis 0.18: chiều cao dưới 20 px nên **lọc** (hoặc đánh dấu ignore), dù nó gây ra vệt đèn đỏ trên đường.
- Cần cải thiện kịch bản: Giữ cấu hình nơi này; tạo thêm biến thể xe #7 vượt ra khỏi đầu xe buýt (lộ ≥ 50%) để có ca "xe bị xe buýt che rồi xuất hiện".

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm/gầm cầu có cột bê tông lớn bên trái và tường gạch trắng chiếu đèn mạnh bên phải; mặt đường có nhiều vũng nước phản chiếu đèn rất rõ. Vì ở trong hầm, mưa rơi không thể có, nên đây không phải "đêm mưa ngoài trời". Đuôi xe buýt nằm sát cột bê tông; không thấy dấu hiệu xuyên ở góc nhìn này (mép đuôi bo tròn hiện trọn ở x ≈ 185–200, mặt cột kết thúc ở x ≈ 180, `visibility` của bus là 0.986; căn cứ là RGB phóng 3× và overlay). Người đi bộ (nữ, áo be) đứng trước đuôi xe gần bánh sau. Có đèn đỏ hắt lên chân cột bên trái. Lệch S-01 về bối cảnh.
- Nhận xét nhãn: `bus` #1 (vis 0.99) sát. `person` #3 (49×138 px) sát. `car` #2 lộ 38×9 px dưới gầm (vis 0.03): **lọc**. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Loại điểm spawn trong hầm khỏi lô "đêm mưa" hoặc gắn nhãn cảnh riêng `tunnel`; nếu giữ, ghi rõ trong metadata để không lẫn vào thống kê thời tiết.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Chập tối, trời xám; mặt đường ướt bóng, phản chiếu ánh đèn lên vạch kẻ. Xe buýt hơi xéo, đầu xe chạm gần mặt tiền tòa nhà trắng có cục nóng điều hòa bên phải. Người đi bộ đang bước trên vạch kẻ trắng trước nửa đầu xe. Không có xe khác. Cảnh tương đối sáng (độ sáng trung bình cao hơn đa số ảnh). Đúng bố cục S-01, thiếu mật độ.
- Nhận xét nhãn: `bus` #1 (vis 0.99) sát, bao gương. `person` #3 (43×133 px) sát. Không có vật thiếu nhãn.
- Cần cải thiện kịch bản: Tăng số xe chạy tự do nhìn thấy được (đặt 2–3 xe ở làn ngược chiều trong bán kính 30 m) để sát "tối đa 40 xe"; hiện 6 xe trong metadata đều bị che hết.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư ngoại ô, đường cong, nhà gỗ và cây lớn hai bên, có thảm cỏ. Mặt đường có mảng ẩm nhưng mờ, không có vũng. Xe buýt nằm ngang nhưng đầu xe đè lên lề cỏ bên phải (bánh trước trên cỏ). Người đi bộ đi sát bánh sau, đầu gối chồng lên bánh xe. Không có xe khác. Cảnh vắng, khác bối cảnh đô thị của S-01.
- Nhận xét nhãn: `bus` #1 (vis 0.98) và `person` #3 (45×129 px) đều sát; mask người tách rõ khỏi bánh xe. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Ràng buộc xe buýt nằm trên mặt đường (không đè cỏ); bối cảnh ngoại ô này có thể giữ như biến thể nhưng nên thêm xe đỗ ven đường để có che khuất phụ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng, đèn đường hai bên, cây lá vàng và tường gạch bên phải. Mặt đường có ánh ướt rải rác nhưng không thấy vệt mưa. Xe buýt ngang đường, đầu xe chạm làn sát lề cỏ. Người đi bộ bước trước nửa phải thân xe, giữa hai bánh. Không có xe khác (metadata chỉ có 3 đối tượng). Đúng phần lõi S-01, mật độ rất thấp.
- Nhận xét nhãn: `bus` #1 (vis 0.99) sát; `person` #3 (38×115 px) sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Mật độ thấp so với "tối đa 40 xe, 20 người": nên spawn giao thông trong bán kính gần camera thay vì rải khắp bản đồ (ví dụ 10 xe trong 50 m quanh ego).

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đêm, đường đô thị có chung cư nhiều tầng và cửa cuốn bên phải. Mặt đường có lớp mờ sáng, không thấy vũng. Xe buýt rất gần (box 680 px, bắt đầu từ x≈46), thân hơi chéo phối cảnh. Người đi bộ đứng ở đuôi xe, chân chồng lên bánh sau. Không có xe nào nhìn thấy dù metadata có 34 xe bị che. Đúng S-01 về bố cục, khoảng cách có vẻ gần hơn mức yêu cầu.
- Nhận xét nhãn: `bus` #1 (vis 0.98) sát, `person` #3 (52×146 px) sát; mask tách đúng chân người khỏi bánh xe. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ghi khoảng cách ego–xe buýt vào metadata mỗi frame và giữ trong 10–12 m như kịch bản; thêm vài frame người ở giữa thân thay vì luôn ở mép bánh.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm, đèn đường đôi phía trên; mặt đường ướt có vệt phản sáng rõ. Đầu xe buýt áp sát tường đá có đèn tường tròn sáng chói bên phải; không thấy dấu hiệu xuyên ở góc nhìn này (đầu xe, cản trước và gương chiếu hậu hiện trọn trước mặt tường, `visibility` của bus là 0.989; căn cứ là RGB và overlay). Người đi bộ (áo vàng đen) bước trước nửa đầu xe. Sau đuôi xe buýt bên trái lấp ló một xe con (chỉ thấy góc). Nền nhà dân mái đỏ. Gần S-01, có che khuất xe bởi xe buýt.
- Nhận xét nhãn: `bus` #1 (vis 0.99) và `person` #3 (36×113 px) sát. `car` #17 (23×29 px, vis 0.27) là phần xe lấp ló sau đuôi xe buýt: sát kích thước mốc 20 px, nên **giữ kèm cờ occluded** vì đây chính là ca che khuất cần học. `car` #2 dưới gầm (80×6 px, vis 0.03): **lọc**.
- Cần cải thiện kịch bản: Thêm biến thể xe #17 lộ nhiều hơn (30–60%) bằng cách dời xe ra 1–2 m; kiểm tra va chạm đầu xe buýt với tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm, đèn đường bên trái, tường chắn có đèn phía sau và một xe con đỏ đang chạy làn phải, rất giống bối cảnh ảnh 04 (cùng tường, cùng xe đỏ) nhưng góc khác. Mặt đường ướt, có vệt phản chiếu. Người đi bộ (áo nâu, quần nâu) bước trước nửa đuôi xe buýt. Đúng S-01 và có xe khác.
- Nhận xét nhãn: `bus` #1 (vis 0.99) sát. `person` #3 (48×140 px) sát. `car` #14 (181×59 px, vis 0.97) sát, bị cắt ở mép phải ảnh nên nên thêm thuộc tính truncated nếu định dạng hỗ trợ. Không thiếu nhãn.
- Cần cải thiện kịch bản: Bối cảnh trùng ảnh 04: nên giới hạn số frame mỗi điểm spawn (ví dụ tối đa 2 frame/vị trí) và đổi màu/mẫu xe nền.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm, đèn đường cao phía sau; mặt đường có các vũng nước lớn phản sáng rõ nhất lô. Đầu xe buýt sát tường đá ốp lục giác bên phải (giống tường ảnh 02). Người đi bộ đứng ngay trước bánh trước, sát đầu xe. Không có xe khác. Đúng S-01, dấu hiệu đường ướt tốt nhưng vẫn không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus` #1 (vis 0.98) sát. `person` #3 (38×122 px) sát; mask phân biệt được người và bánh xe phía sau. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ mức `precipitation_deposits` của frame này làm chuẩn cho cả lô; thêm frame người vừa bước ra khỏi đầu xe (lộ một nửa) để có ca xuất hiện đột ngột.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đêm, đèn chiếu sân cỏ và băng ghế bên phải; mặt đường ướt có vệt phản sáng đèn. Xe buýt ngang đường, đầu xe chạm mép vỉa hè. Người chính (áo be) đứng ngay trước bánh trước. Có người thứ hai (nữ, áo xanh lá) đứng trên vỉa hè phải, không băng qua. Đây là một trong 2/30 ảnh có hơn một người nhìn thấy. Đúng S-01 và đa dạng hơn.
- Nhận xét nhãn: `bus` #1 (vis 0.98) sát. `person` #3 (48×145 px) và `person` #7 (53×187 px, vis 1.0) đều sát. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Cấu hình 2 người như ảnh này nên thành mặc định; thêm biến thể người #7 bước xuống đường theo sau người chính.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Trời tối xám, mặt đường có mảng ướt bên trái. Xe buýt đặt chéo rõ (đuôi gần camera hơn đầu), tường gạch và mái nhà bên phải. Người đi bộ đi sát đuôi xe, ngay trước bánh sau. Không có xe khác (metadata chỉ 3 đối tượng). Đúng S-01 về bố cục; góc xe buýt khác hẳn mô tả "gần như ngang đường".
- Nhận xét nhãn: `bus` #1 (vis 0.98) sát; `person` #3 (53×148 px) sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giới hạn yaw xe buýt trong ±10° so với vuông góc làn; hoặc giữ góc chéo này như biến thể có chủ đích và ghi yaw vào metadata.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm, đèn đường sáng, mũi tên rẽ trên mặt đường bên phải và hàng rào gỗ; đường ướt bóng có vệt phản chiếu. Xe buýt rất gần (box 726 px, lớn nhất lô). Người đi bộ đi giữa khung, trước nửa đầu xe. Không có xe khác. Đúng S-01, khoảng cách gần.
- Nhận xét nhãn: `bus` #1 (vis 0.99) sát. `person` #3 (52×163 px) sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ảnh này và các ảnh 05, 12 cho thấy khoảng cách xe buýt dao động; cần ghi khoảng cách thực và thêm các frame xa hơn (15–20 m) để model học nhiều tỉ lệ.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu đỏ hai bên, vạch dừng trắng ngang đường, dãy nhà gạch có cửa sổ sáng đèn. Mặt đường có vũng nước bên phải. Xe buýt nằm ngang qua ngã tư, người đi bộ đứng ngay trước giữa thân xe, sát vạch dừng. Không có xe khác. Đúng S-01, bối cảnh ngã tư hợp lý.
- Nhận xét nhãn: `bus` #1 (vis 0.99) sát. `person` #3 (27×126 px) hẹp vì người đứng nghiêng, box vẫn sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe chờ đèn đỏ ở làn bên cạnh ego (một phần nhìn thấy ở mép trái/phải) để đúng tình huống ngã tư thật.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn: dầm bê tông lớn phía trên, cột trụ cầu ngay sau đầu xe buýt bên phải. Mặt đường có ánh ướt. Xe buýt ngang, người đi bộ đứng trước bánh trước. Dưới cầu thì mưa bị che, nên dấu hiệu mưa không hợp lý. Không có xe khác. Lệch một phần S-01 về thời tiết.
- Nhận xét nhãn: Box `bus` #1 (vis 0.99) sát, mask không lấn sang cột trụ. `person` #3 (41×128 px) sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Gắn cờ `covered_area` cho các điểm dưới cầu; nếu muốn ca mưa, dời điểm spawn ra khỏi gầm cầu ít nhất 15 m.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đêm, đường rộng có cầu cạn ở nền; đèn pha của một sedan tối màu bên trái (lộ phần đầu từ sau đuôi xe buýt) chiếu sáng mặt đường ướt. Người đi bộ bước trước đuôi xe buýt. Đèn tín hiệu đỏ ở xa phía phải. Đây là ca tốt cho S-01: xe khác bị xe buýt che một phần, người băng qua, đường ướt có lóa đèn.
- Nhận xét nhãn: `bus` #1 (vis 0.98) và `person` #3 (54×154 px) sát. `car` #4 (129×77 px, vis 0.58) sát phần đầu xe lộ ra, nên **giữ và đánh dấu occluded**. `car` #2 (6×2 px, vis 0.001): **lọc**.
- Cần cải thiện kịch bản: Tạo thêm nhiều frame kiểu này (xe con nhô ra từ sau xe buýt, đèn pha bật) với tỉ lệ lộ 20–80%.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm: tường gạch trắng có đèn huỳnh quang bên phải, mảng tường/cột bê tông lớn chiếm 1/4 trái và che đuôi xe buýt. Đuôi xe buýt khuất sau khối bê tông (`visibility` 0.862); ảnh 2D không cho biết đuôi xe nằm sau hay nằm trong khối này **[cần kiểm tra trong simulator hoặc bằng vị trí actor]**. Mặt đường tối, gần như khô. Người đi bộ (áo nâu) bước trước bánh trước. Không mưa, không có xe khác. Lệch S-01 về thời tiết và bối cảnh.
- Nhận xét nhãn: `bus` #1 vis 0.86 do khối bê tông che phần đuôi; box vẫn kéo đến mép trái phần nhìn thấy (x=230), sát. `person` #3 (44×137 px) sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Loại điểm spawn trong hầm khỏi lô đêm mưa (giống ảnh 08); thêm kiểm tra va chạm với static mesh.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất lô (độ sáng trung bình cao nhất): dưới khung cầu thép/gỗ có đèn vàng, nhà kính và gạch bên phải, ghế đá và bụi cây bên trái. Mặt đường bóng có phản chiếu nhẹ. Đầu xe buýt lấn lên vỉa hè bên phải. Người đi bộ đi giữa khung. Không có xe khác. Không có cảm giác "đêm mưa"; lệch S-01 về ánh sáng.
- Nhận xét nhãn: `bus` #1 (vis 0.98) và `person` #3 (49×153 px) sát. Có một vật tối ở mép phải dưới (x≈930, y≈350–420) trông như cột/chân đèn, không thuộc lớp cần gán. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giảm phơi sáng/đèn khu vực hoặc loại điểm dưới cầu; buộc xe buýt nằm trên làn chạy.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm/hầm có hàng cột, đèn trần. Một cột bê tông lớn nằm giữa camera và xe buýt, che đoạn giữa thân xe. Người đi bộ đứng ngay trước chân cột, gần như hòa vào bóng tối, chỉ thấy được viền khi nhìn kỹ. Mặt đường tối, có vũng phản chiếu nhẹ. Không có xe khác. Đây là ca che khuất + thiếu sáng rất khó, nhưng không phải đêm mưa ngoài trời.
- Nhận xét nhãn: `bus` #1 vis 0.66 (thấp nhất lô), box bao cả hai phần thân hai bên cột: đúng quy ước "box bao phần nhìn thấy" nhưng box chứa cả cột ở giữa. `person` #3 (53×150 px) vis 1.0 về mặt hình học, nhưng độ tương phản cực thấp; vẫn nên **giữ** vì đây là ca model cần học (người tối trong bóng), có thể gắn thêm cờ `low_contrast`. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ như ca khó có chủ đích nhưng tách khỏi nhóm "đêm mưa"; thêm biến thể ngoài trời có cột cầu che tương tự.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Một trong những ảnh tối nhất lô, trời đêm thật sự. Vạch qua đường (zebra) ngay trước xe buýt, mặt đường ướt; vòng xoay có cỏ bên phải. Người đi bộ mặc tối đứng trên vạch qua đường trước bánh trước, tương phản thấp. Sau đầu xe buýt có xe con đỏ đang bật đèn pha. Rất khớp S-01: đêm, đường ướt, xe buýt chắn tầm nhìn, người qua đường, có xe khác bị che một phần.
- Nhận xét nhãn: `bus` #1 (vis 0.99) sát. `person` #3 (33×117 px) sát dù khó nhìn bằng mắt. `car` #6 (57×36 px, vis 0.46) sát phần đầu xe lộ ra: **giữ, occluded**. `car` #2 (3×3 px): **lọc**.
- Cần cải thiện kịch bản: Ảnh mẫu tốt; tăng tỉ lệ frame có vạch qua đường và độ tối như ảnh này trong lần chạy sau.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới khung cầu thép như ảnh 23, đèn vàng, mặt đường ướt bóng. Đầu xe buýt lấn lên vỉa hè cạnh bức tường gạch đỏ bên phải. Người đi bộ bước giữa khung. Rất xa phía trái dưới gầm cầu có một chấm xe. Cảnh khá sáng, ít cảm giác mưa đêm. Bối cảnh lặp với ảnh 23.
- Nhận xét nhãn: `bus` #1 (vis 0.99) và `person` #3 (48×146 px) sát. `car` #4 (9×4 px, vis 1.0) là xe rất xa: **lọc** vì quá nhỏ.
- Cần cải thiện kịch bản: Giới hạn số frame dùng cùng điểm spawn dưới khung cầu; ràng buộc xe buýt trên làn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất lô. Một khối tường/nhà tối chiếm gần nửa trái khung, che đuôi xe buýt; đuôi xe khuất sau khối tường (`visibility` 0.797); ảnh 2D không cho biết đuôi xe nằm sau hay cắm vào tường **[cần kiểm tra trong simulator hoặc bằng vị trí actor]**. Người đi bộ đứng sát đuôi xe trong vùng tối, chỉ thấy lờ mờ khi phóng to. Mặt đường ướt có vũng phản chiếu đèn. Đầu xe sát tường đá có đèn bên phải. Không có xe khác. Ca rất khó, khớp "đêm" và "che khuất", nhưng bố cục bị tường cắt.
- Nhận xét nhãn: `bus` #1 vis 0.80 vì phần đuôi bị khối tường che; box bắt đầu đúng tại mép tường. `person` #3 (29×131 px, vis 1.0) sát nhưng khó thấy bằng mắt; **giữ** làm ca thiếu sáng. Không thiếu nhãn.
- Cần cải thiện kịch bản: Kiểm tra va chạm xe buýt với tòa nhà; thêm đèn đường hoặc đèn pha ego (bật `low_beam`) để vùng người có chút ánh sáng như ngoài đời.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đêm, chung cư có ban công và cửa cuốn bên phải (giống bối cảnh ảnh 12). Mặt đường có ánh ướt nhẹ. Xe buýt ngang gần, người chính đứng trước bánh trước. Có người thứ hai (nam, áo sơ mi kẻ) đứng trên vỉa hè xa bên phải. Không có xe khác nhìn thấy (35 xe bị che). Đúng S-01, là 1 trong 2 ảnh có người thứ hai.
- Nhận xét nhãn: `bus` #1 (vis 0.98) sát. `person` #3 (53×152 px) và `person` #29 (40×92 px, vis 0.999) đều sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Cho người #29 có hành vi băng qua ở frame sau; giảm lặp bối cảnh với ảnh 12.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư, đèn tín hiệu vàng bên trái, cột đèn tín hiệu trắng đứng ngay trước góc đầu xe buýt bên phải. Mặt đường khô hơn các ảnh khác, có vệt đỏ phản chiếu dưới gầm xe buýt. Người đi bộ bước trước gần bánh sau. Không có xe khác. Đúng bố cục S-01, mưa yếu.
- Nhận xét nhãn: `bus` #1 (vis 0.98) phần đầu bị cột che một chút; box sát. `person` #3 (40×131 px) sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `wetness` và `precipitation` ở điểm này; thêm xe chờ đèn để mật độ gần thực tế hơn.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm, đầu xe buýt sát tường đá có đèn tường tròn chói bên phải, đúng bối cảnh tường của ảnh 13. Cột đèn bên trái, nhà mái đỏ và hàng rào ở nền. Mặt đường có ánh ướt. Người đi bộ bước trước bánh trước. Có vệt sáng đỏ dưới gầm phía đuôi xe từ xe bị che. Đúng S-01 phần lõi, bối cảnh lặp.
- Nhận xét nhãn: `bus` #1 (vis 0.98) và `person` #3 (38×117 px) sát. `car` #2 lộ dưới gầm 81×11 px (vis 0.09): **lọc**.
- Cần cải thiện kịch bản: Giảm số frame tại điểm tường đá này (đã gặp ở 13, 15, 30); đa dạng mẫu xe buýt (lô chỉ có một mẫu Fuso Rosa cùng một bộ sơn "CARLA").

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Mưa không thể hiện rõ, chỉ có đường ướt.** Ở độ phân giải đã xem, mình không thấy vệt mưa rơi trong ảnh nào; dấu hiệu "mưa" chỉ là mặt đường bóng/vũng nước (rõ nhất ở 08, 15, 19, 25, 27). Thêm vào đó có 6 ảnh ở hầm hoặc dưới cầu (08, 20, 22, 23, 24, 26), nơi mưa không thể rơi. **[cần bạn phóng to kiểm tra lại vệt mưa]**
  2. **Cảnh thưa và đơn điệu so với yêu cầu mật độ.** Metadata có 533 đối tượng nhưng 457 (86%) có box `null` vì bị che hoàn toàn. Chỉ 6/30 ảnh có `car` dùng được (cạnh ≥ 20 px): 04, 07, 13, 14, 21, 25; chỉ 2/30 ảnh có người thứ hai (16, 28). Không ảnh nào có "xe con phía trước" giữa camera và xe buýt như kịch bản. Cả 30 ảnh dùng cùng một mẫu xe buýt, cùng tư thế gần như vuông góc, và người chính ở các ảnh đủ sáng đều mặc trang phục tông be/nâu.
  3. **Lỗi đặt xe buýt và lặp bối cảnh.** Xe buýt xuyên vật thể hoặc đè lên vùng không phải mặt đường: cây xuyên thân (02), đầu xe trên vỉa hè/cỏ (05, 10, 23, 26), đuôi xe khuất sau tường/cột ở 22 và 27, chưa xác định được có xuyên hay không (**[cần kiểm tra]**); ở 08 và 13 không thấy dấu hiệu xuyên ở góc nhìn này (căn cứ RGB, overlay và visibility). Nhiều bối cảnh lặp: tường đá có đèn tròn (13, 30), tường + xe đỏ (04, 14), tường lục giác (02, 15), khung cầu thép (23, 26), chung cư cửa cuốn (12, 28). Kích thước xe buýt trong khung dao động 492–726 px chiều rộng, nên khoảng cách thực có thể không đều trong 10–12 m (lô không kèm vị trí actor nên chưa xác nhận được).
  - Về nhãn: box và mask từ mô phỏng sát vật ở cả 30 ảnh. Có 8 box cạnh dưới 20 px nên lọc khi train (05 #4, 07 #7, 08 #2, 13 #2, 21 #2, 25 #2, 26 #4, 30 #2), hầu hết là xe lộ dưới gầm xe buýt với visibility < 0.2. Người trong 24, 25, 27 có visibility 1.0 nhưng độ tương phản rất thấp: nên giữ và gắn cờ ca khó.
- Tình huống còn thiếu: trẻ em (không có `walker` trẻ em nào); người xuất hiện từ sau đuôi/đầu xe buýt mà mới lộ một phần (người chính đều đứng trọn trước xe, visibility ≥ 0.999 ở cả 30 ảnh); nhiều người băng cùng lúc; xe máy và người lái xe hai bánh; xe buýt đỗ sát lề (thay vì chắn ngang đường); ban ngày, sương mù, ngược sáng; giao thông đông; xe con dẫn đầu.
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: `precipitation` 70–80, `precipitation_deposits` 60–80, `wetness` 80, `fog_density` 12–30, giữ `sun_altitude_angle` −8° và thêm biến thể −20° (đêm hẳn); loại các điểm spawn trong hầm và dưới cầu (hoặc gắn cờ `covered_area`).
  - Đặt xe buýt: kiểm tra va chạm với static mesh và `lane_type == Driving` cho cả 4 góc; yaw 90° ± 10° (thêm biến thể đỗ song song lề 0° ± 5°); khoảng cách ego 10–12 m, ghi vào metadata mỗi frame; thêm 1–2 mẫu xe buýt/xe khách khác.
  - Người đi bộ: 2–4 người mỗi cảnh, trong đó ≥ 1 trẻ em (blueprint `walker.pedestrian.*` dạng child), đa dạng trang phục (tối màu, áo mưa); trigger người bước ra từ sau đầu xe buýt khi ego cách 15 m và chụp liên tục để có visibility 0.2–1.0.
  - Giao thông: spawn 8–12 xe trong bán kính 50 m quanh ego (thay vì rải đều bản đồ), luôn có một xe con dẫn đầu cách 6–8 m lệch làn; thêm xe máy.
  - Đa dạng: tối đa 2 frame mỗi điểm spawn, ≥ 3 bản đồ (Town03 + Town05 + Town10HD), bật đèn pha ego để người trong vùng tối có ánh sáng tự nhiên.
