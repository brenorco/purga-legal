# PurgaLEGaL

![Ícone do PurgaLEGaL](imagens/icone.png)

Em toda impressão com mais de uma cor, a impressora limpa o bico numa torre que vai para o lixo. O **PurgaLEGaL** imprime essa torre como **pecinhas de encaixar**. A sua peça e as trocas de cor continuam iguais.

## O que ele faz
- **Mesma medida sempre**: as peças são feitas para encaixar nas de outras impressões, em qualquer impressora.
- **Desenho 3D das peças** numa aba do OrcaSlicer, andar por andar.
- **Confere antes**: o painel diz o que falta ajustar e tem o botão "Arrumar para mim".
- **Decide sozinho**: se não compensa (peça fina, torre pequena), sai a torre normal e ele diz o motivo.
- **Painel e ajuda em português.** Não usa a internet.

## Exemplo: um pinguim de 4 cores
![O pinguim, a torre de purga que ele gera, os andares separados e uma poltrona montada com as mesmas peças](imagens/exemplo-montagem.png)

Nesta impressão, a torre de purga vira estas 6 peças:

![1 tijolo 1×4, 2 tijolos 2×4, 2 tijolos 2×2 e 1 tijolo médio 2×4, com as medidas](imagens/exemplo-pecas.png)

- Os desenhos vêm de um fatiamento real (Bambu Lab A1, camada de 0,16 mm). Ainda não são fotos de peças impressas.
- A torre em peças usa 24,1 g; a normal usaria 22,9 g.
- As cores dos tijolos no desenho só separam uma peça da outra. Na impressão, elas saem misturadas.
- As peças mudam conforme o modelo, a impressora e os ajustes.
- Para testar, baixe o [pinguim em 3MF](https://github.com/brenorco/purga-legal/raw/main/exemplo/pinguim-4-cores.3mf) e escolha um filamento para cada parte.

## Como usar
1. Ligue a torre de purga (Processo > Multimaterial).
2. Abra a aba **PurgaLEGaL** e clique em **Ligar os tijolos**.
3. Confira o lugar da torre na mesa e fatie.
4. Nas Bambu Lab, as peças entram ao fatiar. Nas outras marcas, entram ao exportar ou enviar.
5. Depois de imprimir, separe os andares com a mão.

## Do que precisa
OrcaSlicer 2.5 ou mais novo, bico de 0,4 mm, 2 cores ou mais do mesmo tipo de filamento, camada de 0,08 a 0,28 mm e primeira camada de 0,12 a 0,35 mm.

**Recomendado: OrcaSlicer 2.6.0 ou mais novo**, assim que for lançado (hoje está em desenvolvimento). A correção que mostra as peças na prévia em todas as marcas já foi [proposta ao Orca](https://github.com/OrcaSlicer/OrcaSlicer/pull/17513), mas ainda não foi aceita. Na 2.5 o plugin funciona, só que sem essa prévia fora da Bambu Lab.

## Bom saber
- **Ainda em teste.** Foi fatiado com perfis de Bambu Lab, Snapmaker, Anycubic, Creality, Flashforge, Prusa, Qidi, Sovol e Voron, mas ainda não foi impresso. Comece por uma peça pequena.
- No OrcaSlicer 2.5.5 e anteriores, a prévia só mostra as peças nas impressoras Bambu Lab. Nas outras, use "Ver os tijolos antes de exportar".
- As cores saem misturadas, e o encaixe varia com a impressora e o filamento.
- Não use junto com o plugin OrcaBricks: deixe só um ligado.

## Acessos e licença
- Lê o arquivo que você acabou de fatiar e troca só a torre de purga. Guarda os ajustes na pasta que o Orca reserva para o plugin. Não usa a internet, não fala com a impressora e não coleta dados.
- Licença MIT: pode usar, copiar e modificar, mantendo os avisos de autoria.
- Dúvida ou problema, inclusive de segurança: avise no [GitHub](https://github.com/brenorco/purga-legal/issues) ou no Instagram.

## In English
PurgaLEGaL prints the multicolor prime tower as stackable bricks instead of waste, always in the same size. Panel and help are in Portuguese. Sliced with many printer profiles, not printed yet: start with a small part.

## Autor e crédito
Feito por **Breno Corrêa**. Instagram: [@reisda3d](https://www.instagram.com/reisda3d). Código: [github.com/brenorco/purga-legal](https://github.com/brenorco/purga-legal).

Baseado no [OrcaBricks](https://github.com/Xalies/OrcaBricks), de Sonny Gilbert "Xalies" (licença MIT), com mudanças. Projeto independente, sem ligação com o OrcaBricks, com o OrcaSlicer ou com marcas de brinquedos.

![Aba do PurgaLEGaL com o desenho das peças](imagens/tela.png)

## Instalar
Pela loja do OrcaSlicer (Arquivo > Plugins), que avisa quando há versão nova. Ou baixe `purga_legal_any.py` e use Arquivo > Plugins > instalar plugin local.

## Licença
MIT. O texto completo, com a licença do OrcaBricks, está em [LICENSE](LICENSE).
