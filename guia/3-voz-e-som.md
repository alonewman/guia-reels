# 3. Voz, trilha e volume

## Narração e falas (ElevenLabs)

- **Texto para voz**, modelo `eleven_v4`, idioma português. Não use o "Voice Changer" em cima do áudio do Grok: herda a
  entonação ruim dele.
- **Uma voz fixa por papel**, para sempre: a narradora só narra, cada personagem tem a sua. Personagem novo: escolha
  uma voz brasileira da biblioteca e anote numa tabela (`papel → voz`).
- Escreva a fala exata com uma **tag de emoção curta** no começo: `[animada]`, `[seca]`, `[curiosa]`, `[séria, firme]`.
- **Pronúncia:** escreva como se fala quando a voz erra ("Lili Labs" vai para a voz como "Lili Lébs"). Na tela e na
  legenda, a grafia certa.
- Gere 2 ou 3 versões de cada bloco e escolha a melhor. Transcreva o áudio final para conferir se falou o texto inteiro.

## Fala sincronizada com a boca do clipe

O clipe do Grok tem a boca mexendo (a fala estava no prompt). Para encaixar a voz da ElevenLabs:
1. Descubra onde a boca começa e termina no clipe (transcrição do áudio do Grok, ou olhando).
2. A voz nova começa quando a boca começa.
3. Se a voz for mais longa, **acelere a voz** (até 1,2–1,25×). **Nunca deixe o vídeo mais lento** para caber a fala.

## Ritmo da fala

- No máximo ~0,25 s de silêncio entre um bloco e o próximo. Pausa maior só quando a pausa é a piada, e com algo
  acontecendo na tela.
- O vídeo dura o tempo das falas, não mais. Não corte fala para caber num número de segundos.

## Trilha e efeitos

- Trilha instrumental leve, **original ou licenciada** (perfil comercial não pode usar música da biblioteca de
  "artistas" do Instagram). A ElevenLabs gera trilha e efeitos.
- Trilha baixa por baixo da voz (uns -9 dB em relação à narração).
- Efeitos curtos marcam as ações: plim (mensagem chegando), whoosh (corte), carimbo (resultado).

## Volume final

Mixe tudo em **-14 LUFS**, pico até **-1,5 dBTP**. É o padrão das redes: nem baixo demais, nem estourado.
Com `ffmpeg`: `ffmpeg -i mix.wav -af loudnorm=I=-14:TP=-1.5:LRA=11 final.wav`. No CapCut, use "normalizar volume".
