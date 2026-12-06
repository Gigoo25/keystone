# Changelog

Release notes for each Keystone version, newest first. When a release pull request merges, the Release workflow publishes its section as the GitHub release. Notes for releases before 0.1.8 are on the [releases page](https://github.com/seeARMS/keystone/releases).

## 0.1.9

Adds vision request options to the Home Assistant app, optional CUDA and face models, and steadier AI Port detections.

- **Vision:** The Home Assistant app has `vision_extra_body` and `vision_max_tokens` options, also available as `KEYSTONE_VISION_EXTRA_BODY` and `KEYSTONE_VISION_MAX_TOKENS`. Use them to turn off thinking on reasoning models that fail with `finish_reason=length` or HTTP 502 `structured_output_failed`. OpenAI-compatible backends can send images before text and use JSON schema structured output. (#178)
- **Home Assistant:** The app runs on the standard image and uses the Intel GPU when one is present, plain CPU otherwise. A memory profile option limits memory use. (#183)
- **AI Port:** Filters false detections during IR and auto-exposure transitions (#166), serves max-size snapshots from the analyzer's full-size frames (#173), adds `aiport.restream_tls` to pull paired UniFi cameras over RTSPS (#160), and supports CUDA for the YOLOX detector (#170).
- **Find Anything:** Indexes objects across the full event and adds indexing debug logs. (#188)
- **Faces:** YuNet and SFace are available as optional face models. (#164)
- **Speech to text:** Opt-in CUDA for the FP32 Whisper encoder. (#174)
- **Protect:** System metrics are reported as fractions, not percentages. (#184) The docs explain that Protect fixes the AI Key port when 8080 is taken. (#182)

## 0.1.8

Keeps AI Port tracks together so one walk past a camera makes one event, crops sharp square thumbnails for AI Port cameras, adds localized captions, and lets keystone-aio use an existing PostgreSQL server.

- **AI Port tracking:** One tracker now follows every object type at the default 1–2 fps. A person crossing the frame, a vehicle or an animal stays one track instead of splitting into several events and thumbnails. (#148, #146)
- **AI Port thumbnails:** Smart-detect snapshots from AI Port cameras are square and cropped from the full-resolution frame, so they no longer look stretched or pixelated next to native UniFi cameras. (#144)
- **Captions:** Export frames are taken from the clip's real start, so captions describe the event instead of the scene before it. (#129) If a model echoes the prompt's example JSON, Keystone no longer saves the placeholder tag `lowercase` as a tag or caption. (#157, #155)
- **Localized descriptions:** Set `vision.language` (or `KEYSTONE_VISION_LANGUAGE`) to write event captions and the AI Summary in another language. Structured tags stay in English, so Protect search keeps working. (#136) Event captions follow the configured language more reliably on models such as Qwen3-VL. (#150, #149)
- **PostgreSQL:** `keystone-aio` can use an existing PostgreSQL server with pgvector by setting `KEYSTONE_POSTGRES_HOST`. Protect still reaches Find Anything at Keystone's IP. (#140, #125) The native installer and `keystone macos setup` allow `controller.trusted_peers` in `pg_hba.conf`, which fixes adoption when the console is also the router for Keystone's VLAN. (#139, #96)
- **Dashboard:** Shows Protect's Face Recognition setting and when Protect last reported it, separately from local model readiness. (#138)
- **Home Assistant:** The app gets GPU access and uses the Intel image on amd64. (#134)
