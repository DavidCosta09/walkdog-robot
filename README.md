# walkdog-robot

Automação de testes end-to-end do aplicativo **Walkdog** ([walkdog.vercel.app](https://walkdog.vercel.app)) usando [Robot Framework](https://robotframework.org/) e a biblioteca [Browser](https://marketsquare.github.io/robotframework-browser/Browser.html) (Playwright).

## O que este repositório contém

| Arquivo | Descrição |
|---------|-----------|
| `hello.robot` | Exemplo mínimo: apenas log no console (sem navegador). |
| `home.robot` | Abre a home, valida o título principal (`h1`) e captura screenshot. |
| `signup.robot` | Fluxo completo de cadastro de dog walker (formulário, CEP, upload de CNH, popup de confirmação). |
| `toretto.jpg` | Imagem usada pelo teste de cadastro como arquivo da CNH. |
| `logs/` | Saída de execuções (relatório HTML, log, `output.xml`, log do Playwright). |

## Pré-requisitos

- Python 3.8 ou superior  
- [Node.js](https://nodejs.org/) (necessário para instalar os browsers do Playwright via `rfbrowser init`)

## Instalação

```bash
pip install robotframework robotframework-browser
rfbrowser init
```

O comando `rfbrowser init` baixa o Chromium (e opcionalmente outros browsers) usados pela biblioteca Browser.

> Opcional: crie um `requirements.txt` no projeto com `robotframework` e `robotframework-browser` para fixar versões em equipe ou CI.

## Como executar os testes

Na raiz do repositório, o fluxo principal de cadastro com relatórios em `./logs/`:

```bash
robot -d ./logs/ signup.robot
```

Outras suites (sem `-d`, os artefatos vão para o diretório atual):

```bash
robot hello.robot
robot home.robot
```

Para rodar tudo de uma vez, ainda enviando saída para `./logs/`:

```bash
robot -d ./logs/ .
```

Sem `-d`, o Robot gera `log.html`, `report.html` e `output.xml` na pasta de onde o comando foi executado.

### Headless

Nos arquivos `home.robot` e `signup.robot`, `New Browser` está com `headless=False` para depuração visual. Para CI ou execução sem janela, altere para `headless=True` ou use variáveis de ambiente / argumentos conforme a [documentação da Browser](https://marketsquare.github.io/robotframework-browser/Browser.html).

## Sobre o aplicativo sob teste

- **URL base:** `https://walkdog.vercel.app`  
- **Home:** validação do texto *"Cuidado e diversão em cada passo"* no `h1`.  
- **Cadastro (`/signup`):** preenchimento de dados fictícios, busca de CEP, upload de arquivo e envio do formulário; espera-se o texto da SweetAlert2: *"Recebemos o seu cadastro e em breve retornaremos o contato."*

Os dados em `signup.robot` (nome, e-mail, CPF, CEP, endereço) são exemplos para automação; ajuste se o ambiente ou as regras de negócio mudarem.

## Estrutura resumida

```
walkdog-robot/
├── hello.robot      # smoke de aprendizado Robot
├── home.robot       # E2E home + screenshot
├── signup.robot     # E2E cadastro dog walker
├── toretto.jpg      # anexo do teste de CNH
├── logs/            # artefatos de execução (gerados)
└── README.md
```

## Licença

Não há arquivo de licença no repositório; defina uma se for publicar ou redistribuir o código.
