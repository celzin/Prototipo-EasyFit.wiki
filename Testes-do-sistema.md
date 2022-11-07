# Dois processos para testagem do sistema

## 1️⃣   **Ciclo do Processo de Teste**

<p>

- Utilizamos a ideia de **desenvolvimento em Espiral** para o processo de criação de nosso software, então basicamente o processo de teste se dará da seguinte maneira:
- **planejar → projetar → executar → entregar**
    - (com esse **ciclo girando** e se **renovando** sempre que chega ao fim)

</p>

<div align="center">
  
| Etapas do processo de teste | Tempo estimado |
| :---: | --- |
| Planejar testes | 20% |
| Projetar testes | 30% |
| Executar testes | 45% | 
| Entrega | ... | 

**Tabela 1:** Tabela de descrição de testes do projeto.

</div>

## 2️⃣   **Testes unitários**

<p>

Por se tratar de um projeto utilizando Dart e Flutter, iremos utilizar um **pacote test**, instalando-o na parte de dependências no *pubspec.yaml*

Todos os testes são executados dentro de uma função test.

Se o resultado do teste não houver erros, retorna +1

![image](https://user-images.githubusercontent.com/84406892/200321719-d0f55913-d30d-42f7-9d9d-89d006bd83ee.png)

**Imagem 1:** Saída dos testes sem erro.

Havendo erros, retornará

![image](https://user-images.githubusercontent.com/84406892/200321872-53d91962-01b8-4fb5-a9db-fd0da31341bf.png)

**Imagem 2:** Saída dos testes com erro.

Também mostra o arquivo, linha e descrição do teste onde ocorreu o erro (essa descrição é colocada na função test), e também retorna, quando possível, dois valores, sendo um o valor esperado e o outro o valor encontrado.

</p>