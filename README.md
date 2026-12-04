# Perfis de Reclamações de Energia Elétrica

- Componentes:
  - Carlos Henrique Cortez Gomes
  - Dieguito Maradona Silva de Oliveira
  - Fabrício Oliveira de Souza
  - João Carlos de Magalhães Rodrigues
  - João Lucas Corcino Carvalho

Quais reclamações de energia elétrica têm características em comum? Quais ficam distantes dos padrões observados e merecem revisão? Este projeto usa aprendizado não supervisionado para investigar essas perguntas com dados do Consumidor.gov.br de outubro de 2026.

O DBSCAN identificou **65 perfis** no período de ajuste. Nos cinco últimos dias do mês, a regra de associação vinculou **2.230 das 2.719 reclamações (82,0%)** a esses perfis e separou **489** para revisão.

## Dados

**[Acessar a base de reclamações finalizadas em outubro de 2026 no Google Planilhas](https://docs.google.com/spreadsheets/d/1XeQUwKLL8tsgR3fN48pkCqIQXBZvd7GV/edit?usp=sharing&ouid=115491469446706220800&rtpof=true&sd=true)**

Para executar o notebook, selecione **Arquivo → Fazer download → Microsoft Excel (.xlsx)** e salve a planilha completa como `finalizadas_2026-10.xlsx`. O arquivo tem cerca de 34 MiB e fica fora do repositório. O próprio notebook filtra o setor de energia elétrica.

A fonte original é o portal de [Dados Abertos do Consumidor.gov.br](https://www.consumidor.gov.br/pages/dadosabertos/externo/).

A planilha contém 414.538 registros de todos os setores e 19 colunas. Das 13.463 reclamações de energia elétrica, o notebook removeu 226 linhas idênticas após padronizar os textos. Como a base não contém um identificador de protocolo, a comparação usa todos os campos disponíveis.

As **13.237 reclamações** restantes foram divididas pela data de finalização.

| Etapa | Período em outubro de 2026 | Registros | Finalidade |
| --- | --- | ---: | --- |
| Ajuste | 1 a 21 | 8.270 | Preparar as variáveis e formar os grupos |
| Calibração | 22 a 26 | 2.248 | Definir a distância máxima para associar novos casos |
| Teste | 27 a 31 | 2.719 | Medir a cobertura em reclamações posteriores |

## Métodos comparados

O modelo dá mais peso ao **tipo de problema** (1,00), seguido pelo canal de contratação (0,55), contato prévio com a empresa (0,40), existência de resposta (0,35) e tempo de resposta (0,30). Como os dois últimos campos dependem do atendimento, a análise se aplica a reclamações já finalizadas.

O notebook converte as categorias em indicadores binários (*one-hot encoding*), preenche tempos ausentes com a mediana, aplica `log1p` e padroniza o tempo de resposta. O pré-processamento usa apenas o período de ajuste para aprender essas transformações e produz 56 colunas.

### Visualização em duas dimensões

Em uma amostra de 2.000 reclamações, a métrica *trustworthiness* avaliou a preservação dos 15 vizinhos mais próximos. Quanto mais perto de 1, melhor. Os melhores resultados de cada método foram **t-SNE (0,987)**, **UMAP (0,985)**, **autoencoder (0,884)** e **PCA (0,873)**. As duas primeiras componentes do PCA explicaram 20,9% da variância. Para alcançar 90%, foram necessárias 22.

### Agrupamento

Para formar os grupos, o projeto usou uma projeção UMAP de **cinco dimensões**, com 30 vizinhos e `min_dist=0`. O UMAP permite projetar novas reclamações no mesmo espaço. O **DBSCAN** identifica regiões densas e pode deixar casos sem grupo. O **K-Means** atribui cada caso ao centro mais próximo. O notebook também testou o K-Means diretamente nas 56 colunas.

| Método | Entrada | Grupos | Sem grupo | Silhueta nas 56 colunas | Silhueta em 5D |
| --- | --- | ---: | ---: | ---: | ---: |
| DBSCAN | UMAP 5D | 65 | 14,2% | 0,324 | 0,835 |
| K-Means | UMAP 5D | 65 | 0% | 0,137 | 0,786 |
| K-Means | UMAP 5D | 25 | 0% | 0,042 | 0,575 |
| K-Means | 56 colunas | 25 | 0% | 0,443 | −0,187 |

Uma silhueta maior indica grupos mais bem separados no espaço avaliado. O cálculo partiu de uma amostra de 1.500 registros e excluiu os casos sem grupo do DBSCAN. O K-Means ajustado nas 56 colunas obteve a maior silhueta nesse espaço. A análise de perfis adotou o DBSCAN porque ele também permite identificar casos isolados.

## Resultados principais

- **Cobrança e contestação** concentraram 7.178 reclamações (54,2% do recorte mensal).
- **No ajuste**, o DBSCAN com `eps=0.8814` e `min_samples=50` agrupou 7.094 registros e marcou 1.176 como ruído. O maior grupo reuniu 435 reclamações de pessoas que contrataram por telefone, com diferentes motivos de queixa.
- **O tempo de resposta variou entre perfis.** No grupo de 132 casos, 99% relataram interrupção ou instabilidade no fornecimento e a mediana foi de 9 dias. Em outro grupo, com 161 casos, 94% relataram dificuldade para cancelar o serviço pelo SAC e a mediana foi de 1 dia.
- **A composição dos grupos variou com a projeção.** Ao trocar a semente do UMAP de 42 para 17 ou 73, o DBSCAN encontrou 67 grupos em ambos os testes. A parcela sem grupo passou de 14,2% para 22,7% e 17,1%, respectivamente.

### Associação de novas reclamações

Para cada caso novo, o notebook procura o ponto de núcleo mais próximo do DBSCAN. A reclamação recebe o grupo desse ponto se o tipo de problema já apareceu no ajuste e a distância é de até **0,1354**. Esse limite corresponde ao percentil 95 das distâncias dos 1.891 casos de calibração com problema conhecido e dentro do raio do DBSCAN.

Dos 489 casos sem grupo no teste, **488** ultrapassaram o limite e **1** apresentou um problema inédito. A cobertura de 82,0% mede a parcela que recebeu um grupo. Para estimar a taxa de acerto, seria necessário revisar as decisões. Os resultados se restringem a um mês e cerca de 61% dos registros ficaram sem nota do consumidor, o que limita comparações de satisfação.

> **Nota de reprodução.** Os valores acima seguem as tabelas salvas no notebook e a apresentação do projeto. Algumas células de interpretação e a conclusão do notebook citam 66 grupos e 81,4% de cobertura, valores que divergem das saídas salvas.

## Como executar o notebook

### Google Colab

1. Abra o [Google Colab](https://colab.research.google.com/) e faça upload de `Projeto_IA_Nao_Supervisionado_Revisado.ipynb`.
2. Insira uma célula antes da primeira célula de código e execute o comando abaixo. Se o Colab solicitar, reinicie a sessão após a instalação.

   ```python
   %pip install -q pandas==2.2.3 openpyxl==3.1.5 numpy==2.4.6 matplotlib==3.10.0 scikit-learn==1.6.1 umap-learn==0.5.12 threadpoolctl jinja2
   ```

3. Execute as células originais em ordem. Quando a etapa de limpeza solicitar o arquivo, selecione `finalizadas_2026-10.xlsx` e aguarde a leitura.

### JupyterLab local

Coloque o notebook e a planilha na mesma pasta. Abra um terminal nessa pasta e crie um ambiente virtual com **Python 3.12**, versão registrada no notebook.

**macOS ou Linux**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Com o ambiente ativo, instale as dependências e abra o notebook.

```bash
python -m pip install jupyterlab ipykernel ipython threadpoolctl jinja2 pandas==2.2.3 openpyxl==3.1.5 numpy==2.4.6 matplotlib==3.10.0 scikit-learn==1.6.1 umap-learn==0.5.12
python -m jupyterlab Projeto_IA_Nao_Supervisionado_Revisado.ipynb
```

Selecione o kernel do ambiente virtual e execute todas as células em ordem. Confira se a limpeza retorna **13.237 registros** e se a matriz de ajuste tem **8.270 linhas e 56 colunas**. Ao final, consulte `perfis` para ver os grupos e `resultado_teste` para ver a distância e a decisão de cada caso.

## Equipe

- Carlos Henrique Cortez Gomes
- Dieguito Maradona Silva de Oliveira
- Fabrício Oliveira de Souza
- João Carlos de Magalhães Rodrigues
- João Lucas Corcino Carvalho
