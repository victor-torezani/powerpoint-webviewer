# PowerPoint WebViewer

Suplemento para PowerPoint que mostra uma página web ao vivo dentro do slide (Windows, Mac e PowerPoint na web).

Baseado no [Live Website Viewer for PowerPoint](https://github.com/peopleworks/powerpointwebviewer), de **Pedro Hernandez — PeopleWorks Services**, licença MIT (ver `LICENSE`). A documentação original está em `README.upstream.md`.

## O que muda nesta cópia

Ver `CHANGELOG.md` (versão 1.5.0): hospedagem própria, sandbox mais restrito, confirmação antes de abrir links externos salvos na apresentação e redirecionamento do `dialog.html` com confirmação.

## Publicar (GitHub Pages)

1. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, pasta `/ (root)`, **Save**.
2. Após 1–2 minutos, confirme que abre: `https://victor-torezani.github.io/powerpoint-webviewer/viewer.html`.

## Instalar no PowerPoint

O suplemento é instalado a partir do arquivo `manifest.xml` (baixe-o do repositório).

- **PowerPoint na web:** Inserir → Suplementos → Meus Suplementos → *Carregar Meu Suplemento* → escolha o `manifest.xml`.
- **PowerPoint para Windows:** coloque o `manifest.xml` numa pasta compartilhada da rede; em Arquivo → Opções → Central de Confiabilidade → Configurações → Catálogos de Suplementos Confiáveis, adicione o caminho da pasta (`\\computador\pasta`), marque *Mostrar no Menu* e reinicie o PowerPoint. Depois: Inserir → Meus Suplementos → *Pasta Compartilhada*.
- **PowerPoint para Mac:** copie o `manifest.xml` para `~/Library/Containers/com.microsoft.Powerpoint/Data/Documents/wef` e reinicie o PowerPoint.

Em computadores corporativos, a instalação de suplementos fora da loja pode estar bloqueada pela TI.

## Usar

Insira o suplemento no slide, cole o endereço (`https://...`) e clique em **Load**. O endereço fica salvo no slide.

## Testes

```
node --test tests/url-tools.test.js
```
