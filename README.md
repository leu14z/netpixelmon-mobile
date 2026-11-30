# NetPixelmon Lite / Mobile (1.16.5)

Perfil **Modo Lite (`netpixelmonlite`)** para Minecraft **1.16.5 (Forge 36.2.42 + Pixelmon 9.1.13)**, baseado no modpack oficial do NetPixelmon e estruturado em **3 camadas** para PC fraco / Mobile (PojavLauncher / Zalith).

## As 3 Camadas do Modo Lite

1. **Seleção de Mods ([netpixelmonlite_selected_mods.json](netpixelmonlite_selected_mods.json)):**
   - **Desabilitados:** `jei-1.16.5-7.8.0.1009.jar`, `journeymap-1.16.5-5.8.5p7.jar`, `farsight_view-1.7.jar`, `chat_heads-0.6.0-forge-1.16.5.jar`.
   - **Adicionado:** `xaerominimap-forge-1.16.5-26.6.0.jar` no lugar do JourneyMap.
   - **Sprites dos Pokémon no Xaero sem pack externo e sem erro 3D:** O `NetPixelmonModoLite-1.0.0.jar` integra um bridge (`MixinXaeroRadarIconManager`) que usa diretamente o sprite 2D nativo do Pixelmon (`Pokemon.getSprite()`) no atlas do Xaero (funcionando para todas as espécies, formas, Shinies, Megas e skins customizadas, com fallback seguro contra erros OpenGL).
   - **Otimização mantida:** `OptiFine_1.16.5_HD_U_G7.jar`, `entityculling`, `ferritecore`, `saturn`, `starlight`, `memoryleakfix`, `fastrender`, `francium`, `doespotatotick`, `entitycollisionfpsfix`, `forgetmechunk`, `lazydfu`, `smoothboot`, `dynamic-fps`, `NetPixelmonModoLite-1.0.0.jar` (tecla `L` alterna sprites 2D no mundo).

2. **`options.txt`, `optionsof.txt` e `config/xaerominimap.txt`:**
   - `options.txt`: `renderDistance:1`, `particles:2`, `ao:0`, `mipmapLevels:0`, `graphicsMode:0`, `entityShadows:false`, `biomeBlendRadius:0`, `renderClouds:off`.
   - `optionsof.txt`: `ofAnimatedWater:2`, `ofAnimatedLava:2`, animações/partículas desligadas (`false`), `ofFastRender:true`, `ofFastMath:true`.
   - `config/xaerominimap.txt`: `mapSafeMode:true` (evita tela preta/erros de FBO com `ofFastRender:true` e mobile GLES), `mobIcons:2`, `hostileIcons:2`, `tamedIcons:2`, `updateNotification:false`.

3. **Configuração do Pixelmon ([config/pixelmon/graphics.yml](config/pixelmon/graphics.yml)):**
   - Equivalente 1.16.5 do `pixelmon.hocon`: `global-sprite-toggle: false`, `emissive-textures-distance: 32`, `render-distance-weight: 1.0`, `range-to-display-attack-animations: 32`, `only-show-attack-effects-to-battlers: true`, `enable-smooth-pokemon-shading: false`, `potion-particles-visible: false`.

> **Nota sobre GitHub:** O `mods/Pixelmon-1.16.5-9.1.13-universal.jar` (~427 MB) está no `.gitignore` porque o GitHub bloqueia arquivos acima de 100 MB em push comum; todos os demais mods (`39` `.jar` leves), configs e `options*.txt` sobem normalmente no repositório.
