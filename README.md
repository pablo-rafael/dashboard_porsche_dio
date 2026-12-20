# Porsche Sales Intelligence --- Dashboard de Vendas

Dashboard interativa em HTML para análise de 100 vendas de veículos
Porsche. O projeto foi desenvolvido a partir da base sanitizada
disponibilizada no desafio da DIO e evoluído para incluir indicadores de
desempenho comercial e de situação das entregas.

> **Status:** dashboard em HTML único, com filtros, gráficos,
> indicadores e carregamento local de planilhas.\
> **Tecnologias:** HTML, CSS e JavaScript; leitura de Excel/CSV no
> navegador.

## 1. Objetivo do projeto

Transformar uma planilha de vendas em uma ferramenta de apoio à decisão.
Em vez de apresentar apenas gráficos isolados, a dashboard responde
perguntas de negócio sobre desempenho comercial, realização das entregas
e impacto financeiro dos pedidos ainda não concluídos ou cancelados.

## 2. Perguntas de negócio escolhidas

As perguntas foram escolhidas para acompanhar tanto o resultado
comercial quanto o que efetivamente aconteceu depois da venda.

### 2.1 Qual é o volume de vendas e qual receita foi gerada?

**Por quê:** oferece uma visão geral do desempenho e serve como
referência para interpretar os demais indicadores. A quantidade de
registros e a soma dos preços permitem observar volume e receita bruta
no recorte selecionado.

### 2.2 Quais modelos, anos, regiões e formas de pagamento concentram as vendas?

**Por quê:** ajuda a identificar a composição da carteira e diferenças
entre segmentos. Os filtros e gráficos por modelo, ano, estado/cidade e
método de pagamento permitem investigar onde estão as vendas e comparar
os recortes.

### 2.3 Que percentual das vendas foi efetivamente entregue e quanto da receita está em aberto ou foi perdido por cancelamentos?

**Por quê:** uma venda registrada não significa necessariamente uma
entrega concluída. A pergunta diferencia receita associada a pedidos
entregues, receita ainda em pipeline e receita cancelada. Ela motivou a
inclusão dos quatro KPIs adicionais:

  -----------------------------------------------------------------------
  KPI                                 Regra de cálculo
  ----------------------------------- -----------------------------------
  Taxa de Entrega Efetivada           Quantidade com status `Delivered` ÷
                                      total de vendas

  Receita em Pipeline (Presa)         Soma de `SalesPriceSanitized`
                                      quando o status é diferente de
                                      `Delivered` e `Cancelled`

  Taxa de Cancelamento                Quantidade com status `Cancelled` ÷
                                      total de vendas

  Receita Perdida (Cancelada)         Soma de `SalesPriceSanitized`
                                      quando o status é `Cancelled`
  -----------------------------------------------------------------------

As taxas são apresentadas como percentual. A receita é calculada a
partir do preço sanitizado. Todos os indicadores devem acompanhar o
recorte definido pelos filtros.

## 3. O que foi evoluído na dashboard

A versão final reúne:

-   Indicadores de topo para volume e receita, além dos quatro KPIs de
    entrega, pipeline e cancelamento;
-   filtros para recortar os dados por dimensões comerciais e
    geográficas, como modelo, ano, cidade/estado e método de pagamento;
-   gráficos de composição das vendas e situação dos pedidos;
-   detalhamento tabular dos registros filtrados;
-   exportação dos registros do recorte para CSV;
-   layout responsivo e identidade visual escura inspirada no universo
    Porsche;
-   área de upload acima dos filtros para carregar uma nova planilha
    Excel ou CSV e atualizar a análise no navegador.

A leitura da planilha acontece localmente no navegador. Para arquivos
Excel, a página depende da biblioteca de leitura carregada pelo HTML;
por isso, a primeira abertura/importação pode exigir conexão com a
internet, conforme a implementação da biblioteca.

## 4. Prompt utilizado e evolução até a versão final

O desenvolvimento foi feito de forma iterativa em conversa com o
ChatGPT. O texto abaixo é uma **reconstituição organizada do prompt de
especificação** que consolida os requisitos solicitados ao longo das
iterações; não deve ser entendido como transcrição literal de uma única
mensagem inicial.

### Prompt-base consolidado

> Crie uma dashboard de vendas Porsche em um único arquivo HTML,
> utilizando como fonte a planilha de vendas sanitizada. Use uma
> identidade visual premium inspirada na marca Porsche, com tema escuro,
> boa hierarquia visual e layout responsivo.
>
> Inclua indicadores de topo para total de vendas e receita, gráficos
> que permitam analisar a distribuição das vendas por modelo, ano,
> localização e método de pagamento, filtros interativos para esses
> campos e uma tabela de detalhamento dos registros. Os gráficos,
> indicadores e a tabela devem ser atualizados de acordo com os filtros
> aplicados.
>
> Utilize os campos sanitizados da planilha: `SaleDateSanitized`,
> `PorscheModelSanitized`, `ModelYearSanitized`, `SalesPriceSanitized`,
> `VehicleMileageSanitized`, `PayMethodSanitized`, `CitySanitized`,
> `StateSanitized` e `DeliveryStatusSanitized`. Converta valores
> numéricos adequadamente e trate datas inválidas sem inventar datas.
>
> Garanta que o detalhamento tenha cabeçalhos legíveis e alinhados
> horizontalmente, com rolagem horizontal em telas estreitas. Entregue
> um HTML independente para execução no navegador.

### Alterações solicitadas durante o refinamento

1.  **Primeira versão:** criação da dashboard a partir da planilha, com
    indicadores, gráficos, filtros e detalhamento.
2.  **Novos KPIs:** inclusão de Taxa de Entrega Efetivada, Receita em
    Pipeline (Presa), Taxa de Cancelamento e Receita Perdida
    (Cancelada), usando os critérios de status definidos no desafio.
3.  **Correção do detalhamento:** ajuste dos cabeçalhos da tabela para
    ficarem na horizontal, com alinhamento das colunas e rolagem
    horizontal quando necessário.
4.  **Upload de dados:** criação de uma área acima dos filtros para
    selecionar uma nova planilha Excel (`.xlsx`/`.xls`) ou CSV e
    atualizar os dados da dashboard sem editar o código.
5.  **Validação da importação:** a planilha carregada deve conter os
    campos sanitizados esperados para alimentar os indicadores e
    visualizações.

## 5. Comparação e tratamento das duas planilhas

Foram comparados os dois arquivos disponibilizados:

-   **Arquivo da primeira solicitação:**
    `8683bed0-cc33-4e06-bca9-04db9c31f9e2.xlsx`
-   **Arquivo anexado posteriormente:**
    `8683bed0-cc33-4e06-bca9-04db9c31f9e2 - Copia.xlsx`

Ambos possuem uma aba chamada `Sanitized` e 100 registros. A diferença
principal está na composição das colunas.

### Estrutura encontrada

  Característica                        Primeira planilha   Cópia anexada
  ----------------------------------- ------------------- ---------------
  Registros                                           100             100
  Colunas                                               9              21
  Campos originais (crus)                             Não             Sim
  Campos sanitizados                                    9               9
  Identificador, cliente e vendedor                   Não             Sim

A primeira planilha contém somente os nove campos sanitizados:

-   `SaleDateSanitized`
-   `PorscheModelSanitized`
-   `ModelYearSanitized`
-   `SalesPriceSanitized`
-   `VehicleMileageSanitized`
-   `PayMethodSanitized`
-   `CitySanitized`
-   `StateSanitized`
-   `DeliveryStatusSanitized`

A cópia anexada contém os campos originais e suas versões sanitizadas,
além de `sale_id`, `customer_name` e `salesperson`. Exemplos de pares
disponíveis: `sale_date`/`SaleDateSanitized`,
`sale_price`/`SalesPriceSanitized`, `model_year`/`ModelYearSanitized`,
`city`/`CitySanitized` e `delivery_status`/`DeliveryStatusSanitized`.

### Problemas observados nos dados crus

A cópia permite visualizar por que a sanitização é necessária. Foram
observados:

-   datas em formatos diferentes e datas impossíveis, como `2024-02-30`
    e `April 31st, 2024`;
-   anos escritos como texto (`twenty twenty four`, `20-23`) ou como
    número;
-   preços com símbolos, moedas, separadores e sufixos diferentes, por
    exemplo `$79,500.00`, `235000 USD`, `USD 112.750` e `$121k`;
-   quilometragem com unidades e formatos variados, como `9,800 miles`,
    `1.200 mi`, `Miles: 6,400`, `zero miles` e `KM 18,900`;
-   variações de maiúsculas/minúsculas, grafia e nomes em cidade,
    estado, forma de pagamento e status. Exemplos de status crus incluem
    `delivered`, `DELIVERED`, `delivered!!!`, `DELIVERD` e `in Transit`.

### Tratamento aplicado/considerado

Para a dashboard, foi utilizada a versão sanitizada dos dados, e não os
campos crus. Isso evita misturar formatos diferentes e reduz o risco de
cálculos incorretos.

-   **Datas:** uso do campo sanitizado em formato padronizado. Os
    valores classificados como `INVALID` foram preservados como
    inválidos, sem atribuir uma data presumida.
-   **Ano do modelo:** utilização do campo sanitizado numérico
    (`ModelYearSanitized`).
-   **Preço:** utilização de `SalesPriceSanitized` como número,
    permitindo somas e cálculos de receita.
-   **Quilometragem:** utilização de `VehicleMileageSanitized` como
    número.
-   **Categorias:** utilização dos campos sanitizados para padronizar
    modelo, forma de pagamento, cidade, estado e status.
-   **Privacidade/minimização:** a dashboard utiliza os campos
    necessários à análise e não precisa expor `customer_name` ou
    `salesperson`.

**Ponto importante:** a primeira planilha já contém apenas os campos
sanitizados. A cópia anexada permite comparar lado a lado os dados crus
e sanitizados. Não foi necessário refazer a limpeza dos campos crus para
construir os indicadores, pois a dashboard foi alimentada pelas colunas
sanitizadas. O valor `INVALID` na data continua sendo uma informação de
qualidade de dados e não deve ser convertido em uma data fictícia.

### Conferência dos principais números da base

Na base sanitizada de 100 vendas, a contagem por status resultou em 41
registros `Delivered` e 7 `Cancelled`. Assim:

-   Taxa de Entrega Efetivada: **41%**;
-   Taxa de Cancelamento: **7%**;
-   Receita em Pipeline: **US\$ 7.123.750,00**;
-   Receita Perdida (Cancelada): **US\$ 625.250,00**.

Esses valores são uma conferência da base completa, sem filtros. Ao
aplicar filtros, os indicadores devem ser recalculados para o
subconjunto selecionado.

## 6. Ferramenta e abordagem de desenvolvimento

O desenvolvimento foi realizado com **ChatGPT em conversa, gerando e
refinando o arquivo HTML**.

Não foi utilizado o Canvas como ferramenta de edição nesta interação e
não foi criado um agente personalizado com skill própria. O trabalho foi
conduzido por solicitações incrementais em linguagem natural, com
entrega do HTML atualizado a cada etapa.

Essa distinção é importante para relatar corretamente o processo e não
atribuir ao projeto ferramentas que não foram utilizadas.

## 7. Como executar e testar

1.  Baixe ou clone este repositório.
2.  Abra `index.html` em um navegador atualizado.
3.  Na área de upload, selecione a planilha Excel ou CSV com os campos
    sanitizados esperados.
4.  Confirme a importação e observe a atualização dos KPIs, gráficos e
    tabela.
5.  Aplique um filtro, por exemplo, selecione um modelo ou estado, e
    confira se os totais e gráficos mudam.
6.  Limpe os filtros para voltar à visão geral.
7.  Teste a exportação CSV do detalhamento filtrado.

### Estrutura esperada para a importação

O arquivo deve conter os nove cabeçalhos sanitizados listados na seção
5. Os nomes dos campos são importantes para que a dashboard identifique
corretamente cada dimensão e métrica. Se a planilha tiver apenas os
campos crus, ela deve ser sanitizada antes da importação ou adaptada
para incluir os campos sanitizados correspondentes.

## 8. Evidências para o portfólio

A atividade pede evidências visuais de que a dashboard está funcionando.
Inclua neste README capturas de tela reais da sua execução. As imagens
abaixo são espaços reservados: substitua os caminhos pelos arquivos de
captura que você adicionar ao repositório.

### Visão geral da dashboard

![Captura da dashboard completa](docs/dashboard-visao-geral.png)

*Substitua por um print real mostrando os KPIs, gráficos e filtros.*

### Exemplo de filtro aplicado

![Captura da dashboard com filtro
aplicado](docs/dashboard-filtro-aplicado.png)

*Substitua por um print real com um filtro selecionado e os indicadores
atualizados.*

### Upload da planilha

![Captura da área de upload](docs/dashboard-upload.png)

*Substitua por um print real mostrando a área de upload e, se possível,
a confirmação de leitura da planilha.*

> **Dica:** tire as capturas com a dashboard aberta no navegador após
> carregar a planilha. Para o exemplo de filtro, escolha um modelo ou
> estado, deixe o filtro visível e capture os KPIs já atualizados. Não
> use imagens ilustrativas como se fossem evidências de execução.

## 9. Publicação no GitHub Pages

Para publicar a dashboard:

1.  Crie um repositório público no GitHub.
2.  Salve o arquivo da dashboard com o nome `index.html` na raiz do
    repositório.
3.  Adicione este `README.md` e, quando disponíveis, as capturas na
    pasta `docs/`.
4.  Acesse **Settings → Pages**.
5.  Em **Build and deployment**, escolha a publicação a partir da branch
    principal e da pasta raiz (`/root`).
6.  Salve e aguarde o GitHub Pages disponibilizar o endereço público.
7.  Inclua abaixo os links do seu projeto.

-   **Repositório:** `INSIRA_AQUI_A_URL_DO_REPOSITORIO`
-   **Dashboard publicada:** `INSIRA_AQUI_A_URL_DO_GITHUB_PAGES`

## 10. Aprendizados

O principal aprendizado foi transformar perguntas de negócio em
indicadores e visualizações que se complementam. A análise não termina
na receita registrada: acompanhar entregas, pedidos em aberto e
cancelamentos ajuda a entender quanto da venda se converteu em resultado
efetivo.

A comparação entre os arquivos também evidencia a importância da
preparação dos dados. Padronizar datas, números e categorias antes da
análise reduz ambiguidades e torna os resultados mais confiáveis.
