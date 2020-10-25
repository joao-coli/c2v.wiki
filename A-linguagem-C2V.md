# Linguagem
- [Estrutura](#estrutura)
- [Comandos](#comandos)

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
Existem dois tipos gerais de comandos dentro da C2V: comandos de definição e comandos de listagem.

### Comandos de definição
Comandos de definição estão no padrão `atributo: valor` e são, basicamente, atribuições de valores para atributos. Os valores possíveis são números (inteiros ou de ponto flutuante, como 120.0, por exemplo) ou cadeias de caracteres entre aspas duplas (como "oi", por exemplo).
Atributos disponíveis:
- **loja** (*obrigatório*): define o nome da loja. Deve receber uma cadeia de caracteres.
- **titulo** (*obrigatório*): define o nome do produto. Deve receber uma cadeia de caracteres.
- **preco** (*obrigatório*): define o preço do produto. Deve receber um número.
- **descricao** (*obrigatório*): define a descrição do produto. Deve receber uma cadeia de caracteres.
- **codigo** (*opcional*): define o código do produto. Deve receber uma cadeia de caracteres.
- **imagem** (*opcional*): define a imagem para o produto. Deve receber uma cadeia de caracteres contendo um caminho válido para uma imagem do tipo 'jpg', 'jpeg', 'png' ou 'bmp'.
