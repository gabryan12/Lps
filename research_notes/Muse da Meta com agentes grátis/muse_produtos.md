# Produtos Muse da Meta: posts, imagens, vídeos, aparência/voz e gratuidade (consulta em 28/12/2026)

## Quais produtos Muse existem, datas e capacidades?

### Takeaway
"Muse" é ao mesmo tempo o agente pessoal da Meta (app, muse.ai, WhatsApp) e uma família de modelos. Para criação de conteúdo, os principais são Muse Image 2 e Muse Video 2 (16/12/2026): vídeo de 4 a 30 s em 720p com áudio e diálogo sincronizados, extensão, edição por texto e montagem de várias cenas. CONFIRMADO em fontes oficiais.

### Cited Findings
- 16/12/2026: a Meta lançou Muse Video 2 e Muse Image 2. Eles atuam no Muse e, com recursos específicos, no Meta AI, Instagram, Edits, WhatsApp e Messenger; também na Meta Model API e no Muse Code — [Meta Newsroom](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)
- No Muse: clipes de até 30 s com áudio sincronizado; um único pedido pode virar um vídeo com várias cenas montadas; dá para estender clipes; imagem ou vídeo de referência mantém personagens e estilo; dá para escolher um quadro-chave e pedir mudança naquele instante; aba "Ideas" com presets — [Meta Newsroom](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)
- Imagem (Muse Image 2): retratos, produtos, pôsteres, lugares, ilustrações; criação e edição no Muse e no Meta AI — [Meta Newsroom](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)
- Instagram: efeitos que transformam foto em vídeo curto estilizado para Stories. Edits: novos efeitos. WhatsApp/Messenger/Instagram Direct: criação e edição de imagem melhoradas no chat do Meta AI — [Meta Newsroom](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)
- API Muse Video 2 (`muse-video-2.0`): 4 a 30 s, só 720p, 24 fps, MP4 com áudio; proporções 16:9, 9:16, 4:3, 3:4, 1:1, 21:9; até 20 imagens, 5 vídeos e 5 áudios de referência; continuação de clipe; edição de vídeo — [Meta dev docs, vídeo](https://dev.meta.ai/docs/muse-video)
- Limitações declaradas pela própria Meta: personagens ficam consistentes "nem sempre exatamente"; a voz pode mudar de um clipe para outro; música pode não se manter na continuação — [Meta dev docs, vídeo](https://dev.meta.ai/docs/muse-video)
- API Muse Image 2: gera e edita com até 10 imagens de entrada, texto legível em pôsteres, pessoas e produtos reconhecíveis entre imagens, proporções de 1:4 a 4:1, até cerca de 4,6 MP — [Meta dev docs, imagem](https://dev.meta.ai/docs/muse-image)
- Muse Image (1ª versão) foi lançado por volta de 07/07/2026 — [BBC](https://www.bbc.com/news/articles/c2dy6e8klw0o), [Axios](https://www.axios.com/2026/07/10/meta-ai-image-consent)
- Outros modelos na API: Muse Wonder, Spark 1.3, Ember 1.1 (texto), Muse Voice Transcribe (transcrição), Muse Realtime Voice (voz em tempo real) e SAM 3.1 (segmentação) — [Meta API, preços](https://dev.meta.ai/docs/pricing-rate-limits)
- A documentação da Meta publica arquivos de "skill" para agentes (ex.: `https://dev.meta.ai/docs/skills/muse-video-2-guide.md`, "read the video generation skill"), úteis para ligar skills/agentes externos à API — [Meta AI Research](https://research.meta.ai/blog/muse-video2-and-image2), [Meta dev docs, vídeo](https://dev.meta.ai/docs/muse-video)
- Muse Video 2 e Image 2 também estão em terceiros (Runway, Higgsfield, fal; Adobe Firefly anunciado como "em breve") — [Meta, página do modelo](https://dev.meta.ai/models/muse-video)

### Inferences
- Para "postagem bem elaborada + vídeo editado" sem código, o caminho é o agente Muse (app/muse.ai). Para ligar um agente externo (Claude etc.) com controle programático, o caminho é a Meta Model API, que é paga.
- A edição é generativa (por texto), não um editor de linha do tempo; cortes finos, legendas e trilha contínua provavelmente exigem outra ferramenta (ex.: Edits). A própria Meta recomenda trocar a trilha do vídeo unido depois.

### Gaps
- Não abri as docs de "Muse Code", conectores/MCP ou "Personal Agent Protocol" (fora do meu recorte).
- Não confirmei publicação/agendamento automático de posts pelo Muse no Instagram.

## Dá para clonar o próprio visual e a própria voz?

### Takeaway
Existe o recurso oficial "Your likeness" nos apps Meta AI e Vibes (selfie + até 3 fotos + gravação de voz opcional), mas não está disponível em todo lugar e NÃO confirmei que funciona no Brasil ou no app Muse. Na API, referências de imagem e áudio aproximam rosto e voz, sem garantia de fidelidade, e é pago.

### Cited Findings
- Meta AI/Vibes: Menu > foto de perfil > "Your likeness" > tirar foto no app; opcional: mais 3 fotos e gravar a voz para os vídeos; dá para apagar depois — [Meta Help Center](https://www.meta.com/help/artificial-intelligence/1457099185405523/)
- Permissões: só eu / seguidores aprovados / seguidores que sigo de volta / todos; a pessoa é notificada quando usam sua imagem e pode apagar o conteúdo. Opções variam por idade e país; os apps "ainda não estão disponíveis em todo lugar" — [Meta Help Center](https://www.meta.com/help/artificial-intelligence/1457099185405523/) (página marcada como atualizada há 6 semanas)
- No Meta AI, digitar "me/myself" no prompt coloca você na imagem/vídeo; "@usuario" adiciona outra pessoa autorizada (máx. 2 pessoas) — [Meta Help Center](https://www.meta.com/help/artificial-intelligence/1457099185405523/)
- Julho/2026: o recurso de marcar qualquer conta pública do Instagram (com opt-out) para gerar imagens da pessoa foi retirado cerca de 3 dias após o lançamento, depois de críticas — [BBC](https://www.bbc.com/news/articles/c2dy6e8klw0o), [Variety](https://variety.com/2026/biz/news/meta-suspends-ai-image-instagram-feature-backlash-1236806989/)
- API de vídeo: `reference_images` aceita rosto; `reference_audios` serve para "voice to keep consistent"; a consistência não é exata e a voz pode variar — [Meta dev docs, vídeo](https://dev.meta.ai/docs/muse-video)
- As vozes do agente Muse (19 em português; "vozes personalizadas por comando") e o avatar expressivo são a persona do ASSISTENTE, não um clone do usuário — [Meta Newsroom Brasil](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/)

### Inferences
- Não se deve prometer ao usuário "clonar visual e voz de graça no Muse no Brasil": precisa ser testado na conta dele.
- "Muse Realtime Voice/Avatar" não é ferramenta de clonagem para gravar vídeos de postagem.

### Gaps
- Nenhuma fonte encontrada confirma que "Your likeness" existe no app Muse, ou está liberado no Brasil.
- Não confirmei se o Muse consumidor aceita áudio de referência para imitar a voz do usuário.
- Páginas de Vibes podem estar desatualizadas diante da mudança da marca para Muse; status atual incerto.

## O que é grátis, quais limites e marcas d'água, e o que é pago?

### Takeaway
O Muse é grátis até um limite de uso que a Meta não publica; vídeo consome esse limite e usuários relatam um teto de vídeos separado. Pagos: Power US$ 20/mês e Máximo US$ 100/mês. A API é paga por uso: US$ 0,01 por imagem e US$ 0,08 por segundo de vídeo.

### Cited Findings
- Oficial: "Muse is available for free with a usage limit"; ao atingir, assinar ou esperar renovar. Power US$ 20/mês (500M tokens/semana), Maximum US$ 100/mês (3B/semana). Assinaturas em teste limitado, não disponíveis em todos os locais; 18+ — [Meta Help Center](https://www.meta.com/help/subscriptions/1021145227643680/)
- Brasil: "O uso é gratuito para a maioria das necessidades do dia a dia, com planos de assinatura para quem quer fazer ainda mais" — [Meta Newsroom Brasil](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/)
- INCERTO (fonte secundária, concorrente comercial): usuários do Reddit relatam bloqueio após 2 a 20 vídeos por semana no grátis e limites por 24 h/7 dias também no pago — [Jovita, limite de vídeo](https://usejovita.com/blog/muse-video-limit), [Jovita](https://usejovita.com/blog/meta-muse-video-2); relato semelhante (403 após 11 a 20 clipes) em [EvoLink](https://evolink.ai/blog/where-to-use-muse-video-2). Um usuário grátis diz que cada vídeo usa cerca de 3% dos tokens semanais — [Jovita](https://usejovita.com/blog/meta-muse-video-2)
- INCERTO: conta oficial da Meta no Threads teria dito que vídeo pode ser feito grátis no app Muse, com liberação gradual por conta (citado por terceiro, não verificado) — [Jovita](https://usejovita.com/blog/meta-muse-video-2)
- INCERTO: cota grátis de 100M tokens/semana atribuída a post de Zuckerberg; não verifiquei no original e a ajuda oficial não dá número — [llmpricing.dev](https://llmpricing.dev/en/articles/meta-muse-pricing/)
- API: imagem US$ 0,01; vídeo US$ 0,08/s gerado e US$ 0,08/s de vídeo de entrada (30 s = US$ 2,40); voz em tempo real US$ 0,02/min; transcrição US$ 0,18/h. Cobrança pay-as-you-go; a página não menciona nível grátis para imagem/vídeo — [Meta API, preços](https://dev.meta.ai/docs/pricing-rate-limits)
- Marca d'água: imagens e vídeos do Muse ou Meta AI levam o Content Seal, marca INVISÍVEL que ajuda a rotular como IA quando compartilhados nos apps da Meta — [Meta Newsroom](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)
- Há sites não oficiais usando o nome "Muse Video/Muse AI" (musevideo.ai, muse-video.ai, muse-ai.pro etc.), alguns com marca d'água visível e créditos próprios; um alerta sobre domínios falsos de "ilimitado grátis" está em [EvoLink](https://evolink.ai/blog/where-to-use-muse-video-2)

### Inferences
- "Fazer tudo de graça" é realista só em volume baixo, dentro do app Muse. Produção regular de vídeo esbarra no limite; automação via agente externo usa a API paga.
- Os termos oficiais de Muse estão em muse.ai; sites com domínios parecidos devem ser evitados.

### Gaps
- Número oficial da cota grátis e do limite de vídeos: não publicado.
- Não encontrei menção oficial a marca d'água visível nos vídeos do Muse (ausência de menção não é confirmação de que não existe).
- Cotas grátis de imagem no Meta AI/WhatsApp: não encontradas.

## Está disponível no Brasil e em português?

### Takeaway
O agente Muse está no Brasil desde 03/12/2026 (18+, iOS, Android, muse.ai, WhatsApp) e ganhou voz em português em 16/12. A liberação específica de Muse Video 2 no Brasil NÃO foi confirmada: o anúncio não lista países e a liberação é gradual por conta.

### Cited Findings
- Muse no Brasil desde 03/12/2026, em português, no iOS, Android, muse.ai e WhatsApp, 18+ — [Meta Newsroom Brasil](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/)
- 16/12/2026: voz em português (19 vozes) e avatares no app Muse; criação do Muse também por WhatsApp, Facebook e Messenger; liberação gradual — [Meta Newsroom Brasil](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/), [Exame](https://exame.com/inteligencia-artificial/muse-19-vozes-portugues-whatsapp/)
- Alguns veículos citaram 20 vozes; o número oficial é 19 — [Guia de TI](https://guiadeti.com.br/noticias/meta-libera-voz-portugues-avatares-muse/)
- Muse Image 1 (julho) começou em "países limitados" — [AI at Meta no X](https://x.com/AIatMeta/status/2074577662840832382?lang=en)
- Secundário: rollout de vídeo focado primeiro nos EUA, UE e parte da Ásia restritas — [EvoLink](https://evolink.ai/blog/where-to-use-muse-video-2). Outros relatam que alguns usuários na UE não têm vídeo — [Jovita](https://usejovita.com/blog/meta-muse-video-2)

### Inferences
- O usuário brasileiro deve abrir o app Muse e testar se a geração de vídeo aparece na conta antes de planejar em cima dela.

### Gaps
- Sem fonte oficial sobre Muse Video 2 / Image 2 no Brasil.
- Não confirmei se o anúncio "Muse no Brasil" inclui criação de vídeo no dia 1.
- Disponibilidade da Meta Model API para desenvolvedores no Brasil: não verificada.

## Termos: uso comercial, consentimento de imagem e rótulo de IA

### Takeaway
O usuário mantém os direitos sobre o conteúdo que envia e responde integralmente pelo que publica; é proibido se passar por alguém, violar direitos de terceiros ou remover marcas/metadados de IA. A Meta concede a si uma licença ampla sobre o conteúdo enviado. Os termos principais (vigentes desde 22/12/2026) não trazem, nos trechos lidos, garantia expressa de uso comercial.

### Cited Findings
- Você retém a propriedade intelectual do conteúdo que cria/compartilha; concede à Meta licença mundial, gratuita, sublicenciável, para operar e melhorar o Muse; conforme configurações, também para personalização inclusive de anúncios; uso para treinar IA pode ser desativado em "Data Controls" — [Muse Supplemental Terms](https://muse.ai/terms)
- Proibido: processar biometria sem consentimento expresso; se passar por pessoa/empresa ou enganar; endossos/avaliações falsas; violar privacidade ou PI; imagens íntimas não consensuais; apresentar respostas do Muse como humanas quando a lei exigir divulgação — [Muse Supplemental Terms](https://muse.ai/terms)
- Proibido remover, desativar ou adulterar marca, marca d'água ou metadado que identifique o resultado como IA — [Muse Supplemental Terms](https://muse.ai/terms)
- O usuário é o único responsável por todo artefato que o Muse cria ou publica a seu pedido — [Muse Supplemental Terms](https://muse.ai/terms)
- A Meta diz que criadores e pequenas empresas podem usar as ferramentas para produzir anúncios e conteúdo no Muse e compartilhar nos seus canais — [Meta Newsroom](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/)
- API bloqueia celebridades A-list, políticos nacionais, personagens de grandes estúdios, endossos falsos realistas e conteúdo sexual/humilhante com pessoas reais — [Meta dev docs, vídeo](https://dev.meta.ai/docs/muse-video), [imagem](https://dev.meta.ai/docs/muse-image)
- Termos de IA da Meta variam por região; o usuário é responsável pelo uso das saídas e não há garantia de não violação — [Meta AI Terms](https://www.facebook.com/legal/ai-terms) (lido só via trecho de busca)
- Na Alemanha, uma entidade de defesa do consumidor notificou a Meta sobre cláusulas dos termos do Muse — [The Next Web](https://thenextweb.com/news/meta-muse-terms-germany-consumer-group-legal-warning)

### Inferences
- Uso comercial nos próprios canais parece permitido (a própria Meta incentiva), com responsabilidade toda do usuário. Para clonar terceiros, obter consentimento por escrito (LGPD e direito de imagem) e sinalizar que é IA.

### Gaps
- Não li os termos do Muse por inteiro nem os Meta AI Terms aplicáveis ao Brasil.
- Não pesquisei a política atual de rótulo "AI info" do Instagram nem regras brasileiras específicas (ex.: eleitorais, LGPD).
