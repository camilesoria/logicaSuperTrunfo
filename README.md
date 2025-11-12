# Desafio Super Trunfo - Comparação Interativa (Solução em C)

> Status: Concluído 🚀

Este repositório contém a minha solução para o desafio "Super Trunfo - Países", um projeto acadêmico focado na lógica de comparação e na criação de menus interativos em C.

## 🎯 Nível Realizado

Este código implementa a solução completa para o **Nível Mestre** do desafio.

O programa é totalmente interativo. Ele primeiro cadastra os dados de duas cartas (jogadores) e, em seguida:
1.  Pede ao usuário para escolher o **primeiro** atributo a ser comparado, usando um menu.
2.  Pede ao usuário para escolher o **segundo** atributo, com uma validação que impede escolher o mesmo atributo duas vezes.
3.  Compara os valores de ambos os atributos, usando **operadores ternários** para determinar o vencedor de cada rodada.
4.  Calcula um vencedor final com base na soma dos atributos e lida com empates.

## 🛠️ Conceitos Aplicados

* **Linguagem C**
* **`switch-case`:** Utilizado para criar os menus de seleção de atributos.
* **`if / else if / else`:** Usado para a validação de entrada (verificar se os atributos escolhidos são iguais) e para exibir o resultado final do jogo.
* **Operador Ternário (`? :`):** Usado de forma avançada para a lógica principal de comparação (ex: `resultado1 = valor1 > valor2 ? 1 : valor1 < valor2 ? 2 : 0;`).
* **Ponteiros (Básico):** Uso de `char *` (ponteiro para char) para armazenar o *nome* do atributo escolhido e exibi-lo no final (ex: `atrEscolhido1 = "População";`).
* **Validação de Entrada:** O código verifica ativamente se o usuário cometeu um erro (como escolher o mesmo atributo duas vezes).
* **Entrada e Saída (`printf`, `scanf`):** Incluindo o ` %[^\n]` para ler nomes com espaços.

## ⚙️ Como Executar

Se você quiser testar o projeto:

1.  Clone este repositório:
    ```bash
    git clone https://github.com/camilesoria/logicaSuperTrunfo.git
    ```
2.  Navegue até a pasta do projeto e compile o arquivo `.c`:
    ```bash
    gcc logicaSuperTrunfo.c -o super_trunfo_interativo
    ```
3.  Execute o programa:
    ```bash
    ./super_trunfo_interativo
    ```

---

## 📜 Descrição Original do Desafio (Fornecida pela Faculdade)

Bem-vindo ao desafio "Super Trunfo - Países"! Neste projeto, você desenvolverá um sistema para comparar cartas baseadas em atributos de cidades. O desafio é dividido em três níveis: Novato, Aventureiro e Mestre. Cada nível adiciona novas funcionalidades e complexidades, permitindo um aprendizado progressivo.
