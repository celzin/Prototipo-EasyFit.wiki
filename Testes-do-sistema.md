# Dois processos para testagem do sistema

## 1️⃣   **Ciclo do Processo de Teste**

<p>

- Utilizamos a ideia de **Desenvolvimento em Espiral** para o processo de criação de nosso software, então basicamente o processo de teste se dará da seguinte maneira:
- **Planejar → Projetar → Executar → Entregar**
    - (com esse **ciclo girando** e se **renovando** sempre que chega ao fim)

</p>

<div align="center">
  
| Etapas do processo de teste | Tempo estimado |
| :---: | :---: |
| Planejar testes | 20% |
| Projetar testes | 30% |
| Executar testes | 45% | 
| Entrega | 5% | 

**Tabela 1:** Tabela de descrição de testes do projeto.

</div>

## 2️⃣   **Testes unitários**

<p>

- Por se tratar de um projeto utilizando Dart e Flutter, iremos utilizar um **pacote test**, instalando-o na parte de dependências no *pubspec.yaml*

- Todos os testes são executados dentro de uma função test.

- Se o resultado do teste não houver erros, retorna +1

<div align="center">

![image](https://user-images.githubusercontent.com/84406892/200321719-d0f55913-d30d-42f7-9d9d-89d006bd83ee.png)

**Imagem 1:** Saída dos testes sem erro.

</div>

- Havendo erros, retornará

<div align="center">

![image](https://user-images.githubusercontent.com/84406892/200321872-53d91962-01b8-4fb5-a9db-fd0da31341bf.png)


**Imagem 2:** Saída dos testes com erro.

</div>


- Também mostra o arquivo, linha e descrição do teste onde ocorreu o erro (essa descrição é colocada na função test), e também retorna, quando possível, dois valores, sendo um o valor esperado e o outro o valor encontrado.

</p>

## **3️⃣  Planejamento dos testes**

- Os testes serão realizados através de dispositivos virtuais criados nas máquinas e dispositivos móveis dos desenvolvedores. Em nosso planejamento, seguiremos a ideia de prototipação e testagens frequentes, com o desenvolvimento em equipe e novas análises de risco e requisitos conforme cada teste aplicados e funções testadas.

## **4️⃣  Especificação dos testes**

- Pensando em cenários mais específicos para nossos testes, pode-se apontar uma menor proporção de testes para a plataforma do iOS devido à menor disponibilidade de acesso a tais aparelhos, porém a linguagem aplicada abrange todas as plataformas.

## **5️⃣  Modelagem dos testes**

- Para aplicação de nossos testes, serão implementados, primeiramente, os cenários principais apresentados para a ideia principal do aplicativo e posteriormente, as funções secundárias, porém não menos importantes, que complementaram o aplicativo.

## **6️⃣   Preparação do ambiente de testes**

- Toda a arquitetura de testes serão aplicados na plataforma do Android Studio, primeiramente em um dispositivo virtual e, posteriormente, em dispositivos móveis reais.

## **7️⃣   Execução dos testes**

- Alguns testes já foram executados em diversas versões do aplicativo, todas elas arquivadas no GitHub. Porém, como ainda estamos no processo de desenvolvimento do projeto, não é possível afirmar que os critérios de aceite foram, nem mesmo, parcialmente cobertos.