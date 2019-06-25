## **TDD - Test Driven Development**
* O conceito de Desenvolvimento Guiado por Testes define que antes de criarmos um código novo (classe), devemos escrever um teste (classe de test case) para ele. Essa prática traz vários benefícios às equipes de desenvolvimento e inclusive estes testes serão usados como métrica em todo o tempo de vida do projeto.

* Em nosso projeto, foi utilizado o Maven juntamente com o JUnit para os testes, onde sempre que a ferramenta de integração contínua (Travis CI) é chamada para analisar algum commit ou Pull Request, alguns testes que criamos são então executados, estes testes se encontram no diretório src/TestesCompletos.

## **Issues Testadas**

- Issue#2 ( https://github.com/ES2-UFPI/Trabalho-Final-Comput3iros/issues/2 )
- Issue#4 ( https://github.com/ES2-UFPI/Trabalho-Final-Comput3iros/issues/4 )
- Issue#6 ( https://github.com/ES2-UFPI/Trabalho-Final-Comput3iros/issues/6 )
- Issue#7 ( https://github.com/ES2-UFPI/Trabalho-Final-Comput3iros/issues/7 )
- Issue#9 ( https://github.com/ES2-UFPI/Trabalho-Final-Comput3iros/issues/9 )
- Issue#15 ( https://github.com/ES2-UFPI/Trabalho-Final-Comput3iros/issues/15 )
- Issue#15 ( https://github.com/ES2-UFPI/Trabalho-Final-Comput3iros/issues/16 )
- Issue#50 ( https://github.com/ES2-UFPI/Trabalho-Final-Comput3iros/issues/50 )
- Alguns outros testes foram feitos mas não tinham uma issue específica para os mesmos.

## **Maven**

* A parte de teste utilizados foi desenvolvido utilizando o Maven, uma ferramenta de gerenciamento e compreensão de projetos de software desenvolvido pela Apache. Com base no conceito de um modelo de objeto de projeto (POM), o Maven pode gerenciar a criação, o relatório e a documentação de um projeto a partir de uma informação central.
O Maven permite que um projeto construa usando seu modelo de objeto de projeto (POM) e um conjunto de plugins que são compartilhados por todos os projetos usando o Maven, fornecendo um sistema de construção uniforme.

## **JUnit**

* O JUnit é um framework open-source, que se assemelha ao raio de testes software java, criado por Erich Gamma e Kent Beck, com suporte à criação de testes automatizados na linguagem de programação Java. Esse framework facilita a criação e manutenção do código para a automação de testes com apresentação dos resultados.

* Para usar o JUnit em sua máquina basta ter em mente essas duas idéias:

- 1) Caso você não tenha o JUnit instalado, faça o download do arquivo junit.jar em www.junit.org, após inclua-o no classpath para compilar e rodar os programas de teste.

- 2) Porém o JUnit já vem configurado nas versões recentes de IDE’s como Eclipse, NetBeans, JBuilder, BlueJ e outros.

- No nosso caso, o Maven já integra o Junit para que o Travis CI faça os testes devidamente.