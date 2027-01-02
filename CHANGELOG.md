## [3.6.1](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v3.6.0...v3.6.1) (2027-01-02)


### Bug Fixes

* **items:** phone do npwd sai com o sd-phone na cidade mesmo com o data/items.lua editado ([5cbca9d](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/5cbca9d13dcf8612f4ede01de486ac0319913a77))

# [3.6.0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v3.5.0...v3.6.0) (2026-12-29)


### Bug Fixes

* **bridge/esx:** sync item status effects across ESX versions ([#1980](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1980)) ([73cf2c4](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/73cf2c466a57d89114974f5a6b8c96ab01c4a852))
* **client/inventory:** missing export for GetSlotIdsWithItem ([#1985](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1985)) ([ca61e6d](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/ca61e6d8c535f579cbb9a2bf567b4ea8697a7550))
* **modules/bridge:** lua 5.5 compat ([#1987](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1987)) ([e93310a](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/e93310a0df7847d38c39b8a382235cf1d6177e26))
* prevent using items and unloading weapons while using an item ([0faf14e](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/0faf14e11ae403a61bd2ad0af2bc66285fded192)), closes [#1978](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1978)
* **server/mysql:** delay schema setup to next tick ([8e5cebb](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/8e5cebba60be259f692bb084b5609a0a35ea5c25)), closes [#1986](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1986)
* **server:** disallow opening vehicle inventories with raw string id ([ac910ad](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/ac910ada2b05e4b9a653cf0f55e6b49f3a51592d))
* **web:** avoid requesting 'none' for missing item images ([#1984](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1984)) ([39d4cc7](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/39d4cc7ee7e33e8b5636bb0460a74c69a237899b))


### Features

* **client:** Add glovebox seat restriction ([#1964](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1964)) ([b7c938f](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/b7c938f3e9489f66870d5c4c4b2eef337a767285))
* **mysql:** add setup method for framework integration ([675016d](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/675016d91fd995cf6510851ea88c232dccbe4bd2))
* **upstream:** motor do ox_inventory 2.48.3 da overextended ([264ce04](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/264ce04adce6b7a920a368bb6593f5c0ea319381))

# [3.5.0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v3.4.0...v3.5.0) (2026-12-09)


### Bug Fixes

* **build:** @types/node 20 pro vite 8 instalar na CI ([12d7ddf](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/12d7ddf164483e9fd5393f39ce639c46598df34b))


### Features

* **imagens:** imagens dos itens da MRI saem daqui e passam a vir do mri_Qbox ([e0a0298](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/e0a0298b80a3169dc7efae79ac106b352614bc19))
* **imagens:** web/images igual ao original, fotos nossas de item e arma vêm do mri_Qbox ([437f921](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/437f9212230cd050811c65f8a334a080712b0a13))

# [3.4.0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v3.3.0...v3.4.0) (2026-10-27)


### Bug Fixes

* **web:** ícone do cabeçalho do outro inventário com a cor da cidade, igual ao seu ([84c5537](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/84c5537dee89580005263b3c93f0b883162d984a))
* **web:** legenda sem piscar no hover e arraste mais leve (backend com um teste de colisão por movimento, posição do item direto no DOM, tooltip parado quando fechado) ([0068002](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/00680028280124ff2428724a07b81c69d84222ff))


### Features

* **mri:** aviso de item pelo ox_lib quando ele publica mri:itemNotify; card próprio na fonte da suíte ([6fb8c65](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/6fb8c65b37e625aa7dc63cedd57786e1116176bf))
* **mri:** convars inventory:* pela aba Ajustes do mri_Qbox, aplicadas no boot e na hora quando dá ([39c0f7d](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/39c0f7d1568c269783fb9a16bf3d9d15a32aa4d1))
* **mri:** fundo atrás da grade (formato, cor e opacidade) e opacidade do slot pela aba Inventário do /uiconfig ([9c999f8](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/9c999f8f35e98e58c9e275653ed5b32ee8f2177d))
* **mri:** visual do inventário pela aba Inventário do /uiconfig; aviso de item volta ao slot embaixo no meio ([c0fc73b](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/c0fc73b8aa6544e8f5dd49bddc710b7c6cbe68ca))

# [3.3.0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v3.2.1...v3.3.0) (2026-10-21)


### Features

* imagem do item printed_document (folha impressa do sd-computers) ([bb8f95c](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/bb8f95c832368da875c3fed0b6ee20681d74538a))

## [3.2.1](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v3.2.0...v3.2.1) (2026-10-18)


### Bug Fixes

* **images:** remove as imagens dos itens do kloud-farmjob ([89c8cd4](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/89c8cd43efe34e7e2384c6565f4d46ab1f58f7cb))

# [3.2.0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v3.1.0...v3.2.0) (2026-10-10)


### Features

* **images:** remove a imagem dos sprays do mri_QexoticPaints ([6f270b4](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/6f270b4dbb517188611b317377a3a3ee9962ee79))
* **items:** data/items.lua volta ao original; itens da MRI vêm do mri_Qbox ([78d6316](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/78d6316b951a75e49f45eeb88621be99fd04c993))
* **items:** itens da MRI só substituem os do data/items.lua quando o arquivo é o original ([f630cb0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/f630cb0ecd99dbed44befd3a8b2e62057d27e29d))
* **items:** troca os itens do ars_ambulancejob pelos do mri_Qmedical ([08514bc](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/08514bcf2af72e569409a6c34dcbb0e8d2c2c311))
* **mri:** edições do editor do inventário do mri_Qbox por cima de data/, aplicadas na hora ([a2a6f86](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/a2a6f86e1a12941c72bb33e1352b87704f952ddd))
* **shops:** data/shops.lua volta ao original; lojas da MRI vêm do mri_Qbox ([0f50caf](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/0f50caf3be6dbeaa89e993f18d1be0b31d54e939))

# [3.1.0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v3.0.0...v3.1.0) (2026-10-07)


### Features

* **items:** botões de juntar e separar chaves no vehiclekey e no keybag (mri_Qcarkeys) ([ff0fb01](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/ff0fb01b39fbde906efff29b684beafc2641003a))
* **items:** botões do keybag passam a guardar as chaves soltas na bolsa (container) ([90983e0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/90983e0a6645aae490e426ae5acb7a97c072450b))
* **items:** keybag vira keyring (molho de chaves) com botões de juntar chaves ([5084352](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/5084352cf1fd0db0743d3386a3c972073cb121a4))

# [3.0.0](https://github.com/mri-Qbox-Brasil/ox_inventory-source/compare/v2.47.9...v3.0.0) (2026-10-01)


* feat!: release própria da MRI no modelo source + espelho público ([047bd93](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/047bd935a95b35910dc1d22285b544add05af9bf))


### Bug Fixes

* add glass missing item ([7b2d003](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/7b2d00319a18437b23e23e27338cc28f61236e18))
* drug item images ([0f27465](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/0f27465a08b771ebf7232508f75776d74799489d))
* drug items ([8c17c7c](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/8c17c7ccfe1ede67ed3d1b2aa0f4bb00389b6464))
* **fonts:** tira a Saira hospedada; fonte vem do ui-kit (Google Fonts) e troca junto com o /uiconfig ([768caae](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/768caaeb51cc10162bbf6576c09b84bee362094b))
* parameter name in defaultGetPlayerName function ([#1967](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1967)) ([b5c3991](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/b5c39919bcce3f534a458d7e23966e6bdb27e620))
* **server:** reject client-supplied invid for vehicle inventories ([ce8ad4c](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/ce8ad4c624cacebf0b2434a3aa27b363fb4c4b06))
* **server:** yield while waiting for player ped ([#1972](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1972)) ([41430ab](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/41430abd9e9568e25f5524677d9a338cf49f2dac))
* **web/InventorySlot:** drop incorrect NodeJS.Timeout cast ([f353d69](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/f353d69811bcaea7d2a8278412f13b44487002b8))
* **web:** soltar item no chão não recarrega o painel com o nome do drop ([ac4802e](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/ac4802e3710cb4430f260c6f90da46a7a73f993c))


### Features

* add item speaker para mri_Qboombox ([b4973e5](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/b4973e50063b0d4aa6331b1c6a8c9b8aa18d550d))
* **inventory:** exibe id + citizenid antes do nome do player ([96e5c05](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/96e5c051ad70604ad4ab510c61c77dbe5adbfc1a))
* itens do sd-phone e sd-tablet (8 cores cada) no lugar do phone do npwd ([9a7b229](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/9a7b22932a33dfac2a8fef97e6f909147cf8bf0c))
* **server/inventory:** add GetInventories export. ([#1971](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/1971)) ([172b391](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/172b3914d0cf1967ead8cccc583763e8d5316eb7))
* **theme:** consume mri:color suite convar via --primaryColor ([77a5560](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/77a5560747b4101d992738fb2c200afb01049fe0)), closes [#00E699](https://github.com/mri-Qbox-Brasil/ox_inventory-source/issues/00E699)
* **web:** botão direito pega item do chão e controles com glifos de teclas e mouse ([8195abf](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/8195abf004196b54eae74ed6b82c6c466f780bbc))
* **web:** controles do inventário no padrão de jogo, sem legenda ([e48da79](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/e48da7914fbe0e3d216d174f5ee06e3c7626a758))
* **web:** notificação de itens estilo arena, sons do GTA e animações ([025dd15](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/025dd157459f1973e389fa18f691fad5b401fa63))
* **web:** redesign do inventário no tema da suíte ([aaff662](https://github.com/mri-Qbox-Brasil/ox_inventory-source/commit/aaff6624e7d50b5977fc3d9e41b8d04f8e1cd3d4))


### BREAKING CHANGES

* numeração própria a partir da 3.0.0, separada da do
overextended (o fork estava na 2.47.9 do upstream).
