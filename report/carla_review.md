# Report review lô ảnh CARLA

Kịch bản tham chiếu: [S-01](../SCENARIO.md) — người đi bộ băng qua phía trước xe buýt, ban đêm có mưa, camera gắn trên xe. Ảnh nhãn là overlay từ `objects.json`; visibility dưới đây là giá trị trong nhãn mô phỏng.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm ngang gần như kín khung, người chính ở giữa và nhìn rõ toàn thân. Cảnh tối đúng hướng S-01 nhưng không thấy hạt mưa; mặt đường chỉ có phản sáng nhẹ.
- Nhận xét nhãn: Box bus (visibility 0,986) và person (1,0) ôm sát vật. Nhiều xe/người nền bị che hoàn toàn nên không có box nhìn thấy; giữ frame vì ca người lộ rõ, không cần thêm nhãn cho phần bị che kín.
- Cần cải thiện kịch bản: Tăng mưa nhìn thấy được và thêm một frame có người mới ló khỏi mép bus để tạo chuyển tiếp che khuất → lộ rõ.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bus dịch sang trái, người băng qua ở sát đầu xe; cây và tường bên đường che một phần bố cục. Ánh sáng đêm phù hợp, nhưng mưa chưa thể hiện rõ.
- Nhận xét nhãn: Box bus (0,938) vẫn đủ chặt, person (1,0) rõ. Các instance xe/người phía sau bus visibility 0, nên không thể đánh giá box; đây là frame che khuất hợp lệ.
- Cần cải thiện kịch bản: Bổ sung mưa nặng hơn và khoảng cách người–bus biến thiên, tránh để bus luôn chiếm cùng một dải cao trong khung.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bus ở trung tâm, người chính hơi lệch trái và đứng trên vạch đường. Cảnh đô thị ban đêm đúng mục tiêu nguy hiểm, song nền khô và sạch hơn kỳ vọng của S-01.
- Nhận xét nhãn: Box bus (0,987) và person (0,999) bám biên mask tốt. Xe nền đều bị che hoàn toàn; không có vật nhìn thấy bị bỏ nhãn trong vùng chính.
- Cần cải thiện kịch bản: Thêm vũng nước, tia mưa trên kính và một xe con lộ một phần để kiểm tra box nhỏ trong điều kiện mưa.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Bus che ngang đường, người chính bước ra phía trái; xe con ở mép phải làm cảnh có thêm giao thông. Ánh sáng đêm và phản xạ đèn đạt một phần, nhưng không có mưa rõ.
- Nhận xét nhãn: Bus 0,926, person 1,0 và car 1,0 đều có box hợp lý. Các xe còn lại không có pixel nhìn thấy; car ở phải đủ lớn để giữ, còn đối tượng ẩn nên loại khỏi annotation 2D.
- Cần cải thiện kịch bản: Đặt xe con ở nhiều khoảng cách hơn và cho một số frame xe bị cắt bởi biên ảnh để kiểm tra `truncated`.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất lớn, sát mép trái; người chính vẫn lộ đầy đủ ở giữa. Có ánh đèn trên mặt đường, nhưng cảnh thiếu dấu hiệu mưa và quá giống các frame bus ngang khác.
- Nhận xét nhãn: Bus 0,987 và person 0,999 tốt. Một car chỉ còn dải 77×5 px, visibility 0,012; box đúng phần thấy nhưng quá mỏng, nên lọc khỏi tập huấn luyện chính và giữ trong log hard-negative nếu cần.
- Cần cải thiện kịch bản: Tăng số frame ở giai đoạn người bị che 50–80%, không chỉ thay đổi vị trí bus; thêm cảnh mưa làm giảm tương phản.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bus chiếm phần lớn bề rộng đường, người chính ở phía phải và có silhouette rõ. Chụp ban đêm đạt, song mặt đường không cho thấy mưa liên tục.
- Nhận xét nhãn: Box bus 0,985 và person 1,0 sát mask, kích thước person 44×138 đủ dùng. Các instance nền bị bus che hoàn toàn, không cần vẽ box giả.
- Cần cải thiện kịch bản: Thêm biến thiên FOV hoặc khoảng cách 8–15 m để bus không lặp cùng kích thước; giữ một số frame này làm mẫu dễ.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Bus ngang đường, người chính ở gần giữa; có xe con lớn ở mép trái và một xe thấp phía dưới bus. Nền tối, đèn đường phản chiếu nhẹ, mưa vẫn không rõ.
- Nhận xét nhãn: Bus/person lần lượt 0,986/1,0; car trái 0,935 đủ giữ. Car 82×18 visibility 0,183 rất thấp, nên đánh dấu khó học hoặc lọc tùy mục tiêu.
- Cần cải thiện kịch bản: Tạo thêm xe con lộ rõ phía trước bus và giảm số xe chỉ còn vài pixel để cân bằng hard-negative với mẫu dễ.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Người chính đứng sát phía trái bus, có vẻ đang bước vào vùng xe chạy; xe xa chỉ ló một dải nhỏ. Cảnh tối đúng, nhưng thiếu hạt mưa hoặc nước bắn.
- Nhận xét nhãn: Bus 0,986 và person 1,0 chính xác. Car 38×9 visibility 0,031 quá nhỏ và hầu như không có tín hiệu; nên lọc khỏi train set, không xem là lỗi thiếu nhãn.
- Cần cải thiện kịch bản: Tăng kích thước/độ sáng của xe phụ ở một số frame, đồng thời cho người lệch vị trí hơn để tránh chỉ học một vùng giữa ảnh.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bus lệch trái, người chính ở bên phải và tương đối tách khỏi thân xe. Bối cảnh đô thị ban đêm phù hợp, nhưng sắc trời và mặt đường vẫn khô.
- Nhận xét nhãn: Box bus 0,988/person 1,0 đều chặt; không có vật hữu hình lớn nào thiếu box trong overlay. Các object sau bus visibility 0 nên không vẽ.
- Cần cải thiện kịch bản: Thêm điều kiện kính chắn gió có giọt nước và cho bus che người theo các mức khác nhau, thay vì chỉ che nền.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Người nằm bên trái thân bus, khoảng trống đường phía trước khá sạch. Khung cảnh tối đúng S-01 nhưng giao thông quá thưa so với mật độ tối đa yêu cầu.
- Nhận xét nhãn: Bus 0,980 và person 1,0; person 45×129 còn đủ lớn. Không có box car nhìn thấy, vì vậy frame chủ yếu học bus–person.
- Cần cải thiện kịch bản: Tăng xác suất có xe con hữu hình ở tiền cảnh/hậu cảnh, không chỉ spawn xe nhưng để chúng bị bus che toàn bộ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Bus ở giữa, người chính ngay dưới cửa sổ thân xe; hình học rõ và dễ quan sát. Ánh sáng chập tối ổn, nhưng không có mưa thể hiện bằng pixel.
- Nhận xét nhãn: Box bus 0,989/person 1,0 ôm sát mask. Person 38×115 hơi nhỏ hơn các frame khác nhưng vẫn trên ngưỡng thực hành; các instance ẩn giữ ở mức không gán.
- Cần cải thiện kịch bản: Bổ sung người thấp visibility và người ló nửa thân, đồng thời giữ vài frame visibility cao như mẫu chuẩn.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus kéo dài gần toàn chiều ngang, người chính lệch trái. Tối và có đèn đường, nhưng nền lặp với nhiều ảnh khác và không cho cảm giác mưa 42.
- Nhận xét nhãn: Bus 0,978/person 1,0; box người 52×146 rõ. Không có xe nhìn thấy để kiểm tra lớp car.
- Cần cải thiện kịch bản: Đa dạng map/đường nhánh và bật precipitation đủ cao để nước đọng, mưa rơi, đèn phản xạ khác nhau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bus giữa khung, người chính sát mép phải; một xe ở đáy và một xe nhỏ bên cạnh làm rõ lớp giao thông phụ. Cảnh đêm đạt một phần, mưa không nhận ra bằng mắt.
- Nhận xét nhãn: Bus 0,989/person 1,0 ổn. Car 80×6 visibility 0,028 và car 23×29 visibility 0,265 đều rất khó; car nhỏ nên lọc, car dải nên chỉ dùng làm mẫu kiểm thử che khuất.
- Cần cải thiện kịch bản: Tạo xe phụ lớn hơn 20×20 px trong nhiều frame và giảm tỷ lệ object chỉ có vài pixel.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bus và người chính ở giữa, xe con lớn xuất hiện ngoài mép phải. Đây là một trong các frame có bối cảnh giao thông đầy đủ hơn; tuy vậy mưa vẫn chỉ suy ra từ ánh sáng.
- Nhận xét nhãn: Bus 0,987, person 1,0, car 0,968; ba box đều đủ diện tích và sát vật. Nên giữ làm mẫu tốt cho ba lớp.
- Cần cải thiện kịch bản: Nhân rộng cấu hình này với xe con ở trái/phải và khoảng cách khác, thêm rain streak để tránh dữ liệu chỉ có đèn đêm.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Bus lệch trái, người chính ở bên phải thân bus, đường phía trước ít vật cản. Ánh sáng ban đêm đúng, nhưng bối cảnh quá sạch và khô.
- Nhận xét nhãn: Bus 0,981/person 0,999; người 38×122 hơi nhỏ nhưng rõ. Không có car hữu hình trong frame để gán.
- Cần cải thiện kịch bản: Thêm xe con gần camera hoặc xa bus với kích thước đủ lớn; thêm frame người bị bus che 30–70%.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người: một người chính phía trước bus và một người phụ lộ bên phải, giúp thể hiện tình huống có người khuất/đi cùng. Đêm rõ, mưa không rõ.
- Nhận xét nhãn: Bus 0,978; hai person lần lượt 0,999 và 1,0, box đều bám mask. Người phụ 53×187 đủ lớn và không nên bị bỏ vì là tình huống ngoài người chính.
- Cần cải thiện kịch bản: Tăng số frame có người phụ bị che sau bus rồi ló ra dần, thay vì chỉ xuất hiện hoàn toàn ở mép phải.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus chiếm từ vùng cao xuống giữa ảnh, người chính lệch trái và tách khỏi thân bus. Cảnh chập tối phù hợp, nhưng nền giao thông hầu như không thấy.
- Nhận xét nhãn: Bus 0,984/person 1,0, box người 53×148 đủ tin cậy. Không có car nhìn thấy; các xe được mô phỏng nhưng bị che kín.
- Cần cải thiện kịch bản: Điều chỉnh spawn/heading để một phần xe chạy tự do luôn xuất hiện ở vùng nhìn thấy trong một tỷ lệ frame.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rộng và hơi lệch trái, người chính đứng gần giữa; ánh sáng tối và nền đô thị nhất quán. Không thấy mưa rơi hoặc nước bắn.
- Nhận xét nhãn: Bus 0,986/person 1,0, box người 52×163 tốt. Các instance còn lại visibility 0; annotation hiện tại không bỏ sót object hữu hình.
- Cần cải thiện kịch bản: Tạo biến thiên hướng đi của người và góc quay camera, không chỉ thay đổi vài pixel vị trí bus.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Bus hơi nghiêng về trái, người chính khá nhỏ ở phía phải. Cảnh đêm đạt nhưng người dễ bị hòa vào thân bus nếu không có đèn tách nền.
- Nhận xét nhãn: Bus 0,988/person 1,0; box 27×126 của person hẹp, nên giữ nhưng đánh dấu mẫu khó/kiểm tra chất lượng, không dùng làm mẫu dễ duy nhất.
- Cần cải thiện kịch bản: Bổ sung đèn viền hoặc vật liệu phản sáng ngẫu nhiên cho người và thêm các kích thước người 40–60 px rộng.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bus nằm ngang, người chính phía phải thân xe và thấy trọn người. Bối cảnh tối đúng ca nguy hiểm, song nền lặp và không có mưa trực quan.
- Nhận xét nhãn: Bus 0,986/person 1,0, box người 41×128 ổn. Không có car nhìn thấy để kiểm tra lớp car.
- Cần cải thiện kịch bản: Thêm frame có xe con phía trước theo đúng mô tả S-01 và cho người đi từ hai hướng khác nhau.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Người chính phía trái bus, xe con bên trái khá rõ; một car chỉ còn vài pixel ở gần đáy. Đây là frame có biến thiên giao thông hữu ích nhưng nền vẫn khô.
- Nhận xét nhãn: Bus 0,985/person 1,0; car trái visibility 0,58 nên giữ. Car 6×2 visibility 0,001 không có giá trị học, nên lọc khỏi tập chính.
- Cần cải thiện kịch bản: Giảm số object cực nhỏ bằng ngưỡng spawn/khoảng cách tối thiểu, đồng thời thêm xe phụ có box từ 20×20 px trở lên.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bus bị nền/tối che một phần, người chính ở bên phải. Cảnh có cảm giác tối nhất trong nhóm nhưng không có chi tiết mưa tương ứng.
- Nhận xét nhãn: Bus visibility 0,862 thấp hơn đa số nhưng box vẫn bao phần nhìn thấy hợp lý; person 1,0. Giữ bus làm mẫu visibility thấp, không bổ sung box cho vật ẩn.
- Cần cải thiện kịch bản: Tạo chuỗi exposure/visibility có chủ đích và thêm mưa làm giảm tương phản, thay vì để tối do bối cảnh đơn thuần.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Bus nằm ngang, người chính ở gần tâm và tương đối rõ. Cảnh đô thị đêm phù hợp nhiệm vụ, nhưng gần như cùng bố cục với nhiều frame trước.
- Nhận xét nhãn: Bus 0,984/person 1,0; box 49×153 đủ lớn và sát. Không có car/person phụ lộ rõ.
- Cần cải thiện kịch bản: Giảm lấy mẫu liên tiếp của cùng pose, tăng khoảng cách thời gian giữa frame và thay đổi lane/độ lệch bus.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bus ở giữa dưới vùng tối/che khuất mạnh, người chính lộ phía trái thân xe. Đây là mẫu khó về tương phản và che khuất, nhưng vẫn không thấy mưa.
- Nhận xét nhãn: Bus visibility 0,66 nên giữ như hard case nếu dùng kèm nhãn chất lượng; person 1,0 và box 53×150 rõ. Không có vật hữu hình bị thiếu box.
- Cần cải thiện kịch bản: Tăng thêm frame bus bị che theo nhiều mức 0,4–0,8 visibility và ghi riêng cờ khó thay vì trộn tất cả vào mẫu thường.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Bus trung tâm, người chính phía phải; có một xe bên phải và một mảnh xe rất nhỏ dưới bus. Cảnh đúng nhóm vật thể nhưng thiếu cảm giác mưa đêm.
- Nhận xét nhãn: Bus 0,987/person 1,0; car 57×36 visibility 0,457 còn dùng được. Car 3×3 visibility 0,002 nên loại khỏi train set.
- Cần cải thiện kịch bản: Kiểm soát ngưỡng khoảng cách với camera để loại bớt object 3×3 và tạo thêm car đủ hình dạng trong vùng sáng.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Bus lớn và người chính rõ; xe con chỉ còn dải 9×4 ở mép trái. Khung cảnh tối đúng nhưng gần như không có mưa hay nước trên mặt đường.
- Nhận xét nhãn: Bus 0,987/person 1,0 tốt. Car visibility 1,0 nhưng diện tích chỉ 36 px², vì vậy nên lọc theo kích thước dù visibility cao.
- Cần cải thiện kịch bản: Dùng kích thước tối thiểu cho actor được đưa vào đánh giá và tăng mật độ xe hữu hình ở khoảng cách trung bình.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Bus lệch phải, người chính ở trái thân xe; phần nền tối và có tường/đường dẫn làm che bus. Đây là frame khó hơn về visibility nhưng không chứng minh được mưa.
- Nhận xét nhãn: Bus visibility 0,797, box người 29×131 với visibility 1,0; người hẹp nhưng còn đủ chiều cao. Nên gắn cờ hard case cho bus.
- Cần cải thiện kịch bản: Bổ sung mưa và thay đổi vật cản nền; không nên để tường/ánh sáng là nguyên nhân duy nhất làm giảm visibility.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Người chính ở phải bus và có người phụ xa hơn ở sát mép phải; đây là frame tốt để kiểm tra nhiều người. Ánh sáng đêm đạt, mưa nhìn thấy không rõ.
- Nhận xét nhãn: Bus 0,980; hai person 1,0/0,999, box lần lượt 53×152 và 40×92 đều hợp lý. Giữ cả người phụ vì lớn hơn ngưỡng tối thiểu.
- Cần cải thiện kịch bản: Tăng số ca người phụ bị che sau bus rồi ló ra dần, và thêm nền có người/xe để kiểm tra nhầm lẫn thay vì chỉ thêm một người ở mép.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Bus lệch phải, người chính ở giữa thân xe, đường phía trước thông. Bố cục đúng S-01 nhưng lặp mạnh với 0043cbf5 và 316d1bd3; không thấy mưa rơi.
- Nhận xét nhãn: Bus 0,982/person 1,0, box người 40×131 sạch. Các car/person nền đều visibility 0; không có box hữu hình đáng kể bị bỏ.
- Cần cải thiện kịch bản: Chọn frame thưa hơn từ sequence, thay đổi vị trí xe buýt và thêm precipitation/road wetness để tăng đa dạng thật.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Bus hơi lệch phải, người chính ở sát thân xe; xe con chỉ lộ một dải thấp phía trái. Cảnh tối và có đèn nhưng không có mưa trực quan.
- Nhận xét nhãn: Bus 0,985/person 1,0 tốt. Car 81×11 visibility 0,094 quá mỏng, nên loại khỏi train set hoặc chỉ giữ làm ca kiểm tra lọc.
- Cần cải thiện kịch bản: Tăng car lộ rõ trong một số frame, hạ tỷ lệ actor bị che hoàn toàn và thêm mưa/giọt kính để đúng mục tiêu S-01.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:** (1) gần như toàn bộ ảnh có cùng hình học bus nằm ngang và người đứng trước thân bus, độ đa dạng pose/góc nhìn thấp; (2) bối cảnh là ban đêm nhưng mưa 42 không biểu hiện rõ qua hạt mưa, nước bắn hoặc vũng phản chiếu; (3) nhiều xe/người được spawn nhưng bị che hoàn toàn, còn các car lộ ra thường quá nhỏ (visibility 0,001–0,265 hoặc chỉ vài pixel).
- **Tình huống còn thiếu:** người chỉ ló đầu/nửa thân sau bus; người băng từ hai hướng; người mặc áo mưa/đi dưới ô; xe con cắt ngang hoặc tiến gần từ hai bên; bus bị che một phần bởi cây/cột; frame ngược sáng, mưa nặng, kính có giọt nước; nhiều người đi bộ và traffic density thực sự nhìn thấy.
- **Đề xuất kịch bản cho lần chạy sau:** giữ Town03/seed 1729 để so sánh nhưng tạo các bucket có kiểm soát: mưa nhẹ/vừa/nặng, exposure 3 mức, bus cách camera 8/12/16 m và lệch trái/giữa/phải; waypoint người đi bộ với visibility mục tiêu 0,2/0,5/0,8/1,0; bắt buộc một tỷ lệ frame có car box lớn hơn 20×20 px; lấy mẫu thưa theo thời gian để tránh 30 ảnh gần trùng. Sau đó chạy QC theo box/mask và lọc các object quá nhỏ trước khi đưa vào train set.
