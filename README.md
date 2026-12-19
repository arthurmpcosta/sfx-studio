# SFX Studio

Editor e sintetizador de efeitos sonoros que roda inteiro no navegador e exporta WAV. Um único arquivo HTML, sem instalação, sem servidor e sem dependências.

*[English version below](#english)*

![SFX Studio no tema escuro](docs/screenshot-dark.png)

## Usar

Abra `index.html` em um navegador moderno (Chrome, Edge, Firefox ou Safari). Funciona também offline e a partir do disco. Se publicar o repositório no GitHub Pages, a ferramenta fica disponível por um link.

Nenhum áudio sai do seu computador: decodificação, efeitos e exportação acontecem localmente com a Web Audio API. A geração por IA também é local, no seu ComfyUI.

## O que faz

**Fontes de áudio**

- Abre WAV, MP3, OGG, M4A e FLAC (conforme o suporte do navegador), por clique ou arrastando o arquivo para a janela.
- Geração por IA local via [ComfyUI](https://github.com/comfyanonymous/ComfyUI): descreva o som e receba vários candidatos para ouvir, comparar e levar ao editor (detalhes abaixo).
- Sintetizador com 9 predefinições (moeda, laser, explosão, power-up, impacto, pulo, blip, alarme, aleatório). Cada clique sorteia uma variação nova; 15 parâmetros ajustáveis (onda, frequência, deslize, envelope, punch, vibrato, arpejo, filtro com varredura).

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

## Geração por IA local (ComfyUI)

![Painel de IA local com candidatos gerados](docs/screenshot-ai.png)

O SFX Studio conversa com um ComfyUI rodando no seu computador. Ele foi testado com o workflow **Stable Audio 3.0 Medium Base**, mas aceita outros workflows de áudio em formato API.

1. **Inicie o ComfyUI liberando o navegador.** Na instalação portátil ou manual, acrescente `--enable-cors-header "*"` ao comando de inicialização (por exemplo, no fim da linha de `run_nvidia_gpu.bat`). No ComfyUI Desktop, procure a opção de cabeçalho CORS nas configurações do servidor.
2. **Exporte o workflow em formato API:** no ComfyUI, abra o workflow e use *Workflow → Exportar (API)*.
3. **No SFX Studio,** clique em *Gerar → IA local*, carregue o `.json` (ou arraste para a janela) e conecte. O workflow e o endereço ficam salvos no navegador.

A cada pedido o SFX Studio preenche no workflow a descrição, a duração, a categoria (SFX ou One-shot), a reescrita da descrição pelo modelo de texto e uma seed diferente por candidato. A saída é trocada por FLAC, sem perda, e o prompt reescrito é capturado. O arquivo original do workflow não é alterado.

Ao exportar, a opção de ficha de procedência salva um `.json` ao lado do WAV com a origem do som (arquivo, sintetizador ou modelo, com workflow, prompt e seed), as edições aplicadas e as medições de pico e LUFS.

**Notas**

- Os modelos de áudio entendem melhor descrições em inglês.
- Se aparecer o erro `Unsupported Flash Attention tensor strides`, é um problema conhecido do ComfyUI no modelo de texto (Qwen 3.5) que reescreve a descrição. Desmarque *Reescrever descrição* e gere de novo; a descrição vai direto para o modelo de áudio.
- Se o SFX Studio estiver aberto pelo GitHub Pages, o navegador pode pedir permissão para acessar a rede local. Abrir o `index.html` a partir do disco evita isso.
- Verifique a licença do modelo que você usar antes de distribuir os sons gerados.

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
| Ctrl+Enter | Na descrição da IA local, gerar os candidatos |
| ? | Ajuda |

Duplo clique em qualquer controle deslizante volta ao valor padrão.

## Privacidade e armazenamento

A ferramenta não faz requisições de rede. Preferências (idioma, tema, formato de exportação) e predefinições próprias ficam no `localStorage` do navegador. Use "Exportar JSON" para fazer backup das predefinições.

## Limitações conhecidas

- Arquivos decodificados são convertidos para a taxa de amostragem do dispositivo de áudio do navegador; escolha a taxa na exportação.
- O processamento roda na thread principal; arquivos longos (vários minutos) podem demorar alguns segundos para atualizar a prévia.
- A medição de loudness usa a filtragem K e o gating da ITU-R BS.1770-4; para clipes menores que 400 ms, usa o clipe inteiro como um único bloco.

## Roteiro

Próximos passos: camadas para montar um efeito a partir de várias fontes, exportação pronta para jogos (variações, calibração por função sonora) e integração com outras ferramentas de produção de jogos.

## Licença

[MIT](LICENSE).

---

<a id="english"></a>

## English

SFX Studio is a sound-effect editor and synthesizer that runs entirely in the browser and exports WAV. It is a single HTML file with no install, no server and no dependencies.

![SFX Studio in the light theme](docs/screenshot-light.png)

**Use it:** open `index.html` in a modern browser. It works offline and from disk, and can be hosted on GitHub Pages. No audio ever leaves your computer.

**Features**

- Open WAV, MP3, OGG, M4A and FLAC, synthesize a sound with the built-in generator (9 presets, 15 parameters), or generate candidates with a local AI model through ComfyUI.
- Trim by dragging on the waveform, set gain, normalize by peak or loudness (LUFS, ITU-R BS.1770), add fades and a reverb tail, change speed and pitch independently, reverse and downmix to mono.
- 13 chainable, reorderable effects: EQ, filter, distortion, bitcrush, ring modulator, tremolo, vibrato, chorus, flanger, phaser, compressor, echo and reverb.
- A/B comparison, loop, peak and LUFS meter, undo and redo, commit-to-source for chained edits, and chain presets with JSON import and export.
- Export 16 or 24-bit PCM or 32-bit float WAV at 48, 44.1, 32, 22.05 or 16 kHz.
- Local AI generation: load a ComfyUI workflow exported in API format (tested with Stable Audio 3.0 Medium Base), start ComfyUI with `--enable-cors-header "*"`, describe the sound and get several candidates. Output is switched to lossless FLAC and each export can carry a provenance JSON (model, prompt, seed, edits, measurements).
- Portuguese and English UI, light, dark or system theme, mobile layout and keyboard shortcuts (press `?` in the app).

**License:** [MIT](LICENSE).
