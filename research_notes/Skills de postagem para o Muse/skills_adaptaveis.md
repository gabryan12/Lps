# Skills adaptáveis para criar posts de Instagram no Muse (pesquisa em 2026-12-28)

## 1. O Muse aceita skills? Como levar um SKILL.md para ele?

### Takeaway
Não há botão documentado para importar SKILL.md; o caminho é colar o texto no chat e pedir para o Muse guardar como skill personalizada. A Meta diz que o Muse consegue desenvolver "custom skills" no computador dele, mas a ajuda ao consumidor só fala de skills feitas pela Meta.

### Cited Findings
- Muse disponível no Brasil desde 03/12/2026, em português, iOS, Android, muse.ai e WhatsApp, 18+, grátis para a maioria das necessidades do dia a dia, com planos pagos — [Meta BR](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/)
- Ajuda oficial: skills são capacidades embutidas, "developed by Meta"; não é preciso instalar — [Meta Help](https://www.meta.com/help/artificial-intelligence/2797651547267109/)
- Blog oficial: a máquina virtual do Muse tem recursos para "developing custom skills" — [muse.ai](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)
- Vazamento não oficial do prompt do sistema: `~/workspace/custom-skills/` = "custom skills saved for this user"; skills do sistema ficam em `/opt/muse/skills/`, só leitura — [repo de prompts vazados](https://github.com/asgeirtj/system_prompts_leaks/blob/main/Meta/muse-agent/system_prompt.md)
- Guia de terceiro: colar o SKILL.md e acrescentar "use this skill whenever... Remember it for our future conversations"; "Muse doesn't have an official skill-install flow yet" — [awesome-muse-skills](https://github.com/aicodedecode/awesome-muse-skills)
- Contradição: outro guia diz para colar ou anexar os arquivos e que o Muse NÃO lembra a skill colada em um chat posterior — [social-media-skills.com](https://www.social-media-skills.com/install/agents/muse)
- Outro guia sugere guardar o bloco de instruções na Biblioteca do Muse e colar em conversas novas — [metaflow.life](https://metaflow.life/blog/how-to-create-meta-muse-skills) (fonte fraca: cita datas de 2027, futuras)

### Inferences
- Melhor tentativa: colar o texto, pedir "salve como skill personalizada", abrir um chat novo e testar. Se não aplicar, colar de novo.
- Scripts Python/Node, comandos `/ig-*`, `brand-profile.md` e APIs externas devem ser removidos ou trocados por perguntas ao usuário.

### Gaps
- Nenhuma fonte oficial explica como o usuário cria, lista ou apaga uma skill personalizada. Não testado no app.

## 2. Candidatas abertas (3 a 5)

### Takeaway
Quatro boas fontes com arquivo LICENSE MIT conferido; o melhor é combinar trechos, não instalar nenhuma inteira.

### Cited Findings
1. **social-media-skills/skills** (MIT, Frank Heijdenrijk; [LICENSE](https://raw.githubusercontent.com/social-media-skills/skills/main/LICENSE))
   - Contribui: [hook-writer](https://github.com/social-media-skills/skills/blob/main/skills/hook-writer/SKILL.md) (gancho tirado do próprio conteúdo, 2-3 opções de mecanismos diferentes, sem prometer demais); [carousel-writer](https://github.com/social-media-skills/skills/blob/main/skills/carousel-writer/SKILL.md) (capa promete, uma ideia por slide, CTA de salvar); [caption-writer](https://github.com/social-media-skills/skills/blob/main/skills/caption-writer/SKILL.md) (primeira linha antes do "mais", um objetivo, um CTA); [reels-script](https://github.com/social-media-skills/skills/blob/main/skills/reels-script/SKILL.md) (funcionar sem som, gancho em 3 s, tabela cena/texto/fala).
   - Adaptar: trocar `brand-profile.md`/`voice.md` por um bloco "minha marca"; tirar referências a WoopSocial, Veo e `references/`.
2. **Jakeschincariol/instagram-agent-skill** (MIT; [repo](https://github.com/Jakeschincariol/instagram-agent-skill))
   - Contribui: [ig-reel](https://github.com/Jakeschincariol/instagram-agent-skill/blob/main/skills/ig-reel/SKILL.md) (mapa de tempo gancho/por que importa/corpo/entrega; texto de tela com até 6 palavras; nunca inventar números); [ig-caption](https://github.com/Jakeschincariol/instagram-agent-skill/blob/main/skills/ig-caption/SKILL.md) (decidir se o gancho está no vídeo ou na legenda; um pedido só).
   - Adaptar: remover `hookscore.py`, `beats.py`, `caption.py` e caminhos `~/.claude/...`.
3. **sergebulaev/instagram-skills** (MIT; [repo](https://github.com/sergebulaev/instagram-skills))
   - Contribui: [ig-carousel-planner](https://github.com/sergebulaev/instagram-skills/blob/main/skills/ig-carousel-planner/SKILL.md) (6-10 slides, melhor ponto no slide 2-3, último slide é resumo salvável; marca `[MY TAKE]` em vez de inventar opinião).
   - Adaptar: remover Publora, Pixfaro e scripts de memória.
4. **aicodedecode/awesome-muse-skills** (MIT, Abhit Tomar; [repo](https://github.com/aicodedecode/awesome-muse-skills))
   - Contribui: [social-media-designer](https://github.com/aicodedecode/awesome-muse-skills/blob/main/skills/social-media-designer/SKILL.md) (formatos 4:5 e 9:16, texto grande, zonas cobertas pela interface, alt text). Feito para colar no Muse; cerca de 670 palavras.
   - Cuidado: o repo também republica 2.535 skills de terceiros, cada uma com licença própria; ler antes de usar.
- Opcional: [charlie947/social-media-skills](https://github.com/charlie947/social-media-skills) (MIT), `reels-scripting` analisa um Reel de referência, mas a rota por URL exige chaves Apify e Gemini.
- Descartada: [inference-sh social-media-carousel](https://github.com/inference-sh/skills/blob/main/guides/social/social-media-carousel/SKILL.md): depende da CLI `maku` com login; não achei arquivo LICENSE.
- Instagram limita a 5 hashtags por post/Reel desde 18/12/2025 — [digitalapplied](https://www.digitalapplied.com/blog/instagram-limits-hashtags-5-organic-reach-strategy-2026), [swapbiswas](https://swapbiswas.com/blog/instagram-hashtag-limit/)

### Inferences
- MIT permite adaptar; ao redistribuir trechos substanciais, manter o aviso de copyright e licença.

### Gaps
- Pesos de algoritmo citados nas skills (ex.: envios valem 3-5x curtidas), melhores durações e margens seguras não foram verificados; ficaram fora do rascunho.
- Nenhuma candidata é em português.

## 3. O que já existe no disco

### Takeaway
Existe a skill `postagem-instagram` (plugin sincronizado); o fluxo editorial é reaproveitável, as ferramentas não.

### Cited Findings
- Arquivo: `/root/.claude/plugins/synced/c2665ad0-f53a-4791-b63a-2041e8566b13_908f3829-7a17-4f04-961a-87b7f94a020a/postagem-instagram/skills/postagem-instagram/SKILL.md` (arquivo local)
- Reaproveitável (mesmo arquivo): briefing mínimo (nicho, tema, objetivo, tom), sem reperguntar; formato pelo objetivo (carrossel para salvamento, Reels para alcance, post único para prova social); carrossel 7-10 slides; Reels com gancho em 3 s; legenda com 3-5 hashtags; 3 ganchos + dia/horário; nunca inventar métricas; confirmar antes de publicar; separar dado real de estimativa.
- Não portável (mesmo arquivo): Supermetrics, `manage_social_media`, Playwright, skills `frontend-design`, `video-use`, `remotion-best-practices`.
- Em `/home/user/Lps/.claude/skills/*/SKILL.md` não há skill de postagem; só `prospeccao-google` menciona termos de Instagram, para prospecção (busca local por palavras-chave).

### Inferences
- O rascunho abaixo pode ser visto como versão "Muse" dessa skill, somada às ideias das candidatas.

### Gaps
- Nenhuma.

## 4. Texto pronto para colar no Muse

### Takeaway
Rascunho abaixo de 400 palavras; o usuário preenche só o bloco "Minha marca".

### Cited Findings
- Base: skill local `postagem-instagram` e as candidatas da seção 2.

```text
Salve isto como uma skill personalizada chamada "postagem-instagram" e use sempre que eu pedir post, carrossel, Reels ou legenda. Se não conseguir salvar, me avise.

MINHA MARCA
Negócio: [ ] | Público: [ ] | Tom: [ ] | Cores/fontes: [ ]

REGRAS
- Escreva em português do Brasil, simples e direto.
- Nunca invente números, preços, depoimentos, resultados, prazos ou fontes. Se faltar, escreva [PREENCHER] ou pergunte.
- Nunca publique nem agende sem minha aprovação.

PASSOS
1. Confirme tema e objetivo (alcance, salvamentos, mensagens ou vendas). Pergunte só o que faltar.
2. Escolha o formato e explique em uma frase: Reels (alcance), carrossel (ensinar, ser salvo), post único (um recado ou prova).
3. Crie 3 ganchos diferentes (dúvida, erro comum, resultado, história), tirados do próprio conteúdo, e recomende um. Não prometa o que o post não entrega.

ESTRUTURA
- Carrossel: 6 a 10 slides. 1 = gancho; 2 e 3 = o melhor conteúdo; uma ideia por slide; penúltimo = resumo; último = uma única chamada para ação.
- Post único: uma mensagem, um título grande, uma chamada.
- Reels: 15 a 45 segundos. Tabela com tempo, cena, texto na tela e fala. Gancho até o 3º segundo; precisa fazer sentido sem som; termine entregando o prometido.

VISUAL
- Feed: 1080x1350. Reels e stories: 1080x1920.
- Texto grande, curto, com bom contraste; mesmo padrão em todos os slides.
- Longe das bordas; no vertical, evite topo, rodapé e lateral direita.
- Descreva cada arte antes de gerar. Depois confira a ortografia na imagem.

LEGENDA
- Primeira linha forte, com até uns 125 caracteres.
- Parágrafos curtos, com as palavras que o público buscaria.
- Uma chamada para ação.
- De 3 a 5 hashtags específicas.

REVISÃO (faça antes de me mostrar e corrija)
[ ] O gancho é claro e verdadeiro?
[ ] Há algo inventado?
[ ] Lê bem no celular?
[ ] Só uma chamada para ação?
[ ] Soa como a minha marca, sem clichês?

ENTREGA
Formato e motivo, 3 ganchos, roteiro ou slides, descrição visual, legenda, texto alternativo e o que preciso preencher ou confirmar. Sugestão de horário só com dados meus; sem dados, diga que é um teste.
```

### Inferences
- Para salvar de fato, testar em um chat novo: "faça um carrossel sobre X" e ver se o checklist é seguido.
- Se o Muse estiver conectado ao Instagram, pode-se pedir que use as métricas reais da conta; a capacidade exata desse conector não foi verificada.

### Gaps
- O rascunho não foi testado no Muse.
