---
name: reels-feltro
description: Produz Reels de Instagram com personagens de feltro (estilo stop-motion) do pedido à prévia - roteiro com checklist, quadros no Nano Banana Pro, clipes no Grok Imagine, vozes na ElevenLabs, montagem e revisão. Use quando pedirem para fazer, roteirizar, produzir ou revisar um Reels, um vídeo curto ou um lote de Reels.
---

# Reels de feltro

Antes de qualquer coisa, leia `marca.md` (nesta pasta). Se ainda tiver campos `<preencher>`, pare e preencha com a
pessoa antes de produzir.

O guia completo, que esta skill segue, está em `guia/` (mesma pasta): `1-roteiro.md`, `2-quadros-e-clipes.md`,
`3-voz-e-som.md`, `4-montagem.md`, `5-revisao.md`. Leia a parte de cada etapa quando chegar nela.

## Pastas

Cada Reels ganha `reels/<aaaa-mm-dd>-<slug>/` com: `roteiro.md`, `prompts/`, `quadros/`, `clipes/`, `audio/`,
`mapa.tsv` (clipe, quadro, prompt, custo), o `.mp4`, `capa.png`, `legenda.txt` e `prancha.png`.
Referências fixas dos personagens em `referencias/` (na raiz do projeto).

## Etapas e pontos de parada

1. **Pauta:** do tema dado, ou proponha 3 a partir de `marca.md` (público e dores).
2. **Roteiro** com a ficha e a checklist de `guia/1-roteiro.md`. Mostre e **pare até a pessoa aprovar**. Sem OK, nada
   de imagem, clipe ou voz.
3. **Quadros** (`guia/2-quadros-e-clipes.md`): prompt-base de `marca.md` + referências fixas. Confira cada quadro
   contra as referências; até 3 tentativas. Num lote novo, mostre o primeiro quadro do personagem principal antes
   dos outros.
4. **Clipes** no Grok, 9:16, 6 s, 720p, uma ação por clipe. Confira numa folha de quadros; até 4 tentativas.
   Reaproveite clipes de Reels anteriores quando servirem.
5. **Vozes, trilha e mix** (`guia/3-voz-e-som.md`): `eleven_v4`, vozes fixas de `marca.md`, mix em -14 LUFS.
6. **Montagem** (`guia/4-montagem.md`): cortes de 1,5–3 s, legenda palavra por palavra, camadas na hora da fala,
   rosto livre, final padrão se houver assinatura. Depois capa, legenda do post e `prancha.png`.
7. **Revisão** pelo subagente `revisor-reels` (que não escreveu a peça), com `guia/5-revisao.md`. Corrija o que ele
   reprovar e rode de novo.
8. **Entrega como prévia**, com os arquivos enviados à pessoa e o parecer do revisor.

## Regras fixas

- **Nunca publicar nem agendar.** Tudo sai como prévia para aprovação.
- **Custo novo precisa de OK:** créditos do Grok, plano maior da ElevenLabs, anúncio pago. Antes de um lote, diga
  quantos clipes e quanto vai custar.
- Chaves só em variável de ambiente (`ELEVENLABS_API_KEY` etc.). Nunca em arquivo, commit ou chat. Nunca digite senha:
  se um login expirar, pare e peça à pessoa.
- Nunca dados, prints ou conversas reais de clientes. Conversas são inventadas, com o selo "Conversa de exemplo".
- Não inventar número nem resultado do produto.
- Windows: rode Python com `PYTHONUTF8=1` (sem isso os acentos chegam errados na voz).
