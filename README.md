# genai-pyenv
gerenciamento de versões Python

## PYENV instalação
### [pyenv](https://github.com/pyenv/pyenv)
1. Dependências:
   > sudo apt update
   
```shell
sudo apt install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
libffi-dev liblzma-dev
``
   
2. Instalação automática (recomendada)
   > curl -fsSL https://pyenv.run | bash

3.1 Adicionar os comandos para o ~./bashrc
   > echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
   
   > echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
   
   > echo 'eval "$(pyenv init - bash)"' >> ~/.bashrc

3.2 Adicionar os comandos para o ~./zshrc
   > echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
   
   > echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
   
   > echo 'eval "$(pyenv init - bash)"' >> ~/.zshrc

## Listar versões disponíveis para instalar
> pyenv install --list

## Instalar uma versão específica (ex.: Python 3.11.13)
> pyenv install 3.11.13

## Usar essa versão como padrão global
> pyenv global 3.11.13

## Definir a versão local (apenas para um diretório/projeto)
> cd meu_projeto/

> pyenv local 3.12.7

## Ver versões existentes e qual versão esta atualmente ativa no pyenv
> pyenv versions

## Alternar rapidamente
Isso muda apenas para a sessão atual do terminal.
> pyenv shell 3.10.13


## Comandos úteis para o Pyenv
- pyenv install --list: ou pyenv install -l: Exibe todas as versões de Python disponíveis para download. 
- pyenv install <versão_do_python>: Instala uma versão específica do Python. 
- pyenv versions: Mostra todas as versões de Python instaladas no seu sistema e indica qual delas está em uso com um asterisco *. 
- pyenv global <versão_do_python>: Define uma versão padrão de Python para todo o sistema. 
- pyenv local <versão_do_python>: Define uma versão de Python para um projeto específico dentro de um diretório. 
- pyenv shell <versão_do_python>: Define a versão de Python apenas para a sessão atual do seu terminal. 
- pyenv uninstall <versão_do_python>: Remove uma versão específica do Python. 
- pyenv update: Atualiza a base de dados de versões de Python disponíveis para instalação. 


