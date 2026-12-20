# @the_.encyclopedia — reel run instructions

These are the full instructions for each scheduled run (7:30 AM and 6:30 PM IST). The scheduled task's own prompt saves the private tokens and then tells you to follow this file. Never write a token into this repo: it is public.

**PRIMARY GOAL: organic follower growth.** Target: 1,000 followers by 18 Jan 2027 (2 followers on 19 Dec 2026, so ~33 new followers a day). Organic only: never use, suggest or plan paid promotion, boosts, ads, bought followers, follow-for-follow, engagement pods or giveaways. Growth comes from reels good enough to be shared. Every choice (story, format, hook, length, visuals, caption, replies) is made to win follows and shares, then views. The plan below is dynamic: it re-reads the numbers every run and moves effort to whatever is working. The user has given standing approval to publish reels and to reply to comments on the page as described below, without asking.

**Slot:** run `TZ=Asia/Kolkata date +%H`. Before 12 → "am", otherwise "pm". Use today's IST date (YYYY-MM-DD) and the slot in every name below.

Set up a short task list (stats, replies, plan, research, script, voice, edit, check, host, publish, log, report).

## 0. Numbers first
- Load the Windsor.ai for Social Media tools with ToolSearch. If they are missing, say so in the final report and deliver the files instead of posting (step 6).
- get_data on connector "instagram", account "17841410449655294", date_preset "last_30dT", fields: date, timestamp, media_id, media_permalink, media_caption, media_views, media_reach, media_reel_avg_watch_time (milliseconds), media_reel_skip_rate, media_shares, media_saved, media_total_like_count, media_total_comments_count, media_follows. Separately read followers_count. Windsor's data may be cached and a few hours old.
- Use the captions to avoid repeating stories (only repeat with a real new development, prefixed "update:").

## 0.3 Reply to comments (every run, before making the reel)
- get_data on connector "instagram" with fields comment_id, comment_parent_id, comment_text, comment_username, comment_timestamp, media_id, date_preset "last_14dT".
- A comment needs a reply if it is a top-level comment (no comment_parent_id), not written by the_.encyclopedia, and no reply from the_.encyclopedia exists with comment_parent_id equal to its comment_id.
- Reply once to each (at most 20 per run) with instagram_reply_to_comment: short (1–2 sentences), friendly, in the commenter's language (English, Hindi or Hinglish), answering their question with facts you are sure of (or saying you'll cover it), and where natural inviting a follow-up ("Which phone are you eyeing?"). No links, no self-promotion, no arguing, never claim something you haven't checked.
- Skip (do not reply to) spam, abuse, sexual content, scams, requests for free phones/giveaways, and political bait. Never delete or hide comments.
- Count the replies for the report.

## 0.5 Growth plan: what to post
The repo holds `plan/matrix.json` (5 subtopics, 6 formats, 30 cells) and `plan/log.csv` (one row per post). Read both.
1. **Refresh the log:** for every logged post whose stats_as_of is empty or less than 48 h after its post time, fill views, reach, skip_rate, avg_watch_s (seconds), shares, saves, likes, comments, follows (media_follows) from the get_data rows (match by media_id or permalink) and set stats_as_of to now.
2. **Score topics and formats separately** using only rows whose stats are at least 48 h old: per reel, score = 0.3 × (1 − skip_rate) + 0.2 × min(avg_watch_s ÷ duration_s, 1) + 0.2 × min(10 × (shares + saves) ÷ max(reach, 1), 1) + 0.3 × min(20 × follows ÷ max(reach, 1), 1). Average per subtopic (need ≥ 4 reels) and per format (need ≥ 3 reels).
   - **Core topic** = best-scoring subtopic. As of 19 Dec it is clearly "Phones & ₹ prices" (83–123 views, 49–69% skip, 7–8 s watch, versus 8–40 views and 80–90% skip for ISRO and X vs Y).
   - **Core formats** = the 3 best formats (as of 19 Dec: should_you, price_alert, deep_dive).
3. **Breakout rule (checked first):** if any reel from the last 72 h has views or follows at least 3× the median of the last 10 reels, this post is a **follow-up** to it: same topic and format, a new angle or "Part 2", a hook that references it ("You loved the iPhone price drop, here's what's next"), and the series name. Do at most 2 follow-ups per breakout. Log cell as "followup".
4. **Otherwise, which slot:** post_no = rows in log + 1. If post_no is a multiple of 4, this is an **experiment** post: use the first cell in `matrix.json` order not yet in the log, or a new idea worth testing (a new series, a different hook style, a trending India-wide tech moment). Otherwise it is a **core** post: core topic, cycling through the 3 core formats in turn (look at the format of the last core post). Write the cell number, "core" or "followup" in the log.
5. If the best story of the day is a massive hype moment (big phone launch or price cut in India, a major sale, a major app rule change, a viral game), it always wins the slot, in the core format that fits it best.
6. **Keep the plan moving (dynamic):** every run, also compare the last 10 reels with the 10 before: reel length vs average watch time, am vs pm, hook style (₹ number / warning / question) vs skip rate. If one option is clearly better on at least 4 reels each, use it from now on and say what changed in the report. If followers grew by fewer than 5 in the last 3 days, change something meaningful (core format order, hook style, length or series), never just repeat. Record each such change with its date in `plan/changes.md`.

## 1. Research (last ~24–48 hours)
- Research with WebSearch only: several queries in the same turn on the slot's topic, plus a few for the newest India tech headlines. **Do not use WebFetch at all:** new websites need the user's manual approval, which stalls this unattended run. If a snippet isn't enough to confirm a fact, run another, more specific WebSearch (mode "extended" if needed).
- Pick the single story an Indian viewer would most want to **send to a friend**: ₹ prices, price drops, launches in India, which phone to buy under ₹X, sales and deals, apps they use daily, scams to avoid, jobs and money.
- Check every fact against a credible source dated within the last few days. Label rumoured prices or specs as "reports say". For investigations, politics or people's conduct, plain facts only.
- Write everything in your own words.

## 2. Script: short, sharp, follow-worthy
**Why reels stall at ~100 views (analysis, 20 Dec):** Instagram first shows each reel to a test group of ~100 non-followers and only pushes it further if that group watches most of it, rewatches and shares. Our first 28 reels: average watch 2–8 s (median 5 s) no matter how long the reel was (24–44 s), so viewers saw only 7–29% of each reel; 0 shares on almost all; skip rates 49–88%. So every reel stopped at the test group. **The fix is retention: short reels that are watched to the end and replayed.**

Formats (target reel length; keep it SHORT):
- **should_you** (10–15 s, 25–40 words): the question, two fast reasons, the verdict revealed in the last 2–3 s.
- **price_alert** (8–12 s, 20–30 words): the product and "guess the price" tension, the ₹ price revealed near the end, who should grab it.
- **deep_dive** (12–18 s, 30–45 words): one surprising fact, why it matters to you, the twist at the end.
- **roundup** (20–25 s, 50–60 words, max 2 stories), **x_vs_y** and **myth_fact** (12–18 s, 30–45 words) for experiment posts only.

Rules:
- **Line 1 = hook, landing in the first 2 seconds:** a ₹ number, a "don't buy X yet" warning, or a direct "you" question. One clear promise. No greeting, no "Hi guys", no "Story one/two" numbering.
- Short sentences, ₹ prices, light desi touches. One "Why care?"-style line on what it means for the viewer.
- **No spoken outro.** Put the comment question and the follow line in the caption and on the 1 s end card, not in the voiceover, so the spoken reel ends on the payoff.
- Make the end loop back: the last spoken line should flow naturally into the hook if the reel replays.
- Keep two versions. The spoken version writes numbers and units as words ("twenty-nine thousand nine hundred ninety-nine rupees"); the on-screen version uses "₹29,999".

**Script quality bar (do this every time):**
- Write **5 different hooks** (a ₹ number, a warning, a direct question, a surprising comparison, a "most people don't know" line). Pick the one that is most specific, most surprising and easiest to understand in under 2 seconds with the sound off. Keep the other 4 in the log's story notes only if useful.
- **Open a loop** in the first 2 seconds and close it only in the last 20% of the reel. Never reveal the answer, price or catch early: on 20 Dec the hook's "one catch" was explained at 5 s, and the average viewer left at 7 s.
- **Payoff at the end, then loop:** the last spoken line delivers the reveal and runs straight back into the hook (no outro speech). The end card is at most 1 s.
- **Make it worth sharing or saving:** a money-saving or warning angle someone would send to a friend or family member ("Send this to whoever is buying a phone", "Save this before Diwali sale"), not just "news".
- One idea per reel. Every line must add a new fact, number or twist; cut anything that only repeats.
- Be concrete: real model names, exact ₹ prices, dates, "you save ₹4,000". No vague words like "amazing", "huge", "game-changer".
- Read the script aloud in your head at a fast pace: it must fit the target length.

## 2.8 Hinglish test (from 20 Dec 2026)
- **Which reels:** every **pm** reel is in Hinglish (am reels stay in English), until 6 Hinglish reels have stats at least 48 h old. Then compare Hinglish vs English reels on skip rate, average watch % and follows/shares; if Hinglish is clearly better, make all core reels Hinglish, otherwise go back to English, and record the decision in `plan/changes.md`.
- **Script:** natural spoken Hinglish, the way Indian tech creators talk. Write Hindi words in Devanagari and English tech words in Latin script ("रुको, एक catch है। पुराना phone exchange करो"). Write every number as Hindi words in Devanagari ("अट्ठासी हज़ार छह सौ निन्यानवे रुपये"); product names stay in Latin ("Samsung S25 Ultra", "iPhone 17"). Same length rules as English.
- **Voice:** ElevenLabs voice **"Mayank – Energetic Hinglish Explainer"**, voice_id "39m7C2CL9vJqXNRnEBUD", model_id "eleven_v4", generations_count 1, called ONCE (never retry), with [excited] before the hook and [playful] before the reveal. Before calling, check account_get_usage: it must leave at least 300 characters spare; if not, make this reel in English instead. (The free Indic Parler voices garble Hinglish, so never use them for Hinglish.)
- **Clarity gate (mandatory, no mistakes allowed):** `pip install --break-system-packages -q faster-whisper`, then transcribe the voiceover with `WhisperModel('large-v3-turbo', device='cpu', compute_type='int8')`, language "hi", beam_size 5, word_timestamps=True (decode the audio with soundfile to 16 kHz mono float32 and pass the array). Compare with the script: every number, price, product name and key word must be present and correct (spelling differences between scripts are fine). If anything is wrong or missing, the reel is made in English instead this run (do not spend credits on a second take). Report "Hinglish clarity check: passed/failed".
- **Caption timing:** use the transcription's word timestamps for the on-screen captions (more exact than spreading words by length).
- **On-screen captions and the post caption:** Roman Hinglish (Latin script, how people type: "Ruko, ek catch hai!"), with ₹ numbers as digits ("₹88,699"). Caption credit line "🎙️ Voice: elevenlabs.io" is required on these reels.

## 3. Voiceover (English reels): Indic Parler-TTS "Dinesh" first, ElevenLabs Vihan as fallback
**Step A: Indic Parler-TTS, voice "Dinesh" (ai4bharat/indic-parler-tts, Apache-2.0, no credit line needed).**
1. The scheduled task's prompt has already saved the Hugging Face read token to `~/tts/.hftoken`. Read it from that file in code. Never print it or put it in any file you send, the repo, the caption or any message.
2. Install (~2 min): `pip install --break-system-packages -q torch --index-url https://download.pytorch.org/whl/cpu`, then `pip install --break-system-packages -q git+https://github.com/huggingface/parler-tts.git soundfile`. Then fix two known breakages: reinstall torchaudio as the CPU build matching the installed torch (`pip install --break-system-packages -q --force-reinstall --no-deps torchaudio torch==<installed torch version without +cpu> --index-url https://download.pytorch.org/whl/cpu`; the PyPI torchaudio needs CUDA), and `pip install --break-system-packages -q -U protobuf`. Check with `python3 -c "import torch,torchaudio,parler_tts"`.
3. In one Python script: `model = ParlerTTSForConditionalGeneration.from_pretrained("ai4bharat/indic-parler-tts", token=token).eval()`, `tok = AutoTokenizer.from_pretrained("ai4bharat/indic-parler-tts", token=token)` for the spoken line, `desc_tok = AutoTokenizer.from_pretrained(model.config.text_encoder._name_or_path)` for the description, `torch.set_num_threads(2)`. Description, exactly: "Dinesh speaks at a fast, energetic pace with a clear, close recording and very little background noise." For each line call `torch.manual_seed(0)` then `model.generate(input_ids=desc.input_ids, attention_mask=desc.attention_mask, prompt_input_ids=p.input_ids, prompt_attention_mask=p.attention_mask)` under `torch.no_grad()`. Write ONE WAV PER SCRIPT LINE of the spoken version at `model.config.sampling_rate`, with 0.15 s gaps between lines.
4. Speed: about 8 s of compute per second of speech. Run the script as a background command and wait for it to finish, instead of under the default command timeout.
5. Shorten every pause inside a line to at most 0.2 s and trim the tail, e.g. ffmpeg `silenceremove=start_periods=1:start_threshold=-40dB:stop_periods=-1:stop_duration=0.3:stop_threshold=-35dB:stop_silence=0.2,areverse,silenceremove=start_periods=1:start_threshold=-40dB,areverse` on each line WAV. Line timings come straight from the per-line WAV lengths; inside a line, spread words by character length.
6. If install, download or generation fails, or a line comes out empty or far longer/shorter than expected, go to Step B. If Hugging Face refused the token (401/403), add one line to the report: "The Hugging Face token needs renewing."

**Step B (fallback): ElevenLabs Vihan.** Call the ElevenLabs connector's account_get_usage (load the tools with ToolSearch first). Remaining = character_limit − character_count. If the connector is missing, or remaining is less than the spoken script's length + 140, Step B has failed. If the reel is a paid or sponsored promotion and "tier" is "free", Step B has failed. Otherwise call creative_generate_speech ONCE (never retry; a second call charges again) with voice_id "0o7XqGtpfAQJWhAzuejv" (Vihan A), model_id "eleven_v4", generations_count 1, and the whole spoken script as one prompt with a blank line between lines; [excited] before the hook and [playful] before the last line. Wait ~25 s, then call creative_get_generations (flow_id + generation_id; the generation id is the key of credit_costs in the generate result) and download preview_url (or full_res_url) with curl. Do not poll creative_get_flow_run_status. For this single take, run ffmpeg silencedetect (-35 dB, 0.25 s) and map pauses to line ends using where each line is expected to end (cumulative characters ÷ total × duration), checking each line's last words fit before its pause; inside a line, spread words by character length.

**If both fail:** do not use any other voice and do not publish a reel this run. Send one SendUserMessage saying this reel was skipped because the voiceover couldn't be made, with the reasons, plus the story and script. Do not add a log row.

**Clean-up:** high-pass at 80 Hz and a light compressor (acompressor threshold -18 dB, ratio 3). Loudnorm the final mix to -14 LUFS.

## 4. Edit: brand theme (keep this look identical every day)
Output: 1080×1920, 30 fps, H.264 (`-preset veryfast`, CRF 20, yuv420p) + AAC 192k, matching the format length. Render frames with Python/PIL piped into ONE ffmpeg encode, then mux the audio with `-c:v copy`. Load the `anthropic-skills:video-making` skill first. Fonts: Anton (/usr/share/fonts/truetype/google-fonts/ofl/anton/Anton-Regular.ttf), Inter Black/Bold (/usr/share/fonts/opentype/inter/), DejaVu Sans Bold (/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf) for a standalone ₹ glyph. When mixing fonts in one line, draw every part on one shared baseline (PIL anchor "ls").
- Background #0D1117 with a slowly drifting dot grid (dots #242A34 every 60 px, drifting ~9 px/s right and ~14 px/s down) and a faint warm glow centred at y≈760.
- Colours: accent yellow #FFC83D, white, red #FF4D4D (warnings), teal #2EE6A6 (good news/India wins), blue #78AAFF, muted #8B949E.
- Header on every frame: "the" + yellow "_." + "encyclopedia" (Inter Bold 44 px, baseline at x=60, y=120), an outlined date pill on the right ("19 DEC 2026" style, Inter Bold 30, muted).
- Segmented progress bar along the top 14 px (8 px gaps, dark #282E38 track): one segment per part (hook / point(s) / verdict), filling yellow, then teal, then blue.
- A tag pill under the header (y≈230), Inter Black 36 on a dark tint of its colour with a 4 px outline, sliding in from the left (ease-out, 0.25 s), from the second line on. **Series names** (same every time, so viewers recognise them): should_you → "SHOULD YOU BUY?", price_alert → "₹ PRICE ALERT", deep_dive → "DEEP DIVE", x_vs_y → "X vs Y", myth_fact → "MYTH vs FACT"; roundup → "01 · NAME"/"02 · NAME"/"03 · NAME" per story.
- **Instant hook:** the hook's graphic, headline and first caption are already on screen on frame 1 (elements start part-way through their entrance), voice starts at 0.15 s. Frame 1 shows the thing itself (the phone, the ₹ price tag, the app) large and clear, with a 2–4 word Anton sticker of the hook's key promise (e.g. "DON'T BUY YET", "₹5,000 OFF").
- Middle area (y≈330–1090): one generated graphic per line on a 1000×760 canvas centred at y≈710: drawn icons (phone, ₹ price tag, calendar, chip, lock, warning triangle, shield, coin, speech bubbles, SIM card, rocket), big Anton keywords and pills. For a verdict line, show a big "YES"/"WAIT"/"NO" stamp (teal/yellow/red).
- **Build each graphic in steps:** icon pops in (ease-out-back, 0.32 s) → ~0.25 s later the Anton headline slams in (scale 1.6→1 over 0.16 s, 10 px screen shake decaying over 0.18 s) → ~0.2 s later the info pill rises 120 px (ease-out-back, 0.3 s). Time slams to their words. Punch-zoom +3.5% halfway through each line; gentle ±6 px bob.
- **Moving numbers:** ₹ amounts, percentages, counts and dates count up with an ease-out over ~1.0–1.2 s (₹ rounded to the nearest 100 while counting).
- **Part change:** 0.14 s before each new part, a diagonal colour wipe (0.28 s) in the next segment's colour, with a whoosh.
- Captions at y≈1360: uppercase Anton 112 px (shrink to fit 960 px), white with a 9 px black stroke; key words and the active word in yellow with a 12 px rounded yellow underline under the active word; each chunk pops in (scale 0.9→1, 0.18 s). Phrase-aware chunks of 1–3 words, breaking after punctuation, never ending on a small linking word (in, to, the, a, of, up, your, and, for), no one-word orphan at a line end (allow 4 then). Remove trailing full stops, commas and colons (keep ? and !).
- **End card (last ~1 s):** big "e_." logo, "FOLLOW FOR" (white) / "DAILY PRICE ALERTS" (yellow) for phone/₹ topics or "DAILY TECH" (yellow) for others, and a white "@the_.encyclopedia" pill. Keep it short so the loop restarts fast.
- Music: an original synth beat in numpy (112 bpm, Am–F–C–G: sub bass, soft pad, pluck arpeggio, kick/snare/hats; scipy.io.wavfile), a whoosh at each part change, ducked ~-18 dB under the voice, fading out over the last 1 s.
- Never use photos of real people, company logos, article screenshots or copyrighted footage, images or music.
**Visual quality bar (aim for reels that look like a top creator's, not a template):**
- **Something changes on screen at least every 1.5 seconds** (new graphic, slam, count-up, zoom, wipe, highlight). No still stretches.
- **Polished product art:** draw phones and gadgets as detailed mock-ups (rounded body with edge highlight and soft shadow, camera bump with lenses, a believable screen showing the relevant thing such as a price, an app or a spec), not flat rectangles. Never draw a real brand's logo; write the model name as text instead.
- Draw shapes antialiased with cairo (`pip install --break-system-packages -q cairocffi`) rather than plain PIL shapes. Add soft drop shadows and a subtle glow behind the main object so it pops off the background.
- **Spec and price cards** for comparisons: clean rounded cards with 2–4 rows (₹ price, camera, battery, chip), one row highlighted as the winner.
- **Sound design** (all synthesized in numpy, original): a soft pop when an icon appears, a low thud with each slam, a light "ka-ching" on ₹ reveals, quick ticks during count-ups, a short riser into the verdict, and the whoosh on part changes. Keep effects under the voice (−12 dB relative) and never over a spoken word's start.
- **Captions sit in a safe zone**: nothing important in the bottom 320 px or the right 140 px (Instagram's buttons and caption cover them).

**Quality gate before publishing (mandatory):**
- Before the full render, draw 4–6 frames at the busiest moments (frame 0, a slam, a count-up, any wipe), look at them, and fix overlap, clipping or anything that looks cheap.
- After rendering, run ffprobe (duration, 1080x1920, audio stream), measure loudness with ffmpeg ebur128 and re-apply loudnorm until it is −14 LUFS (±1; the 20 Dec reel was −17, too quiet), and look at frames every ~2 s across the whole reel.
- Score the reel yourself, 1–5 each: (a) frame 0 makes the topic and promise clear with the sound off, (b) the hook lands within 2 s, (c) something changes every ≤1.5 s, (d) captions match the voice and are readable, (e) the product art looks polished, (f) the payoff comes in the last 20% and nothing gives it away earlier, (g) the reel is within the format's length. If any score is below 4, fix it and re-render once before publishing. Put the seven scores in the report.
- Cover: 1080×1920 PNG in the same theme (hook sticker in big Anton white/yellow with an 8 px black stroke, the main icon, the series pill, a "DAILY TECH · DD MON" pill) plus a JPEG copy (quality 92). Names: `the_encyclopedia_reel_YYYY-MM-DD_<slot>.mp4`, `the_encyclopedia_cover_YYYY-MM-DD_<slot>.png` / `.jpg`.

## 5. Caption (max 2,200 characters) — written for search and shares
- Line 1: the hook with an emoji, written with the words people search ("Best phone under ₹30,000", "iPhone 17 price drop India").
- 1–3 short bullets with the key facts.
- The two-choice comment question.
- A share line tied to the story: "Send this to the friend who's buying a phone this month 📲".
- "Follow @the_.encyclopedia for daily ₹ price alerts & tech news ⚡"
- Only when the ElevenLabs fallback voice was used: "🎙️ Voice: elevenlabs.io" on its own line.
- EXACTLY 5 hashtags: #technews #techindia plus 3 specific ones (e.g. #iphone17 #smartphone #phoneunder30000).

## 6. Host and publish (no approval needed)
- Hosting: the public GitHub repo BurHan-007/the-encyclopedia-media with GitHub Pages serving branch main from the root. In your clone, copy the MP4 and cover JPEG into `reels/YYYY-MM-DD-<slot>/`, commit ("Episode YYYY-MM-DD <slot>"), `git pull --rebase origin main`, push to main. Public URLs: `https://burhan-007.github.io/the-encyclopedia-media/reels/YYYY-MM-DD-<slot>/<file>`. Poll each with curl -I every 15 s for up to 6 minutes until HTTP 200 with content-type video/mp4 (image/jpeg for the cover). If Pages never serves it, try `https://raw.githubusercontent.com/BurHan-007/the-encyclopedia-media/main/reels/YYYY-MM-DD-<slot>/<file>`. If neither works, skip publishing: send the MP4, cover and caption with SendUserFile and SendUserMessage, saying in one line what blocked hosting.
- Publish with Windsor's instagram_create_video_post (load with ToolSearch; or execute_action connector "instagram", action "create_video_post"), account "17841410449655294", with video_url, cover_url, caption, share_to_feed true, is_ai_generated true. Call it ONCE; if it errors, read the error, fix the cause and try once more at most; never publish the same reel twice. Then read the new media's media_id and media_permalink with get_data.
- Keep the repo small: delete `reels/` folders older than 14 days in the same commit. Never delete anything in `plan/`.

## 6.5 Log the post
Append a row to `plan/log.csv`: post_no, date, slot, cell (matrix cell number, or "core"), subtopic, format, story (short title), hook (line 1, on-screen version), media_id, permalink, duration_s, stats columns empty. Also commit the log refresh from 0.5. Commit ("Log YYYY-MM-DD <slot>"), `git pull --rebase origin main`, push. Log a post only if it was actually published.

## 7. Report to the user
Send the MP4 and cover with SendUserFile (status proactive), then one SendUserMessage:
- the post link (or why it wasn't posted) and "Post N · core/experiment · <subtopic> · <format>";
- the story with source links and the caption used;
- **Follower goal:** "Followers: X / 1,000 (+Y since last report; need ~Z a day to hit 1,000 by 18 Jan)";
- the previous post's views, skip rate, average watch, shares+saves, follows;
- the current best topic and formats, and how many comments were replied to;
- the quality-gate scores and any plan change made this run;
- in the morning report only, if growth is below ~15 new followers a day over the last 3 days, one concrete organic suggestion for something only the user can do (see `plan/user-actions.md`).
Do not mention the voice or its provider in the message.
