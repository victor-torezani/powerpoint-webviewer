# PowerPoint WebViewer

Suplemento para PowerPoint que mostra uma página web ao vivo dentro do slide (Windows, Mac e PowerPoint na web).

Endereço: `https://powerpoint-webviewer.victortorezani.com.br/`

## Instalar no PowerPoint

O suplemento é instalado a partir do arquivo `manifest.xml`.

- **PowerPoint na web:** Inserir → Suplementos → Meus Suplementos → *Carregar Meu Suplemento* → escolha o `manifest.xml`.
- **PowerPoint para Windows:** coloque o `manifest.xml` numa pasta compartilhada da rede; em Arquivo → Opções → Central de Confiabilidade → Configurações → Catálogos de Suplementos Confiáveis, adicione o caminho (`\\computador\pasta`), marque *Mostrar no Menu* e reinicie o PowerPoint. Depois: Inserir → Meus Suplementos → *Pasta Compartilhada*.
- **PowerPoint para Mac:** copie o `manifest.xml` para `~/Library/Containers/com.microsoft.Powerpoint/Data/Documents/wef` e reinicie o PowerPoint.

Depois de atualizar o `manifest.xml`, remova e insira o suplemento de novo (o PowerPoint guarda a versão anterior em cache).

## Usar

1. Insira o suplemento no slide (entra com 1000 × 563, em 16:9) e estique o quadro até ocupar o slide inteiro.
2. Cole o endereço (`https://...`), escolha a resolução e clique em **Load**. Endereço e resolução ficam salvos no slide.
3. Na apresentação, a barra some sozinha. Para reabri-la, passe o mouse no canto superior direito.

**Resolução:** em *Auto*, a página é desenhada no tamanho do quadro no slide (1280 px de largura no slide inteiro). Em 1600, 1920 ou 2560 px, a página é desenhada nessa largura e reduzida para caber no quadro — útil para páginas feitas para telas Full HD.

## Páginas próprias

Coloque os arquivos `.html` na pasta `paginas/`. Elas abrem direto; links para outros sites pedem confirmação.

## Segurança

- Só aceita endereços `http://` e `https://`.
- A página exibida não pode baixar arquivos, abrir janelas fora do sandbox nem mostrar alertas.
- Link salvo na apresentação que aponta para fora deste domínio só abre após confirmação.

## Testes

```
node --test tests/url-tools.test.js
```

## Licença

MIT — ver `LICENSE`.
