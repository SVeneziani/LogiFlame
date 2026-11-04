# LogiFlame

![LogiFlame — completed working prototype](Foto/IMG_3559.jpeg)

[Progetto PCBWay e ordine delle schede](https://www.pcbway.com/project/shareproject/LogiFlame_Analog_LED_Flame_Effect_Without_a_Microcontroller_bb357984.html)

**Una fiammella analogica: tre timer, nessun microcontrollore e nessun firmware.**

Progetto di **Sergio Veneziani**, nato dagli esperimenti con i NE555 e diventato una piccola scheda SMD con contenitore dedicato.

Tre oscillatori a frequenze differenti vengono miscelati con pesi diversi e filtrati. Un operazionale dell’LM324, insieme al transistor D882 e alla resistenza di misura, regola la corrente del LED. L’effetto sembra irregolare, ma non è un generatore di vera casualità.

## Stato del progetto

Il PCB realizzato e assemblato dall’autore ha funzionato alla prima accensione il 27 ottobre 2026. Il montaggio finale comprende batteria ricaricabile, modulo esterno di carica/alimentazione USB-C, interruttore e contenitore traslucido.

**L’ingresso previsto della scheda è 5 V stabilizzati.** Il funzionamento sperimentato a 3,7 V non è garantito dalle specifiche dei NE555 bipolari. Il consumo osservato dall’autore è intorno a 50 mA variabili: non è una misura certificata della media e non permette da solo di garantire un’autonomia.

[Fotografie della realizzazione](Foto/README.md)

## Cosa trovi qui

- [Progetto KiCad](hardware/kicad/), schema e PCB modificabili.
- [Distinta componenti](hardware/BOM.csv), estratta dallo schema attuale.
- [Schema in SVG](docs/LogiFlame.svg).
- [Gerber originali](hardware/gerber/) e ZIP dell’ordine.
- [File del contenitore](enclosure/), Fusion, STEP e STL.
- [Note tecniche](docs/HARDWARE.md) e rapporti di verifica.

Sono usati tre NE555 SOIC-8, un LM324 SOIC-14, un D882 SOT-89 e passivi prevalentemente 0402. Il bulb esterno è nominalmente da 3 V / 200 mA: il circuito lo pilota a una corrente inferiore, variabile con l’effetto.

Prima di riprodurlo, leggere le note sul pinout del D882, sulla potenza della resistenza da 1 ohm e sui file di fabbricazione. Il modulo batteria/caricatore è separato dal circuito e il suo modello esatto deve ancora essere documentato.

## Crediti e licenza

Progettazione, PCB, assemblaggio, contenitore e prove: **Sergio Veneziani**. Assistenza allo sviluppo e alla ricerca guasti: OpenAI ChatGPT/Codex.

Contributi originali al progetto condivisi con **CC BY-NC-SA 4.0**, come LogiVOX: attribuzione, uso non commerciale e condivisione delle modifiche distribuite con la stessa licenza. Per uso commerciale serve un accordo separato. Vedere [LICENSE.md](LICENSE.md).
