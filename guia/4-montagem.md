# 4. Montagem

Duas formas: **Remotion** (o vídeo é feito em código; o Claude monta tudo a partir de um arquivo `peca.json`) ou
**CapCut** (na mão). As regras abaixo valem para as duas.

## Formato

9:16, 1080×1920, 30 fps, do começo ao fim. Os clipes de 720p são ampliados para 1080×1920.

## Ritmo: sem espaço vazio

- **Corte a cada 1,5–3 s.** Nenhum plano parado mais de 3 s. Clipe longo vira vários planos: outro trecho, um zoom
  mais fechado (punch-in) ou outro clipe.
- **Varie o enquadramento a cada corte:** alterne zoom 1,0 e ~1,6. O mesmo clipe com zoom 1,0→1,2 parece um plano só.
- As camadas **entram junto com a fala** que as cita, não depois.
- **O final não segura:** no máximo ~0,7 s depois da última fala.

## Camadas por cima do vídeo

- **Legenda palavra por palavra**, no tempo da voz: pílula escura com texto branco, a palavra falada em destaque na cor
  da marca. Embaixo do centro, longe dos botões da direita do Instagram.
- **Título do gancho:** grande, no topo, entrando palavra por palavra.
- **Conversas de WhatsApp:** inventadas, nomes fictícios, no visual do WhatsApp, no máximo 2 balões por vez, com o
  selo "Conversa de exemplo" no canto.
- **Pílulas e selos:** as perguntas viram pílulas que flutuam; o resultado ("Visita marcada ✓") bate com efeito de carimbo.
- **Nunca cubra o rosto** do personagem com legenda, balão ou cartão. Foi o erro mais comum nas revisões. Zoom forte
  cresce a partir de baixo, para o rosto subir; cartões ficam na metade de baixo.

## Final padrão (quando tem assinatura)

Fundo na cor da marca, tudo alinhado à esquerda: logo pequeno → slogan em duas linhas grandes → traço → pílula com o
CTA → site. O personagem não aparece no final. Sem legenda nessa tela (o texto já é grande).

## Capa

- 1080×1920, mas com tudo que importa dentro do **miolo 3:4** (de y 240 a y 1680): é o que a grade do perfil mostra.
- Fundo: um quadro limpo de um clipe do próprio Reels.
- Frase curta de 2–3 linhas, uma palavra em destaque.
- Alterne a cor da capa (ex.: azul, laranja, azul...) na ordem de postagem: forma um xadrez bonito no perfil.
- Não repita o mesmo cenário em capas vizinhas.

## Legenda do post

Curta, no tom da marca, com uma pergunta ou chamada para comentar. Sem hashtag em excesso (3 a 5 bastam).

## Folha de contato (para conferir de uma vez)

Uma imagem com 1 quadro por segundo do vídeo inteiro:

```
ffmpeg -i reel.mp4 -vf "fps=1,scale=240:-1,tile=6x8" -frames:v 1 prancha.png
```

## Com o Claude Code e Remotion

Cada Reels vira uma pasta com `roteiro.md`, `clipes/`, o áudio e um `peca.json` que descreve os planos (qual clipe,
de que segundo, que zoom) e as camadas (título, chat, notificação, carimbo, pílula, cartão), com os tempos amarrados às
falas. O Claude escreve o `peca.json`, renderiza e você só olha a prévia.

Antes, instale a skill oficial do Remotion ([remotion-dev/skills](https://github.com/remotion-dev/skills)):
`npx skills add remotion-dev/skills`. Ela ensina o Claude a criar o projeto, as legendas e o render; este guia
ensina o estilo.
