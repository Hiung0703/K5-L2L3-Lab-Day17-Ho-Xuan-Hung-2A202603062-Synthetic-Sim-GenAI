# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion v1.5, checkpoint `stable-diffusion-v1-5/stable-diffusion-v1-5`, chạy trên Google Colab bằng Diffusers. Chế độ sinh là text-to-image: prompt dạng văn bản được chuyển thành ảnh dashcam giả lập. Colab dùng GPU NVIDIA/CUDA vì pipeline chuyển model sang `cuda`; `torch.float16` được dùng để giảm VRAM.
- Prompt (theo 5 nhóm trong [SCENARIO.md](../SCENARIO.md)):
  - G1: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
  - G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
  - G3: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
  - G4: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
  - G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`
- Số ảnh sinh ra: 25 ảnh, từ 5 prompt và mỗi prompt sinh 5 ảnh. Kích thước lúc sinh là 768×432. Số ảnh đang giữ trong `ai_images/`: 25, gồm 5 ảnh cho mỗi nhóm G1–G5; các ảnh được đóng gói thành `ai_images.zip` trước khi đưa vào workspace. Chưa có ảnh nào được tách sang thư mục loại.
- Phân tích code gán nhãn: `scripts/label_ai.py` quét các ảnh `.png/.jpg/.jpeg/.webp` trong `ai_images/`, đọc kích thước bằng Pillow, rồi tạo gallery `out/label_ai.html`. Taxonomy lấy từ `simkit.labels.ROAD` và chỉ cho phép `person`, `car`, `bus`. Khi dùng `--resume`, parser CVAT kiểm tra XML version 1.1, đúng tên task `Day17-ai-images`, đúng danh sách ảnh/kích thước, box không rỗng và nằm trong biên; các thuộc tính `occluded`, `truncated`, `source` cũng được kiểm tra. Vì vậy `boxes.xml` là nhãn rectangle CVAT, không phải mask pixel.
- Kiểm tra file và nhãn: `boxes.xml` có 25 ảnh tương ứng, kích thước 768×432, không có ảnh thừa/thiếu và chỉ dùng ba lớp hợp lệ. Tổng cộng có 140 box: `person` 52, `car` 82, `bus` 6; có 12 box `occluded` và 8 box `truncated`. G4_04 không có box vì ảnh gần như không có vật thể nhìn thấy; đây là ảnh rỗng nhãn hợp lệ về mặt XML nhưng không nên ưu tiên dùng làm positive training.
- Lỗi thường gặp ở ảnh AI:
  - Một số ảnh không bám đủ prompt: G2 có nhiều ảnh chủ yếu là xe và phản chiếu đường ướt nhưng thiếu người băng qua; G4 có ảnh chỉ có xe rất nhỏ hoặc người/xe không xuất hiện rõ.
  - G1–G5 vẫn có sai khác về kiểu xe, phối cảnh và mức độ giống ảnh dashcam; một số ảnh có cảm giác ảnh minh họa hơn là dữ liệu camera đồng nhất.
  - Có nguy cơ box bị gán theo vật thể dự kiến trong prompt thay vì vật thể thực sự nhìn thấy; cần xem lại thủ công từng box trước khi dùng huấn luyện. Không gán box cho vật thể không nhìn thấy. Đặc biệt, code kiểm tra cấu trúc và biên box nhưng không tự đánh giá box có ôm đúng vật thể trên ảnh hay không.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: Ảnh AI đa dạng hơn về bối cảnh Việt Nam, ngõ hẹp, phố đông, sương mù và phản chiếu mưa; đồng thời bổ sung các tình huống mà lô CARLA thiếu. Ngược lại, ảnh AI không đồng nhất về camera, ánh sáng và hình học; một số vật thể bị biến dạng hoặc thiếu người chính. CARLA có nhãn tự sinh nhất quán hơn về hệ tọa độ và visibility, nhưng bối cảnh lặp và chưa thể hiện mưa đúng yêu cầu.
- Đánh giá trước khi nộp: Giữ đủ 25 ảnh để thể hiện đủ 5 nhóm, nhưng nên tái sinh ít nhất G2 và G4, sau đó gán lại box. Ưu tiên ảnh có người/xe buýt đúng kịch bản; loại ảnh không có object mục tiêu hoặc box không thể xác nhận bằng mắt. Nếu chưa kịp sinh lại, phải ghi rõ G4_04 là ảnh không có nhãn và không dùng làm positive.
