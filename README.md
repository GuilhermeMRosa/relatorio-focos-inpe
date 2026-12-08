# gerador de relatório de focos de calor

notebook jupyter que transforma os focos de calor do INPE em um relatório em PDF, em linguagem simples, para apoiar decisões de quem cuida de um município.

desafio de seleção para iniciação científica, tema 4.

## o que ele faz

1. pergunta a região, o município e o período, com menu numerado e validação.
2. limpa os dados e calcula os indicadores.
3. escreve o texto a partir dos números, com a conclusão e uma recomendação.
4. desenha três gráficos: focos por dia, comparação com o estado e mapa das detecções.
5. salva o PDF na pasta `relatorios/`.

trocar de município ou período não exige alterar o código.

## como executar

precisa de python 3.10 ou mais novo.

1. instale as dependências:

   ```
   pip install -r requirements.txt
   ```

2. baixe o arquivo `focos_mensal_br_202408.csv` (cerca de 342 MB) e coloque em uma pasta chamada `dados` na raiz do projeto:

   https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/mensal/Brasil/

3. abra `relatorio_focos.ipynb` (VS Code ou `jupyter notebook`) e execute todas as células.
4. responda ao menu. nas datas, Enter usa o início e o fim dos dados.

outros arquivos `focos_mensal_br_*.csv` colocados em `dados/` são lidos junto, o que amplia o período disponível.

## demonstração passo a passo

`demonstracao.ipynb` percorre o mesmo caminho em blocos pequenos, mostrando os dados, a limpeza, os filtros, os indicadores, o texto, os gráficos e o PDF. está salvo com os resultados de São Félix do Xingu (PA), para ler sem executar.

## exemplos prontos

| relatório | PDF |
|---|---|
| São Félix do Xingu (PA), agosto de 2024, situação crítica | [abrir](relatorios/relatorio_1507300_20240801_20240831.pdf) |
| Corumbá (MS), agosto de 2024, situação crítica | [abrir](relatorios/relatorio_5003207_20240801_20240831.pdf) |
| Guarantã do Norte (MT), agosto de 2024, situação de atenção | [abrir](relatorios/relatorio_5104104_20240801_20240831.pdf) |
| Anajatuba (MA), agosto de 2024, situação moderada | [abrir](relatorios/relatorio_2100709_20240801_20240831.pdf) |
| Mirador (MA), período menor: 10 a 20/08/2024 | [abrir](relatorios/relatorio_2106706_20240810_20240820.pdf) |

## fonte dos dados

programa queimadas, INPE: https://data.inpe.br/queimadas/

## escolhas do projeto

* **satélite de referência (`AQUA_M-T`) para contar e comparar.** há vários satélites no arquivo e somar todos contaria o mesmo fogo mais de uma vez. o INPE usa o AQUA como referência em comparações.
* **todos os satélites no mapa.** ali o objetivo é ver onde houve detecção.
* **municípios do menu.** para Norte, Centro-Oeste e Nordeste, o menu mostra 3 municípios com muitos focos, 3 com quantidade média e 3 com poucos, escolhidos a partir dos próprios dados. é uma amostra para demonstração das três situações.
* **tendência.** com menos de 30 focos o texto não afirma que aumentou ou diminuiu, porque poucos focos mudam muito o resultado. o limite é deste projeto.
* **filtro pelo código do município (`municipio_id`).** há nomes repetidos no país.
* **situação.** "crítica" quando o município teve mais focos que 90% dos municípios brasileiros com registro no período, "de atenção" acima de 75% e "moderada" nos demais. os limites são deste projeto, não são uma classificação oficial.
* **limpeza.** `-999` é tratado como sem informação. FRP negativa é descartada.

## limitações

* um foco de calor é uma detecção, não um incêndio.
* nuvens e o horário de passagem do satélite limitam a detecção.
* as datas estão em GMT, três horas à frente de Brasília.
* com um mês de dados não dá para dizer se o período foi pior que o normal.
* como a classificação compara quantidade com o país inteiro, ela não considera o tamanho do município.
* o mapa não mostra os limites do município.
* o menu usa `input()`, então precisa de alguém para responder.

## próximos passos

* oferecer todos os municípios e também o relatório por estado.
* comparar com o mesmo mês de outros anos.
* relacionar os focos com a qualidade do ar (SISAM).

## uso de IA

o código foi escrito com apoio de IA (Claude). as decisões de escopo e de funcionamento foram discutidas e definidas por mim.
