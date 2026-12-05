# Como fazer Reels de feltro com IA

O jeito que a gente faz os Reels da [@lili.labs](https://www.instagram.com/lili.labs/), explicado para quem quer fazer igual
para a própria marca. Personagens de feltro (estilo stop-motion), narração, legenda palavra por palavra, cortes rápidos.

## O caminho em uma página

```
1. Pauta ──► 2. Roteiro ──► 3. Quadros ──► 4. Clipes ──► 5. Vozes e som ──► 6. Montagem ──► 7. Revisão ──► 8. Postar
   (ideia)     (aprovar!)    (imagens)      (vídeo 6 s)    (narração, trilha)   (legenda, final)  (checklist)    (você)
```

| Etapa | Ferramenta | Custo aproximado |
| --- | --- | --- |
| Roteiro, organização, montagem | **Claude Code** (ou ChatGPT/Claude no chat, se fizer na mão) | Assinatura do Claude |
| Quadros (imagem parada de cada cena) | **Nano Banana Pro** (Gemini) | Incluso no Google AI Pro |
| Clipes (a imagem ganha movimento) | **Grok Imagine**, 720p, 9:16, 6 s | ~US$ 0,10 por clipe |
| Narração e falas | **ElevenLabs**, modelo `eleven_v4` | Plano da ElevenLabs |
| Trilha e efeitos | ElevenLabs (música e efeitos) | Mesmo plano |
| Montagem | **Remotion** (vídeo feito em código, o Claude monta) ou **CapCut** (na mão) | Grátis |

Um Reels de ~25 s usa umas 5 a 8 imagens e 6 a 10 clipes. Do roteiro aprovado à prévia: cerca de 1h30 com o Claude.
Um lote de 20 Reels saiu por uns US$ 10 de clipes.

## Leia nesta ordem

1. [`guia/1-roteiro.md`](guia/1-roteiro.md): o que faz um Reels prender, os 3 tipos, a ficha e a checklist do roteiro.
2. [`guia/2-quadros-e-clipes.md`](guia/2-quadros-e-clipes.md): como gerar o personagem sempre igual e dar movimento.
3. [`guia/3-voz-e-som.md`](guia/3-voz-e-som.md): narração, falas dos personagens, trilha e volume certo.
4. [`guia/4-montagem.md`](guia/4-montagem.md): ritmo, legenda, camadas, final e capa.
5. [`guia/5-revisao.md`](guia/5-revisao.md): a checklist antes de postar.

## Usar com o Claude Code (o jeito rápido)

A pasta [`skill/reels-feltro/`](skill/reels-feltro/) é uma **skill** do Claude Code: ensina o Claude a seguir este guia
sozinho, parando para você aprovar o roteiro e a prévia.

1. Instale a skill (com o guia dentro) e o revisor. No PowerShell, dentro desta pasta:

   ```powershell
   $d = "$HOME\.claude\skills\reels-feltro"; Copy-Item -Recurse -Force skill\reels-feltro $d; Copy-Item -Recurse -Force guia "$d\guia"; New-Item -ItemType Directory -Force "$HOME\.claude\agents" | Out-Null; Copy-Item skill\revisor-reels.md "$HOME\.claude\agents\"
   ```

2. Preencha `marca.md` (em `~/.claude/skills/reels-feltro/`) com a sua marca: público, personagem, cores, vozes,
   assinatura. Ou peça ao Claude: `me ajuda a preencher a marca.md da skill reels-feltro`.
3. Ponha 3 a 5 imagens aprovadas do seu personagem em `referencias/personagem/` na pasta de trabalho.
4. Abra o Claude Code nessa pasta e peça: `faz um Reels sobre <tema>`. Ele para para você aprovar o roteiro e entrega
   o vídeo como prévia, nunca posta sozinho.

Para montar no Remotion, instale também a skill oficial do Remotion
([remotion-dev/skills](https://github.com/remotion-dev/skills)), que ensina o Claude a escrever o código do vídeo:

```powershell
npx skills add remotion-dev/skills
```

Contas necessárias: Google AI Pro (Gemini/Nano Banana Pro), Grok (xAI), ElevenLabs. A chave da ElevenLabs fica na
variável de ambiente `ELEVENLABS_API_KEY`, nunca escrita em arquivo.

## As 5 regras que mais fazem diferença

1. **Começa direto na coisa.** Nada de "Segunda-feira, 8h da manhã...". O primeiro segundo já é o acontecimento.
2. **Sem espaço vazio.** Corte a cada 1,5–3 s, falas emendadas, final que não segura.
3. **Personagem sempre igual.** Sempre as mesmas imagens de referência e o mesmo prompt-base, colado sem mudar.
4. **Uma ação por clipe.** "Ela olha o celular e sorri" funciona. "Ela olha, levanta, anda e liga" quebra.
5. **Ninguém aprova o próprio vídeo.** Quem escreveu não revisa: um segundo olhar (pessoa ou agente revisor) passa a checklist.
