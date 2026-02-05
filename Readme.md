# Markdown
- Introdução
- Segundo
- Terceiro

## Lista Numerada

1. Primeiro
1. Segundo
1. Terceiro

## Trechos de Códigos

```bash

# Configurando usuário e Git Tree
git config --global user.name "Seu Nome"

git config --global user.email "Seu email"

git config --global alias.tree "log --oneline --graph --decorate --all" 

# Criando diretório
mkdir primeiro
cd prmeiro

# Iniciando repositório
git init
git branch -m main

# Adicionando ao repositório
echo "Ola, mundo" > ola.txt

# Salvando e Comitando
git add ola.txt
git commit -m "Adicionando ola.txt"


#Checagem
git tree
 
 //deve ficar assim: 

*xxxxx (HEAD -> main) Adicionando ola.txt



