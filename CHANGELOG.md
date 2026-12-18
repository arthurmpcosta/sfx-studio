# Changelog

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
