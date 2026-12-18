# SFX Studio

Editor e sintetizador de efeitos sonoros que roda inteiro no navegador e exporta WAV. Um único arquivo HTML, sem instalação, sem servidor e sem dependências.

*[English version below](#english)*

![SFX Studio no tema escuro](docs/screenshot-dark.png)

## Usar

Abra `index.html` em um navegador moderno (Chrome, Edge, Firefox ou Safari). Funciona também offline e a partir do disco. Se publicar o repositório no GitHub Pages, a ferramenta fica disponível por um link.

Nenhum áudio sai do seu computador: decodificação, efeitos e exportação acontecem localmente com a Web Audio API.

## O que faz

**Fontes de áudio**

- Abre WAV, MP3, OGG, M4A e FLAC (conforme o suporte do navegador), por clique ou arrastando o arquivo para a janela.
- Gerador de efeitos com 9 predefinições (moeda, laser, explosão, power-up, impacto, pulo, blip, alarme, aleatório). Cada clique sorteia uma variação nova; 15 parâmetros ajustáveis (onda, frequência, deslize, envelope, punch, vibrato, arpejo, filtro com varredura).

**Edição**

- Corte arrastando na onda, com alças, campos numéricos, teclado e aparar silêncio automático.
- Ganho, normalização por pico (−1 dBFS) ou por loudness (LUFS, ITU-R BS.1770) e limitador suave.
- Fades de entrada e saída e cauda de silêncio para eco e reverb terminarem.
- Velocidade com ou sem preservar o tom (WSOLA) e tom em semitons com ou sem preservar a duração.
- Inversão e conversão para mono.

**Efeitos** (encadeáveis, com ordem ajustável)
Equalizador, filtro, distorção (5 predefinições), bitcrush, modulação em anel, tremolo, vibrato, chorus, flanger, phaser, compressor, eco e reverb.

**Fluxo de trabalho**

- Prévia com comparação A/B (com e sem efeitos), loop, medidor de pico e LUFS e indicação de clipping.
- Desfazer e refazer (até 60 passos) e "Consolidar" para transformar o resultado em nova origem e encadear edições.
- Predefinições de cadeia prontas e próprias, com importação e exportação em JSON.
- Exportação em WAV 16 ou 24 bits PCM ou 32 bits float, em 48, 44,1, 32, 22,05 ou 16 kHz.
- Interface em português e inglês, tema claro, escuro ou do sistema, layout para celular e navegação por teclado.

## Atalhos

| Tecla | Ação |
|---|---|
| Espaço | Tocar ou pausar |
| Esc | Parar |
| L | Loop |
| B | Comparar com e sem efeitos |
| I / O | Marcar início ou fim do corte na posição de reprodução |
| G | Nova variação da última predefinição do gerador |
| Ctrl+Z / Ctrl+Shift+Z | Desfazer / refazer |
| Ctrl+E | Exportar WAV |
| ← → | Com a onda em foco, move o início do corte (Shift: o fim) |
| ? | Ajuda |

Duplo clique em qualquer controle deslizante volta ao valor padrão.

## Privacidade e armazenamento

A ferramenta não faz requisições de rede. Preferências (idioma, tema, formato de exportação) e predefinições próprias ficam no `localStorage` do navegador. Use "Exportar JSON" para fazer backup das predefinições.

## Limitações conhecidas

- Arquivos decodificados são convertidos para a taxa de amostragem do dispositivo de áudio do navegador; escolha a taxa na exportação.
- O processamento roda na thread principal; arquivos longos (vários minutos) podem demorar alguns segundos para atualizar a prévia.
- A medição de loudness usa a filtragem K e o gating da ITU-R BS.1770-4; para clipes menores que 400 ms, usa o clipe inteiro como um único bloco.

## Roteiro

A próxima versão vai integrar geração de efeitos por modelos de IA locais (via ComfyUI), camadas para montar efeitos a partir de várias fontes e exportação pronta para jogos com metadados de procedência.

## Licença

[MIT](LICENSE).

---

<a id="english"></a>

## English

SFX Studio is a sound-effect editor and synthesizer that runs entirely in the browser and exports WAV. It is a single HTML file with no install, no server and no dependencies.

![SFX Studio in the light theme](docs/screenshot-light.png)

**Use it:** open `index.html` in a modern browser. It works offline and from disk, and can be hosted on GitHub Pages. No audio ever leaves your computer.

**Features**

- Open WAV, MP3, OGG, M4A and FLAC, or synthesize a sound with the built-in generator (9 presets, 15 parameters).
- Trim by dragging on the waveform, set gain, normalize by peak or loudness (LUFS, ITU-R BS.1770), add fades and a reverb tail, change speed and pitch independently, reverse and downmix to mono.
- 13 chainable, reorderable effects: EQ, filter, distortion, bitcrush, ring modulator, tremolo, vibrato, chorus, flanger, phaser, compressor, echo and reverb.
- A/B comparison, loop, peak and LUFS meter, undo and redo, commit-to-source for chained edits, and chain presets with JSON import and export.
- Export 16 or 24-bit PCM or 32-bit float WAV at 48, 44.1, 32, 22.05 or 16 kHz.
- Portuguese and English UI, light, dark or system theme, mobile layout and keyboard shortcuts (press `?` in the app).

**License:** [MIT](LICENSE).
