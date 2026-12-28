# Free voice cloning, avatar/lip-sync video and agent-driven editing to complement Meta Muse (notes as of 2026-12-28)

Scope: user is Brazilian (PT-BR), cloning only own or consented likeness. "Official" means vendor page, repo or model card. "Secondary" means blog or aggregator; treat with caution. Most claims below rest on ONE source; the ones with two say so.

## Q1. Which voice cloning tools are free and support Brazilian Portuguese?

### Takeaway
The best free and commercially usable options run locally: Chatterbox Multilingual (MIT, with a dedicated pt-BR finetune, but the repo is archived), Qwen3-TTS (Apache-2.0, Portuguese) and Pocket TTS (CPU-only, CC BY 4.0, Portuguese). ElevenLabs' free plan does not include voice cloning, and XTTS-v2 and F5-TTS are not safe for commercial use.

### Cited Findings
- Chatterbox (Resemble AI): code MIT. Multilingual V3/V2 (~23 languages) includes Portuguese, and a "Single Language Pack" has dedicated finetunes for Brazilian Portuguese (pt-br) and European Portuguese (pt-pt). Turbo and Nano are English-only. Every output carries the inaudible Perth watermark. Runs on CUDA, CPU or Apple MPS. The README says the repo is now an archive, "no longer maintained" as of August 2026. The reference clip should match the target language or the accent may carry over. — [Official GitHub](https://github.com/resemble-ai/chatterbox)
- Qwen3-TTS (Alibaba): Apache-2.0; 10 languages including Portuguese; "3-second rapid voice clone" with the Base models (0.6B and 1.7B); released 22 Jan 2026. Examples use a CUDA GPU; no minimum VRAM is stated; FlashAttention 2 is recommended to save memory. The page does not say whether Portuguese is BR or PT. — [Official GitHub](https://github.com/QwenLM/Qwen3-TTS)
- Pocket TTS (Kyutai): model card cc-by-4.0; 6 languages including Portuguese (BR vs PT not stated; listed voice "rafael (pt)"); clones from a WAV; runs on CPU with 2 cores (about 6x real time on a MacBook Air M4); Python 3.10-3.14, PyTorch 2.5+. Access to files is gated (Hugging Face login, share info). Terms prohibit cloning without explicit lawful consent and presenting output as genuine recordings. — [Official model card](https://huggingface.co/kyutai/pocket-tts)
- XTTS-v2 (Coqui): 17 languages including Portuguese; clones from a ~6 s clip; licensed under the Coqui Public Model License (CPML). — [Official model card](https://huggingface.co/coqui/XTTS-v2). Secondary search summaries state CPML is non-commercial only — [documentarytube](https://www.documentarytube.com/blog/best-open-source-voice-cloning-tools/) (CPML text itself not fetched).
- F5-TTS weights are reported as CC-BY-NC-4.0 (non-commercial). — Secondary, from search summary of roundups such as [documentarytube](https://www.documentarytube.com/blog/best-free-ai-voice-cloning-tools/); not verified on the model card.
- ElevenLabs Free: $0, 10,000 credits/month shared across products; NO voice cloning listed (Instant Voice Cloning starts at Starter, $6/month, first month $1, or $60/year; Professional cloning starts at Creator); no commercial license on Free (starts at Starter). — [Official pricing](https://elevenlabs.io/pricing)
- Meta's own free option: Reels AI translation clones the creator's voice with optional lip-sync; Portuguese was added in October 2025; translated Reels are labeled "Translated with Meta AI". — [TechCrunch](https://techcrunch.com/2025/10/09/meta-adds-hindi-and-portuguese-support-for-its-ai-translation-feature-for-reels), [Influencer Marketing Hub](https://influencermarketinghub.com/meta-ai-translation-for-reels/). Reported free for public Instagram accounts where Meta AI is available, and Facebook creators with 1,000+ followers (secondary). One secondary source says Brazil is excluded, which conflicts with launch coverage naming Brazil as a target market — [Kompozy](https://kompozy.io/guides/instagram-reels-ai-auto-translation). UNRESOLVED: the user should check inside the app.

### Inferences
- Meta's translation is dubbing of an already-recorded Reel into another language, not a general TTS that reads a new script in your voice.
- For PT-BR narration in one's own voice: try Chatterbox pt-BR finetune first (GPU or free cloud GPU), Qwen3-TTS second, Pocket TTS if there is no GPU. Test all with your own 10-30 s sample; no benchmark for PT-BR naturalness was found.
- "Free" cost of local tools is setup effort and hardware, not money.

### Gaps
- No reliable independent PT-BR quality comparison found.
- Official VRAM figures for Qwen3-TTS and Chatterbox Multilingual not stated in pages read.
- Fish Speech / OpenAudio, CosyVoice, OpenVoice current licenses not verified (a secondary source says OpenVoice is MIT but lists no Portuguese).
- CapCut's voice-cloning terms and free-plan availability not found.

## Q2. Which avatar / lip-sync / talking-video options are free, what GPU do they need, and what free cloud GPUs exist?

### Takeaway
Free and local: MuseTalk (runs on as little as 4 GB VRAM, slowly) and LatentSync 1.5 (8 GB) for lip-syncing real footage of yourself; Wan-Animate / Wan S2V are far heavier. Hosted free plans (HeyGen etc.) are tiny, watermarked and generally not for commercial use, and free Colab explicitly disallows deepfakes.

### Cited Findings
- MuseTalk: code MIT; README says weights usable "for any purpose, even commercially", but flags HDTF training data as something to check for commercialization; third-party components keep their own licenses. Inference tested on RTX 3050 Ti Laptop 4 GB (fp16): about 5 minutes for an 8-second video. 30 fps+ on Tesla V100. Face region 256×256; 25 fps recommended; needs FFmpeg, Python 3.10. Audio languages listed: Chinese, English, Japanese, among others (Portuguese not named). — [Official GitHub](https://github.com/TMElyralab/MuseTalk)
- LatentSync (ByteDance): Apache-2.0; inference VRAM 8 GB (v1.5), 18 GB (v1.6, trained at 512×512). — [Official GitHub](https://github.com/bytedance/LatentSync); the 8/18 GB figures also appear in secondary guides, e.g. [ltx.io](https://ltx.io/blog/open-source-lip-sync-models) (2 sources).
- Wan 2.2 family: Apache-2.0. S2V-14B (image + audio to talking video, 480p/720p) single-GPU command "can run on a GPU with at least 80GB VRAM". Animate-14B (character animation or replacement from a driving video + character image) has no VRAM figure on the page. — [Official GitHub](https://github.com/Wan-Video/Wan2.2)
- Quantized (GGUF Q3) Wan-Animate runs on a free Colab T4 at 480p: community notebook reports 15-25 min setup and 5-15 min per 5-second clip. — [community repo](https://github.com/ari-sawali/wan-animate-colab) (secondary, unverified). Quantized VRAM estimates: ~16 GB at Q8, ~9 GB at Q4 for "Wan-Animate-2" — [vramfirst](https://vramfirst.com/how-much-vram-for/wan-animate-2-14b) (secondary).
- InfiniteTalk (long talking video on Wan 2.1 14B): reported Apache-2.0 with low-VRAM mode; VRAM claims conflict (no minimum vs 24 GB+). — secondary, e.g. [talking-avatar.dev](https://talking-avatar.dev/alternatives/10-best-open-source-lip-sync-alternatives-2026)
- Google Colab free: max 12 h runtime depending on availability; GPUs heavily restricted and not guaranteed; "Creating deepfakes is disallowed" on all managed runtimes; using mainly through a web UI (and SSH/remote desktop) is restricted on free runtimes. — [Official Colab FAQ](https://research.google.com/colaboratory/faq.html)
- Kaggle free: reported ~30 GPU-hours/week, up to 12 h per session, T4 x2 or P100, phone verification required. — secondary: [community repo](https://github.com/fabiopjudo99-max/ai-video-free), [tutorial](https://aifilm.shorttalesforyou.com/wan-2-2-comfyui-kaggle-free-ai-video/) (2 secondary sources; official Kaggle page not fetched).
- HeyGen Free (official): 3 videos/month, up to 1 minute each, watermarked, 1 custom video avatar plus stock presenters; 1080p listed under paid Creator. Commercial use not addressed on the pricing page. — [Official pricing](https://www.heygen.com/pricing). Secondary sources say free-plan videos are non-commercial only and Avatar IV is limited to 10 s per video — [itechguides](https://www.itechguides.com/talking-photo-apps-for-creators/), [cloudspress](https://www.cloudspress.com/which-ai-talking-photo-tool-should-an-agency-pick/).
- D-ID: trial only (reported 14 days, 3 minutes, full-screen watermark, personal use). — secondary [itechguides](https://www.itechguides.com/d-id-alternatives/)
- Hedra: free outputs watermarked, non-commercial (secondary) — [iimagined](https://iimagined.ai/blog/best-ai-talking-avatar-generator-free)
- Vidnoz: free daily credits (conflict: 30 vs 60/day), watermarked; commercial-use status conflicting/unconfirmed. — secondary [iimagined](https://iimagined.ai/blog/best-ai-talking-avatar-generator-free), [genie-artificiel](https://www.genie-artificiel.com/en/ai-news/ai-avatar-generator-pricing/)

### Inferences
- Most practical free route for a "digital me": record real footage of yourself once, generate new PT-BR audio with a cloned voice, then lip-sync the footage with MuseTalk or LatentSync 1.5. This keeps a consistent likeness without generating a face from scratch.
- A PC with an NVIDIA 8 GB+ GPU covers LatentSync 1.5 and MuseTalk; 4 GB can run MuseTalk slowly. 18 GB+ (e.g. 24 GB class) for LatentSync 1.6.
- Do NOT recommend free Colab for face/lip-sync work on a real person: its FAQ bans "deepfakes" and does not (on the page read) carve out self-likeness. Kaggle's rules on this were not checked.

### Gaps
- No verified Portuguese lip-sync quality data for MuseTalk or LatentSync (lip-sync is audio-driven, but quality outside training languages is unproven).
- Official Kaggle limits and acceptable-use policy not fetched. Hugging Face ZeroGPU quotas not researched.
- HeyGen terms of service (commercial use on Free) not read directly.
- Muse's own likeness/avatar features are out of scope here (other researchers).

## Q3. Which editing tools are free and can be driven by an agent? Where does "free" have real limits?

### Takeaway
The fully free agent stack is Claude Code (or another agent; the agent itself may require a paid subscription) + FFmpeg + HyperFrames (Apache-2.0) + local Whisper; Remotion is free only for individuals/companies up to 3 people; video-use is MIT but requires an ElevenLabs API key. Meta Edits (watermark-free) is the safest free manual app; CapCut's free plan has asset-level commercial restrictions.

### Cited Findings
**Agent-drivable**
- video-use (Browser Use): Claude Code/Codex skill, MIT. Removes filler words and dead space, color grades, adds 30 ms fades, burns subtitles, creates overlays (HyperFrames, Remotion, Manim, PIL), self-checks cuts. Needs ffmpeg, Python (uv/pip), optional yt-dlp, and an ElevenLabs API key (Scribe transcription). Install: clone, symlink to ~/.claude/skills/video-use, `uv sync`, put ELEVENLABS_API_KEY in .env. — [Official GitHub](https://github.com/browser-use/video-use) (a secondary source claimed no license; the official repo page says MIT)
- HyperFrames (HeyGen): Apache-2.0, "free, open-source"; turns HTML/CSS/JS into deterministic MP4; agent skills for Claude Code, Codex, Cursor, Gemini CLI (`npx skills add heygen-com/hyperframes`); needs Node 22.19+ and FFmpeg; the /media-use skill covers voiceover and transcripts via HeyGen or free local tools. — [Official GitHub](https://github.com/heygen-com/hyperframes)
- Remotion: Free License for "individuals and companies of up to 3 people"; otherwise company license ($25/seat/month "Creators", or $0.01/render with $100/month minimum "Automators"). — [Official pricing docs](https://www.remotion.dev/docs/license/pricing)
- faster-whisper: MIT; word-level timestamps (`word_timestamps=True`); runs on CPU with int8. — [Official GitHub](https://github.com/SYSTRAN/faster-whisper)
- MCP servers: mcp-video (81 tools over FFmpeg + Remotion, "free", Python 3.11+) — [project site](https://kyanitelabs.github.io/mcp-video/); Video_Editor_MCP (FFmpeg) — [GitHub](https://github.com/Kush36Agrawal/Video_Editor_MCP). Community CapCut MCP servers exist that edit CapCut drafts and need CapCut and usually a separate backend — [Atx-Guy/capcut-mcp-server](https://github.com/Atx-Guy/capcut-mcp-server). None were tested; licenses/maintenance not checked; CapCut ones are unofficial.

**Meta Edits**
- Free, watermark-free export (launch coverage) — [TechCrunch](https://techcrunch.com/2025/04/22/meta-releases-its-capcut-rival-edits-globally); repeated by secondary guides such as [creatorflow](https://creatorflow.so/blog/best-video-editing-app-instagram-reels/).
- Edits assistant (announced 1 Oct 2026): analyzes your account data, suggests hooks, captions, scripts; free with daily prompt cap; rolling out to US users (no other countries mentioned); higher limits via Meta One "coming soon". — [The Next Web](https://thenextweb.com/news/instagram-edits-assistant-ai-creators-reels)
- Edits Plus paid tier reported announced 10 Dec 2026: $4.99/month for 200 GB and higher AI limits (AI transitions, video style editing, assistant become capped); free tier 10 GB cloud. — secondary [gradezilla](https://gradezilla.org/edits-plus/), [valueyournetwork](https://www.valueyournetwork.com/en/edits-plus-instagram-price/); not confirmed on a Meta page.
- No agent API/MCP for Edits was found.

**CapCut**
- Terms: you grant a broad, perpetual, worldwide, sublicensable license over your content (wording differs between international and US versions). — [CapCut ToS](https://web-sg.capcut.com/clause/terms-of-service?lang=en), [US version](https://www.capcut.com/clause/terms-of-service?lang=en&store_region=US) (seen via search excerpts)
- Commercial rights depend on each asset (templates, effects, music) per the Materials License Agreement; some library items are personal/non-commercial only. — secondary [autoae](https://autoae.online/blog/is-capcut-free-for-commercial-use)
- Free plan: Pro-locked templates/certain AI effects add a watermark. — secondary [zsky](https://zsky.ai/blog/is-capcut-ai-free), [growwithai](https://growwithai.io/tools/capcut/). Free AI credits availability is disputed.

**Publishing rules that affect cloned/AI content**
- Instagram requires labels on realistic AI video/audio; on 2 Dec 2026 extended to photorealistic images. Unlabeled realistic AI content is not recommended to new audiences; repeat offenders lose recommendation account-wide. — [TechCrunch](https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/), [PetaPixel](https://petapixel.com/2026/12/03/ai-generated-photos-that-look-real-now-require-a-label-on-instagram/), [Help Center](https://help.instagram.com/761121959519495) (2+ sources)
- Brazil: TSE electoral rules ban deepfakes in campaign material even with consent (not relevant to ordinary creator content, relevant if political). — [Migalhas](https://www.migalhas.com.br/coluna/migalhas-de-protecao-de-dados/457011/proibicao-das-deepfakes-nas-eleicoes-de-2026), [O Povo](https://www.opovo.com.br/noticias/politica/eleicoes/2026/07/25/amp/ia-nas-eleicoes-2026-saiba-o-que-e-proibido-prazos-e-multas.html)

**Real limits of "free" (summary)**
| Tool | Cost/limit | Watermark | Commercial |
|---|---|---|---|
| Chatterbox | local, free; unmaintained | inaudible Perth | MIT |
| Qwen3-TTS | local, GPU | none stated | Apache-2.0 |
| Pocket TTS | local, CPU | none stated | CC BY 4.0 (attribute); consent terms |
| XTTS-v2 | local | none stated | CPML (reported non-commercial) |
| ElevenLabs Free | 10k credits/month, no cloning | n/a | No |
| MuseTalk / LatentSync | local, 4-18 GB VRAM | none stated | MIT / Apache-2.0 (check MuseTalk data caveat) |
| HeyGen Free | 3 videos/month, 1 min | Yes | Reportedly no |
| Edits | free; AI features capped | No | not verified |
| CapCut Free | features locked | On Pro/AI items | per asset |
| Remotion | free up to 3 people | No | Yes within that limit |
| HyperFrames / FFmpeg / faster-whisper | free | No | open-source licenses |

(Table restates the findings above.)

### Inferences
- Suggested pipeline: Muse for ideas/visuals; record own talking footage; cloned PT-BR voice (Chatterbox/Qwen3/Pocket); MuseTalk/LatentSync if new words need lip-sync; video-use or HyperFrames + FFmpeg for cuts/captions; finish in Edits; label as AI on Instagram.
- To make video-use truly free one would have to swap Scribe for faster-whisper (a code change the agent could make; not an officially supported option in the repo page read). faster-whisper has no built-in speaker diarization in the features read.
- "Claude Code skills are free" means the skill code is free; running Claude itself normally needs a paid plan or API credits (general knowledge, pricing not researched here).

### Gaps
- Whether ElevenLabs' free 10k credits cover Scribe API calls for video-use, and how many minutes, was not confirmed.
- Meta Edits terms for commercial use and whether the assistant/AI features are available in Brazil or in Portuguese: not found.
- CapCut Materials License Agreement not read directly.
- FFmpeg license details not researched (well-known open source).
