# Atividade 01: Conceitos Básicos de Machine Learning

> **Bootcamp:** Atlântico Avanti  
> **Módulo:** Básico em Machine Learning  
> **Aluno(a):** Igor Santana Sampaio  
> **Tipo:** Diagnóstica  

---

## 1. Explique, com suas palavras, o que é Machine Learning?

**Machine Learning** é uma subárea da Inteligência Artificial onde construímos modelos capazes de aprender/executar tarefas .Em vez de programar todas as regras manualmente, fornecemos dados para que o computador encontre padrões e aprenda como resolver um problema por conta própria. Por exemplo um filtro que analisa se um novo e-mail é *Spam* ou não.

---

## 2. Explique o conceito de conjunto de treinamento, conjunto de validação e conjunto de teste em Machine Learning.

Para compreender esses três conceitos, podemos utilizar a analogia de um estudante se preparando para uma prova importante:

* **Conjunto de Treinamento:** É a fase de aprendizado, onde passamos os dados para o modelo identificar padrões e características. *Seria o aluno estudando o conteúdo da apostila e fazendo exercícios com o gabarito ao lado.*
* **Conjunto de Validação:** É a fase de ajuste de rota. Usamos dados que o modelo ainda não viu para verificar se ele está realmente aprendendo ou apenas "decorando", permitindo ajustar os seus hiperparâmetros. *Seria o aluno fazendo um simulado: ele recebe uma nota preliminar e descobre onde precisa focar mais antes da prova real.*
* **Conjunto de Teste:** É a prova final. São dados não vistos/apresentados ao modelo já finalizado para atestar o seu desempenho real. *É o dia do provar, serve para medir a nota real, sem chance de fazer novos ajustes no modelo.*

---

## 3. Explique como você lidaria com dados ausentes em um conjunto de dados de treinamento.

Depende, eu iria analisar as seguintes situações:

1. **Deleção (*Drop*):** Se a quantidade de dados ausentes for excessivamente grande em uma coluna (ou se aquela amostra não fizer falta ao volume total), eu iria fazer a remoção daquele atributo ou registro, para não distorcer o aprendizado do modelo.
2. **Imputação de Dados:** Se a perda daquelas linhas for prejudicial ao tamanho do *dataset* ou a porcentagem de dados faltantes for pequena, eu iria preencher os NaN's utilizando valores estatísticos do próprio conjunto, tais como a **média**, a **mediana** ou a **moda**.

---

## 4. O que é uma matriz de confusão e como ela é usada para avaliar o desempenho de um modelo preditivo?

A **Matriz de Confusão** é uma tabela que compara os valores reais de um conjunto de dados com os valores preditos pelo modelo, permitindo avaliar detalhadamente onde ele está acertando e que tipo de erro está cometendo. Ela se divide em quatro quadrantes:

* **VP (Verdadeiro Positivo):** O valor real era verdade e o modelo previu como verdade.
* **VN (Verdadeiro Negativo):** O valor real era falso e o modelo previu como falso.
* **FP (Falso Positivo):** O valor real era falso, mas o modelo previu que era verdade
* **FN (Falso Negativo):** O valor real era verdade, mas o modelo previu que era falso

E a partir dessa matriz podemos calcular métricas tipo **Acuracia**, **Precisão**, **F1-Score** e **Recall**

---

## 5. Em quais áreas você acha mais interessante aplicar algoritmos de Machine Learning?

Eu acho interessante em **Cidades Inteligentes e Segurança Pública**. 

Criar um algoritimo que poderia ser usado em sistemas de monitoramento por câmeras de um centro urbano ou em áreas rurais para atuar na prevenção da violência. O modelo seria treinado para identificar risco como a detecção de uma arma de fogo ou o reconhecimento de uma postura hostil em um local de grande circulação. Com base nisso, o sistema emitiria alertas para as autoridades locais antes que o crime acontecer.