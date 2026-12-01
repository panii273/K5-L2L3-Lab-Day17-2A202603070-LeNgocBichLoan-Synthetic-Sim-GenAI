# Ảnh sinh bằng AI

- Model / công cụ:
  - **Stable Diffusion v1.5** (`stable-diffusion-v1-5/stable-diffusion-v1-5`, fp16) cho text-to-image ở mọi nhóm.
  - **ControlNet scribble** (`lllyasviel/control_v11p_sd15_scribble`, fp16) trên nền SD 1.5 cho 3 ảnh G1. Mình tự vẽ phác thảo bố cục: xe buýt đỗ sát lề phải, trẻ đeo ba lô ló ra ở mép đầu xa của xe.
  - Đã thử và không giữ ảnh nào: `stable-diffusion-v1-5/stable-diffusion-inpainting`.
  - Chạy local trên NVIDIA RTX 3050 Laptop 4 GB; diffusers 0.32.2, torch 2.5.1+cu121, scheduler PNDM. Riêng ControlNet phải bật `enable_model_cpu_offload` (~50 s/ảnh).
  - Tham số chung: 768×432, 30 bước, guidance 7.5, ControlNet conditioning 0.9. Mỗi ảnh có seed cố định.
  - Prompt, negative, seed và tham số của từng ảnh nộp được ghi trong `ai_images/provenance.json`.
  - Giấy phép: CreativeML OpenRAIL-M (xem `data/class_pack/LICENSES/SD15.md`). Ảnh chỉ dùng cho bài học và không mô tả người thật cụ thể.

- Prompt (ghi các prompt đã dùng):

  **Vòng 1 (cả 5 nhóm):** 3 prompt × 3 seed (1729, 2601, 4410) mỗi nhóm.
  - Negative: `cartoon, illustration, painting, anime, 3d render, deformed body, distorted face, extra limbs, melted vehicle, warped wheels, duplicate objects, text, watermark, logo, aerial view, top-down view, car interior, dashboard visible`

  | Nhóm | v0 (prompt gợi ý trong SCENARIO) | v1 | v2 |
  |---|---|---|---|
  | G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | `realistic car dashcam photo, street in Ho Chi Minh City, a city bus parked at the curb, a small child in school uniform running out from behind the bus into the road, afternoon, motorbikes in background` | `front-facing dashcam view, Hanoi neighborhood street, white bus parked on the right side, little girl with backpack stepping into the lane in front of the bus, overcast morning` |
  | G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | `realistic dashcam photo at night in Saigon, heavy rain, raindrops on windshield, person in raincoat crossing the street at a zebra crossing, headlights reflecting on wet asphalt` | `front dashcam view, Hanoi avenue at night, pouring rain, man with umbrella crossing in front of the car, streetlight glare, cars ahead with red tail lights` |
  | G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | `realistic dashcam photo, narrow alley in Hanoi old quarter, daytime, cars and motorbikes parked along both sides, pedestrians walking, tube houses, power lines overhead` | `front-facing car camera, small lane in Ho Chi Minh City, sunny day, a parked car and a white van on the side, people walking, shop fronts` |
  | G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | `realistic dashcam photo, Vietnamese highway in thick morning fog, low visibility, a coach bus ahead, cars with headlights on, motorbike rider on the roadside` | `dashcam photo, Vietnamese city street at sunset, strong backlight, sun glare directly into the camera, pedestrians crossing, cars and a bus ahead` |
  | G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | `realistic dashcam photo, Hanoi street at evening rush hour, dense traffic, many motorbike riders, cars and a city bus, pedestrians on the sidewalk, tail lights` | `front dashcam view, Ho Chi Minh City main road at 5 pm rush hour, crowded with motorbikes, taxis and a public bus, people waiting at a bus stop` |

  **Vòng 2 (chỉ G1, SD 1.5).**
  - Negative: `minivan, van, truck, cropped-out bus, empty road, empty sidewalk, no pedestrian, duplicated child, deformed limbs, warped wheels, cartoon, illustration, aerial view, watermark`
  - Prompt A (seed 3101/3202/3303/3404): `Forward-facing dashcam photograph, a large full-size city bus parked along the right curb, clearly visible rear and long side of the bus, the bus fills the right half of the frame. One school-age child with a backpack is stepping into the road from behind the rear of the parked bus, partially occluded by the bus, one foot on the roadway. Vietnamese residential street, daylight, realistic proportions, wide street-level view through a car windshield.` Vượt 77 token nên CLIP cắt mất phần `Vietnamese residential street…windshield`.
  - Prompt B (seed 3101–3404 và 5001–5008): `Dashcam photo of a large parked city bus filling the right half of the frame, rear and side of the bus visible. A child with a backpack steps out from behind the bus into the road. Daytime residential street in Vietnam, realistic road scene.`
  - Inpaint, có và không có phác thảo (seed 7101/7202/7303, ảnh nền là ảnh B): `a young Vietnamese schoolchild with a backpack stepping out onto the road from behind the parked bus, full body, partially hidden by the bus, realistic street photo`
  - Prompt C, lô r4–r11 (96 seed; danh sách seed trong log): `Dashcam photo, a little schoolchild with a backpack running into the road from behind a big parked bus on the right side, the child is close to the camera, Vietnamese residential street, daytime, realistic.`

  **Vòng 3 (G1 có kiểm soát bố cục, ControlNet scribble).**
  - Prompt (31 token CLIP, gồm token đầu/cuối): `dashcam photo, a small child with a backpack stepping out from behind a parked city bus into the road, Vietnamese residential street, daytime, realistic`
  - Negative: `cartoon, illustration, drawing, sketch, deformed limbs, extra limbs, distorted face, adult, duplicated child, van, truck, watermark, text, aerial view`
  - Phác thảo `a`: nhìn thấy đuôi và hông trái xe. Phác thảo `b`: nhìn thấy hông trái dài.
  - Seed: t1 30101/30202/30303/30404 cho cả `a` và `b`; t2 31101/31202/31303/31404 chỉ với `a`.

  **Vòng 3 (G2, G4 bổ sung, SD 1.5).** Seed 40101/40202/40303/40404 cho mỗi prompt; mọi prompt dưới 40 token.
  - Negative: như vòng 1, bỏ `anime, logo, dashboard visible`, thêm `empty street`.
  - G2a: `dashcam photo at night, heavy rain, a pedestrian with an umbrella crossing the street in front of the car, wet asphalt reflecting headlights, Hanoi street, motorbikes, realistic`
  - G2b: `view through a rainy car windshield at night, people in raincoats crossing a zebra crossing, Vietnamese city street, street lights, wet road, realistic photo`
  - G4a: `dashcam photo, dense morning fog on a Vietnamese city street, a bus and cars ahead with headlights on, motorbike riders and a pedestrian visible in the fog, realistic`
  - G4b: `dashcam photo, Vietnamese street at sunset, strong backlight and sun glare, silhouettes of pedestrians crossing and motorbike riders, cars ahead, realistic`

- Số ảnh sinh ra: **209**            Số ảnh giữ lại: **24** (G1 4, G2 5, G3 5, G4 5, G5 5)

  | Nhóm · lượt | Sinh | Giữ | Loại | Lý do loại chính |
  |---|---:|---:|---:|---|
  | G1 · vòng 1 | 9 | 0 | 9 | Cả 9 ảnh không có xe buýt |
  | G1 · prompt A | 4 | 0 | 4 | Có xe buýt nhưng không có trẻ; cảnh kiểu Âu/Mỹ do prompt bị cắt |
  | G1 · prompt B | 12 | 0 | 12 | Có xe buýt đỗ, không có trẻ |
  | G1 · inpaint (thường + phác thảo) | 24 | 0 | 24 | Không vẽ ra được trẻ trong vùng mask; 1 người bị dính chập thân |
  | G1 · prompt C (r4–r11) | 96 | 1 | 95 | Chỉ có xe buýt hoặc chỉ có trẻ; xe van/tải thay xe buýt; trẻ ở xa xe; đầu/chân biến dạng; trẻ chỉ đi cạnh hoặc vòng qua đầu xe mà không thể hiện tình huống ló ra từ sau xe (4 ảnh dự phòng cũ bị loại theo lý do này khi rà lại). Ảnh `r8_C_s15893` (từng giữ làm `g1_02`) bị loại ở lượt chốt: xe buýt ở giữa làn, trẻ đi dọc hông xe, bố cục chưa thể hiện tình huống ló ra từ sau xe buýt |
  | G1 · ControlNet t1 | 8 | 2 | 6 | Trẻ ở tiền cảnh đi xe máy, không cạnh xe buýt (a_s30101, b_s30101 — ảnh b không có xe buýt); trẻ ở xa trên vỉa hè (a_s30202); người lớn đứng sát lề (b_s30303); người đi xe đạp (b_s30202, b_s30404) |
  | G1 · ControlNet t2 | 4 | 1 | 3 | Xe buýt thành khối hộp/ki-ốt, có người đi xe máy hoặc xe đạp (s31101, s31303); người quá nhỏ ở xa (s31404) |
  | G2 · vòng 1 | 9 | 2 | 7 | Không có người băng qua; máy đặt sát mặt đường |
  | G2 · bổ sung | 8 | 3 | 5 | Người lái xe hai bánh thay người đi bộ; không có người; bóng người không rõ đang băng qua |
  | G3 · vòng 1 | 9 | 5 | 4 | Phố rộng thay ngõ hẹp; gần như không có người |
  | G4 · vòng 1 | 9 | 2 | 7 | Ảnh sương mù là đường trống, không có xe/người như prompt |
  | G4 · bổ sung | 8 | 3 | 5 | 1 ảnh sương mù chỉ có quầng đèn (loại). 4 ảnh ngược sáng đạt nhưng không lấy, để nhóm có cả sương mù và ngược sáng |
  | G5 · vòng 1 | 9 | 5 | 4 | 3 ảnh nhìn từ trên cao; 1 ảnh đêm chỉ có vệt đèn |
  | **Tổng** | **209** | **24** | **185** | |

  Ảnh đã chọn (`ai_images/`):
  - **G1:**
    - `g1_01`: xe buýt đỏ trắng đỗ sát lề phải; trẻ ở góc đuôi bên trái vừa bước ra lòng đường.
    - `g1_03`, `g1_04`, `g1_05` (ControlNet): trẻ bước ra lòng đường từ mép đầu xa của xe buýt đỗ.
  - **G2:**
    - `g2_01`: người cầm ô lội qua phố ngập.
    - `g2_02`: người băng qua đường ướt dưới đèn tín hiệu.
    - `g2_03`: người cầm ô tím băng qua phố mưa.
    - `g2_04`: người cầm ô hồng đi ngang trước dòng ô tô.
    - `g2_05`: nhóm người mặc áo mưa qua vạch sang đường.
  - **G3:** `g3_01`–`g3_04` là ngõ hẹp có người và xe máy đỗ; `g3_05` là phố có hàng ô tô đỗ và người đi bộ, phố này không hẹp.
  - **G4:**
    - `g4_01`, `g4_02`: ngược sáng hoàng hôn.
    - `g4_03`, `g4_04`, `g4_05`: sương mù dày, có người lái xe máy hoặc ô tô bật đèn.
  - **G5:** `g5_01`–`g5_05`: phố đông xe máy giờ tan tầm, ngang tầm mắt.

- Lỗi thường gặp ở ảnh AI:
  - **Không ghép được hai đối tượng chính trong cùng cảnh nếu chỉ dùng prompt.** SD 1.5 vẽ được trẻ em hoặc xe buýt, hiếm khi cả hai. Prompt C cho tỉ lệ đạt chỉ 1/96. Khi dùng ControlNet scribble để cố định bố cục, tỉ lệ đạt lên 3/12; với phác thảo `a` là 3/8.
  - **Bỏ qua đối tượng trong prompt.** Ảnh sương mù vòng 1 cho ra đường trống; G2 thiếu người qua đường; G5 không có xe buýt.
  - **Sai góc nhìn**: nhìn từ trên cao (G5) hoặc máy đặt sát mặt đường (G2).
  - **Người biến dạng nhẹ**: mặt nhoè hoặc trống, tay dính vào túi, vật lạ trên tay (`g1_01`, `g1_04`); bánh xe buýt méo (`g1_05`). Chữ giả trên biển hiệu và thân xe.
  - **Người nhỏ, dày đặc trong cảnh đông (G5)**: nhiều người dưới hoặc sát ngưỡng 20 px, khó gán đủ box.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - **Hơn:**
    - Bối cảnh Việt Nam/Đông Nam Á: nhà ống, dây điện, hàng quán, người đi xe máy.
    - Mật độ người và xe máy cao (G3, G5). Lô CARLA chỉ 2/30 ảnh có người thứ hai và không có xe máy.
    - Mưa đêm có vệt mưa và phản chiếu đèn rõ (G2); trong lô CARLA mình không thấy vệt mưa rơi.
    - Có thêm ban ngày, sương mù, ngược sáng, và trẻ em — những tình huống lô CARLA không có.
  - **Kém:**
    - Không kiểm soát được bố cục và vị trí vật nếu không có ControlNet. CARLA đặt actor chính xác và có thể chạy lại cùng cảnh với tham số khác.
    - Không có nhãn đi kèm. CARLA có sẵn box, mask và visibility chính xác; ảnh AI phải gán và rà tay.
    - Hình học sai (người, bánh xe, chữ) và kiểu xe buýt lạ. Không đo được khoảng cách hay góc camera.

## Gán nhãn `ai_images/boxes.xml`

- Định dạng: CVAT for images 1.1, task `Day17-ai-images`, 24 ảnh, **174 box** (`person` 149, `car` 19, `bus` 6); 25 box đánh dấu `occluded`.
- Kiểm tra: `python scripts/label_ai.py --resume ai_images/boxes.xml` chạy trên PowerShell, trả mã 0 và nạp lại đủ 24 ảnh (đặt `$env:PYTHONIOENCODING = 'utf-8'` trước khi chạy). Đã kiểm tra thêm bằng script: tên ảnh trong `ai_images/`, XML và `provenance.json` khớp nhau; kích thước ảnh khớp; 174 box nằm trong biên, lớp hợp lệ. Khi bỏ `g1_02`, XML mất đúng 4 box của ảnh này (`person` 1, `car` 2, `bus` 1, trong đó 1 box `occluded`), box của 24 ảnh còn lại giữ nguyên.
- Cách làm:
  1. Tạo nhãn nháp bằng Faster R-CNN COCO (torchvision). Ánh xạ person → `person`, car/truck → `car`, bus → `bus`; bỏ xe máy, xe đạp và box dưới khoảng 20×20 px.
  2. Rà overlay từng ảnh để bỏ box thừa: người ngồi trong xe buýt nhìn qua kính, box trùng, mảng đường hoặc biển hiệu bị nhận nhầm. Sửa lớp (`g2_04`: xe con bị nhận là `bus`; `g5_04`: thêm `bus` cho xe buýt ở nền), gộp box tách đôi (`g5_03`), thêm box bị sót (`g1_01`: người đứng sát hông xe buýt; `g2_03`: bóng người tối).
  3. `occluded` đặt khi ≥ 25% box bị một box gần camera hơn che, cộng thêm các trường hợp đặt tay. `truncated` đặt khi box chạm mép ảnh.
  4. Thuộc tính `source` là `auto` nếu giữ nguyên box nháp, `fixed` nếu đã sửa hoặc thêm.
  5. Lượt bổ sung G5: rà `g5_01`–`g5_05` ở độ phân giải gốc (phóng 4–10×), đối chiếu 8 box của một bản XML tham khảo. Chỉ nhận box khi phân biệt được một người riêng và phần nhìn thấy đạt khoảng 20×20 px trở lên.
     - Thêm 4 box `person` (`source` = `fixed`): `g5_02` +2 (người lái xe áo trắng trên xe ga xanh; người lái xe áo đỏ ở xa), `g5_04` +1 (người lái xe áo đỏ đeo ba lô), `g5_05` +1 (người lái xe áo đỏ, `occluded` vì thùng hàng vàng che lưng).
     - Không nhận 4 box tham khảo ở `g5_01`: phóng 6× chỉ thấy thùng hàng trắng chồng trên xe máy, không thấy đầu, vai hay tay của người; detector xếp 2 trong 4 vùng này là `car`.
     - `g5_03` không thêm: các hình chưa có box đều dưới khoảng 20 px theo một chiều (12×16, 15×30 px), là xe đỗ không người, hoặc chỉ là lát cắt ở mép ảnh.
     - Không thêm ở `g3_01`: vỉa hè phải chỉ có xe máy phủ bạt xanh, phía trên có một mảng giống mặt người khoảng 10×15 px, không thấy thân.
- XML được ghi bằng `simkit.cvat.write_xml`, cùng cấu trúc với nút **Tải XML** của trình gán nhãn, chứ không qua nút bấm.

## Ghi công và giấy phép

- Ảnh CARLA trong review: CARLA Simulator contributors / Computer Vision Center (CVC), CARLA 0.9.16, asset theo CC BY. Xem `data/class_pack/ATTRIBUTION.csv` và `data/class_pack/LICENSES/CARLA.txt`.
- Ảnh AI trong `ai_images/`: sinh bằng Stable Diffusion v1.5 (kèm ControlNet scribble v1.1 cho `g1_03`–`g1_05`) theo CreativeML OpenRAIL-M. Prompt và seed nằm trong `ai_images/provenance.json`.

## Còn chờ duyệt

1. G5 đông người: giữa đám đông của `g5_01` vẫn còn nhiều cụm "xe máy + thùng hàng trắng" có thể là người lái bị che. Mô hình vẽ không rõ hình người nên chưa gán. Hai hình nữa cũng chưa gán: ở `g5_04`, một người áo đỏ chỉ thấy đầu và vai (khoảng 16×20 px, x 286–312, y 230–290); ở `g5_05`, một hình áo trắng mũ đỏ tư thế không hợp lý (x 285–310, y 282–312). Nếu muốn gán thêm, mở `out/label_ai.html` bằng `--resume` rồi bấm **Tải XML**.
2. Đã bỏ `g1_02` khỏi bộ ảnh, XML và provenance (xe buýt ở giữa làn, trẻ đi dọc hông xe, bố cục chưa thể hiện tình huống ló ra từ sau xe buýt). G1 còn 4 ảnh và giữ tên `g1_01`, `g1_03`, `g1_04`, `g1_05`. `g1_05` đạt: xe buýt đỗ sát lề phải, trẻ bước ra lòng đường từ hông xe; bánh xe buýt méo nhẹ nhưng không ảnh hưởng đến box.
