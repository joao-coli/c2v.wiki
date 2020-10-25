# C2V
- [Introdução](#introdução)
- [Contribuição e informações sobre o projeto](#contribuição-e-informações-sobre-o-projeto)
- [Linguagem](#linguagem)
- [Execução](#execução)
- [Saída](#saída)
- [Ferramentas](#ferramentas)
- [Inspirações](#inspirações)

## Introdução
A linguagem C2V (*Code2Vending* ou Coli2Vitor) foi desenvolvida como trabalho final para a disciplina de Construção de Compiladores 1, ministrada pelo Prof. Dr. Daniel Lucrédio no Bloco C do semestre ENPE 2020/1 na Universidade Federal de São Carlos - UFScar. O objetivo da linguagem é criar uma base para uma página de venda de um produto a partir de uma série de comandos simples, que podem estar dispostos em qualquer ordem.
Há um [vídeo explicativo](https://www.youtube.com/watch?v=1Bm8OLrl7xw) breve disponível no Youtube que passa pelo principais pontos deste projeto.

## Contribuição e informações sobre o projeto
Informações como a estrutura do transpilador e informações sobre o código podem ser encontradas na [página do projeto](https://github.com/joao-coli/c2v/wiki/Sobre-o-projeto), de forma a auxiliar aqueles que desejarem contribuir de alguma maneira.

## Linguagem
Apesar de possuir regras simples e com palavras-chave intuitivas, algumas regras devem ser seguidas. A wiki contém uma [página dedicada à linguagem](https://github.com/joao-coli/c2v/wiki/A-linguagem-C2V) onde há uma descrição mais detalhada da linguagem.

## Execução
Uma lista de comandos pode ser obtida a partir da execução de `python3 cv2.py ajuda` ou obtida na [página de execução](https://github.com/joao-coli/c2v/wiki/Execu%C3%A7%C3%A3o-do-programa).

## Saída
Dado um programa válido (isto é, que passe por todos os testes do transpilador) na linguagem C2V, tem-se como saída um arquivo HTML com a página do produto contendo todas as informações inseridas. Caso as análises falhem, porém, os erros encontrados serão impressos no terminal e nenhum arquivo é gerado ou atualizado.

## Ferramentas
A única biblioteca externa utilizada no projeto é a [textX](https://github.com/textX/textX) - testada na versão '2.2.0'. Ademais, a única outra dependência é a linguagem de programação [Python](https://www.python.org/), testada em versões superiores à 3.5, e requisitada tanto pela biblioteca textX quanto pelo próprio transpilador C2V.

Os arquivos de saída com a extensão '.html' podem ser abertos em qualquer navegador moderno e modificados em qualquer editor de texto ou IDE de escolha do usuário.

## Inspirações
O nome do projeto vem de uma simples mudança do nome [B2W](https://ri.b2w.digital/), que é a empresa responsável por gerenciar diversos *marketplaces* como as lojas [Americanas](https://www.americanas.com.br/), [Shoptime](https://www.shoptime.com.br/) e [Submarino](https://www.submarino.com.br/).

Como fonte de inspiração para a documentação e também para esta wiki, vale mencionar os projetos [SimpleSonora](https://github.com/Comp-UFSCar/simple-sonora), [textX](https://github.com/textX/textX) e por fim [Django](https://github.com/django/django), que possui uma das melhores e mais extensas documentações dentre todos os programas e projetos de código aberto no mundo.