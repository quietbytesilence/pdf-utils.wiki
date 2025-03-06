_Welcome to the pdf-utils wiki!_

# Wiki: PDF Utils

Este repositório contém três scripts Python para manipulação de PDFs. Cada script tem uma função específica, desde a contagem de páginas e geração de relatórios até a busca de termos em PDFs e a concatenação de arquivos PDF com rodapés personalizados.

## Índice
1. [Contador de PDFs e Páginas](https://github.com/quietbytesilence/pdf-utils/wiki#1-contador-de-pdfs-e-p%C3%A1ginas)
2. [Buscador de Termos em PDFs](https://github.com/quietbytesilence/pdf-utils/wiki#2-buscador-de-termos-em-pdfs)
3. [Concatenador de PDFs com Rodapé](https://github.com/quietbytesilence/pdf-utils/wiki#3-concatenador-de-pdfs-com-rodap%C3%A9)

---

## 1. Contador de PDFs e Páginas

### Descrição
Este script (`relatório-paginas.py`) conta o número de arquivos PDF em um diretório (e subdiretórios de um nível) e calcula o total de páginas em todos os PDFs encontrados. Ele gera um relatório em um arquivo de texto com os detalhes de cada PDF.

### Funcionalidades
- Conta o número de PDFs em um diretório.
- Calcula o total de páginas em todos os PDFs.
- Gera um relatório em um arquivo de texto.

### Dependências
- `os`: Para manipulação de caminhos e diretórios.
- `PyPDF2`: Para leitura de arquivos PDF.

### Instruções de Uso
1. Coloque o script no diretório onde deseja contar os PDFs.
2. Execute o script:
   ```bash
   python contar_pdfs_e_paginas.py
   ```
3. O script criará um arquivo `relatorio.txt` no mesmo diretório, contendo o número de PDFs e o total de páginas.

### Detalhes do Código
- **Função `contar_pdfs_e_paginas(diretorio=".")`**:
  - Percorre o diretório especificado (e subdiretórios de um nível).
  - Para cada arquivo PDF, conta o número de páginas usando `PyPDF2.PdfReader`.
  - Armazena os detalhes de cada PDF em uma lista.
  - Retorna o número de PDFs e o total de páginas.

- **Função `criar_relatorio(diretorio=".")`**:
  - Chama a função `contar_pdfs_e_paginas` para obter os detalhes dos PDFs.
  - Gera um arquivo `relatorio.txt` com os detalhes de cada PDF, o número total de PDFs e o total de páginas.

---

## 2. Buscador de Termos em PDFs

### Descrição
Este script (`buscador.py`) busca termos específicos em arquivos PDF dentro de um diretório e gera um novo PDF com as páginas onde os termos foram encontrados, destacando as ocorrências.

### Funcionalidades
- Busca termos individuais ou combinados em PDFs.
- Gera um PDF com as páginas onde os termos foram encontrados, destacando as ocorrências.
- Suporta termos combinados com o operador `&`.

### Dependências
- `os`: Para manipulação de caminhos e diretórios.
- `fitz` (PyMuPDF): Para manipulação de PDFs.
- `re`: Para expressões regulares.
- `argparse`: Para processamento de argumentos de linha de comando.
- `tqdm`: Para exibir uma barra de progresso.

### Instruções de Uso
1. Prepare um arquivo de texto (`wordlist.txt`) com os termos de busca, um por linha. Termos combinados devem ser separados por `&`.
2. Execute o script:
   ```bash
   python buscador_termos_pdfs.py -w wordlist.txt -o resultado.pdf
   ```
   - `-w`: Caminho para o arquivo de termos.
   - `-o`: Nome do arquivo de saída (opcional, padrão: `Resultados_DATA.pdf`).
   - `-p`: Diretório onde buscar os PDFs (opcional, padrão: diretório atual).

### Detalhes do Código
- **Função `carregar_termos(arquivo_termos)`**:
  - Carrega os termos de busca de um arquivo de texto.
  - Separa termos individuais e combinados.

- **Função `buscar_termos_em_pdf(caminho_pdf, keywords_individuais, keywords_combinados)`**:
  - Abre um PDF e busca os termos em cada página.
  - Retorna as referências das ocorrências.

- **Função `buscar_em_diretorio(pasta_base, keywords_individuais, keywords_combinados)`**:
  - Percorre o diretório e subdiretórios, buscando PDFs.
  - Usa `tqdm` para exibir uma barra de progresso.

- **Função `gerar_pdf_resultado(referencias, nome_saida)`**:
  - Gera um PDF com as páginas onde os termos foram encontrados, destacando as ocorrências.

- **Função `main()`**:
  - Processa os argumentos de linha de comando e executa a busca.

---

## 3. Concatenador de PDFs com Rodapé

### Descrição
Este script (`Concatenador OFC.py`) concatena todos os PDFs em um diretório em um único arquivo PDF, adicionando um rodapé personalizado em cada página.

### Funcionalidades
- Concatena PDFs em um único arquivo.
- Adiciona um rodapé personalizado em cada página.
- Ordena os PDFs numericamente antes da concatenação.

### Dependências
- `os`: Para manipulação de caminhos e diretórios.
- `PyPDF2`: Para manipulação de PDFs.
- `reportlab`: Para criação de rodapés.

### Instruções de Uso
1. Coloque os PDFs que deseja concatenar no mesmo diretório do script.
2. Execute o script:
   ```bash
   python concatenador_pdfs.py
   ```
3. O script gerará um arquivo `output.pdf` com todos os PDFs concatenados e rodapés adicionados.

### Detalhes do Código
- **Função `create_footer_pdf(text, filename)`**:
  - Cria um PDF temporário com o texto do rodapé.

- **Função `natural_sort_key(s)`**:
  - Ordena os arquivos numericamente.

- **Função `merge_pdfs(output_filename="output.pdf")`**:
  - Concatena os PDFs, adicionando o rodapé em cada página.
  - Usa `PyPDF2` para manipular os PDFs e `reportlab` para criar o rodapé.

