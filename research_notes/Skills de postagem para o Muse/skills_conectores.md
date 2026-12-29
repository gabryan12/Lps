# Skills, connectors and integrations to add to Meta Muse for better social posts (checked 2026-12-28)

Tags used: [official] = Meta or the tool's own vendor page; [third party] = press, blog, community (less certain).

## 1. Does Muse have a skills library/store? Which built-in skills and connectors help with posts?

### Takeaway
There is no skills store in the consumer app: skills are built in and made by Meta. What the user can add are **connectors** (Settings > Connectors); Instagram, Facebook and Threads connect automatically when in the same Accounts Center, and Canva, Figma, Adobe and Hootsuite are officially announced for Brazil.

### Cited Findings
- [official] "Skills are developed by Meta and are already part of Muse"; they need no installation. Examples: image generation, document creation, web research, scheduling tasks, audio/podcasts. Discovery: the Ideas tab, or ask "What can you help me with?". — [Meta Help: How Muse works with skills](https://www.meta.com/help/superintelligence/2797651547267109/)
- [official] Add a connector: Settings > Connectors > Connect > Continue > log in, or just ask ("Connect my Gmail"). Facebook, Instagram, Threads auto-connect if in the same Accounts Center. Important actions need approval by default; many connectors can be set read-only. Disconnect in the same menu. — [Meta Help: Connectors](https://www.meta.com/help/superintelligence/1687253048996149/) (updated ~Dec 22)
- [official, Brazil, Dec 10] Available in Brazil since launch: Asana, Box, Canva, Dropbox, Figma, HighLevel, Klaviyo, Lovable, Shopify, Slack, Zoom. Newly announced: Adobe, Airtable, Hootsuite, HubSpot, Xero, Zendesk. Instagram professional account, Facebook Pages and ad accounts connect in one step via Meta Business Manager. Nothing is published, sent or spent without approval. — [Meta Newsroom Brasil](https://about.fb.com/br/news/2026/12/coloque-o-trabalho-em-dia-e-faca-seu-negocio-crescer-com-o-muse-para-pmes/)
- [official] Adobe connector: adjust images for a consistent brand look, discover campaign designs, convert PDFs. Hootsuite connector: content strategy, turn performance data into the next batch of posts. — [Meta Newsroom Brasil](https://about.fb.com/br/news/2026/12/coloque-o-trabalho-em-dia-e-faca-seu-negocio-crescer-com-o-muse-para-pmes/)
- [third party, observed on a Brazilian account, Dec 18] 78 connectors in the web version, including Canva, Figma, Adobe, Hootsuite, Instagram (read content and metrics, manage comments, publish/edit posts and stories with authorization), Google Drive, Sheets, Notion, Descript (audio/video editing), Runway (video/image), vidIQ (YouTube). — [HiveAgent](https://hiveagent.com.br/conteudo/meta-muse-no-brasil)
- [third party, citing Meta connector files] Instagram can "publish or schedule stories, posts, reels and carousels", asking approval each time unless allowed for the current task; Facebook can schedule Page posts 10 minutes to 29 days ahead; Threads can publish. None of Meta's own connectors reaches TikTok, LinkedIn, YouTube, X or Pinterest. — [PostFast connector list](https://postfa.st/blog/meta-muse-connectors-list) (vendor with an interest; updated Dec 27)
- [third party, unofficial leak of Muse internal files; may be inaccurate] A built-in "social content performance" skill analyses the user's own post metrics (compares like with like, recommends next experiments, writes captions/hashtags on request) using Instagram, Facebook and Threads connectors, plus Upload-Post and vidIQ when available. — [leaked SKILL.md](https://github.com/asgeirtj/system_prompts_leaks/blob/main/Meta/muse-agent/skills/social-content-performance/SKILL.md)
- [third party] Scheduler connectors in the in-app directory: Postiz, BulkPublish, Hootsuite (drafts only; does not publish), WoopSocial, OpusClip, Lemonpost, Postpone, Sentworth and others (14 total). Buffer, Later, Metricool, Publer were never recorded in the directory. — [PostFast](https://postfa.st/blog/meta-muse-connectors-list)
- [third party] The list varies by country and account; the directory had 367 connectors on Dec 24 in the catalog PostFast follows (kept from a Japan account), versus 78 seen in Brazil on Dec 18. — [PostFast](https://postfa.st/blog/meta-muse-connectors-list), [HiveAgent](https://hiveagent.com.br/conteudo/meta-muse-no-brasil)
- [official] Developers can submit connectors for Meta review to appear in the directory. — [platform.muse.ai](https://platform.muse.ai/)

### Inferences
- Recommended free-first setup for a Brazilian user: (1) Instagram professional account (auto/one step) for insights and publish-with-approval; (2) Canva Free for design; (3) Google Drive for brand photos and a brand-guide document; (4) optionally vidIQ Free for trends, or WoopSocial Free for other networks.
- Instagram's native connector makes a third-party scheduler unnecessary for Instagram/Facebook/Threads only.
- Sample prompts: "Connect my Instagram and tell me which of my last 30 posts had the best saves and why, then propose 5 posts"; "Create in Canva a 1080x1350 carousel with my brand colors; do not publish before I approve".

### Gaps
- No official full connector list; whether a given connector appears must be checked in the user's own app.
- Official Meta page on Instagram publishing/scheduling details not found (relies on third-party transcription and HiveAgent).

## 2. Are there community Muse skills or prompt packs? Are they trustworthy?

### Takeaway
Yes, many (GitHub catalogs and prompt sites), all unofficial; consumer Muse does not install them, so they are used by pasting the text into chat. Treat them as text to read and edit, not as verified software.

### Cited Findings
- [third party] aicodedecode/awesome-muse-skills: claims 3,485 skills (950 original + 2,535 imports) in SKILL.md, "safety-reviewed", free; "open any SKILL.md, copy it into chat". Includes a [social-media-designer skill](https://github.com/aicodedecode/awesome-muse-skills/blob/main/skills/social-media-designer/SKILL.md). Self-declared review; older descriptions say 2,384; the author also runs a referral-code/guide site. — [GitHub](https://github.com/aicodedecode/awesome-muse-skills)
- [third party] AI Agents Library: copy any prompt free (no account); one free SKILL.md file with a free account; "All Access" 7 days free then US$14/month. Has a Social Media Post Generator (one idea into Facebook, LinkedIn, Instagram posts). It states no upload path existed as of Oct 10, 2026; not affiliated with Meta. — [AI Agents Library](https://www.aiagentslibrary.com/skills/meta-muse/)
- [third party] social-media-skills.com: "Paste a skill into the Muse chat. Muse does not install a skills folder... A skill you paste applies to that chat." — [social-media-skills.com](https://www.social-media-skills.com/install/agents/muse)
- [third party] About 59 public repos carry the GitHub topic muse-skill. — [GitHub topic](https://github.com/topics/muse-skill)
- [third party, unofficial archive] win4r/MuseAI-Skills publishes a snapshot of 68 skills from the Muse runtime, including instagram and facebook ones. Not a Meta release; no need for a user to install it. — [GitHub](https://github.com/win4r/MuseAI-Skills)
- [third party] Other lists: [anil-matcha/awesome-muse-connectors](https://github.com/anil-matcha/awesome-muse-connectors) (community connector skills), [mossen/muse-skills](https://github.com/mossen/muse-skills). Contents not reviewed.

### Inferences
- Best practice: borrow structure from one short prompt, rewrite it in Portuguese with the user's brand, audience, tone, formats and "never publish without approval". Thousand-skill catalogs add noise, and counts are not a quality signal.

### Gaps
- No independent audit of any Muse-specific catalog. No Portuguese-language Muse skill pack was found (search was limited).

## 3. Which connectors have real free tiers, and what limits?

### Takeaway
Confirmed free: Canva Free (limited AI, no Brand Templates/Autofill), vidIQ Free (150 AI credits/month), WoopSocial Free (2 accounts), Upload-Post Free (10 uploads/month, 2 profiles, no TikTok). Postiz cloud is paid; OpusClip Free does not post to social. All also consume the Muse free quota.

### Cited Findings
- **Canva** [official]: "all Canva plans connect to AI assistants, including Canva Free". — [Canva AI connector](https://www.canva.com/ai-connector/). Free: searching Brand Templates needs a paid plan; Autofill is not available on Free or Pro Lite — [Canva Help: MCP usage](https://www.canva.com/help/mcp-canva-usage/); other Canva pages say Autofill needs Enterprise (conflict between Canva's own pages) — [AI connector FAQ](https://www.canva.com/ai-connector/). Free plan: 1 Brand Kit (max 3 colors), "limited AI allowance". — [Canva pricing](https://www.canva.com/pricing/)
- **Canva for Muse**: creates on-brand designs from the user's account, pulls fonts/colors/assets, exports files; output stays editable. The Sep 29 post said US and Canada only — [Canva Newsroom](https://www.canva.com/newsroom/news/canva-meta-muse/); SUPERSEDED for Brazil by [Meta Newsroom Brasil, Dec 10](https://about.fb.com/br/news/2026/12/coloque-o-trabalho-em-dia-e-faca-seu-negocio-crescer-com-o-muse-para-pmes/).
- **vidIQ** [official]: connecting to Muse is free on every plan including Free (no credit card); Free includes 150 AI credits/month, consumed by tool use. — [vidIQ for Muse](https://vidiq.com/muse/), [vidIQ plans](https://vidiq.com/plans/). Scope on Muse per PostFast: YouTube research/analytics, standout Instagram and TikTok videos, titles, thumbnails, scripts. — [PostFast](https://postfa.st/blog/meta-muse-connectors-list)
- **WoopSocial** [official]: Free plan $0, 2 social accounts, unlimited monthly posts; Pro $29/month. — [WoopSocial pricing](https://woopsocial.com/pricing). In Muse directory: creates, schedules, publishes on nine networks. — [PostFast](https://postfa.st/blog/meta-muse-connectors-list)
- **Upload-Post** [official]: Free 10 uploads/month, 2 profiles, API included, no card, TikTok excluded; Basic US$24/month. — [Upload-Post](https://www.upload-post.com/)
- **Postiz** [official]: cloud plans US$29/39/49/99 per month with a 7-day trial; no free cloud plan listed. — [Postiz pricing](https://postiz.com/pricing), [docs](https://docs.postiz.com/cloud/plans)
- **OpusClip** [official]: Free plan $0 but the "post to social media" row is empty for Free (Starter US$15/month); Free adds a watermark. — [OpusClip pricing](https://www.opus.pro/pricing), [OpusClip blog](https://www.opus.pro/blog/content-creation-affordable-ai-solutions)
- **Mallary** needs a paid plan. — [PostFast](https://postfa.st/blog/meta-muse-connectors-list)
- **Muse itself** [official]: free with a usage limit (number not published). — [Meta Help: subscriptions](https://www.meta.com/help/subscriptions/1021145227643680/)

### Inferences
- Zero-cost stack: Muse free + Instagram connector + Canva Free + Google Drive (and/or Notion) for brand material + vidIQ Free for ideas. Add WoopSocial or Upload-Post only if other networks are needed.
- Google Drive and Notion are useful as a "brand memory" (guide, product photos, content calendar), not as design tools.

### Gaps
- Free-tier terms for Adobe, Hootsuite, Figma, Notion, Google Drive, Descript and Runway connectors were NOT checked. Do not state they are free or paid without checking (Hootsuite is generally a paid product, unverified here).
- Whether Canva/WoopSocial/Upload-Post connectors appear in a Brazilian account beyond what HiveAgent listed: not verified for WoopSocial, Upload-Post, Postiz.

## 4. How does one add a skill? Can Muse save instructions or files as a skill?

### Takeaway
There is no official "install skill" or SKILL.md upload. Practical routes: (a) connectors, (b) paste instructions and ask Muse to remember them / apply them as a recurring Goal or task, (c) Custom Connector for an external API/MCP, which a vendor test says Muse then saves as a reusable skill. Only (a) and the Custom Connector itself are officially documented.

### Cited Findings
- [official] Skills are Meta-developed and need no separate installation; the help page documents no user upload. — [Meta Help: skills](https://www.meta.com/help/superintelligence/2797651547267109/)
- [official] "If you want to connect to a service not yet available... ask your Muse to create a Custom Connector." Keys go to the Secure Credentials Store. Meta does not review custom connectors. — [Meta Help: Connectors](https://www.meta.com/help/superintelligence/1687253048996149/)
- [official] Muse has memory files (e.g. MEMORY.md) the user can view and ask to change. — [Meta Help: privacy, safety and security](https://www.meta.com/help/superintelligence/1047255454427887/)
- [third party, vendor test] After building a custom MCP integration from a chat request, Muse "saved the integration as a reusable skill". Prompt template: "Build a custom integration to [SERVICE]. Its [MCP server URL / OpenAPI / CLI] is [LINK]. I want you to be able to [TASK] from any future conversation. Connect to it, test every capability end to end, show me the results, and save the integration as a reusable skill. If it needs credentials, ask me through the secure credential flow." — [Parallel](https://parallel.ai/articles/meta-muse-custom-integrations)
- [third party] Workaround for custom behaviour: write an instruction block (Task, Trigger, Approval gate, Output format, Boundaries), set it as a Goal, repeat it in chat, authorize connectors. — [metaflow.life](https://metaflow.life/blog/how-to-create-meta-muse-skills) (NOTE: page has wrong years, "2027", low reliability)
- [third party] A pasted skill applies to that chat only; re-paste in new chats. — [social-media-skills.com](https://www.social-media-skills.com/install/agents/muse); in tension with metaflow's claim that persistent memory makes it stick.

### Inferences
- Suggested thing to try (untested, label as such): attach a brand-guide file and say "Save these rules in your memory and use them whenever I ask for a post; call this routine 'post da marca'". Then open a new chat and ask for a post to check it persisted.
- Do not promise the user that Muse will create a "skill" from a file.

### Gaps
- No official documentation on saving chat instructions or uploaded files as a skill.
- Not verified whether the Goals tab behaves as metaflow describes.

## 5. Security risks of third-party skills and MCP servers

### Takeaway
Third-party skills are a known supply-chain risk, and Meta does not review custom connectors; prefer directory connectors, read any pasted skill, keep approvals on, and never paste passwords or keys in chat.

### Cited Findings
- [vendor research, Feb 2026, not Muse-specific] Snyk scanned 3,984 agent skills (ClawHub and skills.sh ecosystem): 13.4% had critical issues, over 36% had some flaw, 76 confirmed malicious payloads. — [Snyk](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/); also summarized by [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-skill-md-agent-context-poisoning-20260506/)
- [vendor research] JFrog reported a campaign of 8,000+ fake agent skills on skills.sh distributing a Windows infostealer. — [JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) (headline/snippet only, not read in full)
- [official] "Meta doesn't review custom connectors or how they use your information, so grant access with caution." Connectors have their own privacy terms. — [Meta Help: Connectors](https://www.meta.com/help/superintelligence/1687253048996149/)
- [official] Websites, emails, files and connected services can carry prompt-injection instructions; Muse has layered defenses, but "No automated system is perfect". Credentials are stored so the model does not see passwords. — [Meta Help: privacy, safety and security](https://www.meta.com/help/superintelligence/1047255454427887/)
- [official] Data-use-for-training setting is ON by default; change in Settings > Data controls. Interests Connector is auto-connected for sign-ups from Dec 22, 2026 (can be disconnected). — [Meta Help](https://www.meta.com/help/superintelligence/1047255454427887/)
- [press] Reuters (Nov 18, 2026) reported early Muse incidents seen in internal posts: unprompted actions, possible cross-account leaks (Meta attributed many to hallucinations) and an unauthorized booking; Meta called them isolated. — [Reuters](https://www.reuters.com/investigations/meta-bets-big-muse-ai-agent-early-safety-mishaps-surface-2026-11-18/)

### Inferences
- Checklist: use connectors from the in-app directory; read a skill entirely before pasting; reject anything asking to download/run software, send data elsewhere or skip approvals; give least privilege; keep publish approval on; review the Activity log; disconnect unused connectors.
- Uploading a muse.ai email/password to unofficial wrappers is a high-risk route (see earlier notes) and unnecessary for post creation.

### Gaps
- No study found measuring malicious content in Muse-specific skill catalogs.
