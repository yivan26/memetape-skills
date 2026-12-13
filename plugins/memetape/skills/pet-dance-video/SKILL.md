---
name: pet-dance-video
description: Turn a dog or cat photo into a viral dancing or singing AI short video using MemeTape's pet templates. Use when the user wants to make a funny dog dance, cat dance, or pet meme video.
---

# MemeTape Pet Dance Video Skill

1. Call `list_templates` with `category: "pet"` and `has_pet: true` (plus optional `query: "dog"` or `"cat"`).
2. Recommend the top 3 matching pet templates with duration and exact credit cost.
3. Call `get_template` and `get_account` once the user chooses one.
4. Call `create_upload_link` with `template_slug` and remind the user to upload a clear, front-facing photo of their pet in good lighting.
5. Verify with `check_upload_session`, confirm credits & photo rights with the user, call `create_video`, and poll `get_video` to return the finished 9:16 MP4 link.
