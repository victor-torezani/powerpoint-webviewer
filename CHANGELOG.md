# Changelog

## [1.5.3] - 2026-12-12

- Resolução padrão de 1600 px; opção *Auto* removida (desenhava a página no tamanho do quadro e desmontava layouts feitos para telas maiores).

## [1.5.2] - 2026-12-12
- Correção: `RequestedWidth`/`RequestedHeight` voltam a respeitar o limite do Office (máx. 1000). Com 1280 × 720 o manifest era recusado e o suplemento não aparecia na pasta compartilhada. Agora 1000 × 563 (16:9).

## [1.5.1] - 2026-12-12
- Visualizador limpo: sem bordas, rodapé, selo de ambiente, textos de boas-vindas e dicas; só a página e uma barra de configuração que aparece na edição.
- Botão **Window** e `dialog.html` removidos.
- Seletor de resolução (Auto, 1280, 1600, 1920, 2560 px): a página é desenhada na largura escolhida e reduzida para caber no quadro.
- `manifest.xml` aponta para `powerpoint-webviewer.victortorezani.com.br`; tamanho inicial 1280 × 720 (slide 16:9 inteiro).
- Interface em português.

## [1.5.0] - 2026-12-11
- Sandbox do quadro sem downloads, janelas fora do sandbox e alertas.
- Confirmação antes de abrir link salvo que aponta para fora do domínio do suplemento.
- CI com permissão somente leitura.
