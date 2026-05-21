# 🛒 E-Commerce Console Shopping Cart — Módulo em C

Este projeto foi desenvolvido como parte da avaliação final (A4) da disciplina de Bases de Linguagem de Programação no curso de Ciência da Computação na Universidade Veiga de Almeida (UVA). O objetivo geral do grupo foi construir o **Fláviozon**, um sistema de e-commerce completo baseado em terminal (console) simulando o fluxo de compras.

### 👥 Trabalho em Equipe & Contribuição
O ecossistema do e-commerce foi dividido de forma modular em 5 partes independentes. Dentro do grupo, fui o responsável exclusivo pelo desenvolvimento do **Módulo Carrinho** (`carrinho.c`), integrando a lógica de negócios e persistência de dados da sacola de compras por meio de um arquivo de cabeçalho compartilhado (`flaviozon.h`).

Minhas principais implementações foram:
* **Gerenciamento Seguro de Memória:** Uso da função `memset` para limpar e inicializar o array estático do carrinho, evitando lixo de memória na execução do programa.
* **Algoritmo de Deduplicação por ID:** Desenvolvimento da lógica de inserção inteligente. Ao adicionar um item, o sistema faz uma busca linear; se o produto já existe na sacola, apenas incrementa a quantidade, evitando itens duplicados.
* **Remoção com Compactação de Array:** Criação da lógica de atualização do carrinho. Caso a nova quantidade de um item seja definida como zero, o sistema remove o produto e faz o deslocamento (shift) de todos os elementos subsequentes para preencher o espaço, mantendo a integridade do array.
* **Cálculos de Totais e Logística:** Desenvolvimento de funções auxiliares para somar os preços dos itens (total da compra) e acumular o peso total em kg, dado essencial consumido pelo módulo de frete da equipe.

### 🛠️ Tecnologias que Pratiquei:
* Linguagem C pura
* Estruturas de Dados (`Structs`) e Ponteiros para persistência de escopo
* Manipulação e compactação manual de Arrays Estáticos com contadores
* Modularização de software e arquivos de cabeçalho (`.h`)

---

## ⚙️ Como rodar o módulo localmente

### Pré-requisitos
Você precisa ter o compilador **GCC** instalado em seu ambiente.

### Passo a Passo

* No terminal, com o arquivo de cabeçalho (`flaviozon.h`), a lógica do carrinho (`carrinho.c`) e o arquivo principal de testes na mesma pasta, compile os códigos:
    ```bash
    gcc main.c carrinho.c -o teste_carrinho
    ```

* Execute o programa gerado para testar os fluxos no console:
    ```bash
    ./teste_carrinho
    ```

---
*Nota: Este repositório destaca a minha contribuição individual com foco em portfólio. A arquitetura geral do projeto acadêmico previa a integração deste código com os demais módulos de catálogo de produtos, cálculo de frete e emissão de nota fiscal desenvolvidos pela equipe.*