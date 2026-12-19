# Changelog

## 1.1.0 — 2026-12-19

### Geração por IA local (ComfyUI)

- Painel "Gerar" com duas abas: IA local e Sintetizador.
- Conexão com o ComfyUI local, mostrando versão, GPU e VRAM livre, e guia de configuração quando a conexão falha.
- Carregamento de workflow em formato API (arquivo ou arrastar) com detecção automática de descrição, duração, categoria, reescrita, seed e modelo. Arquivos no formato de interface são identificados com instrução de como exportar.
- Geração de 1 a 8 candidatos por pedido, com seed distinta por candidato e reescrita compartilhada no lote, progresso, cancelamento e erros do ComfyUI exibidos no próprio candidato.
- Saída trocada por FLAC sem perda e captura do prompt reescrito pelo modelo de texto.
- Candidatos com onda, audição, "Usar no editor", download do original e ficha.
- Ficha de procedência `.json` opcional na exportação (origem, edições e medições), também para arquivos abertos e sons do sintetizador.
- Limpar memória da GPU pelo próprio painel; workflow, endereço e formulário lembrados entre sessões.
- Cartões com o erro conhecido de atenção do Qwen no ComfyUI mostram a solução (desligar a reescrita), e o botão "Limpar falhas" remove cartões que falharam ou foram cancelados.

## 1.0.0 — 2026-12-18

Primeira versão pública, a partir do protótipo interno "SFX Studio v2".

### Interface

- Nova organização por fluxo: origem (arquivo ou gerador), visor de ondas, transporte, painel de edição e rack de efeitos.
- Tela inicial com área de arrastar arquivo e atalhos para sintetizar um efeito sem arquivo.
- Visor de ondas com régua de tempo, leitura de posição do cursor e rótulos que não cobrem a onda.
- Rack de efeitos com interruptores, contagem de efeitos ativos, reordenação e restauração por efeito.
- Diálogos e avisos na própria interface no lugar de `alert` e `prompt`, com "Desfazer" nas ações destrutivas.
- Interface em português e inglês, tema claro, escuro ou do sistema, e layout para celular.
- Acessibilidade: rótulos associados aos controles, `role="switch"` nos efeitos, `aria-pressed` em loop e A/B, foco visível, link para pular ao conteúdo e respeito a movimento reduzido.

### Áudio

- Normalização por loudness (LUFS, ITU-R BS.1770-4) além de pico, e medidor de LUFS na prévia e na exportação.
- Exportação a 32 kHz adicionada.
- Atalhos I/O para marcar o corte na posição de reprodução, setas para ajuste fino e Ctrl+E para exportar.
- Preferências (idioma, tema, formato de exportação, opções do gerador) lembradas entre sessões.

### Correções

- Predefinições antigas com `normalize: true` são convertidas para o novo modo de normalização.
- Nome de arquivo de exportação sempre termina em `.wav`.
- "Aparar silêncio" avisa quando a seleção não tem som em vez de não fazer nada.
- Duplo clique restaura o padrão em todos os controles deslizantes, inclusive os do painel principal.
