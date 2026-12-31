# Inazuma Eleven GO Strikers 2013 - Xbox 360 (RGH) Static Recompilation Port

Port nativo para Xbox 360 (RGH) baseado na arquitetura de recompilação estática **NSMBW360** (Aurora + SDL3 + Xenos GX / xsdk-gcc).

## Status Atual (WIP)
- **Boot & OSInit (`0x80287680`):** Concluído (`__OSInitSTM`, `DVDInit`, `SCInit`, `VIInit`, `NANDInit/ESP_Init`).
- **C++ Static Constructors (`__init_cpp` `0x80294310`):** Concluído.
- **CRI Middleware (`CriFs`):** Inicialização concluída (`CriFsIsReady` -> `0x808F64E6 = 5`), FST com 17.313 arquivos carregado em RAM.
- **Tradução Estática (`Translator.Cli`):** 16.166 funções mapeadas (incluindo vtables de cenas e entidades).
- **Main Game Loop (`0x8032CCA0`):** Rodando a 60 Hz no Xbox 360 (`GXDrawDone`, `GXCopyDisp` `0x802ADF40`, `VISetNextFrameBuffer`, `VIWaitForRetrace`).
- **Em andamento:** Linkagem final dos 200 shards completos + conexão dos leitores `DVDReadPrio` (`0x802D4D30`) / `DVDReadAsyncPrio` (`0x802D4DB0`) para carregamento dos arquivos `.cpk` e renderização Xenos GX.

## Estrutura do Repositório
- `projects/inazuma/` — Manifesto YAML, mapa de funções (`function_map.txt`) e stubs nativos (`inazuma_stubs.cpp`).
- `runtime/` — Camada HLE de sistema, memória e storage adaptada para o título.
- `xenon/` — Pipeline de build, shaders Xenos e inicialização do hardware Xbox 360.
