# fmeca-spares

**Interface online:** <https://fmeca-spares.streamlit.app> — abre no navegador,
sem instalação, com o estudo de caso de demonstração carregado.

**Vídeo demonstrativo:** <https://youtu.be/0_935Md_L74> — tutorial de uso, do
carregamento do formulário FMECA à exportação dos resultados.

Produção técnica do Trabalho de Conclusão de Curso em Engenharia Biomédica de
Chiara Y. H. Akinaga, com orientação do Prof. Dr. Matheus Cardoso Moraes
(Instituto de Ciência e Tecnologia, Unifesp, 2026).

**Aplicativo web para decisão de estoque de peças de reposição na Engenharia
Clínica baseado em FMECA e lead time: estudo de caso em ventilador pulmonar.**

O aplicativo atribui a cada componente do equipamento uma zona de prioridade
de estoque — alta, média ou baixa —, a partir do cruzamento entre a
Criticidade do FMECA e o lead time de fornecimento, com a recomendação de
estoque correspondente. O Downtime Cost quantifica a exposição anual à falta
de cada peça e ordena os componentes dentro de cada zona, sem alterar a zona.
O estudo de caso é o FMECA de um ventilador pulmonar de UTI.

O repositório tem duas partes independentes:

- `fmeca_spares/` — módulo de cálculo em Python. Depende apenas de `openpyxl`.
  É o que pode ser importado em um script, em um notebook ou em outra
  interface, e é o que recebe o DOI.
- `app.py` — interface em Streamlit sobre esse módulo. Coleta parâmetros,
  exibe e exporta; não contém regra de cálculo.

---

## Execução

```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

O app abre com o estudo de caso de demonstração carregado. Para usar dados
próprios, desmarque **Usar o estudo de caso de demonstração** na barra lateral
e envie o formulário FMECA, com o lead time preenchido na aba «Matriz de
componentes».

Sem a interface, o módulo basta:

```python
from fmeca_spares import (
    ler_fmeca, decidir,
    ParametrosCusto, ParametrosZona, ParametrosOcorrencia,
    ordenar_para_relatorio,
)

fmeca = ler_fmeca("dados/matriz_componentes_ventilador_uti.xlsx")

decisoes = decidir(
    fmeca,
    ParametrosCusto(
        # o padrão já é a diária de UTI II adulto do SUS (R$ 600,00)
        frota_equipamentos=10,
    ),
    ParametrosZona(),
    escala_ocorrencia=ParametrosOcorrencia(),
)

for d in ordenar_para_relatorio(decisoes):
    print(d.id, d.nome, d.zona.rotulo, d.dc_anual_esperado)
```

---

## Como o modelo decide

A zona de prioridade sai de dois eixos.

**Eixo de exposição — Criticidade (S × O).** O maior produto entre Severidade
e Ocorrência entre os modos de falha do componente. A Detecção fica fora deste
eixo de propósito: ela governa a prioridade de ação sobre o modo de falha, e
por isso entra no RPN, mas não altera a decisão de ter ou não a peça na
prateleira. Um modo de falha facilmente detectável continua exigindo a peça
para voltar à operação.

**Eixo de reposição — lead time, em dias.** O tempo que o equipamento fica
parado *a mais* por não haver a peça em estoque. Vem da coluna `Lead time
(dias)` da aba «Matriz de componentes».

O cruzamento das duas faixas produz a matriz de zonas de prioridade:

|                       | Criticidade baixa | Criticidade média | Criticidade alta |
| --------------------- | ----------------- | ----------------- | ---------------- |
| **Lead time longo**   | Prioridade média  | Prioridade alta   | Prioridade alta  |
| **Lead time médio**   | Prioridade baixa  | Prioridade média  | Prioridade alta  |
| **Lead time curto**   | Prioridade baixa  | Prioridade baixa  | Prioridade média |

Na interface, a aba «Matriz de zonas» segue a mesma orientação: lead time
no eixo vertical, com a faixa longa em cima, e Criticidade no eixo
horizontal, com a faixa alta à direita.

Cada zona diz quantos dos dois eixos sustentam a posse antecipada da peça, e
traz uma recomendação de estoque que é leitura dessa prioridade, não a saída
do modelo:

| Zona | O modelo afirma | Recomendação |
| --- | --- | --- |
| **Prioridade alta** | os dois eixos sustentam a posse antecipada da peça | manter estoque de segurança local |
| **Prioridade média** | apenas um dos eixos sustenta | avaliar caso a caso a incorporação ao estoque de segurança local |
| **Prioridade baixa** | nenhum dos eixos sustenta | compra sob demanda, com baixo risco de indisponibilidade |

A matriz não atribui políticas de reposição. Na teoria de estoques, o ponto de
pedido não é alternativa ao estoque de segurança, mas o contém (ponto de
pedido = demanda durante o lead time + estoque de segurança), e definir níveis
de reposição exige taxa de consumo e custo de posse, que o modelo não tem.

A matriz é monótona nos dois eixos: subir a Criticidade ou o lead time nunca
reduz a prioridade. Duas leituras merecem registro. Na zona média, apenas um
dos eixos sustenta a posse: criticidade alta com fornecimento em menos de uma
semana, ou criticidade baixa com fornecimento longo. A incorporação da peça
ao estoque depende então de informações internas da instituição, e por isso
a recomendação é avaliar caso a caso. Já o lead time
longo sustenta a prioridade alta sozinho a partir da faixa média de
Criticidade, porque mais de um mês de equipamento indisponível não se
recupera com pedido de compra.

**Consumíveis.** Componentes com `Natureza` = Consumível seguem a mesma matriz
das peças: a zona sai só da Criticidade e do lead time. A Natureza é lida e
exibida, mas não altera a decisão.

---

## Downtime Cost

O Downtime Cost traduz o eixo de reposição em dinheiro. Ele **não reclassifica**
o componente: serve para ordenar dentro de cada zona.

**Custo de leito bloqueado.** O custo de indisponibilidade tem um parâmetro
só: o custo de um dia de leito bloqueado por falta do equipamento.

**Custo evitável por evento.** Manter a peça em estoque evita os dias de espera
pelo fornecimento. O custo evitável é esse tempo cobrado ao custo do leito
bloqueado:

```
DC_evitável = lead_time_dias × custo_leito_dia
```

Toda a carga empírica está num único número: `custo_leito_dia`.

### Procedência do custo de leito bloqueado

O padrão é a **diária de UTI II adulto da tabela do SUS**, procedimento SIGTAP
`08.02.01.008-3`, fixada em **R$ 600,00** (R$ 510,00 de Serviço Hospitalar mais
R$ 90,00 de Serviço Profissional) pela **Portaria GM/MS nº 160, de 27 de
janeiro de 2022**, republicada no DOU de 25 de fevereiro de 2022. Para UTI III adulto, procedimento `08.02.01.009-1`, a
diária é de R$ 700,00 (`DIARIA_UTI_III_SUS`).

A leitura é de custo de oportunidade: é o valor que a unidade deixa de faturar
por cada dia em que o leito não pode ser ocupado por falta do equipamento.

Duas ressalvas de uso, que valem estar no texto do trabalho:

1. **Os valores são de 2022.** Confira a tabela SIGTAP vigente antes de citar.
2. **A diária do SUS fica abaixo do custo operacional efetivo de um leito de
   UTI.** Guimarães, Dallora e Favaro (*Revista Qualidade HC*, n. 57) apuraram
   R$ 1.114,10 por paciente-dia nas UTIs COVID do HC-FMRP no primeiro semestre
   de 2021 contando **apenas materiais e medicamentos**, sem recursos humanos,
   exames nem rateio. Adotar a diária do SUS é, portanto, a escolha
   conservadora: subestima o custo e, com ele, o benefício de manter a peça em
   estoque.

Hospitais privados e instituições com custo apurado pela controladoria devem
informar o próprio valor, caso em que a aba «Parâmetros» da planilha exportada
registra que o número foi informado pelo usuário e pede a fonte no relatório.

**Exposição anual.** O custo por evento depende só do lead time e, por isso,
ordena mal: um componente de lead time longo e falha rara aparece acima de um
componente crítico de falha frequente. A grandeza comparável ao custo de
manter a peça em estoque é a exposição anual:

```
DC_anual = DC_evitável × λ(O) × frota_equipamentos
```

### Escala de Ocorrência → taxa de falha

λ não é estimado a partir dos dados: ele é lido da própria escala de Ocorrência
que o analista usou para pontuar, declarada na aba «Tabela» do formulário
FMECA. A escala do estudo de caso:

| Nota de Ocorrência | λ declarado na escala (falha/ano por unidade) |
| --- | --- |
| 1–2 | λ < 0,5 |
| 3–4 | 0,5 ≤ λ < 1,0 |
| 5–6 | 1,0 ≤ λ < 2,0 |
| 7–8 | 2,0 ≤ λ < 4,0 |
| 9–10 | λ ≥ 4,0 |

A faixa aberta embaixo recebe piso 0, limite natural de uma taxa. A faixa
aberta em cima (O 9–10) não tem teto na escala e é tomada no próprio piso,
λ = 4,0: a leitura conservadora, que subestima a exposição desses componentes
em vez de supor um teto que a escala não declara.

As faixas são **lidas da aba «Tabela»** do formulário, na seção de Ocorrência:
uma linha por faixa de notas ("1–2", "3–4"…), com a taxa no texto da
descrição, por extenso ("abaixo de 0,5", "entre 0,5 e 0,9", "acima de 4,0")
ou com símbolos ("λ < 0,5", "0,5 ≤ λ < 1,0", "λ ≥ 4,0"). Alterar a escala na
planilha altera o cálculo. Se a aba não existir, se alguma taxa não puder ser
lida ou se as faixas não cobrirem as notas de 1 a 10 sem lacunas, o modelo usa
a escala padrão (`ParametrosOcorrencia.faixas`: abaixo de 0,5; 0,5 a 0,9; 1,0
a 1,9; 2,0 a 3,9; acima de 4,0) e a conferência registra um aviso. A interface mostra a escala em uso, e a aba
«Parâmetros» da planilha exportada registra a origem dela.

Dentro de cada faixa, a interface oferece dois valores de λ: a **média** da
faixa (padrão) ou o **teto**, cenário mais desfavorável. Rodar o modelo nos
dois dá o intervalo de custo compatível com a *mesma* pontuação de FMECA. No
módulo, `posicao_na_faixa` aceita qualquer valor de 0 (piso) a 1 (teto).

---

## Falha oculta (Detecção)

A Detecção fica fora da zona de prioridade e não reclassifica nenhum
componente. Ela só marca os modos de falha oculta: pela escala de Detecção da
aba «Tabela» do formulário, a partir de D = 7 a falha só aparece no uso
crítico, ou só é percebida pela consequência.

A peça na prateleira encurta o reparo, mas não antecipa a descoberta da
falha. Por isso, a justificativa de cada componente com modo de falha oculta
traz um alerta. O app mostra ainda um gráfico Criticidade × Detecção com a
faixa das falhas ocultas destacada. Modos com a mesma Criticidade e a mesma
Detecção caem no mesmo ponto e, como têm o mesmo RPN, com o mesmo tamanho; um
numeral ao lado do ponto indica quantos são, e o tooltip lista os Sub IDs. O
limiar (D oculta = 7) é ajustável na interface e em `ParametrosDeteccao`.

---

## Calibração dos limiares

Os valores padrão e sua justificativa. Todos são ajustáveis na interface e em
`ParametrosZona`.

| Limiar | Padrão | Por quê |
| --- | --- | --- |
| Piso da Criticidade alta | 40 | Menor produto S × O que combina perda de função crítica com ocorrência ao menos ocasional: S = 8 (equipamento retirado de uso, risco potencial ao paciente) com O = 5 (falha ocasional), ou S = 10 com O = 4. |
| Piso da Criticidade média | 20 | Faixa em que a exposição vem de um eixo isoladamente: severidade crítica com ocorrência rara (S = 10, O = 2) ou degradação leve de desempenho com ocorrência ocasional (S = 4, O = 5). |
| Teto do lead time curto | 7 dias | Fornecimento que devolve o equipamento à operação na mesma semana, compatível com peça nacional ou pronta entrega. |
| Piso do lead time longo | 30 dias | Acima de um mês de equipamento parado por falta de peça; faixa típica de importação sem representação consolidada no país. |

---

## Entradas

### Formulário FMECA (`.xlsx`)

Duas abas obrigatórias.

**«Matriz de componentes»** — uma linha por componente, com as colunas `ID`,
`Componente / peça`, `Subsistema`, `Função`, `Natureza` (Consumível ou Peça),
`RPN`, `Criticidade` e `Lead time (dias)`.

**«Modos de falha»** — uma linha por modo, com `ID` (do componente),
`Sub ID`, `Componente`, `Subsistema`, `Modo de falha`, `Causa`, os três campos
de efeito, `Forma de detecção` e as notas `O`, `S`, `D` com `RPN` e
`Criticidade`.

As colunas são localizadas pelo texto do cabeçalho, não pela posição: inserir
ou remover uma coluna não quebra a leitura. A Criticidade usada no cálculo é
sempre recalculada de S × O a partir das notas; o valor declarado na aba de
matriz só é usado como recurso quando o componente não tem modo pontuado, e
qualquer divergência entre os dois aparece na aba «Validação» do resultado.

Um formulário em branco pode ser baixado na barra lateral da interface
(«Baixar formulário FMECA em branco»). Ele é gerado a partir do estudo de caso:
mantém abas, cabeçalhos, formatação, as fórmulas de RPN e Criticidade e a aba
«Tabela» com as escalas, sem a identificação do equipamento e sem os dados.
Todas as linhas vêm visíveis e sem filtro aplicado. Para mais linhas,
insira-as dentro da tabela, para que as fórmulas acompanhem.

### Lead time

O lead time é o único dado de fornecimento que o modelo usa. Fica na coluna
`Lead time (dias)` da «Matriz de componentes»: o prazo entre a emissão do
pedido e a peça disponível para instalação, em dias de calendário.

- Sem a coluna, a leitura para com erro.
- Com a célula em branco, o componente fica sem zona atribuída e a
  conferência registra um aviso.
- Valor negativo é erro.

O cabeçalho também é reconhecido como `Leadtime` ou `Prazo`.

No estudo de caso, o lead time de cada componente foi atribuído pelo seu
subsistema:

| Subsistema | Lead time (dias) |
| --- | :---: |
| Interface do paciente | 7 |
| Proteção | 15 |
| Elétrico | 15 |
| Mecânico | 30 |
| Pneumático | 30 |
| Sensoriamento | 60 |
| Eletrônico | 60 |

São prazos de referência por tipo de peça, não prazos de fornecedores
específicos: substitua-os pelos prazos realizados nas compras do hospital
antes de usar o resultado em decisão de compra.

---

## Protocolo mínimo de dados

Para recalibrar o modelo com dados próprios, um hospital precisa de três
conjuntos. Nenhum deles exige instrumentação nova: todos existem, em alguma
forma, no sistema de gestão da manutenção e no setor de compras.

1. **Ordens de serviço corretivas por componente**, com data de abertura e de
   encerramento, no maior período disponível. Dividir o número de eventos de
   cada componente pelo número de equipamentos-ano da frota dá λ direto, e o
   modelo passa a dispensar a tradução a partir da nota de Ocorrência.
2. **Lead time realizado por item**, do histórico de compras: a diferença
   entre a data do pedido e a data de disponibilidade da peça, não o prazo
   prometido em contrato.
3. **Custo de leito bloqueado**, apurado com a controladoria, que precisa
   acordar o que se conta como perda; na falta dele, a diária do SUS.

Enquanto esses dados não existirem, o resultado demonstra o método e não
constitui recomendação de compra.

---

## Estrutura

```
fmeca_spares/
  parametros.py    faixas, limiares, custo de leito bloqueado e Detecção, com validação
  leitura.py       leitura e conferência do formulário FMECA
  modelo.py        Downtime Cost, matriz de zonas de prioridade, resultado por componente
  exportacao.py    planilha de resultado, resumo, parâmetros e validação
app.py             interface Streamlit
dados/             formulário FMECA do estudo de caso e registro das notas de Ocorrência
tests/             suíte pytest
```

## Testes

```bash
pip install pytest
pytest
```

A suíte cobre os utilitários de leitura, a aritmética do FMECA, os limites das
faixas, o cálculo do Downtime Cost, as nove células da
matriz de zonas, a monotonicidade da matriz e a
exportação. Inclui testes de regressão sobre o estudo de caso: se os limiares
padrão ou a planilha de demonstração mudarem, eles falham, o que obriga a
mudança a ser deliberada.

## Limitações

- **O modelo prioriza o quê estocar, não quanto.** As zonas dizem quão
  fortemente os dois eixos sustentam a posse antecipada da peça. O
  dimensionamento da quantidade, do estoque de segurança e do ponto de
  reposição exige a distribuição da demanda e o custo de posse, que o modelo
  não estima.
- **A Ocorrência do estudo de caso vem de notificações, não de histórico de
  manutenção.** Sem o tamanho da frota notificante, não há denominador para
  uma taxa de falha por unidade-ano; a nota é um ordenamento relativo entre
  componentes, e a tradução para λ é a da escala declarada no formulário. O
  critério das notas está em `dados/notas_ocorrencia_maude.md`.
- **A Ocorrência é atribuída por componente, não por modo de falha.** Todos os
  modos de um mesmo componente compartilham a nota, de modo que o RPN varia
  entre eles apenas por Severidade e Detecção.
- **O espaço disponível no almoxarifado não é considerado.** A prioridade
  não leva em conta onde e quanto se pode estocar.
- **O preço da peça não é considerado.** A decisão não pesa a exposição anual
  contra o capital imobilizado em estoque.
- **Não houve validação em campo.** Os limiares padrão são argumentados a
  partir da própria escala de pontuação, não aferidos contra decisões de
  estoque reais.

## Citação

Os metadados estão em `CITATION.cff`. Preencher o DOI e o ORCID após o
depósito no Zenodo.

## Referências dos parâmetros de custo

BRASIL. Ministério da Saúde. **Portaria GM/MS nº 160, de 27 de janeiro de
2022** (republicada no DOU de 25 de fevereiro de 2022). Concede reajuste nos
valores dos procedimentos de Diária de Unidade de Terapia Intensiva. Procedimentos 08.02.01.008-3 (UTI II adulto,
R$ 600,00) e 08.02.01.009-1 (UTI III adulto, R$ 700,00). Disponível em:
https://bvsms.saude.gov.br/bvs/saudelegis/gm/2022/prt0160_25_02_2022_rep.html

GUIMARÃES, G. R.; DALLORA, M. E. L. do V.; FAVARO, M. A. **Custo médio da
diária em UTI COVID-19**. Revista Qualidade HC, n. 57, p. 57-61. Apura
R$ 1.114,10 por paciente-dia nas UTIs COVID do HC-FMRP no primeiro semestre de
2021, considerando apenas materiais e medicamentos. Disponível em:
https://hcrp.usp.br/revistaqualidade/uploads/Artigos/432/432.pdf

## Licença

MIT, em `LICENSE`.
