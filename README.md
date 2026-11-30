# NetPixelmon Mobile — Remote Assets & Config

Arquivos carregados dinamicamente pelo launcher NetPixelmon Mobile sem precisar gerar um novo APK:

- `banners.json`: Banner(s) exibido(s) na tela inicial acima do botão **JOGAR** (`assets/home/...`).
- `loading.json`: Imagens (`assets/loading/...`) e frases/curiosidades exibidas na tela de carregamento ao iniciar o jogo.
- `remote_config.json`: Links oficiais e URL de configuração remota do launcher.

Para trocar a imagem da tela inicial, basta substituir `assets/home/caixa_ben10.jpg` (ou apontar `"image"` em `banners.json` para outra imagem) e fazer commit na branch `main`.
