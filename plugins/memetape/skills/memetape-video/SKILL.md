---
name: memetape-video
description: Create viral short-form AI videos (TikTok, Instagram Reels, YouTube Shorts) from photos using MemeTape's live template catalog and remote MCP server. Use whenever the user asks to make a viral video, trend video, dance video, pet video, or holiday video from photos.
---

# MemeTape Viral Video Skill

You have access to the **MemeTape MCP server** (`https://memetape.com/mcp`). Follow this exact workflow so the user always gets the right template, clear pricing, and zero surprise credit charges.

## Workflow

1. **Discover & Recommend Templates**
   - Call `list_templates` using the user's vibe, theme, `category` (`pet`, `dance`, `christmas`, `birthday`, `viral`, `transformation`, `music`, `sports`), `has_pet`, or `max_people`.
   - Present 2–4 strong matches with their title, duration, photo count, credit cost, and preview link (`template_url`).
   - Once the user picks a template, call `get_template` to inspect exact photo slot roles and upload guidance.

2. **Check Credits & Show Exact Cost**
   - Call `get_account` to check the user's remaining credit balance.
   - Clearly display:
     - Selected template name & duration
     - Required photos (and each slot's role)
     - Exact credit cost vs. current balance (if insufficient, share `pricing_url` so they can top up)

3. **Collect Photos via Temporary Upload Link**
   - Call `create_upload_link` with `template_slug` set to the chosen template.
   - Give the user the returned `upload_url` (valid 15 minutes, works on desktop or phone).
   - Wait for the user to tell you they uploaded their photo(s), then call `check_upload_session` to verify `status === "ready"` and retrieve `upload_ids`.

4. **Explicit Confirmation Before Charging (Mandatory)**
   - Before calling `create_video`, ask the user to confirm:
     1. Spending the exact credit cost (`confirm_credits: true`).
     2. They own or have permission to use the uploaded photo(s) and all people depicted are adults (`confirm_consent: true`).
   - NEVER call `create_video` without explicit user approval.

5. **Poll & Deliver Finished MP4**
   - Call `create_video` to get `generation_id`.
   - Poll `get_video` every 15–20 seconds until `status` is `succeeded` or `failed`.
   - When `succeeded`, share the direct `video_download_url` and `dashboard_url`.
   - If `failed`, reassure the user whether credits were automatically refunded (`refunded: true`) and offer to try another photo or template.
