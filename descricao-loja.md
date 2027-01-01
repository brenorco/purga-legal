Em toda impressão com mais de uma cor, a impressora limpa o bico numa torre que vai para o lixo. O **PurgaLEGaL** imprime essa torre como **blocos de encaixar**. A sua peça e as trocas de cor continuam iguais.

*English version below.*

## O que ele faz
- **Mesma medida sempre**: as peças são feitas para encaixar nas de outras impressões, em qualquer impressora.
- **Desenho 3D das peças** numa aba do OrcaSlicer, andar por andar.
- **Confere antes**: o painel diz o que falta ajustar e tem o botão "Arrumar para mim".
- **Decide sozinho**: se não compensa (peça fina, torre pequena), sai a torre normal e ele diz o motivo.
- **Em português e inglês**: acompanha o idioma do OrcaSlicer, ou você escolhe na aba.
- **Não usa a internet.**

## Exemplo: um pinguim de 4 cores
![O pinguim, a torre de purga que ele gera, os andares separados e uma poltrona montada com as mesmas peças](imagens/exemplo-montagem.png)

Nesta impressão, a torre de purga vira estas 6 peças:

![1 bloco 1×4, 2 blocos 2×4, 2 blocos 2×2 e 1 bloco médio 2×4, com as medidas](imagens/exemplo-pecas.png)

- Os desenhos vêm de um fatiamento real (Bambu Lab A1, camada de 0,16 mm). Ainda não são fotos de peças impressas.
- A torre em peças usa 24,1 g; a normal usaria 22,9 g.
- As cores dos blocos no desenho só separam uma peça da outra. Na impressão, elas saem misturadas.
- As peças mudam conforme o modelo, a impressora e os ajustes.
- Para testar, baixe o [pinguim em 3MF](https://github.com/brenorco/purga-legal/raw/main/exemplo/pinguim-4-cores.3mf), um projeto do OrcaSlicer para a Bambu Lab A1, já com as 4 cores. Com outros ajustes ou outra impressora, as peças da torre mudam.

## Como usar
1. Ligue a torre de purga (Processo > Multimaterial).
2. Abra a aba **PurgaLEGaL** e clique em **Ligar os blocos**.
3. Confira o lugar da torre na mesa e fatie.
4. Nas Bambu Lab, as peças entram ao fatiar. Nas outras marcas, entram ao exportar ou enviar.
5. Depois de imprimir, separe os andares com a mão.

## Do que precisa
OrcaSlicer 2.5 ou mais novo, bico de 0,4 mm, 2 cores ou mais do mesmo tipo de filamento, camada de 0,08 a 0,28 mm e primeira camada de 0,12 a 0,35 mm.

**Recomendado: OrcaSlicer 2.6.0 ou mais novo**, assim que for lançado (hoje está em desenvolvimento). A correção que mostra as peças na prévia em todas as marcas já foi [proposta ao Orca](https://github.com/OrcaSlicer/OrcaSlicer/pull/17513), mas ainda não foi aceita. Na 2.5 o plugin funciona, só que sem essa prévia fora da Bambu Lab.

## Bom saber
- **Ainda em teste.** Foi fatiado com perfis de Bambu Lab, Snapmaker, Anycubic, Creality, Flashforge, Prusa, Qidi, Sovol e Voron, mas ainda não foi impresso. Comece por uma peça pequena.
- No OrcaSlicer 2.5.5 e anteriores, a prévia só mostra as peças nas impressoras Bambu Lab. Nas outras, use "Ver os blocos antes de exportar".
- As cores saem misturadas, e o encaixe varia com a impressora e o filamento.
- Não use junto com o plugin OrcaBricks: deixe só um ligado.

## Acessos e licença
- Lê o arquivo que você acabou de fatiar e troca só a torre de purga. Guarda os ajustes na pasta que o Orca reserva para o plugin. Não usa a internet, não fala com a impressora e não coleta dados.
- Licença MIT: pode usar, copiar e modificar, mantendo os avisos de autoria.
- Dúvida ou problema, inclusive de segurança: avise no [GitHub](https://github.com/brenorco/purga-legal/issues) ou no Instagram.

## Autor e créditos
Criado por **Breno Corrêa**. Instagram: [@reisda3d](https://www.instagram.com/reisda3d). Código: [github.com/brenorco/purga-legal](https://github.com/brenorco/purga-legal).

- **Feito no PurgaLEGaL:** a medida padrão das peças, as conferências antes e depois de fatiar, a decisão de quando compensa, a aba, o painel, o desenho 3D, a ajuda e os idiomas.
- **Aproveitado do [OrcaBricks](https://github.com/Xalies/OrcaBricks):** só a parte que divide a torre em blocos no arquivo de impressão, de Sonny Gilbert "Xalies" (licença MIT), adaptada para manter sempre a mesma medida.

Projeto independente, sem ligação com o OrcaBricks, com o OrcaSlicer ou com marcas de brinquedos.

---

# English

In every print with more than one color, the printer cleans the nozzle on a tower that becomes waste. **PurgaLEGaL** prints that tower as **stackable blocks**. Your model and its color changes stay the same.

## What it does
- **Always the same size**: the pieces are made to fit the ones from other prints, on any printer.
- **3D drawing of the pieces** in an OrcaSlicer tab, level by level.
- **Checks first**: the panel tells you what is missing and has a "Fix it for me" button.
- **Decides by itself**: if it is not worth it (thin model, small tower), the normal tower is printed and it tells you why.
- **In English and Portuguese**: it follows the OrcaSlicer language, or you choose it in the tab.
- **Does not use the internet.**

## Example: a 4-color penguin
![The penguin, the prime tower it produces, the separated levels and an armchair built from the same pieces](imagens/exemplo-montagem-en.png)

In this print, the prime tower becomes these 6 pieces:

![1 block 1×4, 2 blocks 2×4, 2 blocks 2×2 and 1 medium block 2×4, with their sizes](imagens/exemplo-pecas-en.png)

- The drawings come from a real slice (Bambu Lab A1, 0.16 mm layers). They are not photos of printed pieces yet.
- The tower made of pieces uses 24.1 g; the normal one would use 22.9 g.
- The block colors in the drawing just tell the pieces apart. In the print they come out mixed.
- The pieces change with the model, the printer and the settings.
- To try it, download the [penguin 3MF](https://github.com/brenorco/purga-legal/raw/main/exemplo/pinguim-4-cores.3mf), an OrcaSlicer project for the Bambu Lab A1 with the 4 colors already set. With other settings or another printer, the tower pieces change.

## How to use it
1. Turn on the prime tower (Process > Multimaterial).
2. Open the **PurgaLEGaL** tab and click **Turn blocks on**.
3. Check where the tower sits on the plate and slice.
4. On Bambu Lab printers the pieces are added when you slice. On other brands, when you export or send.
5. After printing, separate the levels by hand.

## What you need
OrcaSlicer 2.5 or newer, a 0.4 mm nozzle, 2 or more colors of the same filament type, layer height from 0.08 to 0.28 mm and first layer from 0.12 to 0.35 mm.

**Recommended: OrcaSlicer 2.6.0 or newer**, once it is released (it is still in development). The fix that shows the pieces in the preview for every brand has been [proposed to Orca](https://github.com/OrcaSlicer/OrcaSlicer/pull/17513) but not accepted yet. The plugin works on 2.5, just without that preview outside Bambu Lab.

## Good to know
- **Still being tested.** It was sliced with Bambu Lab, Snapmaker, Anycubic, Creality, Flashforge, Prusa, Qidi, Sovol and Voron profiles, but not printed yet. Start with a small model.
- In OrcaSlicer 2.5.5 and earlier, the preview only shows the pieces on Bambu Lab printers. On others, use "See the blocks before exporting".
- The colors come out mixed, and the fit varies with the printer and the filament.
- Do not use it together with the OrcaBricks plugin: keep only one on.

## Access and license
- It reads the file you just sliced and replaces only the prime tower. It keeps its settings in the folder Orca reserves for the plugin. It does not use the internet, talk to the printer or collect data.
- MIT license: you can use, copy and modify it, keeping the copyright notices.
- Questions or problems, including security ones: tell us on [GitHub](https://github.com/brenorco/purga-legal/issues) or Instagram.

## Author and credits
Created by **Breno Corrêa**. Instagram: [@reisda3d](https://www.instagram.com/reisda3d). Code: [github.com/brenorco/purga-legal](https://github.com/brenorco/purga-legal).

- **Made for PurgaLEGaL:** the standard piece size, the checks before and after slicing, the decision on when it is worth it, the tab, the panel, the 3D drawing, the help and the languages.
- **Reused from [OrcaBricks](https://github.com/Xalies/OrcaBricks):** only the part that splits the tower into blocks in the print file, by Sonny Gilbert "Xalies" (MIT license), adapted to always keep the same size.

Independent project, not affiliated with OrcaBricks, OrcaSlicer or any toy brand.
