# Desistência e engajamento em cursos online: uma análise exploratória da base OULAD

**Gabriel Soares Ferreira do Amaral**

Pós-graduação em Ciência de Dados, PUC-Rio. MVP da disciplina de Análise de Dados e Boas Práticas.

Versão v1.0, de 20/12/2026. O notebook foi executado do início ao fim no Google Colab, com Python 3.13.18 e pandas 2.2.3. As 28 células de código terminaram sem erro.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/amarok30/mvp-analise-de-dados/blob/main/mvp_analise_de_dados.ipynb)

**Notebook no Colab, com leitura e escrita:** <https://colab.research.google.com/drive/1yMR4tTkV7zz__JSik4wJfOgxkIrqoGqH>

**Leitura do projeto:** [perguntas](#1-problema-e-perguntas) · [dados](#2-dados) · [notebook](#3-o-notebook) · [figuras](#4-figuras) · [pré-processamento](#5-pré-processamento) · [como executar](#6-como-executar) · [uso de IA](#8-uso-de-ia).

O relatório completo é o notebook [`mvp_analise_de_dados.ipynb`](mvp_analise_de_dados.ipynb). Este arquivo apresenta o trabalho e mostra como reproduzi-lo.

## RESUMO

Este trabalho faz a análise exploratória e o pré-processamento da base Open University Learning Analytics Dataset
(OULAD), que reúne 32.593 matrículas de alunos em sete módulos de uma universidade a distância, em 2013 e 2014.
O interesse é levantar questões e ideias para o planejamento didático de um curso online próprio. Duas perguntas
orientam a análise: como os cancelamentos se distribuem no tempo e como a desistência varia entre os módulos (H1);
e como o engajamento das quatro primeiras semanas difere entre os resultados finais (H2). O notebook é o relatório do
trabalho. Ele reúne o diagnóstico de qualidade dos dados, cinco figuras, três decisões de pré-processamento com
alternativas executadas e comparadas e a conclusão. Os cancelamentos aparecem antes do início e durante o curso, e a
proporção de desistência varia entre os módulos: 44,5% em CCC e 11,5% em GGG. Nas quatro primeiras semanas, os grupos
aprovados tiveram maior participação registrada: a mediana de cliques vai de 36, entre quem desistiu, a 299, entre quem
foi aprovado com distinção. A análise é descritiva. Não há treinamento de modelo, teste
estatístico nem afirmação de causa.

**Palavras-chave:** análise exploratória de dados; pré-processamento; analítica da aprendizagem; desistência; engajamento.


## 1 PROBLEMA E PERGUNTAS

**Objetivo.** Analisar padrões de desistência e engajamento em cursos online da base OULAD, buscando levantar questões
e ideias para o planejamento didático, a organização das atividades e o acompanhamento dos participantes de um curso
próprio. A análise será exploratória e descritiva, considerando as diferenças entre o contexto da Open University e o
curso que se pretende desenvolver.

**Quadro 1 - Perguntas do trabalho**

| # | Pergunta | Onde está a evidência |
|---|---|---|
| H1 | Como os cancelamentos de matrícula se distribuem ao longo do tempo em relação ao início dos cursos, e como a proporção de desistência varia entre os módulos? | Figuras 2 e 3; Tabelas 17 e 18 |
| H2 | Como o engajamento registrado nas quatro primeiras semanas — quantidade de cliques, dias ativos e uso dos diferentes tipos de atividade — difere entre alunos com diferentes resultados finais? | Figuras 4 e 5; Tabelas 21 a 24 |

Fonte: o autor (2026).

As respostas, com evidências e limites, estão na seção 6 do notebook.


## 2 DADOS

**Quadro 2 - Fonte dos dados**

| Item | Informação |
|---|---|
| Base | Open University Learning Analytics Dataset (OULAD) |
| Fonte | UCI Machine Learning Repository, base 349 |
| Link | <https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset> |
| Descrição das colunas | <https://research.stem.open.ac.uk/ouanalyse/open-dataset-more/> |
| Identificador | DOI 10.24432/C5KK69 |
| Licença | Creative Commons Attribution 4.0 International (CC BY 4.0) |
| Data de obtenção | 19/12/2026 |
| Tamanho | 46.748.244 bytes; 7 tabelas, das quais 5 são usadas |
| SHA-256 | `f2ed1902616c1fe8d2824d872c0b7d2d72be435bf0124d077044fe4be2c6d3e4` |

Fonte: o autor (2026), com base em Kuzilek, Hlosta e Zdrahal (2015).

O notebook baixa o arquivo direto da UCI e compara o SHA-256 com o valor do quadro. Se o arquivo for diferente, a
execução para. Os dados não ficam neste repositório.

**Quadro 3 - Tabelas usadas**

| Tabela | Linhas | Colunas | Conteúdo |
|---|---|---|---|
| `studentInfo` | 32.593 | 12 | Cadastro do aluno e resultado final de cada matrícula |
| `studentRegistration` | 32.593 | 5 | Dia do registro e dia do cancelamento |
| `courses` | 22 | 3 | Duração de cada apresentação de cada módulo |
| `vle` | 6.364 | 6 | Materiais do ambiente virtual e tipo de atividade de cada um |
| `studentVle` | 10.655.280 | 6 | Cliques de cada aluno, por dia e por material |

Fonte: o autor (2026), com base em Kuzilek, Hlosta e Zdrahal (2015).

Cada linha da tabela de análise é uma matrícula: um aluno em uma apresentação de um módulo. Um aluno pode ter mais de
uma matrícula. A coluna `final_result` é o alvo e tem quatro classes: *Withdrawn* (Desistiu), *Fail* (Reprovou), *Pass*
(Aprovou) e *Distinction* (Aprovou com distinção).


## 3 O NOTEBOOK

O notebook segue o modelo da disciplina e mantém os sete títulos principais.

**Quadro 4 - Seções do notebook**

| Seção | Conteúdo |
|---|---|
| 1. Problema e perguntas | Contexto, objetivo, H1, H2 e limites dos dados |
| 2. Fonte e significado dos dados | Proveniência, licença e dicionário das variáveis |
| 3. Ambiente e carregamento | Versões, carga por link com conferência do SHA-256, verificação das chaves e montagem da tabela de análise, com 32.593 linhas e 38 colunas |
| 4. Análise exploratória | Diagnóstico de qualidade (Tabelas 1 a 12), estatísticas descritivas (Tabelas 13 a 15) e Figuras 1 a 5 |
| 5. Pré-processamento e decisões | Decisões D1, D2 e D3, cada uma com alternativas executadas e comparadas (Tabelas 25 a 29) |
| 6. Respostas e conclusão | Respostas a H1 e H2, limites, referências e declaração de uso de IA |
| 7. Checklist de entrega | Localização de cada item pedido no enunciado |

Fonte: o autor (2026).

As tabelas e as figuras usam rótulos em português e números no padrão brasileiro. Os dados mantêm os nomes de colunas e
as categorias originais da fonte. A correspondência está no dicionário da seção 2.2 do notebook.


## 4 FIGURAS

A leitura de cada figura, com evidência e limite, está na seção 4.3 do notebook.

**Figura 1 - Matrículas por resultado final**

![Gráfico de barras com o número de matrículas em cada resultado final](docs/img/figura-1.png)

Fonte: o autor (2026), com dados de Kuzilek, Hlosta e Zdrahal (2015).

**Figura 2 - Cancelamentos por semana da apresentação**

![Histograma do dia do cancelamento, em barras de sete dias, com marcas no início da apresentação e no fim da quarta semana](docs/img/figura-2.png)

Fonte: o autor (2026), com dados de Kuzilek, Hlosta e Zdrahal (2015).

**Figura 3 - Resultado final por módulo**

![Barras empilhadas até 100% com a proporção de cada resultado final nos sete módulos](docs/img/figura-3.png)

Fonte: o autor (2026), com dados de Kuzilek, Hlosta e Zdrahal (2015).

**Figura 4 - Engajamento antes do início e nas quatro primeiras semanas, por resultado final**

![Três painéis de diagramas de caixa: cliques antes do início, cliques nas quatro primeiras semanas e dias ativos nas quatro primeiras semanas](docs/img/figura-4.png)

Fonte: o autor (2026), com dados de Kuzilek, Hlosta e Zdrahal (2015).

**Figura 5 - Uso de cada tipo de atividade nas quatro primeiras semanas, por resultado final**

![Mapa de calor com o percentual de matrículas que usaram cada tipo de atividade, por resultado final](docs/img/figura-5.png)

Fonte: o autor (2026), com dados de Kuzilek, Hlosta e Zdrahal (2015).


## 5 PRÉ-PROCESSAMENTO

Cada decisão executa as alternativas, compara os resultados em uma tabela e aplica uma delas. A divisão em treino e
teste, por aluno, vem antes do cálculo dos valores que preenchem as ausências. A análise exploratória e a escolha dos
tipos de atividade usaram a base completa. Por isso, os conjuntos mostram a preparação dos dados e não servem como
teste de previsão.

**Quadro 5 - Decisões de pré-processamento**

| Decisão | Alternativas comparadas | Alternativa aplicada |
|---|---|---|
| D1. Divisão em treino e teste | Aleatória estratificada; por aluno; temporal | Por aluno |
| D2. Janela de observação do engajamento | Curso inteiro; quatro primeiras semanas | Quatro primeiras semanas |
| D3. Ausências em `imd_band` e em `date_registration` | Categoria "Desconhecido"; moda do treino; remoção das linhas | Categoria "Desconhecido", com a mediana do treino para a data de registro |

Fonte: o autor (2026).

A necessidade, a justificativa, a validação e a limitação de cada decisão estão na seção 5 do notebook.

O resultado são quatro objetos em memória: `X_treino_final`, com 26.122 linhas e 24 colunas, `y_treino_final`,
`X_teste_final`, com 6.471 linhas e 24 colunas, e `y_teste_final`. Nenhum aluno aparece nas duas partes. O trabalho
termina com os dados preparados. Nenhum modelo é treinado.


## 6 COMO EXECUTAR

1. Abra o notebook no Google Colab por um dos links do início deste arquivo.
2. No menu, escolha "Ambiente de execução" e depois "Executar tudo".
3. Aguarde o fim da execução. No Colab, ela levou cerca de um minuto; o tempo depende do ambiente e da conexão. Os dados
   são baixados pelo próprio notebook.

Não é preciso enviar arquivos nem informar credenciais do aluno. O Colab pode pedir login na conta Google de quem
executa.

**Quadro 6 - Versões da execução entregue**

| Biblioteca | Versão |
|---|---|
| Python | 3.13.18 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |
| scikit-learn | 1.6.1 |

Fonte: o autor (2026).

As versões também são impressas na seção 3 do notebook e estão em [`requirements.txt`](requirements.txt). A semente das
operações aleatórias é fixa (`SEMENTE = 42`).


## 7 ESTRUTURA DO REPOSITÓRIO

**Quadro 7 - Arquivos do repositório**

| Arquivo | Conteúdo |
|---|---|
| [`mvp_analise_de_dados.ipynb`](mvp_analise_de_dados.ipynb) | Notebook com o relatório completo, já executado |
| [`README.md`](README.md) | Este arquivo |
| [`docs/img/`](docs/img/) | As cinco figuras do notebook, usadas neste arquivo |
| [`requirements.txt`](requirements.txt) | Versões das bibliotecas da execução entregue |
| [`LICENSE`](LICENSE) | Licença do código (MIT). Os dados seguem a licença CC BY 4.0 da fonte |

Fonte: o autor (2026).


## 8 USO DE IA

A declaração de uso de IA está na seção 6.2 do notebook.


## REFERÊNCIAS

KUZILEK, J.; HLOSTA, M.; ZDRAHAL, Z. **Open University Learning Analytics dataset**. [S. l.]: UCI Machine Learning
Repository, 2015. DOI: <https://doi.org/10.24432/C5KK69>. Disponível em:
<https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset>. Acesso em: 19 dez. 2026.

KUZILEK, J.; HLOSTA, M.; ZDRAHAL, Z. Open University Learning Analytics dataset. **Scientific Data**, v. 4, artigo
170171, 2017. DOI: <https://doi.org/10.1038/sdata.2017.171>.

THE OPEN UNIVERSITY. **Open University Learning Analytics dataset**: data description. Milton Keynes: The Open
University. Disponível em: <https://research.stem.open.ac.uk/ouanalyse/open-dataset-more/>. Acesso em: 19 dez. 2026.
