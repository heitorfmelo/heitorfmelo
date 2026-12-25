<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Agenda Animada" width="100%"></a>

# 🎤 Agenda Animada · Flyers de shows em motion

![Status](https://img.shields.io/badge/Modelo_aprovado-22ff88?style=for-the-badge&labelColor=0a0720)
![C](https://img.shields.io/badge/C-OpenMP-A8B9CC?logo=c&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Python](https://img.shields.io/badge/Python-NumPy-3776AB?logo=python&logoColor=white&style=for-the-badge&labelColor=0a0720)
![Three.js](https://img.shields.io/badge/Three.js-000000?logo=threedotjs&logoColor=white&style=for-the-badge&labelColor=0a0720)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?logo=ffmpeg&logoColor=white&style=for-the-badge&labelColor=0a0720)

> **Repositório vitrine.** O motor é privado. Aqui estão o case, o roteiro, os arquivos usados e as decisões de edição.

---

## 🏆 Case · agenda de shows em motion para artistas

Agenda do mês em vídeo vertical para cantores, DJs, bandas e casas de show postarem no Reels, no TikTok e no status. O modelo do cartaz de papel com a jaqueta rabiscada foi **aprovado como base das próximas agendas**, e já há artistas interessados.

O formato segue o que os artistas realmente postam: a capa com o artista, a lista completa de shows e o vídeo passando **duas vezes no mesmo arquivo**, com a música do artista corrida, sem nenhum corte.

---

## 🗺️ Roteiro

<img src="docs/roteiro.svg" alt="Roteiro de 28,3 segundos: apresentação, mergulho pela lente no drop, lista com marcador, volta rebobinando e segunda passada" width="100%">

* **Quadro 0 é a capa pronta,** para virar a miniatura no feed. No quadro seguinte a tela esvazia e tudo se monta de novo.
* **Entrada pela lente dos óculos** do artista no exato momento do drop: a lista de shows está dentro dela.
* **Marcador passando por todos os shows** antes de voltar, com tempo para ler cada linha.
* **Volta rebobinando o mesmo filme** de trás para a frente, com velocidade contínua: nada pula, nada trava e nenhum clarão esconde a emenda. Uma segunda opção de volta, com clarão no compasso, fica pronta para o cliente escolher.

---

## 📂 Os arquivos de cada agenda

| Arquivo que chega | O que vira no vídeo |
|---|---|
| 📸 **Foto do artista** | Recortada em 4K e com um mapa de relevo, para a câmera girar em volta dela em 2,5D |
| 🖊️ **Versão da foto com os desenhos** | Alinhada à primeira: a diferença entre as duas vira a camada que desenha sozinha na jaqueta |
| 📅 **Lista de shows** | Dia, cidade e estado de cada data, conferidos letra por letra |
| 🎵 **Música do artista** | O drop é medido no grave e a apresentação é montada para terminar exatamente nele |
| 🏷️ **Logo do artista e das produtoras** | Pequenos, ao lado da lista |
| 🧻 **Texturas de papel, giz, rabisco e tinta** | Biblioteca própria, reaproveitada nas próximas agendas sem repetir a arte |

---

## ⚙️ O motor

* **Render em C com OpenMP**, chamado pelo Python, com perspectiva, relevo, separação de cor e borrão de movimento de 30 amostras por quadro.
* **Tremor de tela** com ruído de 15 e 27 Hz: cresce até 25 px na chegada ao rosto, dá um tranco de 54 px no drop e some antes da lista para não atrapalhar a leitura.
* **Drop acertado em 10 ms:** energia do grave (35 a 120 Hz) medida na música inteira, conferida contra o original.
* **Volta conferida por número:** a diferença entre quadros vizinhos é medida no trecho todo, e nenhum quadro pode ficar parado.
* **Prova antes do render:** quadros soltos nos momentos críticos e, depois, o vídeo inteiro em 10 partes, cerca de 20 minutos por versão.

---

## 🎨 Outros estilos

| Estilo | Como é |
|---|---|
| 🧸 **Mundo 3D com física** | Cena em Three.js com física: letras do nome caem e quicam, dominós em cadeia, trem com um show por vagão e painel final com a agenda completa |
| ✂️ **Colagem com cortes na batida** | Cartaz grunge com tinta inundando a tela e o dia gigante batendo no ritmo |
| 🎄 **Tema do mês** | Uma ideia por mês ligada ao artista (Natal, São João, verão), sempre com arte original e sem personagem de estúdio |

---

## 📋 O que o artista manda

1. Uma foto (ou um vídeo de 4 a 5 s) com boa luz e o artista olhando para a câmera.
2. Nome artístico, mês e a lista de shows.
3. Logo e a música que ele quer usar.

## 🛠️ Ferramentas

`C` • `OpenMP` • `Python` • `NumPy` • `Three.js` • `FFmpeg` • `Pillow`

---

<div align="center">

### 💬 Quer a sua agenda do mês animada?

Cantores, DJs, bandas, casas de show e produtoras.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20a%20agenda%20animada%20no%20GitHub%20e%20quero%20saber%20mais."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20a%20agenda%20animada%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
