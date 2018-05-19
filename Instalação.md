## Instalação

Pega o repositório do github: ```git clone https://github.com/VictorArnaud/sdcurve.git```

Instalar dependencias para rodar o python3 e pip3

```
sudo apt-get update

sudo apt-get install -y python3-dev sqlite python3-pip libpq-dev
sudo apt-get install -y gettext
```

Criar o ambiente virtual de desenvolvimento (virtualenvwrapper)

```
sudo pip3 install --upgrade pip
sudo pip3 install virtualenvwrapper
```

No arquivo .bashrc do link insira:

```
WORKON_HOME=~/.virtualenvs
VIRTUALENVWRAPPER_PYTHON=/usr/bin/python3
source /usr/local/bin/virtualenvwrapper.sh
```

* Para criar um ambiente virtual: ```mkvirtualenv <venv_name>```

* Para entrar no ambiente virtual: ```workon <venv_name>```

* Para sair do ambiente virtual: ```deactivate```

* Para remover o ambiente virtual: ```rmvirtualenv <venv_name>```

Instalar dependencias do projeto dentro do ambiente virtual

```
pip install -r requeriments.txt
```

Rodar comandos para popular o banco de dados

```
python3 manage.py migrations
python3 manage.py migrate
```

Rode o servidor

```
python3 manage.py runserver 0.0.0.0:8000
```