<a href="https://heitorfmelo.github.io"><img src="./assets/banner.svg" alt="Vídeos Imobiliários" width="100%"></a>

# 🏢 Vídeos Imobiliários · Edição para corretores, imobiliárias e construtoras

![Status](https://img.shields.io/badge/Em_uso_em_S%C3%A3o_Paulo-22ff88?style=for-the-badge&labelColor=0a0720)
![Blender](https://img.shields.io/badge/Blender-Python-F5792A?logo=blender&logoColor=white&style=for-the-badge&labelColor=0a0720)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?logo=ffmpeg&logoColor=white&style=for-the-badge&labelColor=0a0720)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white&style=for-the-badge&labelColor=0a0720)

> **Repositório vitrine.** O motor e os arquivos dos projetos são privados. Aqui estão o case, os arquivos usados em cada vídeo e as decisões de edição. Os quadros são do vídeo aprovado, sem a apresentadora e sem o nome do empreendimento.

---

## 🏆 Case de sucesso · lançamento residencial na Zona Sul de São Paulo

Vídeo vertical de **61 s** para anúncio de um lançamento, feito para um corretor a partir do book do empreendimento, das tomadas de drone e da gravação da corretora no celular. **Aprovado pelo cliente e hoje em uso por uma empresa de São Paulo.**

O que pedia um estúdio de animação e semanas de produção sai de um motor próprio: o prédio aparece montando andar por andar sobre o terreno filmado, a câmera entra na maquete até a planta do apartamento e o entorno aparece no mapa, categoria por categoria.

Foram **8 versões revisadas com o cliente** até a aprovação. Cada correção dele virou uma regra do motor, e o próximo vídeo já começa de onde este terminou.

---

## 📸 Telas

<img src="docs/telas/predio_no_drone.jpg" alt="Terreno contornado, prédio montando andar por andar e prédio pronto sobre a filmagem do drone" width="100%">

<img src="docs/telas/maquete_e_planta.jpg" alt="Maquete 3D, câmera entrando na torre e planta do apartamento com os cômodos nomeados" width="100%">

<img src="docs/telas/mapa_por_categoria.jpg" alt="Mapa do entorno por categoria, com nome e tempo de cada ponto" width="100%">

<img src="docs/telas/letreiros_e_renders.jpg" alt="Letreiro preso à rodovia filmada e imagens do book com profundidade" width="100%">

<sub>Quadros reais do vídeo entregue. Maquete, planta e mapa são ilustrativos, como avisado no próprio vídeo.</sub>

---

## 📂 Os arquivos de cada vídeo

| Arquivo que chega | O que vira no vídeo |
|---|---|
| 📘 **Book do empreendimento (PDF)** | As perspectivas viram cenas com profundidade; a implantação dá a posição e a pegada do prédio no lote; o FAQ dá as medidas e o número de pavimentos; as plantas viram a planta em 3D; o mapa vira o mapa por categoria; preço e condições são conferidos letra por letra |
| 🚁 **Tomadas de drone do terreno** | A base do prédio em 3D: a câmera do drone é rastreada quadro a quadro e calibrada pelos cantos do lote e pela altura de uma torre vizinha |
| 📱 **Gravação da corretora no celular** | Vem em HDR do iPhone e é convertida para as redes; ela é recortada quadro a quadro para as palavras grandes passarem atrás dela |
| 🎞️ **Takes do próprio cliente** | Quando ele manda um trecho melhor (ex.: a rodovia), o take dele entra no lugar do meu, estabilizado e em câmera lenta suave |
| 🎙️ **Narração** | Transcrita palavra por palavra; cada corte cai no silêncio medido da voz, nunca no meio de uma palavra |
| 🎵 **Trilha e efeitos** | Mixados abaixo da voz, com versão com e sem trilha para o anúncio |

---

## ⚙️ Como o vídeo é montado

1. **Ficha do empreendimento.** Nome, endereço, metragens, preço, distâncias e @ só com o que o cliente confirmou. Todo texto da tela sai dela.
2. **Rastreamento do drone.** Poses da câmera quadro a quadro, para o prédio ficar preso ao terreno sem escorregar.
3. **Prédio por código.** Modelo 3D gerado em Python dentro do Blender, um objeto por pavimento, com varandas, esquadrias, cobertura e as cores do book. Renderizado com sombra real na direção do sol do vídeo.
4. **Maquete até a planta.** A câmera aproxima da torre, os pavimentos de cima saem antes de ela descer e a planta do book vira paredes em 3D, com os cômodos mobiliados e nomeados.
5. **Imagens do book com profundidade.** Cada perspectiva é separada em camadas com o fundo reconstruído, para a câmera andar sem esticar nada.
6. **Mapa por categoria.** Mobilidade, educação e saúde, compras e lazer, cada ponto com nome e tempo de carro e tempo de leitura na tela.
7. **Letras com acabamento de cinema.** Um só sistema tipográfico no vídeo inteiro, letras atrás da apresentadora, nomes dos lugares em cima dos próprios lugares.
8. **Som.** Voz na frente, efeitos de 20 a 28 dB abaixo dela e diferentes entre si, volume final no padrão das redes.
9. **Conferência.** O vídeo inteiro revisado em folhas a cada 0,33 s, área segura do anúncio, textos letra por letra e áudio medido antes de entregar.

---

## 📊 O vídeo aprovado em números

| | |
|---|---|
| ⏱️ Duração | 61 s, com tempo para ler o mapa e a planta |
| 🖥️ Formato | 1080×1920, 30 quadros por segundo (1.835 quadros) |
| 🔊 Volume | −14,8 LUFS, no padrão das redes |
| 🎵 Entrega | duas versões: com trilha e sem trilha (voz + efeitos) |
| 🧱 Render 3D | cerca de 20 s por quadro no prédio e de 25 a 40 s por quadro na maquete |
| 🔁 Revisões | 8 versões até a aprovação |

---

## 🎬 Formatos que eu faço

| Formato | Para quê |
|---|---|
| 🗣️ **Corretor com letras grandes em volta** | Gravação de celular virando anúncio: as palavras-chave aparecem atrás da pessoa |
| 🏗️ **Prédio no terreno** | Lançamento ainda no terreno: o prédio monta sobre o drone e a câmera entra até a planta |
| 🚁 **Drone com letreiros** | Nome de ruas, estações e shoppings presos aos lugares filmados |
| 📋 **Lista de dicas** | Corretor falando, lista numerada e uma janela com a prova de cada item |
| 🖼️ **Fotos viram filme** | 6 a 10 fotos do imóvel viram um passeio com movimento, sem deformar nada |
| 🎥 **Mini-filme de alto padrão** | Material gravado em boa câmera montado como trailer de cinema |

Serve também para loteamentos, construtoras acompanhando obra, hotéis e eventos.

---

## 🛠️ Ferramentas

`Blender (Python)` • `Cycles` • `Python` • `NumPy` • `OpenCV` • `FFmpeg` • `Whisper` • `Pillow`

---

<div align="center">

### 💬 Quer um vídeo assim para o seu lançamento?

Corretores, imobiliárias, construtoras e loteamentos: me mande o book e as tomadas do drone.

<a href="https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20os%20v%C3%ADdeos%20imobili%C3%A1rios%20no%20GitHub%20e%20quero%20saber%20mais."><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/whatsapp.svg" alt="Falar no WhatsApp" height="56"></a>
<a href="https://heitorfmelo.github.io"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/portfolio.svg" alt="Portfólio 3D" height="56"></a>
<a href="https://github.com/heitorfmelo"><img src="https://raw.githubusercontent.com/heitorfmelo/heitorfmelo/main/assets/btn/github.svg" alt="Todos os produtos" height="56"></a>

**[💬 Chamar no WhatsApp](https://wa.me/5579998500905?text=Ol%C3%A1%20Heitor%21%20Vi%20os%20v%C3%ADdeos%20imobili%C3%A1rios%20no%20GitHub%20e%20quero%20saber%20mais.) · [🌐 Abrir o portfólio 3D](https://heitorfmelo.github.io) · [🧊 Ver todos os produtos](https://github.com/heitorfmelo)**

<sub>© Nexora Team · Heitor Freitas Melo · Todos os direitos reservados. Repositório vitrine: o código-fonte não é público.</sub>

</div>
