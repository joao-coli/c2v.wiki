# Execução
O C2V pode ser executado pelo padrão `python3 c2v.py comando`, onde 'comando' é um dos comandos disponíveis no transpilador C2V seguido pelos argumentos necessários, quando preciso.

## Comandos disponíveis
- **ajuda**: imprime na tela do terminal informações de como utilizar o programa. Não requer nenhum argumento/ flag.
- **analisar**: realiza as análises sintática e semântica em um arquivo contendo código C2V. Não gera código.  
    Argumentos (obrigatórios):
    + -e/--entrada: caminho válido para o arquivo de entrada a ser analisado, que deve conter código da linguagem C2V.
- **gerar**: realiza as análises sintática e semântica e, passando nelas, gera o código HTML resultante.  
    Argumentos (obrigatórios):
    + -e/--entrada: caminho válido para o arquivo de entrada a ser analisado, que deve conter código da linguagem C2V.
    + -s/--saida: caminho válido para gerar um arquivo de saída contendo o código HTML gerado.
- **testar**: executa múltiplos arquivos de teste contidos na pasta `casos_de_teste/`.  
    Argumentos (opcionais):
    + --sintatico: se utilizada, performa a análise de casos de teste onde se espera encontrar erros sintáticos. Executa arquivos no diretório `casos_de_teste/erros_sintaticos/`
    + --semantico: se utilizada, performa a análise de casos de teste onde se espera encontrar erros semânticos. Executa arquivos no diretório `casos_de_teste/erros_semanticos/`
    + --geracao: se utilizada, performa a análise e geracao de código de casos de teste onde não se espera encontrar erros. Executa arquivos no diretório `casos_de_teste/corretos/`. Os arquivos de saída são salvos no diretório `saida/corretos/`.
