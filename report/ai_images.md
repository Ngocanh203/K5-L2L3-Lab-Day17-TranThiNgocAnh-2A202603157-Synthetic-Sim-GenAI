# Ảnh sinh bằng AI

## Tóm tắt

- **Model / công cụ:** OpenAI image generation (built-in `imagegen` tool; phiên bản model do công cụ quản lý tại thời điểm sinh).
- **Kích thước:** 20 ảnh, đồng nhất 1672×941 px, góc nhìn camera trên xe, lưu trong `ai_images/`.
- **Số ảnh sinh ra:** 20. **Số ảnh giữ lại:** 20. Không loại ảnh nào vì cả 20 ảnh đều là cảnh đường phố/dashcam có thể dùng để luyện hoặc kiểm thử; những vật không thuộc ba lớp đích (đặc biệt xe máy) không được gán box.

## Prompt đã dùng

Các prompt đều có phần chung: `realistic forward-facing dashcam photograph, Vietnamese road scene, documentary road-safety dataset, wide 16:9, no text, no watermark, no illustration, no logo, natural proportions, avoid distorted limbs and warped wheels`.

- **G1 — `g1_01.png`–`g1_04.png`:** `forward-facing dashcam photograph on a Vietnamese residential street, a parked city bus and a small pedestrian emerging from behind the bus`; thay đổi bên đường, màu bus, mức che khuất và ánh sáng (overcast, late afternoon, after rain).
- **G2 — `g2_01.png`–`g2_04.png`:** `Vietnamese/Hanoi street at night in heavy rain, pedestrian crossing, wet road reflections, city bus and car ahead`; thay đổi ô, áo mưa, vị trí người và khoảng cách bus.
- **G3 — `g3_01.png`–`g3_04.png`:** `narrow Vietnamese alley, parked cars or van, multiple pedestrians, daytime`; thêm các biến thể ngõ hẹp, ánh sáng sáng/mây và số người khác nhau. Prompt nhắc không nhấn mạnh xe máy vì xe máy không thuộc lớp cần gán.
- **G4 — `g4_01.png`–`g4_04.png`:** `Vietnamese road in dense fog or strong backlight, bus and cars ahead, person on roadside`; gồm sương dày, đường núi, sương đô thị và ngược sáng.
- **G5 — `g5_01.png`–`g5_04.png`:** `crowded Vietnamese city street at rush hour, buses, cars, pedestrians`; thay đổi giờ sáng/chiều/tối, bus stop và mật độ người.

## Nhận xét chất lượng và lỗi thường gặp

- Ảnh AI cho bối cảnh Việt Nam đa dạng hơn lô CARLA: ngõ hẹp, cờ/kiến trúc đô thị, bus stop, sương mù, ngược sáng và mưa đêm.
- Lỗi thường gặp là biển số/biển hiệu bị làm mờ hoặc không có chữ đáng tin, hình học xe đôi khi chưa chuẩn tuyệt đối, người ở xa dễ nhỏ hơn ngưỡng 20×20 px, và cảnh đông có người chồng lấn. Vì vậy chỉ gán box cho phần nhìn thấy rõ và không gán xe máy/xe đạp.
- G1 có một số người bị bus che một phần; G2 có mưa và phản chiếu nhưng tương phản thay đổi mạnh; G3 có nhiều người và car dễ chồng lấn; G4 làm rõ ca visibility thấp; G5 có nhiều instance nên phù hợp stress test hơn là mẫu annotation dễ.

## So với CARLA

- **AI hơn:** bù được các tình huống CARLA còn thiếu (ngõ hẹp, tan tầm, sương, ngược sáng, mưa có phản chiếu), bối cảnh Việt Nam tự nhiên hơn và có nhiều bố cục camera khác nhau.
- **AI kém:** không có ground truth mask/depth/instance chuẩn; số lượng người và xe khó kiểm soát, có thể sinh hình học hoặc chi tiết giao thông không nhất quán. CARLA có nhãn chính xác và visibility định lượng, nhưng lô hiện tại lặp bố cục bus ngang, ít thấy mưa và nhiều object bị che hoàn toàn.
- XML trong `ai_images/boxes.xml` chỉ gán ba lớp `person`, `car`, `bus`; box bám phần nhìn thấy, `occluded="1"` cho vật bị che, và `truncated="true"` cho vật chạm biên ảnh.
