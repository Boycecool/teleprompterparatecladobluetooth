# Teleprompter Bluetooth

Teleprompter web para celular, tablet ou computador, controlado por teclado ou controle Bluetooth. Funciona como app instalado no iPhone (Adicionar à Tela de Início) e sem internet depois da primeira abertura.

## Recursos

- Rolagem segurando a tecla (↓ avança devagar, ↑ volta), com ajuste de velocidade pelas setas laterais enquanto segura
- Rolagem automática, pulo de bloco em bloco e repetição do bloco atual
- Rolagem pela voz (experimental, reconhecimento em português do navegador)
- Modo para teleprompter de vidro: girar 180° e espelhar
- Vários roteiros salvos, importação de .docx (Word) e .txt, backup em .json
- Marcações: `*palavra*` destaca em amarelo, `[pausa]` mostra uma marca de respiro
- Tempo restante, linhas fora da guia escurecidas, letra e margens ajustáveis
- Todas as teclas podem ser trocadas na própria página

## Teclas padrão

| Ação | Tecla |
|---|---|
| Avançar / voltar devagar (segurar) | ↓ ou S / ↑ ou W |
| Acelerar / desacelerar (enquanto segura) | → / ← |
| Próximo / bloco anterior | → ou Page Down / ← ou Page Up |
| Repetir o bloco atual | B ou Backspace |
| Rolagem automática | Espaço, Enter ou K |
| Velocidade automática | ] ou . / [ ou , |
| Rolagem pela voz | V |
| Letra maior / menor | + / − |
| Espelhar / girar 180° | M / O |
| Voltar ao início / sair | Home ou R / Esc ou Q |

## Como usar

Abra o `index.html` em qualquer servidor estático (GitHub Pages, Netlify etc.). No iPhone, abra o endereço no Safari e use Compartilhar → Adicionar à Tela de Início.

Os roteiros ficam salvos só no navegador do aparelho. Use o painel "Backup dos roteiros" para guardar uma cópia.

## Arquivos

- `index.html` — o app inteiro (HTML, CSS e JavaScript, sem dependências)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` — instalação como app e funcionamento offline

## Licença

MIT — veja `LICENSE`.
