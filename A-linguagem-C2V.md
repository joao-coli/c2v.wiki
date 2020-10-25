# Linguagem
- [Estrutura](#estrutura)
- [Comandos](#comandos)
- [Exemplos](#exemplos)

## Estrutura
Um programa na linguagem C2V nada mais é que uma lista de comandos, e cada comando define atributos da página de produto a ser gerada. Como, exemplo, o código abaixo gera uma página contendo o nome da loja, nome do produto, seu preço e sua descrição:

```
loja: "Loja de exemplo"
titulo: "Produto fictício"
preco: 1999.99
descricao: "Descrição do produto"
```

Por padrão, esses são os quatro atributos obrigatórios em todo programa na linguagem C2V. A seção de [comandos](#comandos) apresenta mais informações sobre cada um, bem como lista outros comandos disponíveis dentro da linguagem.

## Comandos
Existem dois tipos gerais de comandos dentro da C2V: comandos de definição e comandos de listagem. Para ambos vale a regra de que um atributo ou listagem deve ser definido apenas uma vez, ocorrendo erro caso uma mesmo atributo tenha duas definições no mesmo arquivo C2V.

### Comandos de definição
Comandos de definição estão no padrão `atributo: valor` e são, basicamente, atribuições de valores para atributos. Os valores possíveis são números (inteiros ou de ponto flutuante, como 120.0, por exemplo) ou cadeias de caracteres entre aspas duplas (como "oi", por exemplo).
Atributos disponíveis:
- **loja** (*obrigatório*): define o nome da loja. Deve receber uma cadeia de caracteres.
- **titulo** (*obrigatório*): define o nome do produto. Deve receber uma cadeia de caracteres.
- **preco** (*obrigatório*): define o preço do produto. Deve receber um número positivo.
- **descricao** (*obrigatório*): define a descrição do produto. Deve receber uma cadeia de caracteres.
- **codigo** (*opcional*): define o código do produto. Deve receber uma cadeia de caracteres.
- **imagem** (*opcional*): define a imagem para o produto. Deve receber uma cadeia de caracteres contendo um caminho válido para uma imagem do tipo 'jpg', 'jpeg', 'png' ou 'bmp'. O caminho para esta imagem será passado ao HTML da forma que foi recebido; portanto, caminhos relativos devem ser relativos ao caminho do arquivo de **saída**. Dê preferência a caminhos absolutos.

### Comandos de listagem
Comandos de listagem definem atributos que podem receber uma lista de valores especificados em um determinado padrão. Todos os comandos desse tipo são opcionais. No geral, eles apresentam o seguinte formato:

```
comando:
   inicio
      valor1...
      valor2...
      ...
   fim
```

Comandos disponíveis:
- **lojas**: define uma lista de lojas parceiras a serem adicionadas, contendo um nome e um link para seu site. As lojas aparecerão acima do botão 'comprar', quando existirem, e se comportarão como links.  
    Seus atributos são:
    + nome: define o nome da loja parceira. Deve receber uma cadeia de caracteres.
    + site: define a url para o site da loja parceira. Deve receber uma cadeia de caracteres contendo uma url válida.
    Exemplo:
        ```
        lojas:
          inicio
            nome "Loja 1" site "http://loja1.com"
            nome "Loja 2" site "http://loja2.com"
          fim
        ```
- **avaliacoes**: define uma lista de avaliações para o produto, contendo uma nota, uma descrição e um autor. Quando existirem, as avaliações aparecerão abaixo da seção que contém a imagem, título e preço do produto.  
    Seus atributos são:
    + nota: define a nota dada pelo avaliador. Deve receber um número entre 0 e 10 (inclusive).
    + descricao: define o texto da avaliação. Deve receber uma cadeia de caracteres.
    + autor: define o nome do avaliador. Deve receber uma cadeia de caracteres.
    Exemplo:
        ```
        avaliacoes:
          inicio
            nota 8.3 descricao "Opinião sobre o produto" autor "Avaliador 1"
            nota 9 descricao "Opinião sobre o produto" autor "Avaliador 2"
          fim
        ```
- **sugestoes**: define uma lista de produtos sugeridos, contendo um nome e um preco. Quando existirem, as sugestões aparecerão no rodapé da página.  
    Seus atributos são:
    + nome: define o nome do produto sugerido. Deve receber uma cadeia de caracteres.
    + preco: define o preço do produto sugerido. Deve receber um número positivo.
    Exemplo:
        ```
        sugestoes:
          inicio
            nome "Produto 1" preco 1200
            nome "Produto 2" preco 1399.99
          fim
        ```
- **pagamentos**: define os modos de pagamento aceitos. Quando não informado, o padrão é o modo de pagamento à vista com o valor definido para o preço. O pagamento à vista pode ser redefinido e pode ser declarado ainda um modo com parcelamento.   
    Os modos possíveis são:
    + a vista: define o método de pagamento à vista.
        Atributos:
        * desconto (*opcional*): valor de desconto a ser aplicado ao preço total. Espera um número referente a um percentual (no mínimo 0 e no máximo 100). Caso não informado, seu valor padrão é 0.
        Exemplos:  
        ```
        pagamentos:
          inicio
            a vista
          fim
        ```
        ```
        pagamentos:
          inicio
            a vista desconto 11.2
          fim
        ```
    + parcelado: define o método de pagamento parcelado. O valor de cada parcela é definido pela divisão entre preço e quantidade, por padrão.
        Atributos:
        * de (*opcional*): valor mínimo de parcelas. Espera um número inteiro maior que 1. Caso não inserido, seu valor padrão é 2.
        * ate (*obrigatório*): valor máximo de parcelas. Espera um número inteiro maior que o valor mínimo de parcelas.
        ```
        pagamentos:
          inicio
            a vista desconto 10
            parcelado de 4 ate 12
          fim
        ```
        ```
        pagamentos:
          inicio
            parcelado ate 15
          fim
        ```
    Vale ressaltar que cada modo de pagamento pode ser definido uma única vez. Redefini-los implica em erro.

## Exemplos
Os exemplos podem ser encontrados no diretório `casos_de_teste/` deste repositório, onde estão separados de acordo com sua corretude. 