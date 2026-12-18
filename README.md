# Automação de Relatórios Comerciais — OnePage

Projeto de automação de indicadores comerciais com Python, desenvolvido a partir de um desafio educacional de análise de dados. A solução transforma dados de vendas de uma rede de 25 lojas em relatórios individuais de desempenho e rankings consolidados para a diretoria.

## Objetivo

Automatizar uma rotina de acompanhamento comercial, reduzindo o trabalho manual de calcular indicadores, preparar planilhas e distribuir relatórios por e-mail.

## Fluxo da automação

1. Leitura das bases de vendas, lojas e contatos.
2. Integração e transformação dos dados com Pandas.
3. Separação e exportação das vendas de cada loja em arquivos Excel.
4. Cálculo dos indicadores diários e anuais e comparação com as metas.
5. Geração de relatórios OnePage personalizados em HTML, com sinalização visual de desempenho.
6. Geração dos rankings de faturamento diário e anual.
7. Distribuição dos relatórios individuais e do resumo da diretoria por SMTP, com os respectivos anexos.

## Indicadores de desempenho

| Indicador | Regra de cálculo | Meta diária | Meta anual |
| --- | --- | ---: | ---: |
| Faturamento | Soma do valor final das vendas | R$ 1.000,00 | R$ 1.650.000,00 |
| Diversidade de produtos | Contagem de produtos distintos vendidos | 4 | 120 |
| Ticket médio por venda | Faturamento dividido pela quantidade de vendas distintas | R$ 500,00 | R$ 500,00 |

### Referência temporal

A data de referência é a data mais recente disponível na base geral de vendas (`df_agrupado["Data"].max()`). Essa mesma data é utilizada nos OnePages de todas as lojas, no ranking diário, nos assuntos dos e-mails e nos nomes dos arquivos individuais de backup. Assim, os resultados diários são comparáveis, mesmo quando uma loja não registra vendas nesse dia.

Lojas sem vendas na data de referência apresentam faturamento e diversidade iguais a zero, ticket médio indisponível (`N/D`) e faturamento zero no ranking diário. Os indicadores anuais e o ranking anual consideram a base de vendas de um único ano.

Os indicadores são apresentados em HTML, com sinalização verde para metas atingidas, vermelha para metas não atingidas e cinza para ticket médio indisponível. A diretoria recebe um resumo das melhores e piores lojas por faturamento, acompanhado dos dois rankings em Excel.

## Tecnologias utilizadas

- **Python e Pandas:** integração, transformação, agregação e cálculo de indicadores.
- **OpenPyXL:** leitura e exportação de arquivos Excel por meio do Pandas.
- **Pathlib:** manipulação de arquivos e diretórios.
- **HTML e CSS inline:** apresentação dos relatórios personalizados.
- **EmailMessage, smtplib, ssl e mimetypes:** composição, anexação e transmissão das mensagens.
- **python-dotenv e getpass:** configuração do ambiente e entrada protegida da credencial SMTP.
- **Jupyter Notebook:** ambiente de desenvolvimento e testes.

## Resultados da automação

A automação gera relatórios personalizados para os gerentes
das 25 lojas e um relatório consolidado para a diretoria.

### OnePage — Relatório individual por loja

Relatório HTML enviado por e-mail, contendo indicadores diários
e anuais, comparação com as metas, sinalização de desempenho
e planilha Excel com os dados da respectiva loja.

![Relatório OnePage](imagens/onepage.png)

### Relatório executivo — Diretoria

E-mail consolidado contendo as melhores e piores lojas em
faturamento diário e anual, acompanhado dos dois rankings
em formato Excel.

![Relatório da diretoria](imagens/diretoria.png)

## Organização do projeto

```text
automacao-onepage/
├── imagens/
│   ├── onepage.png
│   └── diretoria.png
├── src/
├── .env.example
├── .gitignore
└── README.md
```

As pastas de dados podem precisar ser criadas localmente. Os arquivos de entrada e saída não fazem parte da distribuição pública.

## Como executar

### 1. Preparar o ambiente

É recomendado utilizar Python 3.12 ou superior. Em um ambiente virtual, instale as dependências:

```bash
python -m pip install pandas openpyxl python-dotenv notebook
```

### 2. Preparar as bases locais

Os arquivos originais do curso não são distribuídos neste repositório. Para executar a automação, utilize bases próprias ou dados sintéticos compatíveis com as seguintes colunas mínimas utilizadas pelo código:

| Arquivo em `dados/brutos/` | Colunas utilizadas |
| --- | --- |
| `Vendas.xlsx` | `ID Loja`, `Data`, `Produto`, `Código Venda`, `Valor Final` |
| `Lojas.csv` | `ID Loja`, `Loja` |
| `Emails.xlsx` | `Loja`, `Gerente`, `E-mail` |

O CSV é lido com separador `;` e codificação `latin-1`. A base de contatos deve incluir uma linha para a diretoria, identificada por `Gerente = Diretoria`. Utilize exclusivamente endereços próprios ou autorizados. A versão inicial pressupõe uma base de vendas de um único ano e cadastros de lojas e gerentes consistentes.

### 3. Configurar o e-mail

Copie `.env.example` para `.env` na raiz do projeto. Informe seu endereço Gmail e mantenha `ENVIAR_EMAILS=false` durante a conferência inicial.

Para testar o envio real, habilite a autenticação adequada na sua conta Google e utilize uma senha de aplicativo, quando disponível. A credencial é solicitada de forma interativa com `getpass`; ela não deve ser escrita no código ou enviada ao GitHub.

Habilite `ENVIAR_EMAILS=true` somente quando estiver pronto para enviar mensagens de teste. A configuração de publicação direciona os testes à conta autenticada; não é necessário enviar mensagens a terceiros para demonstrar o funcionamento.

### 4. Executar a automação

Abra o notebook a partir do diretório `scripts/`, mantendo `onepage.html` nessa pasta. Execute as células em ordem. Os relatórios individuais serão gerados em `dados/saida/lojas/` e os rankings em `dados/saida/diretoria/`.

## Resultados e evidências

Durante o desenvolvimento, foram gerados relatórios individuais das 25 lojas e um relatório consolidado da diretoria com dois anexos de ranking. O envio SMTP foi testado em ambiente controlado, utilizando uma conta própria e endereços de teste associados a ela.

Os envios foram demonstrados durante o desenvolvimento. A padronização temporal foi incorporada posteriormente ao código; as evidências da versão anterior não comprovam a correção dessa alteração. A confirmação do envio não substitui a validação dos dados, da correspondência dos anexos ou dos critérios de cálculo.

## Limitações e próximos passos

Esta é uma versão de portfólio e aprendizado, não uma solução de produção. A referência temporal é compartilhada entre os relatórios e o ranking diário. A versão pressupõe que a base de vendas contenha um único ano; bases com vários anos exigirão um filtro anual explícito.

Outras melhorias planejadas incluem validações de cardinalidade e preservação do faturamento após a integração das bases, conferência dos anexos por loja e tratamento de falhas de envio. O projeto será refinado incrementalmente por meio de novos commits.

## Contexto de desenvolvimento

Projeto desenvolvido como exercício prático de automação e análise de dados, com uso de documentação e assistência de IA para apoio em HTML, integração SMTP e diagnóstico de falhas. As bases do desafio não são redistribuídas por questões de privacidade e de autorização de uso.

**Autor:** Victor Almeida
