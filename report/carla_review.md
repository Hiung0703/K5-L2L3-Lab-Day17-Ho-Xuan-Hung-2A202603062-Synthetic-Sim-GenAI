# Report review lô ảnh CARLA

Kịch bản đối chiếu: [SCENARIO.md](../SCENARIO.md), S-01 — người băng qua đường trước xe buýt, đêm mưa. Bộ ảnh có độ phân giải 960×540; nhãn dùng mask semantic/instance và box trong [objects.json](../labels_carla/objects.json). visibility là tỷ lệ phần vật thể còn nhìn thấy.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bus chắn gần toàn bộ đường; person ở giữa ảnh, lộ toàn thân. Cảnh đêm đủ sáng nhưng không thấy hạt mưa.
- Nhận xét nhãn: Bus 0,986 và person 1,0 (42×128) bám sát. Các object phía sau bị che hoàn toàn nên null hợp lý.
- Cần cải thiện kịch bản: Giữ làm positive rõ; thêm mưa và frame person mới ló ra sau mép bus.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bus rất lớn, person sát bánh phải; cây che một phần bus, nền là phố hẹp có tường đá, không thấy mưa.
- Nhận xét nhãn: Bus 0,938, person 48×145; box/mask đúng. Object sau bus bị che hoàn toàn.
- Cần cải thiện kịch bản: Giữ ca cây che; thêm mưa 42–50 và góc rộng hơn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bus ở khoảng cách trung bình, person trung tâm đang băng qua; ánh sáng đêm ổn nhưng cảnh khô và ít giao thông.
- Nhận xét nhãn: Bus 0,99, person 40×120; nhãn sát, không có box nhỏ bất thường.
- Cần cải thiện kịch bản: Thêm car nhìn thấy ở xa và phản xạ nước/mưa.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Person bên trái bus, car rõ ở mép phải; có đủ bối cảnh nhà/cây nhưng không có mưa.
- Nhận xét nhãn: Bus 0,93, person 44×123, car 129×39 đều hợp lý; đủ ba lớp.
- Cần cải thiện kịch bản: Giữ làm mẫu đủ lớp; thêm biến thể car tiến gần nhưng không che person.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất sát camera, person rõ; car chỉ còn một dải rất mỏng ở xa.
- Nhận xét nhãn: Person 46×156 và bus 0,99 tốt; car 77×5, visibility 0,01 quá nhỏ nên lọc.
- Cần cải thiện kịch bản: Lùi bus về khoảng 10–12 m, cho car đủ kích thước và bật mưa.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bus giữa đường, person bên phải lộ toàn thân; bố cục rõ nhưng giống nhiều ảnh khác và chưa có mưa.
- Nhận xét nhãn: Bus 0,98, person 44×138; nhãn tốt, object ẩn được bỏ box.
- Cần cải thiện kịch bản: Đổi vị trí/hướng person, thêm occlusion 30–70%.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Person trước bus; car lớn ở mép trái và car nhỏ gần giữa tạo thêm giao thông, nhưng không có mưa.
- Nhận xét nhãn: Car trái 0,94, 207×71 tốt; car giữa 0,18, 82×18 nên giữ riêng làm mẫu khó. Bus/person rõ.
- Cần cải thiện kịch bản: Tăng kích thước car giữa, thêm vệt nước và màn mưa.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Person bên trái bus; vùng tối và vật nhỏ gần đáy làm ảnh khó hơn, nhưng vẫn không thấy mưa.
- Nhận xét nhãn: Bus 0,99 và person 49×138 tốt; car 38×9, visibility 0,03 quá nhỏ nên lọc.
- Cần cải thiện kịch bản: Tăng fill light, giữ car ở kích thước học được và thêm mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bus chắn ngang, person bên phải tách nền khá rõ; có tường/cây nhưng cảnh khô.
- Nhận xét nhãn: Bus 0,99, person 43×133; box/mask gọn, không thiếu nhãn.
- Cần cải thiện kịch bản: Cho person sát mép bus hơn và thêm weather mưa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Person nửa trái, bus trung tâm; ánh sáng đều, ít nhiễu, nhưng chưa giống đêm mưa.
- Nhận xét nhãn: Person 45×129 và bus 0,98 sát vật; không có car đủ lớn để đánh giá.
- Cần cải thiện kịch bản: Thêm car ở xa tối thiểu khoảng 20×20 px và mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Person nhỏ hơn ở trung tâm phải, bus giữa ảnh; bố cục lặp và không có mưa.
- Nhận xét nhãn: Person 38×115, bus 0,99; nhãn ổn.
- Cần cải thiện kịch bản: Đổi camera/bus, hướng đi và thêm frame bị che.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus lớn sát mép trái, person lộ toàn thân; tương phản tốt nhưng không có mưa.
- Nhận xét nhãn: Bus 0,98, person 52×146; nhãn đúng, object ẩn null hợp lý.
- Cần cải thiện kịch bản: Lệch bus sang phải, thêm car xa và mưa nhẹ/vừa.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Person trung tâm phải; car ở trái và car rất dẹt gần đáy, bus vẫn là vật cản.
- Nhận xét nhãn: Car 23×29, visibility 0,26 dùng được; car 80×6, 0,03 nên lọc. Person 36×113, bus 0,99 tốt.
- Cần cải thiện kịch bản: Giữ car nhỏ như hard case, tái sinh car dẹt và thêm mưa.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Person giữa ảnh, car lớn ở mép phải; đủ ba lớp rõ, nhưng không có mưa.
- Nhận xét nhãn: Bus 0,99, person 48×140, car 181×59; box/mask đều tốt.
- Cần cải thiện kịch bản: Giữ làm mẫu chuẩn; cho car/person bị bus che một phần.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Person sát mép phải bus, vùng có nguy cơ bị che; đèn tách người khỏi nền nhưng không có mưa.
- Nhận xét nhãn: Person 38×122, bus 0,98; nhãn rõ.
- Cần cải thiện kịch bản: Sinh chuỗi trước–trong–sau khi person bị che, không chỉ frame rời.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai person: một trước bus, một trên vỉa hè; cây/thùng rác làm nền tự nhiên hơn, nhưng không có mưa.
- Nhận xét nhãn: Hai person 48×145 và 53×187, visibility 1,0; bus 0,98; ảnh tốt cho nhiều người.
- Cần cải thiện kịch bản: Giữ distractor, thêm person ló sau bus và mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus gần camera, person bên trái lộ rõ; nền có nhà/cây nhưng ít phương tiện và khô.
- Nhận xét nhãn: Bus 0,98, person 53×148; box/mask sát.
- Cần cải thiện kịch bản: Lùi bus, thêm car đủ lớn, thay nền và bật mưa.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rất rộng, person bên phải lộ toàn thân; dễ đọc nhưng thiếu mưa.
- Nhận xét nhãn: Person 52×163, bus 0,99; object sau bus null đúng.
- Cần cải thiện kịch bản: Cho khoảng trống hai bên, thêm car và phản chiếu mưa.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Person hẹp ở trung tâm phải, bus chiếm phần lớn; person vẫn thấy đủ nhưng ít đa dạng.
- Nhận xét nhãn: Person 27×126 hơi hẹp nhưng hợp silhouette; bus 0,99.
- Cần cải thiện kịch bản: Đổi tư thế/hướng đi và tạo mức che khuất khác nhau.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Person bên phải bus, đèn đường là nguồn sáng chính; không thấy car/mưa rõ.
- Nhận xét nhãn: Person 41×128, bus gần 1,0; nhãn tốt.
- Cần cải thiện kịch bản: Thêm car hậu cảnh, đèn pha và wetness.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Person bên trái, car lớn ở mép trái và một car vài pixel gần đáy; bus chắn ngang, cảnh khô.
- Nhận xét nhãn: Car lớn 0,58, 49×77 dùng được; car 6×2, visibility 0 nên loại. Person 54×154, bus 0,98 tốt.
- Cần cải thiện kịch bản: Giữ car lớn, loại nhiễu 6×2 và thêm mưa.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bus trong không gian tối/hẹp, person sát phải; tương phản giảm và không có mưa.
- Nhận xét nhãn: Bus 0,86 là ca bị che có ích; person 44×137, 1,0. Box đúng phần thấy.
- Cần cải thiện kịch bản: Giữ hard case, thêm mức visibility 0,6–0,9 và đèn xe/mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bus lớn, person gần bánh phải; bố cục rõ nhưng cảnh khô và ít vật phụ.
- Nhận xét nhãn: Bus 0,98, person 49×153; nhãn sát.
- Cần cải thiện kịch bản: Sinh chuỗi person đi từ sau bus ra trước, thêm nước bắn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Person bên trái; cột lớn che bus trong không gian tối, là ca occlusion có ý nghĩa nhưng không có mưa.
- Nhận xét nhãn: Bus 0,66 phản ánh đúng phần bị cột che; person 53×150, 1,0; không nên mở rộng box bus vào vùng khuất.
- Cần cải thiện kịch bản: Tạo thêm mức che 20/40/60/80% và nhánh mưa ngoài trời.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Person nhỏ giữa phải, car ở mép phải và một car 3×3 gần đáy; bus trung tâm, cảnh khô.
- Nhận xét nhãn: Car 57×36, visibility 0,46 dùng được; car 3×3, 0,002 phải lọc. Person 33×117, bus 0,99.
- Cần cải thiện kịch bản: Giữ car mép phải, bỏ 3×3, cho person gần hơn và thêm mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Person rõ trước bus; car chỉ 9×4 ở mép trái, các person khác bị bus che.
- Nhận xét nhãn: Person 48×146, bus 0,99 tốt; car 9×4 quá nhỏ nên loại khỏi tập chính; null cho person khuất đúng.
- Cần cải thiện kịch bản: Tăng car, cho person phụ lộ một phần và bật mưa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Bus lệch phải, person nhỏ bên trái; vật che làm bus visibility thấp, là góc khó hơn nhóm còn lại.
- Nhận xét nhãn: Bus 0,80, box 492×243 đúng phần thấy; person 29×131 hơi hẹp nhưng đủ cao.
- Cần cải thiện kịch bản: Giữ hard case, thêm frame chuyển tiếp và tăng scale person.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có hai person: một sát mép phải bus, một ở mép đường; bus chắn gần trọn mặt đường, cảnh đô thị rõ nhưng khô.
- Nhận xét nhãn: Hai person 53×152 và 40×92, visibility 1,0; bus 0,98; nhãn tốt.
- Cần cải thiện kịch bản: Giữ person phụ làm distractor, thêm mưa và occlusion.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Person trung tâm-trái trước bus; bus lớn, bố cục dễ đọc nhưng lặp và chưa đạt mưa.
- Nhận xét nhãn: Person 40×131, bus 0,98; object sau bus null hợp lý.
- Cần cải thiện kịch bản: Cân bằng bằng frame person bị che 30–70%, thêm car và mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Person bên phải bus; car gần đáy chỉ là dải thấp, ánh sáng rõ nhưng không có hạt mưa.
- Nhận xét nhãn: Person 38×117, bus 0,98 tốt; car 81×11, visibility 0,09 quá dẹt nên lọc hoặc tách hard case.
- Cần cải thiện kịch bản: Tái sinh car với chiều cao đủ lớn, bật mưa và thêm frame person ló ra.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Yêu cầu rain 42 nhưng 30 ảnh hầu như chỉ có cảnh đêm và phản sáng; không thấy hạt mưa, vệt mưa hoặc nước bắn rõ.
  2. Bố cục lặp: bus nằm ngang chiếm phần lớn ảnh, một person lộ toàn thân ở phía trước; ít frame chuyển tiếp khi person bị che.
  3. Nhiều object được sinh nhưng bị che hoàn toàn hoặc chỉ vài pixel (3×3, 6×2, 9×4, cao 5–11 px), không đủ chất lượng cho nhận diện.

- Tình huống còn thiếu: Person chỉ ló đầu/vai hoặc bị che 20–80%; trẻ em và người có vóc dáng/tư thế khác nhau; người đi từ hai hướng; car ở nhiều khoảng cách; mưa nặng, nước bắn, đèn pha gây lóa, phản chiếu mạnh; cảnh đông người và nhiều xe nhưng vẫn giữ được person chính.

- Đề xuất kịch bản cho lần chạy sau: Giữ CARLA 0.9.16/Town03/seed 1729 để so sánh, nhưng kiểm tra lại weather và ghi thông số đã áp dụng. Sinh chuỗi frame sau bus → ló một phần → lộ nửa người → băng qua, chia đều visibility của person/bus. Dùng bus cách 10–12 m, 3–8 car và 2–6 person visible trong frame được chọn; lọc object nhỏ hơn khoảng 20×20 px. Tạo nhánh mưa vừa, mưa to + đèn pha, đường hẹp có vật che và đường mở; chọn 30 frame đa dạng thay vì các frame gần cùng bố cục.


