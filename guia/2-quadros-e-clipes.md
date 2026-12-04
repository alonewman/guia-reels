# 2. Quadros e clipes

Cada cena passa por dois passos: primeiro uma **imagem parada** (o quadro), depois essa imagem **ganha movimento** (o
clipe). Gerar o vídeo direto do texto deixa o personagem diferente a cada cena; partir do quadro mantém ele igual.

```
quadro (Nano Banana Pro) ──► conferir ──► clipe (Grok, 6 s) ──► conferir quadro a quadro
```

## O personagem sempre igual

Isso é o mais importante e o que mais dá trabalho.

1. **Imagens de referência fixas.** Tenha 3 a 5 imagens aprovadas do personagem (rosto, meio corpo, de lado) numa
   pasta `referencias/`. Anexe **sempre as mesmas** em todo quadro.
2. **Prompt-base fixo.** Uma descrição do personagem colada **sem mudar** no começo de todo prompt. Exemplo (o da Lili):

```
Needle-felted wool stop-motion character, handmade felt texture visible on every surface, soft fibers, warm cinematic
lighting, shallow depth of field, miniature handcrafted set.
Lili: a girl around 10 years old made of felt, very voluminous curly navy-blue wool hair, light peach-beige felt skin,
small brown freckles, very big round glossy brown eyes with a white highlight, rosy cheeks, a small orange-pink button
nose, warm friendly expression. She wears a plain white felt t-shirt with orange collar and orange sleeve cuffs, a small
orange square badge on the left chest, and blue denim felt pants.
Same character as the reference images: keep face, hair, proportions and colors identical.
Full-bleed vertical 9:16 composition: the scene fills the entire frame edge to edge, no borders, no bars.
```

   E no fim de todo prompt: `No text, no letters, no logos, no watermark. Framing: waist up.`

3. **Diga para que serve cada referência:** "images 1 to 5 are Lili: copy her identity exactly; use them only for Lili,
   not for pose or background".
4. **Outros personagens** (clientes, funcionários): um prompt-base próprio, num estilo **caricato** (cabeça grande,
   olhos grandes e brilhantes, formas redondas, expressão exagerada) e 2 imagens de referência desse estilo. Fica mais
   simpático e mais consistente que o feltro realista.
5. **Enquadramento por números, não adjetivos:** "camera about 60 cm from her, waist up, head fills 30% of the frame
   height". Nunca `full body standing`: personagem de corpo inteiro parado de frente fica estranho.
6. **Mesma cena em outro momento:** anexe o quadro já aprovado e peça só a mudança.

## Quadros no Nano Banana Pro

- No app do Gemini (gemini.google.com), escolha o modelo de imagem, anexe as referências e cole o prompt. Peça 9:16.
- Prompt complexo funciona melhor em **JSON** (formato, câmera, personagem, roupa, fundo, luz, o que não quer).
- **Confira lado a lado com as referências:** rosto, detalhes da roupa, 9:16 inteiro (sem faixa e sem a imagem
  duplicada), olhar e enquadramento. Errou: ajuste e refaça, no máximo 3 vezes; depois disso, mude a abordagem.
- Com o Claude Code, a skill `nano-banana-pro` faz isso pelo terminal, usando a sua sessão do Gemini.

## Clipes no Grok Imagine

- A partir do quadro (como primeiro quadro do vídeo), **9:16, 6 s, 720p**. O 720p fica bom depois de ampliado na
  montagem e sai bem mais barato e rápido.
- Prompt de movimento **curto, uma ação, câmera simples**:

```
She listens with her finger on her chin, eyes moving up, then smiles. Slow push-in.
Locked-off camera, needle-felted stop-motion look kept identical to the first frame, no text, no captions.
```

- Câmeras que funcionam: `slow push-in`, `gentle pan left`, `static camera`, `slight handheld`. Nada de corte ou troca
  de cenário dentro do clipe: corte se faz na montagem.
- **Personagem falando:** coloque a fala no prompt (`speaks in Brazilian Portuguese, clear lip movement, says exactly:
  '...'`) e sempre `Absolutely no subtitles or words written on screen.` A boca mexe certo; a voz de verdade vem da
  ElevenLabs depois (próxima parte).
- **Confira quadro a quadro:** rosto estável, sem dedo derretendo, sem letra inventada, sem objeto que se deforma.
  Falhou: refaça (até 4 vezes) ou corte o trecho ruim na montagem.
- Anote cada clipe numa planilha simples (`mapa.tsv`): nome, quadro de origem, prompt, custo. Ajuda a refazer e a
  **reaproveitar**: personagens fixos têm clipes que servem em vários Reels.

## Erros comuns

| Erro | Correção |
| --- | --- |
| Rosto diferente (comprido, olhos pequenos) | Conferir se todas as referências foram; repetir a frase de identidade; refazer |
| Detalhe da roupa some ou vira outra coisa | Aceitar só se aquela parte não aparece; senão refazer |
| Imagem com faixa ou duplicada | Frase "full-bleed" no prompt; não pedir "espaço para texto" |
| Aparece texto na imagem | "No text, no letters" no começo do prompt; no clipe, "Absolutely no subtitles" |
| Corpo inteiro | "waist up" e refazer |
| Mãos estranhas | Esconder com o enquadramento ou trocar a ação |
| Dentes estranhos ou boca torta | Não forçar dentes no prompt; cortar o trecho ruim |

## Limites e custos

- O Grok tem limite de uso; quando bater, espere ou compre créditos (decida antes quanto quer gastar).
- Gerar 5 imagens ao mesmo tempo no Gemini pode travar a conta por um tempo: uma de cada vez.
