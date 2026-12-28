# Como conectar agentes e skills ao Muse da Meta (nos dois sentidos) e o que é grátis

Notes dated 2026-12-28. Status tags used in findings: [official] = Meta page, [third party] = press, vendor or community (treat as less certain).

Naming: "Muse" is (a) Meta's personal AI agent app (muse.ai, iOS, Android, WhatsApp), (b) the model family (Spark, Ember, Wonder, Image, Video, Voice) served by the Meta Model API, and (c) Muse Code, a terminal coding agent.

## 1. Does the Muse / Meta AI app support custom skills, agents, connectors or MCP? How is it set up?

### Takeaway
Yes. The Muse agent app has built-in connectors plus "Custom Connectors" that Muse builds itself from an API, CLI or MCP server; this is the free route for plugging external tools into Muse. There is no confirmed way to upload a SKILL.md through a settings screen; sources conflict on whether there is an "add MCP server by URL" setting.

### Cited Findings
- [official] Connectors: Settings > Connectors > Connect, or ask Muse (e.g. "Connect my Gmail"). Facebook, Instagram and Threads connect automatically if in the same Accounts Center. Sensitive actions require approval by default. — [Meta Help: How Muse works with Connectors](https://www.meta.com/help/superintelligence/1687253048996149/)
- [official] "If you want to connect to a service not yet available in the Connector list, you can ask Muse to create a Custom Connector." Keys go into the Secure Credentials Store. Meta does not review custom connectors. — [Meta Help](https://www.meta.com/help/superintelligence/1687253048996149/)
- [third party, tested by vendor] Given a remote MCP URL, Muse wrote a client with the official MCP SDK over streamable HTTP, tested the tools and saved the integration as a reusable skill; it took one message and under a minute. The author states "The Muse app has no 'add MCP server' setting". stdio servers must be installable on the Muse VM (Debian, npm/pip); servers on your own laptop are not reachable. Article dated Nov 22, 2026; the author sells the MCP server used in the test. — [Parallel](https://parallel.ai/articles/meta-muse-custom-integrations)
- Conflict: another vendor says Muse adds remote MCP servers by URL under Settings > Connectors or by chat, with streamable HTTP and OAuth (steps "checked" 25 Sep 2026). — [AnythingMCP](https://anythingmcp.com/guides/clients/muse); contradicted by [Parallel](https://parallel.ai/articles/meta-muse-custom-integrations). Asking in chat works in both accounts.
- [third party, verbatim prompt template from the vendor] "Build a custom integration to [SERVICE]. Its [MCP server URL / OpenAPI document / CLI package] is [LINK]. I want you to be able to [WHAT YOU WANT DONE] from any future conversation. Connect to it, test every capability end to end, show me the results, and save the integration as a reusable skill. If it needs credentials, ask me for them through the secure credential flow." Never paste keys into the chat. — [Parallel](https://parallel.ai/articles/meta-muse-custom-integrations)
- [third party] Built-in "skills" are written by Meta (image generation, documents, research, browsing); Meta says they "are developed by Meta and are already part of Muse". Users add capabilities through connectors. — [AI Agents Library](https://www.aiagentslibrary.com/blog/meta-muse-connectors/). Note Muse does save self-made custom skills on its VM, per [Parallel](https://parallel.ai/articles/meta-muse-custom-integrations).
- [third party] Community catalog "Awesome Muse Connectors" lists about 150 community-built connector skills; an "Agentman Skills" connector (team skill library) appears in the in-app list. — [PostFast connector list](https://postfa.st/blog/meta-muse-connectors-list)
- [official] Developers can submit API/MCP connectors to the Muse Connector Platform for functional, security and legal review, then appear in the directory. — [platform.muse.ai](https://platform.muse.ai/)
- [third party] Connectors named for Muse include Canva, Figma, Notion, Slack, Dropbox, GitHub, HighLevel, Klaviyo, Shopify (useful for content workflows). — [The AI Agent Index](https://theaiagentindex.com/agents/meta-muse)

### Availability and free tier of the Muse app
- [third party] Muse launched in Brazil on 3 Dec 2026, in Portuguese, 18+, on iOS, Android, muse.ai and WhatsApp; free "for most everyday needs". — [Tolky](https://tolky.to/en/blog/meta-muse-things-you-need-to-know), [Marcus Barboza](https://marcusbarboza.com.br/en/blog/meta-muse-brazil-how-to-use)
- [official] Free with a usage limit; Power $20/month (500M Muse tokens/week), Maximum $100/month (3B/week). — [Meta Help: Muse subscriptions](https://www.meta.com/help/subscriptions/1021145227643680/)
- [third party] Brazil app screen prices on 3 Dec: Power R$109, Máximo R$539. Free weekly limit is not disclosed for Brazil (US: 100M tokens/week). A referral code redeemed in Settings within 48h of account creation gives 1 billion tokens to both sides (source is someone promoting his own code; program terms are not on an official page). — [Marcus Barboza](https://marcusbarboza.com.br/en/blog/meta-muse-brazil-how-to-use)
- [third party, measured by an unofficial API vendor] On the Free plan, about 120 seconds of video per week (about twelve 10s clips); one image uses up to 1% of the week; video about 720p. Meta publishes no number; treat as estimate. — [useapi/muse-api](https://github.com/useapi/muse-api)
- [official] Voice mode with animated avatar and "hundreds of voices" to choose from, rolling out in the US first (Nov 5, 2026, updated Dec 18). This is a voice for the assistant, not cloning the user's voice (the page mentions no cloning). — [About Meta](https://about.fb.com/news/2026/11/introducing-muse-ai-voice-expressive-avatars/)

### Inferences
- The cheapest way to give Muse extra "skills" is: free Muse app + ask it to build a Custom Connector to a remote MCP server or API that itself has a free tier. It consumes the Muse weekly quota, and the external service may charge.
- To reuse a SKILL.md, pasting its contents and asking Muse to save it as a skill is plausible, but I found no source documenting that; test before promising.

### Gaps
- No official page found documenting SKILL.md import into the consumer Muse app.
- Exact Brazil free quota unknown.
- Whether the separate "Meta AI" chat (WhatsApp/meta.ai) accepts custom connectors: not found. Connector docs refer to Muse; press says Muse is distinct from Meta AI ([Marcus Barboza](https://marcusbarboza.com.br/en/blog/meta-muse-brazil-how-to-use)).

## 2. Meta Model API for Muse: availability, pricing, free credits, compatibility, tool calling, MCP

### Takeaway
The official API exists (base URL https://api.meta.ai/v1, OpenAI and Anthropic compatible) and is paid per use; it is not a free route beyond a reported one-time $20 credit. Brazil is not on the restricted list, but I could not confirm that a Brazilian account can sign up and get the credit.

### Cited Findings
- [official] Base URL https://api.meta.ai/v1, bearer token MODEL_API_KEY, works with OpenAI and Anthropic SDKs (Responses, Chat Completions, Messages); docs cover tool calling, search grounding, computer use, structured output. — [dev.meta.ai/docs](https://dev.meta.ai/docs)
- [official] Text per 1M tokens (input/output): Wonder $4/$20; Spark 1.1 to 1.3 $1.25/$4.25; Ember 1.1 $0.07/$0.35. Muse Image $0.01 per image; Muse Video 2.0 $0.08 per second (generated and input video); Transcribe $0.18/hour; Realtime Voice $0.02/min; web search $2.50 per 1,000 queries. — [Pricing](https://dev.meta.ai/docs/pricing), [product page](https://dev.meta.ai/products/meta-model-api)
- [official] July 2026 launch post: public preview for "developers in the US". — [Build with Muse Spark](https://dev.meta.ai/resources/blog/build-with-muse-spark/)
- [official] Current Geographic Use Policy restricted territories include China, Cuba, Iran, Russia, Venezuela, Belarus, Pakistan and others; Brazil is not listed. Services "are not offered in all jurisdictions"; circumventing geo controls is forbidden. Muse Video 2 not available in Illinois/Texas. — [Geographic Use Policy](https://dev.meta.ai/legal/geographic-use-policy)
- [third party] $20 free credit per new account. — [Olhar Digital](https://olhardigital.com.br/2026/07/09/inteligencia-artificial/meta-libera-muse-spark-1-1-para-competir-com-openai-e-anthropic/), [Layer3 Labs](https://www.layer3labs.io/guides/muse-spark-pricing-faq), [AI Weekly](https://aiweekly.co/alerts/meta-prices-muse-spark-11-api-at-125425-per-m-tokens). The official pages fetched did not mention it; it dates to the July launch and may have changed.
- [official] MCP is supported in Muse Code: `mcp_servers` block in the settings file, transports `stdio` and `streamable_http`; bundled `migrate` skill imports Claude Code or Codex memory notes and MCP servers; `/mcp` lists connected tools. — [Muse Code: Extending](https://dev.meta.ai/docs/muse-code/extending)
- Conflict on the config key: official search excerpt shows `mcp_servers`; [Parallel](https://parallel.ai/articles/meta-muse-custom-integrations) shows `mcpServers` with `"schema_version": 1` in `~/.config/muse/settings.json`. Follow the official docs.
- [official] Muse Code ships bundled skills (/plan, /grilling and others). — [Bundled skills](https://dev.meta.ai/docs/cookbook/bundled-skills)
- [official] Muse Code subscriptions: four tiers (Everyday, High, Power, Maximum), region-dependent; Contributor mode (your content trains Meta models) is the default on subscriptions and can be turned off; pay-as-you-go API key is the alternative. — [Muse Code subscriptions](https://dev.meta.ai/docs/muse-code/subscriptions)
- [third party] Muse Code has no free plan; tiers $5 / $15 / $50 / $200 per month. — [OrcaRouter](https://www.orcarouter.ai/blog/muse-code-free), [dancingteeth](https://agents.dancingteeth.net/tools/muse-code)
- [official] Muse models are also offered as managed APIs on Google Cloud's Gemini platform (paid cloud route). — [Google Cloud docs](https://docs.cloud.google.com/gemini/platform/models/partner-models/meta)

### Inferences
- "Everything free" is not achievable through the official API: after any starting credit, each image and each second of video is billed (a 30s video is about $2.40 at list price).
- For agents (n8n, OpenClaw-like, OpenCode etc.), any OpenAI-compatible node can point to api.meta.ai/v1 with a key; the July post says OpenCode has a built-in Meta provider ([source](https://dev.meta.ai/resources/blog/build-with-muse-spark/)).

### Gaps
- Official confirmation of $20 credit, card requirement, and Brazil sign-up eligibility today.
- Native remote-MCP tool support inside the Model API itself (as opposed to Muse Code): not found.

## 3. Third-party routes to Muse (MCP servers, aggregators) and cost

### Takeaway
From Claude Code, Claude Desktop or Cursor, Muse can be called through community MCP servers: with an official Meta API key (paid per use), through resellers (paid), or through unofficial wrappers that drive a muse.ai account (service fee plus ToS risk). None found is both free and official.

### Cited Findings
- kevintsai1202/muse-image-mcp (MIT, community): uses the official Meta API (api.meta.ai/v1); tools generate_image, edit_image, iterate_image; images only. Install: `claude mcp add muse-image --scope user --env MUSE_API_KEY=your-key -- npx -y muse-image-mcp`. Requires Node 20.12+. Default model muse-image-1.0. — [GitHub](https://github.com/kevintsai1202/muse-image-mcp)
- BeatAPI/muse-video-2-mcp: reseller, $0.01/s video and $0.008/image (vendor claims), stdio MCP; keys and billing go to BeatAPI, not Meta. — [GitHub](https://github.com/BeatAPI/muse-video-2-mcp)
- fal.ai offers an MCP setup for Muse Video 2 (paid aggregator). — [fal](https://fal.ai/models/meta/muse-video-2/image-to-video/mcp)
- Higgsfield offers Muse Video 2 on its platform (paid credits). — [Higgsfield](https://higgsfield.ai/blog/how-to-generate-videos-meta-muse)
- useapi/muse-api (unofficial, third party): REST API plus hosted MCP (37 tools) at https://api.useapi.net/v1/muse/mcp, a Claude Code agent skill `muse-video`, n8n workflows, Dify plugin. It needs your muse.ai email and password added to useapi.net, and costs $15/month for useapi, using your Muse weekly quota (free Muse plan accepted). — [GitHub](https://github.com/useapi/muse-api)
- Sites such as muse-video.co use the "Muse" name but run on paid credits and have no free tier; not verified as Meta properties. — [muse-video.co](https://muse-video.co/)

### Inferences
- For the user's goal (free), the practical direction is "agent skills inside Muse" (section 1), not "Muse inside another agent".
- A free-of-charge bridge from Claude to the Muse app is possible only manually (Claude writes the script/prompts, user pastes into Muse).

### Gaps
- Security of the listed community servers was not audited. OpenRouter availability and price of Muse models not checked.

## 4. Risks of unofficial methods (browser automation, unofficial wrappers) under Meta terms

### Takeaway
Automating access to Meta products without permission violates Meta's terms and can get accounts suspended or deleted, which would also endanger the Instagram/Facebook account used for posting.

### Cited Findings
- [official] "You may not access or collect data from our Products using automated means (without our prior permission)"; serious or repeated breaches can lead to suspension or deletion of the account. — [Meta Terms of Service](https://www.facebook.com/terms/)
- [official] Meta may "suspend or permanently disable your access to AIs or other Meta services"; third-party integrations are at your own risk. — [Meta AI Terms](https://www.facebook.com/legal/ai-terms)
- [official] Muse Supplemental Terms (effective 22 Dec 2026) forbid, among others: circumventing third-party terms or technical protections; bulk scraping; creating Muse accounts in bulk or by automation; impersonating any specific individual; processing biometric data without express consent; removing AI watermarks/metadata from outputs. The user is solely responsible for what Muse does and publishes. — [muse.ai/terms](https://muse.ai/terms)
- [official] Privacy/data: Meta gets a license over your content, uses it to personalize products including ads (subject to Interests Connector settings), and may use it to improve its AI unless you opt out in Settings > Data Controls. — [muse.ai/terms](https://muse.ai/terms)
- [third party] Amazon began blocking the Muse agent from shopping on its site on 20 Sep 2026: third-party sites can block Muse automation. — [Zinc](https://www.zinc.com/blog/amazon-blocks-meta-muse)

### Inferences
- Wrappers like useapi (which hold your muse.ai password and drive the account) are very likely "automated means without prior permission", and also hand credentials to a third party. Recommend against them, especially on the user's main Meta account.
- Cloning visual/voice is only defensible for the user's own likeness/voice or with express consent; impersonating others is banned by the Muse terms.
