# Python Developer - Mimo

<p align="center">
    <a href="https://www.python.org/">
        <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python" />
    </a>
    <a href="#">
        <img src="https://img.shields.io/badge/status-concluído-brightgreen" alt="Status" />
    </a>
    <a href="LICENSE">
        <img src="https://img.shields.io/badge/license-MIT-blue" alt="License" />
    </a>
    <a href="#projetos">
        <img src="https://img.shields.io/badge/projetos-3-orange" alt="Projetos" />
    </a>
</p>

Repositório pessoal com exercícios e projetos práticos desenvolvidos durante o curso de Python da Mimo. O objetivo é consolidar conceitos de programação, consumo de APIs, manipulação de dados e desenvolvimento de scripts executáveis em terminal.

## Sumário

- [Descrição do Projeto](#descrição-do-projeto)
- [Arquitetura e Estrutura do Repositório](#arquitetura-e-estrutura-do-repositório)
- [Como Executar Localmente](#como-executar-localmente)
- [Uso e Exemplos](#uso-e-exemplos)
- [Troubleshooting / FAQ](#troubleshooting--faq)
- [Contribuição](#contribuição)
- [Autor](#autor)
- [Licença](#licença)

## Descrição do Projeto

Este repositório reúne pequenos projetos em Python que exploram aplicações práticas do mundo real. Cada script é independente, focado em um objetivo específico e pensado para demonstrar conceitos como requisições HTTP, integração com APIs públicas e interação via terminal.

A principal tecnologia utilizada é Python 3, com a biblioteca `requests` para comunicação com serviços externos. Os projetos incluídos neste repositório cobrem temas como chat em linha de comando, consulta de criptomoedas e consumo de dados de API pública do Star Wars.

## Arquitetura e Estrutura do Repositório

A organização do projeto é simples e direta, como mostra a estrutura abaixo:

```text
python-developer-mimo/
├── LICENSE
├── README.md
├── .gitignore
├── projetos-finais/
│   ├── chatgpt-clone.py
│   ├── crypto-craze.py
│   └── star-wars-api.py
└── .gitattributes
```

### Explicação das pastas e arquivos

- `README.md`: documentação principal do projeto.
- `LICENSE`: licença MIT do repositório.
- `.gitignore`: arquivos e diretórios ignorados pelo Git.
- `projetos-finais/`: conjunto de scripts executáveis independentes.
  - `chatgpt-clone.py`: simula interação com chatbot via terminal usando API externa.
  - `crypto-craze.py`: consulta preços de criptomoedas.
  - `star-wars-api.py`: acessa dados públicos de filmes e entidades do universo Star Wars.

### Fluxo de dados

O padrão arquitetural do repositório é de scripts autônomos. Cada arquivo Python:

1. Define a URL da API de destino.
2. Realiza uma requisição HTTP com `requests`.
3. Recebe uma resposta em JSON.
4. Processa e exibe os dados no terminal.

Não há frontend, backend web, banco de dados ou aplicação distribuída. O foco está em aprender Python na prática por meio de programas executáveis e integrações simples.

## Como Executar Localmente

### Pré-requisitos

- Python 3.10 ou superior
- `pip` instalado e configurado
- Conexão com a internet para acessar as APIs

### Configuração de ambiente

Alguns scripts exigem variáveis de ambiente para armazenar chaves de acesso. O repositório não contém um arquivo `.env`, então a configuração deve ser feita diretamente no terminal.

#### Windows (PowerShell)

```powershell
$env:MIMO_OPENAI_API_KEY="sua-chave-aqui"
$env:MIMO_CRYPTO_CRAZE_API_KEY="sua-chave-aqui"
```

#### Linux/macOS

```bash
export MIMO_OPENAI_API_KEY="sua-chave-aqui"
export MIMO_CRYPTO_CRAZE_API_KEY="sua-chave-aqui"
```

> Observação: `chatgpt-clone.py` usa `MIMO_OPENAI_API_KEY` e `crypto-craze.py` usa `MIMO_CRYPTO_CRAZE_API_KEY`.

### Instalação

1. Clone o repositório:

```bash
git clone https://github.com/GiovanniJorge/python-developer-mimo.git
cd python-developer-mimo
```

2. Crie um ambiente virtual opcional:

```bash
python -m venv .venv
```

3. Ative o ambiente virtual:

#### Windows

```powershell
.venv\Scripts\Activate.ps1
```

#### Linux/macOS

```bash
source .venv/bin/activate
```

4. Instale as dependências:

```bash
pip install -r requirements.txt
```

### Execução

Execute cada projeto individualmente:

```bash
python projetos-finais/chatgpt-clone.py
```

```bash
python projetos-finais/crypto-craze.py
```

```bash
python projetos-finais/star-wars-api.py
```

## Uso e Exemplos

### 1) ChatGPT Clone

O script `chatgpt-clone.py` simula uma conversa em terminal, permitindo enviar mensagens e manter um histórico de thread na interação com a API.

```bash
python projetos-finais/chatgpt-clone.py
```

Exemplo de interação:

```text
Welcome! Type your message and press Enter to send.
Type 'exit' to end the program
Type 'new' to switch conversation thread.
```

### 2) Crypto Craze

O script `crypto-craze.py` consulta o preço de criptomoedas e imprime os valores em dólares.

```bash
python projetos-finais/crypto-craze.py
```

### 3) Star Wars API

O script `star-wars-api.py` solicita uma categoria, como `people` ou `planets`, e mostra os dados retornados pela API.

```bash
python projetos-finais/star-wars-api.py
```

## Troubleshooting / FAQ

### Erro: `ModuleNotFoundError: No module named 'requests'`

Solução:

```bash
pip install requests
```

Ou, se estiver usando ambiente virtual:

```bash
pip install -r requirements.txt
```

### Variável de ambiente não definida

Solução:

- Verifique se a variável foi exportada no terminal;
- Reinicie o terminal após a configuração;
- Confirme se o nome da variável corresponde ao código do script.

### A API responde com erro HTTP

Solução:

- Verifique sua conexão com a internet;
- Confirme se a URL da API continua válida;
- Garanta que a chave da API está correta.

### Python não está no `PATH`

Solução:

```bash
python --version
```

Se o comando não funcionar, instale o Python novamente e marque a opção para adicionar ao `PATH`.

## Contribuição

Contribuições são bem-vindas. Se você quiser propor melhorias, corrigir bugs ou adicionar novos projetos, siga os passos abaixo:

1. Faça um fork do repositório.
2. Crie uma branch com nome descritivo.
3. Faça commits com mensagens claras.
4. Abra um pull request explicando a alteração.

Exemplo:

```bash
git checkout -b feature/novo-projeto
git commit -m "Adiciona novo projeto de estudo"
git push origin feature/novo-projeto
```

## Autor

- Nome: Giovanni Jorge
- GitHub: [@GiovanniJorge](https://github.com/GiovanniJorge)

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

