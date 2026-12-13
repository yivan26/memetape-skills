---
name: holiday-trend-video
description: Create viral Christmas, Birthday, and seasonal group dance AI videos from 1–5 photos using MemeTape templates.
---

# MemeTape Holiday & Group Trend Video Skill

1. Ask how many people (or pets) will be in the video and whether it's for Christmas, Birthday, or another celebration.
2. Call `list_templates` with `category: "christmas"` or `"birthday"` (or `query`) and `max_people` matching their photo count.
3. Call `get_template` for their chosen template and show the exact cast/slot roles so the user knows which photo goes in Slot 1, Slot 2, etc.
4. Call `create_upload_link` with `template_slug`, wait for upload confirmation, verify with `check_upload_session`.
5. Confirm exact credit cost and adult/permission consent, call `create_video`, and poll `get_video` until the 9:16 MP4 is ready.
