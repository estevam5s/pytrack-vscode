<p align="center">
  <img src="media/icon.png" alt="Logo PyTrack para VS Code" width="128">
</p>

<h1 align="center">PyTrack para VS Code</h1>

<p align="center">A plataforma PyTrack dentro do editor: projetos, aulas, exercícios, atalhos e IA com a sua chave.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-1.0.2-0078D4"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.85.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.pytrack">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/pytrack-vscode/issues">Problemas</a>
</p>

## Índice

- [Em números](#em-números)
- [Instalação](#instalação)
- [O que a extensão faz](#o-que-a-extensão-faz)
- [Começando](#começando)
- [Configurando a IA (sua chave)](#configurando-a-ia-sua-chave)
- [Snippets incluídos](#snippets-incluídos)
- [Configurações](#configurações)
- [Privacidade & segurança](#privacidade--segurança)
- [Suporte](#suporte)
- [Como funciona](#como-funciona)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Problemas comuns](#problemas-comuns)
- [Perguntas frequentes](#perguntas-frequentes)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Outras extensões do autor](#outras-extensões-do-autor)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Em números

| | |
|---|---|
| Atalhos de código | 58 |
| Linguagens dos atalhos | Python |
| Comandos | 24 |
| Configurações | 4 |
| Bibliotecas de terceiros | nenhuma |
| Roda código no editor | sim |
| VS Code mínimo | 1.85.0 |
| Versão | 1.0.2 |

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **PyTrack, Python na sua IDE** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.pytrack
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/pytrack-vscode/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.pytrack) e usar **Instalar do VSIX** no menu do painel de extensões.

## O que a extensão faz

| Recurso | Descrição |
|--------|-----------|
| **Login** | Entre com a sua conta PyTrack (apenas login, o cadastro é feito no site). |
| **Dashboard completo** | Painel com plano, XP, nível, projetos, aulas e exercícios, tudo num lugar. |
| **Assinatura** | Veja seu plano, status e data de renovação; gerencie com um clique. |
| **Importar projetos** | Traga os projetos do seu plano para o seu workspace, prontos para codar. |
| **Aulas** | Acesse os módulos e conteúdos do seu plano direto da barra lateral. |
| **Exercícios** | Navegue pelos +5.000 exercícios, busque e abra como arquivo para resolver. |
| **Desafio do dia** | Um exercício novo a cada dia para manter o ritmo. |
| **Snippets** | +50 snippets de todo o ecossistema Python (FastAPI, pandas, pytest, async, SQLAlchemy…). |
| **Sintaxe por versão** | Veja como o mesmo código muda do Python 3.0 ao 3.13. |
| ▶**Rodar & formatar** | Rode o arquivo, crie venv, gere `requirements.txt` e formate com Ruff. |
| **Instalar pacotes** | Instale pacotes pip pela paleta, sem decorar comandos. |
| **IA (sua chave)** | Explique, refatore, gere testes e docstrings. Use **a sua própria chave** (OpenAI, OpenRouter, Anthropic, NVIDIA ou custom). |
| **Sair da conta** | Botão de logout seguro a qualquer momento. |

> **Exclusivo do plano [Suprema (R$46)](https://www.pytrack.com.br/precos).** Apenas assinantes Suprema conseguem fazer login na extensão, outros planos verão um aviso para fazer upgrade.

## Começando

1. Instale a extensão **PyTrack** no VS Code.
2. Clique no ícone da PyTrack na barra de atividades (lateral esquerda).
3. **Entrar** → informe e-mail e senha da sua conta PyTrack.
4. Pronto! Seus projetos, aulas e exercícios aparecem na barra lateral.

Ainda não tem conta? **[Crie a sua em www.pytrack.com.br](https://www.pytrack.com.br)** e assine o plano Suprema.

## Configurando a IA (sua chave)

A extensão **não cobra tokens de IA**, você usa a **sua própria chave**, com total controle de custo e privacidade.

1. Paleta de comandos (`Ctrl/Cmd+Shift+P`) → **PyTrack: Configurar IA**.
2. Escolha o **provedor** (OpenAI, OpenRouter, Anthropic, NVIDIA ou custom).
3. Informe o **modelo** (ex.: `gpt-4o-mini`, `claude-3-5-sonnet-latest`, `meta/llama-3.3-70b-instruct`).
4. Cole a sua **chave de API**, ela é guardada com segurança no **SecretStorage** do VS Code (nunca sai do seu computador, exceto para o provedor que você escolheu).

Depois, selecione um trecho de código e rode **PyTrack: Assistente de IA** para explicar, refatorar ou gerar código.

## Snippets incluídos

Digite o prefixo e pressione `Tab`:

`pymain` · `pyfn` · `pyasync` · `pyclass` · `pydataclass` · `pypydantic` · `pyfastapi` · `pyroute` ·
`pytest` · `pyfixture` · `pyparam` · `pytry` · `pyctx` · `pydecorator` · `pylog` · `pyargparse` ·
`pytyper` · `pyopen` · `pyjson` · `pylc` · `pydc` · `pygen` · `pyenum` · `pytype` · `pyrequests` ·
`pyhttpx` · `pypandas` · `pysqlalchemy` · `pyasyncrun`

## Configurações

| Configuração | Padrão | Descrição |
|--------------|--------|-----------|
| `pytrack.apiBaseUrl` | `https://www.pytrack.com.br` | URL base da API da PyTrack. |
| `pytrack.ai.provider` | `openai` | Provedor de IA. |
| `pytrack.ai.model` | `gpt-4o-mini` | Modelo de IA. |
| `pytrack.ai.baseUrl` | `` | URL base (apenas provedor `custom`). |

## Privacidade & segurança

- Seu **token de sessão** e a **chave de IA** ficam no **SecretStorage** do VS Code (armazenamento seguro do sistema).
- A extensão se comunica **apenas** com a API da PyTrack e com o provedor de IA que **você** configurar.
- Nenhum dado é compartilhado com terceiros.

## Suporte

- Plataforma: **[www.pytrack.com.br](https://www.pytrack.com.br)**
- Contato: **[www.pytrack.com.br/contato](https://www.pytrack.com.br/contato)**

## Como funciona

A extensão só liga quando é usada, e conversa com o editor pela API do VS Code.

```mermaid
flowchart LR
  A[Comando, atalho ou menu] --> B[dist/extension.js]
  B --> C[API do VS Code]
  C --> D[Editor, avisos e painéis]
```

## Estrutura do repositório

```text
pytrack-vscode/
├── .github/               integração e publicação (1 arquivo)
├── media/                 imagens (2 arquivos)
├── scripts/               conferência antes de publicar (1 arquivo)
├── snippets/              atalhos em JSON (1 arquivo)
├── src/                   código da extensão (8 arquivos)
├── CHANGELOG.md           o que mudou em cada versão
├── LICENSE                licença MIT
└── package.json           manifesto: nome, versão e o que a extensão oferece
```

## Problemas comuns

| O que acontece | O que fazer |
|---|---|
| O comando não aparece na paleta | Confira se o VS Code é 1.85.0 ou mais novo e recarregue a janela (**Developer: Reload Window**). |
| O comando dá erro | Abra **Ajuda, Alternar Ferramentas do Desenvolvedor**, aba Console, copie a mensagem e mande numa issue. |

## Perguntas frequentes

**Funciona no Cursor, Windsurf ou VSCodium?**

Esses editores usam outra loja. Baixe o `.vsix` nas [releases](https://github.com/estevam5s/pytrack-vscode/releases) e use **Instalar do VSIX**. Não é testada neles.

**Como atualizo?**

O VS Code atualiza sozinho. Para forçar, abra a extensão no painel e clique em **Atualizar**.

**Como removo?**

`code --uninstall-extension EstevamSouza.pytrack`

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/pytrack-vscode.git
cd pytrack-vscode
npm install
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension pytrack-1.0.2.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão, compila e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v1.0.2 && git push origin v1.0.2`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Outras extensões do autor

| Grupo | Extensões |
|---|---|
| Atalhos de código | [NestJS Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-snippets-for-vscode) · [Fastify Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode) · [Apollo Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets) · [Ultimate Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets) · [CodeCraft C/C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.codecraftcplusplussnippets) · [C and C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode) · [Emoji Programming Languages Badges](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.emoji-programming-languages-badges) |
| Temas e ícones | [The Best Themes for Programmers](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-themes-for-programmers) · [NestJS Full Color Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-codes-vscode-theme) · [Slick Icon Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.slick-icon-theme) · [PyTrack Themes](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-themes) |
| Python | [Python Project API](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.generate-python-project) · [Python Project Creator API Master](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pp-ai-api) · [PyTrack Autocomplete](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-autocomplete) |
| Pacotes | [Nest Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nest-essentials) · [Pack Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pack-extension-essentials) · [Node.js Full Pack](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nodejs-full-pack) |
| Ferramentas | [Algorithm Complexity Analyzer Pro](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.algorithm-complexity-analyzer-pro) · [Emoji Commits](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-commited-for-vscode) · [TypeScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-ts-docstrings) · [JavaScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-js-docstrings) · [Barreira ._](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.barreira-appledouble) · [DataForge para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.dataforge-language) |

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/pytrack-vscode/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE).
