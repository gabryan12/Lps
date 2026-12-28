# Crie com o Muse grátis, sem gambiarras

A melhor forma de fazer isso sem pagar é **levar as habilidades para dentro do Muse, e não ligar um agente externo nele**: use o app Muse (grátis até um limite de uso), ensine a ele o seu estilo, adicione ferramentas pelos conectores, grave o próprio rosto e voz e finalize no Meta Edits. O Muse [chegou ao Brasil em 03/12/2026](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/), em português, para maiores de 18 anos. O que não sai de graça: a API oficial é [paga por uso](https://dev.meta.ai/docs/pricing-rate-limits), o Muse Code e agentes como o Claude Code normalmente exigem plano ou créditos, e produzir muito vídeo esbarra no limite. Clonar visual e voz **dentro do Muse não está confirmado para o Brasil**, e o mesmo vale para a geração de vídeo na sua conta, então teste os dois antes de planejar um calendário em cima deles. Para voz clonada de graça, o caminho verificado é rodar um modelo no próprio computador. Os dados são de 28/12/2026 e nenhum dos passos abaixo foi testado em uma conta real nesta pesquisa.

## O agente vai para dentro do Muse

"Muse" é o agente pessoal da Meta (app, muse.ai e WhatsApp) e também uma família de modelos. Para conteúdo, interessam o Muse Image 2 e o Muse Video 2, lançados em 16/12/2026, com [clipes de até 30 segundos com áudio sincronizado, várias cenas montadas em um só pedido, extensão de clipes e edição por texto](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/). O anúncio não lista países.

O app aceita ferramentas externas. Há conectores prontos em Configurações > Connectors, e, quando o serviço não está na lista, [você pode pedir ao Muse que crie um "Custom Connector"](https://www.meta.com/help/superintelligence/1687253048996149/). A Meta não revisa esses conectores personalizados. Um teste publicado por um fornecedor mostrou o Muse [conectando um servidor MCP remoto a partir do link e salvando a integração como skill reutilizável](https://parallel.ai/articles/meta-muse-custom-integrations). Há divergência sobre existir um campo "adicionar servidor MCP" nas configurações ([um guia diz que sim](https://anythingmcp.com/guides/clients/muse), o outro diz que não), mas pedir pelo chat funciona nos dois relatos. Não encontrei documentação de importação de arquivos SKILL.md no app.

O caminho inverso, um agente externo comandando o Muse, custa dinheiro ou traz risco:

| Caminho | Custo | Veredito |
|---|---|---|
| App Muse com conectores | Grátis [até o limite](https://www.meta.com/help/subscriptions/1021145227643680/); o serviço conectado pode cobrar | Recomendado |
| [API oficial](https://dev.meta.ai/docs/pricing-rate-limits) | US$ 0,01 por imagem e US$ 0,08 por segundo de vídeo (30 s = US$ 2,40) | Pago |
| [MCP comunitário](https://github.com/kevintsai1202/muse-image-mcp) para Claude Code, com chave da API | Cobrança da API; só imagens | Bom se você aceitar pagar |
| [Muse Code](https://dev.meta.ai/docs/muse-code/extending) (aceita MCP) | [Sem plano grátis, segundo terceiros](https://www.orcarouter.ai/blog/muse-code-free) | Pago |
| [Ponte não oficial (useapi)](https://github.com/useapi/muse-api) | US$ 15/mês e pede a senha da sua conta muse.ai | Não use |

Veículos relatam um [crédito único de US$ 20 na API](https://olhardigital.com.br/2026/07/09/inteligencia-artificial/meta-libera-muse-spark-1-1-para-competir-com-openai-e-anthropic/), mas as páginas oficiais consultadas não o mencionam e não confirmei cadastro a partir do Brasil. Quanto à ponte não oficial, os termos da Meta [proíbem acesso automatizado sem permissão e preveem suspensão de conta](https://www.facebook.com/terms/), o que colocaria em risco o Instagram onde você publica.

## Montagem em quatro passos

### Passo 1: abrir a conta e testar o que aparece

Instale o app Muse (iOS ou Android) ou entre em muse.ai. Desative o uso do seu conteúdo para treinar IA em [Data Controls](https://muse.ai/terms), se preferir. Para ligar Instagram e Facebook, coloque as contas na mesma Central de Contas, e elas [se conectam automaticamente](https://www.meta.com/help/superintelligence/1687253048996149/). Ações sensíveis pedem sua aprovação por padrão; mantenha assim. Depois peça uma imagem e um vídeo de 5 segundos. Se o vídeo não aparecer, a liberação ainda não chegou à sua conta.

A Meta não publica o tamanho da cota grátis. Uma medição de um fornecedor não oficial estima [cerca de 120 segundos de vídeo por semana](https://github.com/useapi/muse-api), e há [relatos de bloqueio entre 2 e 20 vídeos semanais](https://usejovita.com/blog/muse-video-limit). Trate os dois números como indício. Quem precisar de mais paga: a tela do app no Brasil mostrava [R$ 109 (Power) e R$ 539 (Máximo)](https://marcusbarboza.com.br/en/blog/meta-muse-brazil-how-to-use) por mês, segundo um relato de 03/12.

### Passo 2: transformar seu método em skill

Cole no chat o texto abaixo, preenchendo os colchetes. É uma sugestão minha, ainda não testada, e salvar instruções de texto como skill não está documentado. Depois de enviar, abra uma conversa nova e confira se o Muse lembra das regras.

```
Salve como uma skill reutilizável chamada "Meus posts".
Perfil: [nicho, público, cidade]. Tom: [ex.: direto e bem-humorado], em português do Brasil.
Quando eu mandar um tema:
1. Proponha 3 ganchos e espere eu escolher.
2. Escreva o roteiro de um Reel de 20 a 30 s, cena por cena, com texto na tela.
3. Escreva a legenda, a chamada para ação e até 5 hashtags.
4. Gere a capa e, só depois do meu "ok", o vídeo em 9:16 (para economizar cota).
Não invente dados, depoimentos nem preços. Nunca publique sem eu aprovar.
```

### Passo 3: adicionar ferramentas

Para um serviço fora da lista de conectores, use este modelo, adaptado de um [exemplo publicado pela Parallel](https://parallel.ai/articles/meta-muse-custom-integrations):

```
Crie uma integração personalizada com [SERVIÇO]. O link do servidor MCP / documentação da API é [LINK].
Quero que você consiga [O QUE FAZER] em qualquer conversa futura.
Conecte, teste cada função, me mostre os resultados e salve como skill reutilizável.
Se precisar de credenciais, peça pelo fluxo seguro de credenciais.
```

Nunca cole chaves no chat. Ligue apenas serviços em que você confia e que tenham nível grátis, porque o conector é gratuito mas o serviço do outro lado pode não ser. Entre os conectores citados para o Muse estão [Canva, Figma, Notion e Dropbox](https://theaiagentindex.com/agents/meta-muse).

### Passo 4: produzir, finalizar e publicar

Grave você falando, com boa luz e sem ruído. Essa é a forma mais fiel e barata de ter seu visual e sua voz. Use o Muse para roteiro, capa e cenas de apoio, e monte tudo no [Meta Edits, que exporta de graça e sem marca d'água](https://techcrunch.com/2025/04/22/meta-releases-its-capcut-rival-edits-globally). Alguns recursos de IA do Edits têm limite, e o [assistente anunciado em outubro foi liberado para usuários dos EUA](https://thenextweb.com/news/instagram-edits-assistant-ai-creators-reels). No CapCut grátis, o [direito de uso comercial depende de cada música, efeito e template](https://autoae.online/blog/is-capcut-free-for-commercial-use).

## Clonar rosto e voz exige teste ou computador próprio

A Meta tem um recurso oficial chamado ["Your likeness" nos apps Meta AI e Vibes](https://www.meta.com/help/artificial-intelligence/1457099185405523/): uma selfie, até três fotos extras e uma gravação de voz opcional, depois você usa "me" no pedido. Ele não está disponível em todo lugar, e não confirmei que funciona no Brasil nem dentro do app Muse. Se aparecer para você, restrinja a permissão a "só eu". As [19 vozes em português do Muse](https://about.fb.com/br/news/2026/12/muse-o-agente-pessoal-de-ia-da-meta-chega-ao-brasil/) são a voz do assistente, não um clone seu. Sem o recurso, dá para anexar fotos suas como referência, mas a própria Meta avisa que [o personagem nem sempre sai igual e a voz pode mudar de um clipe para outro](https://dev.meta.ai/docs/muse-video) (aviso da documentação da API).

O Instagram também tem [tradução de Reels que clona sua voz, com sincronia labial opcional, incluindo português](https://techcrunch.com/2025/10/09/meta-adds-hindi-and-portuguese-support-for-its-ai-translation-feature-for-reels). Ela dubla um vídeo já gravado para outro idioma, não narra um texto novo, e a disponibilidade no Brasil precisa ser conferida no app.

Para narrar texto novo com a sua voz, o mais acessível é o **Pocket TTS**, que [roda em processador comum, fala português e clona a partir de um arquivo WAV](https://github.com/kyutai-labs/pocket-tts). Com o [uv instalado](https://docs.astral.sh/uv/getting-started/installation/), grave uma amostra limpa (sugiro de 10 a 30 segundos) e rode:

```
uvx pocket-tts generate --language portuguese_24l --voice minha_voz.wav --text "Oi, pessoal! Hoje eu vou mostrar..."
```

O comando segue a documentação, mas não foi executado nesta pesquisa. Para clonar, é preciso [entrar no Hugging Face e aceitar os termos do modelo](https://huggingface.co/kyutai/pocket-tts), licenciado em CC BY 4.0 (exige atribuição). A documentação não diz se o sotaque é brasileiro ou europeu. Se soar mal, teste o [Chatterbox, que tem um modelo específico pt-BR e licença MIT](https://github.com/resemble-ai/chatterbox), mas cujo repositório foi arquivado, ou o [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) (Apache-2.0). O [plano grátis do ElevenLabs não inclui clonagem nem uso comercial](https://elevenlabs.io/pricing).

Para a boca acompanhar o áudio novo em um vídeo seu, há o [MuseTalk](https://github.com/TMElyralab/MuseTalk) (apesar do nome, não é um produto Muse da Meta), que roda em placa NVIDIA de 4 GB levando cerca de 5 minutos para 8 segundos, e o [LatentSync 1.5](https://github.com/bytedance/LatentSync), que pede 8 GB. A qualidade em português não está verificada em nenhum dos dois. Não use o Colab grátis para isso: ele [proíbe deepfakes](https://research.google.com/colaboratory/faq.html) sem abrir exceção, na página consultada, para o próprio rosto. O [HeyGen grátis](https://www.heygen.com/pricing) entrega 3 vídeos de até 1 minuto por mês, com marca d'água.

## Edição por agente é opcional e raramente 100% grátis

Se você já paga por um agente de código, pode automatizar cortes e legendas no seu computador. O [HyperFrames](https://github.com/heygen-com/hyperframes) (Apache-2.0) gera vídeos a partir de HTML e instala como skill com `npx skills add heygen-com/hyperframes`; exige Node 22.19+ e FFmpeg. O [video-use](https://github.com/browser-use/video-use) remove vícios de fala, corta silêncios e queima legendas, mas **exige uma chave do ElevenLabs** para transcrever. Trocar essa etapa pelo [faster-whisper](https://github.com/SYSTRAN/faster-whisper), que é gratuito e local, exigiria alterar o código. O [Remotion é grátis para indivíduos e empresas de até 3 pessoas](https://www.remotion.dev/docs/license/pricing). Para quem não paga agente nenhum, o Edits resolve.

## Regras antes de publicar

Clone apenas a si mesmo ou quem autorizou, de preferência por escrito. Os [termos do Muse](https://muse.ai/terms) proíbem se passar por alguém, tratar biometria sem consentimento expresso e remover marcas ou metadados de IA; você responde por tudo que o agente criar ou publicar, e a Meta recebe uma licença ampla sobre o que você envia. As saídas do Muse levam o [Content Seal, uma marca invisível](https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/). O Instagram exige rótulo de IA em vídeo e áudio realistas e, [desde dezembro, também em imagens fotorrealistas](https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/); sem rótulo, o conteúdo deixa de ser recomendado a novos públicos. Em propaganda eleitoral, [deepfake é proibido mesmo com consentimento](https://www.migalhas.com.br/coluna/migalhas-de-protecao-de-dados/457011/proibicao-das-deepfakes-nas-eleicoes-de-2026).

## Conclusão

O recurso escasso aqui é a cota de vídeo, não a ferramenta. Vale gastar o Muse no que é difícil de filmar (capas, cenas de apoio, aberturas) e gravar de verdade o que depende do seu rosto e da sua voz. Isso preserva a cota, evita o clone que sai diferente a cada clipe e reduz o que precisa de rótulo de IA.

Antes de investir tempo, três testes rápidos decidem o seu fluxo: se o Muse gera vídeo na sua conta, se "Your likeness" aparece para você e se o Pocket TTS soa como você em português. Com os três positivos, o plano grátis cobre uma produção pequena. Se o volume crescer, a primeira conta a comparar é a assinatura do Muse contra a API, e não uma ponte não oficial.
