# Automação de Relatórios Comerciais — OnePage

Desenvolvi esta automação em Python para acompanhar o desempenho de 25 lojas em um desafio de curso. A partir das vendas, o notebook gera **25 relatórios individuais e um resumo para a diretoria**.

Cada gerente recebe os indicadores da sua loja e uma planilha com as vendas. A diretoria recebe os destaques do dia e do ano, com os dois rankings de faturamento em Excel.

## Exemplos dos relatórios

Testei o envio por SMTP com endereços vinculados à minha própria conta.

### OnePage por loja

Em 26/12/2019, a loja Novo Shopping Ribeirão Preto faturou **R$ 3.400,00** e atingiu as três metas diárias. O relatório sinaliza em verde as metas atingidas, em vermelho os resultados abaixo da meta e em cinza o ticket médio indisponível.

![OnePage com indicadores diários e anuais de uma loja](imagens/onepage.png)

### Resumo da diretoria

O Salvador Shopping liderou o dia com **R$ 3.950,00**. Na outra ponta, o e-mail mostra o Iguatemi Esplanada, uma das lojas que ficaram empatadas com **R$ 0,00** de faturamento. Os rankings completos seguem em anexo.

![Resumo da diretoria com os rankings diário e anual em anexo](imagens/diretoria.png)

## Indicadores e metas

| Indicador | Cálculo por loja e período | Meta diária | Meta anual |
| --- | --- | ---: | ---: |
| Faturamento | Soma de `Valor Final` | R$ 1.000,00 | R$ 1.650.000,00 |
| Diversidade de produtos | Contagem de produtos distintos vendidos | 4 | 120 |
| Ticket médio por venda | Faturamento dividido pelo número de vendas distintas | R$ 500,00 | R$ 500,00 |

Uma venda pode ocupar várias linhas na planilha. Por isso, calculo o ticket médio contando cada `Código Venda` uma única vez por loja e período.

### Como comparo as lojas no mesmo dia

Uso a **data mais recente da base completa de vendas** nos relatórios de todas as lojas, no ranking diário, nos assuntos dos e-mails e nos nomes das planilhas individuais.

Se uma loja não tem vendas registradas nessa data, ela permanece no ranking diário com faturamento zero. A diversidade de produtos também fica em zero e o ticket médio aparece como `N/D`.

O cálculo anual considera todas as vendas do arquivo. A versão atual espera dados de um único ano.

## Como funciona

1. O Pandas cruza as vendas com o cadastro de lojas, calcula os indicadores e monta os rankings.
2. O notebook usa `pathlib` para organizar as pastas e `openpyxl`, via Pandas, para gerar as planilhas.
3. O modelo HTML com CSS inline apresenta os resultados de cada loja. O Python monta as mensagens e os anexos com `EmailMessage` e faz o envio por SMTP com `smtplib` e `ssl`.

## Organização do projeto

```text
automacao-onepage/
├── imagens/
│   ├── onepage.png
│   └── diretoria.png
├── src/                # Notebook da automação e modelo onepage.html
├── .env.example
├── .gitignore
└── README.md
```

As bases do curso e os arquivos gerados ficam fora do repositório público.

## Como executar

### 1. Preparar o ambiente

Recomendo Python 3.12 ou superior. Em um ambiente virtual, instale as dependências com o comando abaixo.

```bash
python -m pip install pandas openpyxl python-dotenv notebook
```

### 2. Preparar os dados

Crie a pasta `dados/brutos/` na raiz do projeto, ao lado de `src/`. Use arquivos próprios ou sintéticos com as seguintes colunas.

| Arquivo | Colunas necessárias |
| --- | --- |
| `Vendas.xlsx` | `ID Loja`, `Data`, `Produto`, `Código Venda`, `Valor Final` |
| `Lojas.csv` | `ID Loja`, `Loja` |
| `Emails.xlsx` | `Loja`, `Gerente`, `E-mail` |

Salve `Lojas.csv` com separador `;` e codificação `latin-1`. Em `Emails.xlsx`, inclua uma linha com `Diretoria` na coluna `Gerente`. Use apenas endereços próprios ou autorizados.

### 3. Configurar o e-mail

Copie `.env.example` para `.env` na raiz do projeto. Preencha `SMTP_EMAIL` com seu endereço Gmail e mantenha `ENVIAR_EMAILS=false` na primeira execução.

Para testar o envio, confira os destinatários e os anexos antes de mudar para `ENVIAR_EMAILS=true`. A configuração de teste direciona as mensagens à conta autenticada. Informe a senha de aplicativo pelo `getpass` quando o notebook solicitar. Mantenha o `.env` e as credenciais fora do Git.

### 4. Executar a automação

Na raiz do projeto, abra o terminal e execute os comandos abaixo.

```bash
cd src
jupyter notebook
```

Abra o notebook da automação e execute as células em ordem. Mantenha o arquivo `onepage.html` na mesma pasta do notebook, em `src/`.

Os caminhos de saída são relativos à raiz do projeto.

| Pasta | Arquivos gerados |
| --- | --- |
| `dados/saida/lojas/` | Planilhas de vendas por loja |
| `dados/saida/diretoria/` | Rankings de faturamento diário e anual |

## Próximos passos

- Permitir a seleção do ano de análise em bases com vários anos.
- Conferir a quantidade de itens e o faturamento por loja antes e depois da junção com o cadastro de lojas.
- Registrar falhas de envio por destinatário e permitir o reenvio das mensagens pendentes.

**Autor:** Victor Almeida
