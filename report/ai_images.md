# Ảnh sinh bằng AI

- Model / công cụ:
  - **Sinh ảnh:** **Stable Diffusion XL Base 1.0** (`stabilityai/stable-diffusion-xl-base-1.0`, giấy phép **CreativeML OpenRAIL++-M**) kết hợp VAE sửa lỗi FP16 (`madebyollin/sdxl-vae-fp16-fix`), chạy trên **Google Colab (T4 GPU)** với `enable_model_cpu_offload()`, scheduler `DPMSolverMultistepScheduler(use_karras_sigmas=True)`, độ phân giải `1024×576` (tỉ lệ 16:9), `20 steps`, `guidance_scale = 7.0`.
  - **Gán nhãn & kiểm duyệt:** Dùng `YOLO11x` (`ultralytics`) tạo nhãn gợi ý ban đầu (ánh xạ COCO sang 3 lớp `person`, `car`, `bus`; bỏ qua xe máy/xe đạp và box dưới ~20×20 px), sau đó **kiểm duyệt trực quan toàn bộ 24 ảnh**, loại bỏ nhãn sai (tài xế trong kính lái xe buýt, biển hiệu cửa hàng, phản chiếu ánh đèn, xe ba gác/xe máy bị nhận nhầm), bổ sung vật thể bị sót (người đi bộ ban đêm, xe trong sương mù), chỉnh tọa độ sát phần nhìn thấy và gắn cờ `occluded`/`truncated`, rồi xác thực lại bằng `scripts/label_ai.py --resume ai_images/boxes.xml` ra tệp chuẩn CVAT 1.1 `ai_images/boxes.xml`.

- Prompt (ghi các prompt đã dùng):
  - **Negative prompt chung (dùng cho toàn bộ 30 ảnh ứng viên):**
    `cartoon, anime, 3d render, CGI, illustration, painting, drawing, deformed anatomy, extra limbs, distorted face, warped wheels, melting cars, floating vehicle, aerial view, drone shot, bird's eye view, top-down view, side profile from sidewalk, watermark, logo, split screen, collage, lowres, blurry`
  - **Danh sách prompt theo 5 nhóm kịch bản (24 ảnh giữ lại từ 30 ảnh sinh ra):**

| File trong `ai_images/` | Nhóm | Nguồn / Seed | Prompt đã dùng |
|---|---|---|---|
| `g1_01.png` | G1 | `g1_01` (`170101`) | `realistic forward-facing car dashcam photo on a Vietnamese residential street, overcast morning, a white and blue city bus parked at the curb, a school child with backpack stepping out onto the road from behind the parked bus, parked motorbikes, natural documentary traffic footage` |
| `g1_02.png` | G1 | `g1_03` (`170103`) | `realistic forward-facing car dashcam photo in front of a Vietnamese school zone, bright daylight, stationary city bus at the roadside, a child stepping out into the lane from behind the bus, cars in distance` |
| `g1_03.png` | G1 | `g1_04` (`170104`) | `realistic forward-facing car dashcam photo on a two-lane Vietnamese suburban street, late afternoon light, parked passenger bus on the right side, a child crossing from behind the bus, shopfronts along sidewalk` |
| `g1_04.png` | G1 | `g1_05` (`170105`) | `realistic forward-facing car dashcam photo on a Vietnamese urban street, light drizzle and damp road, a city bus parked along the curb, a school child emerging from behind the bus, realistic proportions` |
| `g1_05.png` | G1 | `g1_06` (`170106`) | `realistic forward-facing car dashcam photo on a Vietnamese neighborhood road, cloudy midday, stationary green city bus on the right, a child stepping onto the street behind the bus, one sedan further ahead` |
| `g2_01.png` | G2 | `g2_01` (`170201`) | `realistic forward-facing car dashcam photo on a Hanoi city street at night in heavy rain, visible rain streaks, wet asphalt with bright headlight and streetlamp reflections, a pedestrian in dark jacket crossing the road ahead, cars and a city bus in background` |
| `g2_02.png` | G2 | `g2_02` (`170202`) | `realistic forward-facing car dashcam photo on a Vietnamese city avenue at night, pouring rain, windshield raindrops, wet reflective road surface, a pedestrian holding an umbrella crossing the street in front of headlights, cars nearby` |
| `g2_03.png` | G2 | `g2_03` (`170203`) | `realistic forward-facing car dashcam photo on a Ho Chi Minh City street at night during rain, glowing taillights on wet pavement, pedestrian wearing poncho raincoat crossing the road, city bus and sedans ahead` |
| `g2_04.png` | G2 | `g2_04` (`170204`) | `realistic forward-facing car dashcam photo on a rainy night in Hanoi, dim yellow streetlights, heavy rain, pedestrian stepping across a zebra crosswalk in front of the car, wet reflections and car headlights` |
| `g2_05.png` | G2 | `g2_06` (`170206`) | `realistic forward-facing car dashcam photo on a Hanoi intersection at night, rain falling, wet road glare, pedestrian crossing between cars and a city bus, realistic night dashcam grain` |
| `g3_01.png` | G3 | `g3_01` (`170301`) | `realistic forward-facing car dashcam photo inside a narrow Vietnamese urban alley during daytime, compact cars parked tightly along the side, pedestrians walking along the lane, motorbike riders, narrow tube houses, overhead black power cables` |
| `g3_02.png` | G3 | `g3_02` (`170302`) | `realistic forward-facing car dashcam photo in a narrow Hanoi residential alley, natural overcast daylight, parked sedans on the left, people walking and riding scooters, tiled storefronts, authentic Vietnamese street scene` |
| `g3_03.png` | G3 | `g3_03` (`170303`) | `realistic forward-facing car dashcam photo driving slowly through a narrow Vietnamese neighborhood lane, daytime, parked vans and cars blocking part of the path, pedestrians stepping aside, motorbikes` |
| `g3_04.png` | G3 | `g3_04` (`170304`) | `realistic forward-facing car dashcam photo inside a crowded narrow Vietnamese street alley, midday light, cars parked by the curb, multiple pedestrians and motorbike riders sharing the narrow road, concrete poles` |
| `g3_05.png` | G3 | `g3_05` (`170305`) | `realistic forward-facing car dashcam photo in a narrow Vietnamese urban side street, daytime, parked hatchback cars, local residents walking, motorbike riders approaching, realistic shop signs` |
| `g4_01.png` | G4 | `g4_02` (`170402`) | `realistic forward-facing car dashcam photo on a foggy Vietnamese suburban street, thick grey mist obscuring distant buildings, city bus ahead with headlights on, cars and a roadside pedestrian` |
| `g4_02.png` | G4 | `g4_04` (`170404`) | `realistic forward-facing car dashcam photo on a Vietnamese road facing strong low-angle afternoon sun backlight, intense sun glare and lens flare on windshield, silhouetted pedestrian on roadside, bus and cars ahead` |
| `g4_03.png` | G4 | `g4_05` (`170405`) | `realistic forward-facing car dashcam photo on a Vietnamese street at sunrise with harsh golden backlight glare, long shadows on asphalt, silhouetted pedestrians crossing ahead, bus and cars in bright haze` |
| `g4_04.png` | G4 | `g4_06` (`170406`) | `realistic forward-facing car dashcam photo on a Vietnamese avenue at sunset facing blinding low sun, dramatic backlight flare, cars and a city bus ahead in silhouette, person walking along the curb` |
| `g5_01.png` | G5 | `g5_01` (`170501`) | `realistic forward-facing car dashcam photo on a crowded Vietnamese city boulevard at evening rush hour, city buses, multiple cars, pedestrians near crosswalk, dense stream of motorbike riders, realistic urban traffic` |
| `g5_02.png` | G5 | `g5_02` (`170502`) | `realistic forward-facing car dashcam photo at a busy Hanoi intersection during morning rush hour, two city buses, cars queued in lanes, many motorbike riders and pedestrians waiting on curb` |
| `g5_03.png` | G5 | `g5_03` (`170503`) | `realistic forward-facing car dashcam photo on a congested Ho Chi Minh City main road at rush hour, overcast afternoon, city bus in right lane, sedans, vans, dense scooter riders and pedestrians` |
| `g5_04.png` | G5 | `g5_04` (`170504`) | `realistic forward-facing car dashcam photo on a packed Vietnamese urban street at late afternoon rush hour, warm sunlight, buses, taxis, cars, crowded motorbike riders, pedestrians crossing ahead` |
| `g5_05.png` | G5 | `g5_06` (`170506`) | `realistic forward-facing car dashcam photo on a bustling Vietnamese commercial street during peak traffic hour, city bus stopped, cars, pedestrians walking by shops, heavy motorbike traffic` |

  - *(Các prompt ứng viên đã bị loại khi lọc: `g1_02` seed `170102`, `g2_05` seed `170205`, `g3_06` seed `170306`, `g4_01` seed `170401`, `g4_03` seed `170403`, `g5_05` seed `170505`.)*

- Số ảnh sinh ra: **30** (6 ảnh/nhóm × 5 nhóm) — Số ảnh giữ lại: **24** (`G1: 5`, `G2: 5`, `G3: 5`, `G4: 4`, `G5: 5`) — Số ảnh loại bỏ: **6**
  - **6 ảnh bị loại và lý do:**
    - `g1_02` (ứng viên): sinh đường rợp cây nhưng **thiếu xe buýt** theo yêu cầu kịch bản G1.
    - `g2_05` (ứng viên): xuất hiện **phần taplo và vô lăng biến dạng** chiếm 1/3 dưới khung hình thay vì góc quay qua kính lái.
    - `g3_06` (ứng viên): trong ngõ chỉ có xe máy, **thiếu ô tô đỗ**.
    - `g4_01` (ứng viên): sương mù quá đặc kèm vệt sáng nhòe nên không nhìn rõ bất kỳ phương tiện hay người đi bộ nào (0 box).
    - `g4_03` (ứng viên): đường trống hoàn toàn chìm trong sương mù, không có đối tượng cần nhận diện (0 box).
    - `g5_05` (ứng viên): góc nhìn chụp từ trên cầu vượt cao xuống thay vì góc nhìn từ dashcam ô tô.
  - **Thống kê nhãn đã gán trong `ai_images/boxes.xml`:** Tổng cộng **186 box** trên 24 ảnh, gồm `96 person` (người đi bộ và người lái xe máy), `67 car` và `23 bus`; trong đó có `84` box ở trạng thái `occluded="1"` và `26` box bị cắt mép khung hình (`truncated="true"`).

- Lỗi thường gặp ở ảnh AI:
  1. **Không tuân thủ đủ nhiều điều kiện trong một prompt phức tạp:** Ở nhóm `G1`, SDXL vẽ xe buýt và bối cảnh Việt Nam tốt nhưng thường bỏ sót chi tiết "trẻ em bước ra ngay từ phía sau xe buýt đang đỗ" (như `g1_02` thiếu hẳn xe buýt; `g1_02.png` giữ lại chỉ có xe buýt chạy ngược chiều; `g1_03.png` chỉ có người đứng bên lề phải) hoặc biến xe buýt thành đang chạy giữa đường thay vì đỗ sát lề (`g1_01.png`, `g1_04.png`, `g1_05.png`). Tương tự ở `G2`, nhiều ảnh mưa ban đêm vẽ ô tô và vệt mưa rất thật nhưng người đi bộ bị đẩy lên vỉa hè thay vì băng ngang qua lòng đường (`g2_02.png`, `g2_03.png`, `g2_05.png`).
  2. **Sai góc nhìn hoặc dính nội thất xe:** Một số seed sinh ra góc nhìn từ trên cầu vượt (`g5_05` bị loại) hoặc dính vô lăng/bảng đồng hồ méo mó (`g2_05` bị loại).
  3. **Chữ biển hiệu, biển số xe và chi tiết giải phẫu ở xa bị biến dạng:** Các dòng chữ trên kính LED xe buýt, biển số xe màu đỏ/vàng (`g1_01.png`, `g3_01.png`, `g3_02.png`, `g5_05.png`) và biển chỉ dẫn (`g5_02.png`) bị ghép ký tự giả vô nghĩa; khuôn mặt và chân tay người đi bộ ở xa (`g1_01.png`, `g1_05.png`) hơi nhòe hoặc biến dạng nhẹ.
  4. **Nhiễu thị giác trong thời tiết xấu & lai ghép phương tiện:** Trong mưa lớn hoặc sương mù dày (`g4_01`, `g4_03` bị loại), vật thể dễ bị hòa tan vào ánh đèn nhòe; trong ngõ hẹp (`g3_04.png`), model đôi lúc sinh ra xe ba bánh/tuk-tuk lai giữa xe máy và ô tô con dễ gây nhập nhằng khi phân lớp.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Ảnh AI hơn ảnh CARLA:**
    - **Tính chân thực thị giác & bối cảnh Việt Nam:** Mô phỏng được đúng đặc trưng đường phố Việt Nam mà bộ asset CARLA Town03 không có như ngõ hẹp nhà ống, dây điện chằng chịt, biển hiệu cửa hàng, dòng xe máy đông đúc giờ tan tầm (`G3`, `G5`) và xe buýt kiểu Việt Nam.
    - **Thời tiết và ánh sáng tự nhiên hơn hẳn:** Thể hiện rõ hạt mưa rơi dày, mặt đường phản chiếu ánh đèn đêm đa sắc (`G2`), sương mù chuyển độ sâu thực tế (`g4_01.png`) và hiện tượng chói ống kính ngược sáng mặt trời thấp (`g4_02.png`–`g4_04.png`) — điều mà lô CARLA bị thiếu (mặt đường bóng nhưng không có hạt mưa, ánh sáng bị triệt tiêu trong hầm).
    - **Đa dạng nhân vật và phương tiện:** Người đi bộ có đủ trẻ em, người lớn, áo mưa/ô, người lái xe máy và nhiều mẫu ô tô/xe buýt khác nhau thay vì lặp lại 1 nhân vật `person #3` và 1 mẫu `Mitsubishi Fuso Rosa` như cả 30 ảnh CARLA.
    - **Không mắc lỗi va chạm hình học cứng:** Không bị lỗi xe buýt đâm xuyên cột bê tông hay xuyên thân cây như `ba18d40f.png` và `097fbf54.png` của CARLA.
  - **Ảnh AI kém ảnh CARLA:**
    - **Không có nhãn ground truth tự động:** CARLA xuất sẵn bounding box 2D, instance/semantic mask và tỷ lệ `visibility` chính xác đến từng pixel (`labels_carla/objects.json`), còn ảnh AI bắt buộc phải tốn công chạy pre-label, rà soát và chỉnh sửa từng box thủ công (và vẫn dễ bỏ sót/lệch nhẹ ở vùng tối hoặc đông đúc).
    - **Khó kiểm soát hình học 3D và điều kiện từng đối tượng:** Không thể đặt chính xác khoảng cách 10–12 m hay ép đúng 1 người ló ra với `visibility = 0.5` như kịch bản tham số hóa trong CARLA; không có dữ liệu chuỗi frame liên tiếp theo thời gian, depth hay LiDAR.
    - **Lỗi phi vật lý ngẫu nhiên:** Vẫn xuất hiện chữ viết biến dạng, gương mặt/chi người ở xa méo nhẹ hoặc phương tiện lai tạp cần con người lọc bỏ thủ công trước khi đưa vào tập huấn luyện.
