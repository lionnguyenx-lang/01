# Auto Video Creator Pro (Video Plan AI Studio)

Ứng dụng desktop/web giúp tạo video tự động từ nội dung đầu vào bằng AI + FFmpeg.

## 1) Mục tiêu sản phẩm

Người dùng chỉ cần nhập **chủ đề / nội dung chính**, hệ thống tự động:

1. Phân tích nội dung.
2. Viết kịch bản theo thời lượng mục tiêu.
3. Chia cảnh tự động.
4. Tạo prompt ảnh/video từng cảnh.
5. Tạo voice-over (TTS) theo ngôn ngữ đã chọn.
6. Tạo subtitle.
7. Dựng video và render `.mp4` hoàn chỉnh.

### Nhóm use-case chính
- YouTube review phim.
- Kể chuyện / lịch sử.
- Tin tức.
- Video quảng cáo.
- Đa ngôn ngữ: **VI / EN / ES**.
- Định dạng: **16:9, 9:16, 1:1**.

---

## 2) Cấu trúc UI tổng thể

Sidebar:
- 🏠 Dashboard
- ➕ New Project
- 📝 Script
- 🎬 Scenes
- 🖼 Assets
- 🎙 Voice
- ⚙ Render
- 📁 Projects
- ⚙ Settings

### Các màn hình chính
1. Dashboard
2. New Project
3. Script Analysis & Generation
4. Scene Editor
5. Asset Manager
6. Voice Generator
7. Render Video
8. Batch Render
9. Settings

---

## 3) Chức năng chi tiết theo màn hình

## 3.1 Dashboard
- Tạo dự án mới / mở dự án cũ / render hàng loạt.
- Bảng dự án gần đây: tên, ngôn ngữ, thời lượng, trạng thái, ngày tạo.
- Trạng thái hệ thống:
  - FFmpeg / FFprobe
  - TTS API
  - Script AI API
  - Image API
  - GPU khả dụng

## 3.2 New Project
- Metadata: tên dự án, tiêu đề video, tên kênh, thư mục lưu.
- Nhập nội dung từ text trực tiếp, `.txt`, `.docx`.
- Cấu hình:
  - thời lượng mục tiêu,
  - tỉ lệ khung hình,
  - độ phân giải,
  - ngôn ngữ,
  - giọng đọc / accent / emotion / speed,
  - style hình ảnh,
  - nguồn media (AI hoặc media có sẵn),
  - nhạc nền + mix level.

## 3.3 Script Analysis & Generation
- Trích xuất chủ đề, cảm xúc, kiểu video.
- Ước tính số từ theo thời lượng.
- Tạo cấu trúc: Hook → Intro → Main Parts → Twist/Outro → CTA.
- Công cụ chỉnh script: dài hơn, ngắn hơn, kịch tính hơn, đổi ngôn ngữ.
- Kiểm tra lệch thời lượng theo tốc độ đọc.

## 3.4 Scene Editor
Mỗi scene có:
- `id`, `name`, `duration`, `type` (Hook/Intro/Main/Climax/CTA)
- `voice_text`
- `visual_description`
- `image_prompt`
- `media_file`
- `motion`
- `transition`
- `subtitle_enabled`

Chức năng:
- chỉnh sửa văn bản scene,
- tạo lại prompt,
- chọn/tạo media,
- áp motion/transition theo scene hoặc hàng loạt,
- preview scene.

## 3.5 Asset Manager
- **Images**: import/sort/validate/resize/tự gán vào scene.
- **Videos**: import/cắt clip/trích frame/chuyển `.ts -> .mp4`/kiểm tra lỗi.
- **Voice**: tạo voice toàn bài hoặc theo scene, import, khớp scene theo audio.
- **Music**: random/loop/cut/fade.
- **Subtitle**: tạo `.srt`/`.ass`, burn subtitle vào video.

## 3.6 Voice Generator
- Engine: Edge TTS, Google TTS, ElevenLabs, OpenAI TTS, import audio.
- Tạo voice thử, voice full, voice từng scene, ghép scene audio.
- Đo thời lượng và báo độ lệch với mục tiêu.

## 3.7 Render Video
- Chế độ: Draft / Final / Scene-by-scene / Batch.
- Nguồn dựng: ảnh, video, hoặc trộn.
- Cấu hình xuất: codec, fps, crf, preset, output path.
- GPU acceleration: Auto/NVENC/AMF/QSV/CPU.
- Có progress + log chi tiết.

## 3.8 Batch Render
- Quét thư mục audio/videos/images/final.
- Match `audio_01` ↔ `folder_1`, ...
- Render tất cả hoặc từng dòng.

## 3.9 Settings
- Đường dẫn `ffmpeg`, `ffprobe`.
- Default folders.
- API keys cho Script/Image/TTS.
- Test kết nối và lưu cấu hình.

---

## 4) Luồng nghiệp vụ

### Luồng A: Tạo video tự động từ nội dung
New Project → Analyze → Generate Script → Split Scene → Generate Prompt/Media → Generate Voice → Sync Scene → Add Motion/Subtitle → Render Final.

### Luồng B: Dựng bằng media có sẵn
Import audio + images/videos → probe thời lượng → chia scene theo audio → dựng + hiệu ứng → render.

### Luồng C: Render hàng loạt
Scan folder → mapping audio-folder → validate dữ liệu → render tuần tự.

### Luồng D: Cắt video / trích ảnh
Chọn video source → cắt mỗi N giây hoặc trích frame mỗi N giây → xuất ra thư mục đích.

---

## 5) Schema dữ liệu dự án (`project.json`)

```json
{
  "project_name": "valle_salvaje_410",
  "title": "Valle Salvaje Episodio 410",
  "channel_name": "Valle Salvaje al Día",
  "language": "Spanish",
  "target_duration_seconds": 480,
  "aspect_ratio": "16:9",
  "resolution": "1920x1080",
  "style": "cinematic Spanish TV drama",
  "voice": {
    "engine": "edge_tts",
    "voice_name": "Spanish Female Dramatic",
    "speed": "1.0",
    "emotion": "dramatic"
  },
  "render": {
    "fps": 30,
    "codec": "h264",
    "audio_codec": "aac",
    "crf": 20,
    "preset": "veryfast",
    "gpu": "auto"
  },
  "scenes": [
    {
      "id": 1,
      "name": "The secret letter",
      "duration": 12,
      "voice_text": "Nadie esperaba que aquella carta cambiara el destino de toda la familia...",
      "visual_description": "Một người cha cầm bức thư bí mật trong căn nhà gỗ tối.",
      "image_prompt": "A dramatic cinematic frame from an 18th-century Spanish historical TV drama...",
      "media_file": "images/scene_01.jpg",
      "voice_file": "audio/scene_01.wav",
      "motion": "crop_zoom_40_two_corners",
      "transition": "fade",
      "subtitle": true
    }
  ]
}
```

---

## 6) Cấu trúc thư mục đề xuất

```text
app/
  main.py
  ui_dashboard.py
  ui_project.py
  ui_script.py
  ui_scenes.py
  ui_assets.py
  ui_voice.py
  ui_render.py
  script_generator.py
  scene_splitter.py
  prompt_generator.py
  voice_generator.py
  render_engine.py
  ffmpeg_tools.py
  batch_renderer.py
  config.py
  utils.py
projects/
assets/
config.json
```

---

## 7) Danh sách lỗi cần xử lý rõ ràng

- Không tìm thấy `ffmpeg` / `ffprobe`.
- Audio/video không hợp lệ hoặc hỏng (`moov atom not found`).
- File `.ts` chưa convert.
- Thiếu ảnh/video trong folder.
- Không đủ quyền ghi output.
- Đường dẫn/tên file có ký tự lỗi.
- Render bị dừng giữa chừng.

Mỗi lỗi nên có hành động:
- Xem chi tiết
- Tự sửa nếu có thể
- Mở thư mục lỗi
- Bỏ qua file

---

## 8) Gợi ý triển khai kỹ thuật (MVP)

- UI: PySide6 / Electron / web stack (React + FastAPI).
- Video pipeline: FFmpeg + FFprobe.
- AI modules:
  - Script generation (LLM)
  - Prompt generation
  - TTS provider abstraction
- Project storage: JSON + thư mục theo project.
- Hàng đợi tác vụ dài (render/TTS): background workers + progress events.
- Logging: lưu log theo project để debug render.

> Tài liệu này là blueprint chức năng chi tiết cho app “Auto Video Creator Pro / Video Plan AI Studio”.
