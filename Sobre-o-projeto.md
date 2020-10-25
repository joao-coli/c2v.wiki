# Projeto
Desenvolvido em Python com base na biblioteca [textX](https://github.com/textX/textX), o C2V nada mais é que um transpilador simples que leva programas na linguagem C2V a código de marcação de hipertexto - HTML - num padrão para páginas de produtos de um site de e-commerce genérico.

- [Estrutura](#estrutura)
- [Código](#código)

## Estrutura
- `/`  
- |_ `casos_de_teste/`: contém diretórios onde estão armazenados diferentes casos de teste, separados por sua corretude. Todos os subdiretórios contém 3 arquivos.  
    + |_ `corretos/`: casos de teste onde não há erros no código. 
    + |_ `erros_semanticos/`: casos de teste onde há erros semânticos diversos.
    + |_ `erros_sintaticos/`: casos de teste onde há erros sintáticos diversos.
- |_ `imagens`: diretório contendo imagens. Originalmente, contém imagens utilizadas nos casos de teste
- |_ `saida/`: diretório para armazenamento de arquivos de saída.
    + |_ `corretos/`: diretório onde ficam salvos os arquivos de saída para os casos de testes sem erros.
        * |_ `imagens/`: cópia da pasta imagens anterior. Existe aqui pois os casos de teste sem erros usam caminhos relativos para as imagens.
- |_ `src`: diretório contendo o *core* do transpilador, incluindo a gramática, arquivos de análise e geração de código.
    + |_ `__init__.py`: arquivo que indica ao interpretador do Python que este diretório pode ser tratado como um módulo.
    + |_ `Analisador.py`: arquivo contendo classes base para impressão de erros.
    + |_ `c2v.tx`: arquivo contendo a definição da gramática da linguagem C2V por meio da linguagem do textX.
    + |_ `C2VArgParser.py`: arquivo onde são definidos os argumentos aceitos na linha de comando para a execução do transpilador.
    + |_ `C2VGerador.py`: arquivo onde está desenvolvido o gerador de código para o transpilador.
    + |_ `C2VSemantico.py`: arquivo onde está desenvolvido o analisador semântico para o transpilador.
    + |_ `C2VSintatico.py`: arquivo onde está desenvolvido o analisador sintático para o transpilador.
    + |_ `template.html`: arquivo onde está desenvolvido o template em HTML para a geração de código. Contém diversos placeholders nos lugares onde se esperariam os atributos e comandos.
- |_ `.gitignore`: arquivo do git para evitar que arquivos de cache e compilação individuais cheguem ao repositório.
- |_ `c2v.py`: arquivo de execução do transpilador. Gere todo o *pipeline* e interpretação de argumentos.
- |_ `README.md`: arquivo contendo informações relevantes sobre o projeto.

## Código
Em geral, todos os arquivos de código possuem alguma documentação. Funções mais complexas tem mais documentação atrelada, ao passo que trechos de código considerados mais explícitos nem sempre apresentam a mesma quantidade de comentários.