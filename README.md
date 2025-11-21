Cálculo de IMC em JavaFX

Aplicação desenvolvida como exercício de laboratório para prática de interface gráfica em JavaFX, lógica de programação, cálculo de IMC e manipulação de arquivos.

Objetivo

Criar um sistema gráfico que permita cadastrar pessoas, calcular o IMC, exibir os resultados e salvar/carregar registros usando um arquivo no formato CSV.

Funcionalidades

Cadastro de Nome, Altura e Peso.

Cálculo automático do IMC.

Exibição da classificação do IMC conforme tabela padrão.

Salvamento dos dados em um arquivo dados_pessoas.txt no formato CSV.

Carregamento dos registros salvos e exibição em uma tabela (TableView).

Interface gráfica construída em JavaFX.

Tecnologias Utilizadas

Java

JavaFX

FileWriter e BufferedReader (manipulação de arquivo)

TableView para listagem de dados

Estrutura Recomendada do Projeto
src/
 └── sample/
      ├── Pessoa.java
      ├── ArquivoUtil.java
      └── IMCApp.java

1. Pessoa.java

Classe que representa cada pessoa cadastrada.
Atributos: nome, altura, peso e imc.
Inclui método para cálculo automático do IMC.

2. ArquivoUtil.java

Classe utilitária responsável por:

Salvar a lista de pessoas em arquivo CSV.

Carregar os dados salvos e convertê-los em objetos Pessoa.
Usa FileWriter, BufferedWriter e BufferedReader.

3. IMCApp.java

Classe principal da aplicação JavaFX.
Responsável por:

Interface gráfica.

Ações dos botões (Calcular, Salvar e Carregar).

Lógica de vinculação entre campos e tabela.

Cálculo do IMC

Fórmula utilizada:

IMC = peso / (altura * altura)

Classificação usada no sistema:

Abaixo do peso: IMC < 18.5

Peso normal: 18.5 ≤ IMC < 24.9

Sobrepeso: 25 ≤ IMC < 29.9

Obesidade Grau 1: 30 ≤ IMC < 34.9

Obesidade Grau 2: 35 ≤ IMC < 39.9

Obesidade Grau 3: IMC ≥ 40

Formato do Arquivo

O arquivo dados_pessoas.txt deve conter linhas no seguinte formato:

nome,altura,peso,imc


Exemplo:

Ana Silva,1.65,60.0,22.04
João Costa,1.80,95.0,29.32

Como Executar

Certifique-se de ter Java e JavaFX configurados.

Compile as classes.

Execute a classe principal IMCApp.java.

Preencha os campos e utilize os botões para calcular, salvar ou carregar dados.

Tratamento de Erros

Conversão de valores numéricos possui tratamento para entradas inválidas.

Erros de leitura e escrita no arquivo são tratados e exibidos ao usuário.

Arquivo de Exemplo

O projeto deve incluir um arquivo dados_pessoas.txt contendo alguns registros já cadastrados para teste.
