# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion 1.5 / Diffusers trên Google Colab (T4); 
- Prompt (ghi các prompt đã dùng): 
    * Dashcam photo, Vietnamese residential street in Hanoi, a school-age child stepping out from behind a parked city bus, partly occluded, realistic street scene, natural proportions
    * Night dashcam photograph on a Hanoi road, two pedestrians crossing in heavy rain, bus and a car ahead, windshield wiper at frame edge, reflective wet pavement
    * Dashcam photo looking down a narrow Hanoi alley in daylight, pedestrians walking beside parked cars, realistic Vietnamese neighborhood details, natural perspective
    * Dashcam photo on a Vietnamese road in dense morning fog, bus and cars ahead, pedestrian at roadside, low visibility and soft headlights, realistic proportions
    * Dashcam photo of a crowded Hanoi street at rush hour, buses, cars and pedestrians sharing the road, realistic Vietnamese traffic, natural proportions
- Số ảnh sinh ra: 30           Số ảnh giữ lại: 30
- Lỗi thường gặp ở ảnh AI: cảnh vật trong ảnh méo mó đến mức không nhìn ra vật; nhiều ảnh không đáp ứng kịch bản cụ thể mà mình cần
- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  + Điểm mạnh của ảnh AI so với ảnh CARLA:
    * Đa dạng cảnh vật, sự vật trong ảnh hơn, có thể gần với thực tế hơn
  + Điểm yếu của ảnh AI so với ảnh CARLA:
    * cảnh vật trong ảnh méo mó đến mức không nhìn ra vật (với mô hình đơn giản nhưng kém chất lượng) 
    * nhiều ảnh không đáp ứng kịch bản cụ thể mà mình cần
  

## Prompt set đề xuất (chưa chạy)

Dùng mỗi prompt một lần để tạo 25 ảnh ban đầu (5 ảnh/nhóm). Lọc ảnh lỗi nhưng giữ ít nhất 4 ảnh mỗi nhóm; nếu thiếu, sinh bù trong nhóm đó. Lưu prompt và thông tin model thực tế để cập nhật report sau.

### G1 · Trẻ em xuất hiện từ sau xe buýt

1. `Dashcam photo, Vietnamese residential street in Hanoi, a school-age child stepping out from behind a parked city bus, partly occluded, realistic street scene, natural proportions, no text, no watermark`
2. `Front windshield dashcam view on a quiet Vietnamese neighborhood road, child with a backpack emerging beside the rear of a stopped bus, daytime, realistic traffic perspective, no text, no watermark`
3. `Dashcam photo, small Vietnamese town street, a child cautiously crossing from behind a roadside bus, bus blocks part of the child, overcast daylight, realistic proportions, no text, no watermark`
4. `Driver eye-level dashcam photograph, parked bus near a Vietnamese school street, child just visible at the bus front, a few cars in the background, late afternoon, no text, no watermark`
5. `Dashcam view on a narrow residential street in Vietnam, child walking out from behind a stationary bus into the road, clear partial occlusion, realistic urban environment, no text, no watermark`

### G2 · Đêm mưa, người băng qua đường

1. `Dashcam photo through a car windshield on a Hanoi street at night, adult pedestrian crossing in heavy rain in front of a bus, wet asphalt reflections, realistic headlights, no text, no watermark`
2. `Driver eye-level dashcam view, rainy Vietnamese city intersection at night, pedestrian crossing near a stopped bus, visible rain streaks and wet road, realistic proportions, no text, no watermark`
3. `Night dashcam photograph on a Hanoi road, two pedestrians crossing in heavy rain, bus and a car ahead, windshield wiper at frame edge, reflective wet pavement, no text, no watermark`
4. `Dashcam photo, Vietnamese street at night after a downpour, one person crossing in front of a bus, puddles and headlight reflections, realistic traffic scene, no text, no watermark`
5. `Front-facing dashcam view in heavy nighttime rain in Vietnam, pedestrian partly obscured by a bus while crossing, wet road, visible rain on windshield, realistic scene, no text, no watermark`

### G3 · Ngõ hẹp ban ngày

1. `Dashcam photo looking down a narrow Hanoi alley in daylight, pedestrians walking beside parked cars, realistic Vietnamese neighborhood details, natural perspective, no text, no watermark`
2. `Front windshield dashcam view in a narrow Vietnamese residential lane, a person walking between a parked van and a car, bright overcast daylight, realistic proportions, no text, no watermark`
3. `Driver eye-level photo of a crowded narrow alley in Vietnam, several pedestrians and tightly parked cars, daylight, realistic street photography, no text, no watermark`
4. `Dashcam photograph on a Vietnamese alley with a small bus parked partly along the curb, pedestrian passing beside it, daytime, realistic road perspective, no text, no watermark`
5. `Dashcam view from a slowly moving car in a narrow Vietnamese lane, one pedestrian close to the camera and parked cars receding into the distance, daylight, realistic scene, no text, no watermark`

### G4 · Sương mù hoặc ngược sáng

1. `Dashcam photo on a Vietnamese road in dense morning fog, bus and cars ahead, pedestrian at roadside, low visibility and soft headlights, realistic proportions, no text, no watermark`
2. `Driver eye-level dashcam view on a rural road in Vietnam, thick fog partly hiding a bus and a pedestrian crossing, muted daylight, realistic traffic perspective, no text, no watermark`
3. `Dashcam photograph on a Vietnamese city road at sunrise, strong backlight silhouettes a pedestrian and a bus, realistic glare and long shadows, no text, no watermark`
4. `Front windshield dashcam view on a foggy Vietnamese street, a person emerging beside a bus with cars behind, headlights diffused by fog, realistic scene, no text, no watermark`
5. `Dashcam photo on a Vietnamese road with low sun glare, pedestrian near the lane edge, bus and car ahead, realistic exposure and natural proportions, no text, no watermark`

### G5 · Giờ tan tầm đông đúc

1. `Dashcam photo of a crowded Hanoi street at rush hour, buses, cars and pedestrians sharing the road, realistic Vietnamese traffic, natural proportions, no text, no watermark`
2. `Front-facing dashcam view at evening rush hour in a Vietnamese city, a pedestrian crossing between slow cars near a bus, dense but realistic traffic, no text, no watermark`
3. `Driver eye-level dashcam photograph on a busy Vietnamese avenue, two buses, several cars and pedestrians near the curb, late afternoon, realistic street scene, no text, no watermark`
4. `Dashcam view through a car windshield in a crowded Vietnamese downtown street, bus stopped ahead, pedestrians crossing between cars, realistic traffic density, no text, no watermark`
5. `Dashcam photo of a Vietnamese city intersection at rush hour, one bus turning slowly, cars queued and pedestrians crossing, realistic perspective and proportions, no text, no watermark`
