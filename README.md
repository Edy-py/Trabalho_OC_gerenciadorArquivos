# Gerenciador de Arquivos em Terminal

Programa de linha de comando em Python para criar, ler, copiar, renomear e excluir arquivos e diretórios por meio de um menu numerado. Trabalho em grupo, com um módulo de lógica por integrante.

## O que faz

- Lê e exibe o conteúdo de um arquivo de texto (UTF-8).
- Lista os arquivos de um diretório.
- Cria arquivos com conteúdo e cria diretórios, incluindo os diretórios pais que faltarem.
- Renomeia arquivos e diretórios, sem sobrescrever um item que já exista.
- Copia arquivos e diretórios inteiros.
- Exclui arquivos e diretórios.
- Mostra mensagens de erro no menu quando o caminho não existe ou a operação falha.

## Tecnologias

Python (biblioteca padrão: os, shutil, pathlib)

## Como executar

Requer Python 3.10 ou superior. Não há dependências externas.

```bash
git clone https://github.com/Edy-py/Trabalho_OC_gerenciadorArquivos.git
cd Trabalho_OC_gerenciadorArquivos
python main.py
```

## Estrutura

| Arquivo ou pasta | Conteúdo |
|---|---|
| `main.py` | Menu principal e escolha das opções |
| `modulo_telas.py` | Telas, entrada de dados e mensagens |
| `modulo_edilson.py` | Listar arquivos, criar diretório e criar arquivo |
| `modulo_rafael_martins.py` | Ler, renomear e excluir arquivo |
| `modulo_rafael_naves.py` | Copiar arquivo, copiar e excluir diretório |

## Limitações

- A exclusão é permanente e não pede confirmação. Excluir um diretório apaga todo o conteúdo dele.
- Criar um arquivo com o nome de outro já existente substitui o conteúdo anterior.
- A listagem mostra apenas arquivos, não subdiretórios.

## Autor

**Edílson Alves da Silva**, Ciência da Computação, Universidade Federal de Catalão (UFCAT).

Em grupo com **Rafael Martins de Andrade** e **Rafael Naves**.
