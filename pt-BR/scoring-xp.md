---
title: Pontuação e XP
description: Entenda como o FlyHub pontua os voos, aplica penalidades, concede XP e ranqueia os pilotos nos modos de rastreamento online e offline.
icon: "star"
sidebarTitle: "Pontuação e XP"
---

O FlyHub usa a pontuação para medir o quão seguro e realista foi a conclusão de um voo.

Existem dois resultados separados:

- **Nota do voo** é a nota de desempenho do voo, mostrada em uma escala de 0 a 10.
- **XP** é a experiência ganha no voo, com base nas horas voadas, na nota final e em quaisquer modificadores de XP.

Os voos online são pontuados pela telemetria do simulador. Os voos offline são pontuados pelos seus check-ins, pelo debrief, pela confiança, pela plausibilidade e pela pontualidade.

## Pontuação online e offline

| Modo de rastreamento | Como é pontuado | Comportamento do XP |
| :--- | :--- | :--- |
| Rastreamento online | O FlyHub lê a telemetria do simulador durante o voo. Ele pode pontuar o pouso, o uso da pista, os limites de decolagem e pouso específicos de cada aeronave, a conformidade de peso e combustível do OFP, as restrições de velocidade, a velocidade de táxi, as luzes, o trem de pouso, o altímetro, a estabilidade da aproximação, quicadas, quedas e eventos de telemetria. | O XP total está disponível, a menos que penalidades, detecção de queda, SimRate ou outros modificadores o reduzam. |
| Modo manual e offline | Você conclui o voo com check-ins obrigatórios e um debrief final. O FlyHub pontua o voo a partir das suas informações, da plausibilidade da rota, do tempo e da confiança. | O XP offline é reduzido porque o FlyHub não consegue verificar a telemetria completa. A pontualidade e a confiança podem melhorar o multiplicador offline. |

## O que significa a nota do voo

O FlyHub começa pelo pouso e depois ajusta a nota com base no restante do voo.

A nota mostrada no diário de bordo é a **nota final**, não apenas a nota bruta do toque na pista.

A nota final pode incluir:

- Desconto por toque na pista (com base na força G do pouso; veja Pontuação do pouso).
- Alinhamento com a pista e análise da zona de toque.
- Penalidades operacionais.
- Penalidades de aproximação e pouso.
- Detecção de queda ou de trapaça.
- Compensação por condições difíceis, quando o voo foi mais difícil que o normal.

A nota final é limitada à faixa normal de 0 a 10. Uma queda grave ou a detecção de trapaça pode forçar a nota a 0.

## Fórmula do XP

O FlyHub calcula o XP base com base nas horas que você realmente voou e na sua nota final. A mesma fórmula é usada no Voo Livre, no Modo Carreira e no VA World.

```text
Hours = time in the air, capped at (Distance NM / 250) + 0.5
XP    = (270 + 345 x Hours^0.75) x (Final Score / 9)^2
```

Exemplo:

```text
1000 NM flight, 2 h 20 min in the air, 9.5 final score

(270 + 345 x 2.33^0.75) x (9.5 / 9)^2 = 1027 XP
```

- **Contam as horas reais, não a distância.** Voar mais rápido ou usar aceleração de tempo não rende XP extra. O limite de distância só impede que pousos de espera ou voltas acrescentem horas.
- **Voos longos pagam mais, com retornos decrescentes.** Um voo de 12 horas rende cerca de quatro vezes o XP de um voo de 1 hora, e não doze vezes.
- **A nota multiplica o XP.** Um 9 é a nota de referência:

| Nota final | 10 | 9.5 | 9 | 8 | 7 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Multiplicador de XP | x1.23 | x1.11 | x1.00 | x0.79 | x0.60 | x0.31 |

O XP é salvo com cada voo quando ele é concluído. Os voos concluídos antes da introdução desta fórmula mantêm o XP que ganharam.

## Modificadores de XP

O XP pode ser alterado depois que o XP base é calculado.

| Modificador | O que faz |
| :--- | :--- |
| Voo online sem penalidades de XP | Usa o XP base total. |
| Voo offline | Aplica um multiplicador offline com base na confiança, na plausibilidade, na qualidade do debrief e na pontualidade. |
| SimRate ou compressão de tempo | Reduz o XP quando o voo é concluído bem mais rápido que o tempo planejado no ar. |
| Bônus de rede VATSIM ou IVAO | Adiciona um bônus de +10% de XP quando o FlyHub consegue verificar que pelo menos 80% do voo foi feito online na conta de rede correspondente. |
| Queda | Concede 0 XP pelo voo. |
| Detecção de trapaça | Pode forçar a nota e o XP a 0. |

## Pontuação do pouso

Nos voos online, o FlyHub avalia principalmente o impacto do pouso pela **força G no toque na pista**.

A velocidade vertical ainda aparece no relatório do voo, mas a força G é uma medida melhor do que a aeronave realmente sentiu no toque. Um toque pode parecer suave em pés por minuto e ainda assim ser forte por causa da atitude da aeronave, de quicadas, de mudanças na razão de descida, da inclinação da pista ou da compressão do trem de pouso.

Todo voo começa em **10.00**. A força G do toque define a nota do pouso, e todas as outras penalidades são então subtraídas dela. No relatório do voo, qualquer ponto perdido no toque aparece como um card próprio de **Touchdown** em Ajustes de pontuação, ao lado de cards como Ajuste do altímetro ou Precisão do pouso. Os cards são ordenados pela quantidade de pontos que custaram. Cada um explica o que aconteceu, mostra os números principais, dá uma dica para a próxima vez e mantém os dados brutos em **Dados técnicos**.

| Faixa do toque | Força G do toque | Desconto |
| :--- | :--- | :--- |
| Butter (suave demais) | Abaixo de 1.05 G | De 0 a 0.50, aumentando conforme o toque fica mais suave. Chega a 0.50 em 0.85 G ou menos. Veja a seção Por que pousos butter são penalizados. |
| Ótimo | De 1.05 G a 1.40 G | Nenhum. Esta é a faixa-alvo. |
| Bom | De 1.40 G a 1.70 G | De 0 a 1.00, aumentando com a força G. |
| Firme | De 1.70 G a 2.00 G | De 1.00 a 1.30. |
| Forte | De 2.00 G a 2.20 G | De 1.30 a 1.60. |
| Muito forte | De 2.20 G a 2.50 G | De 1.60 a 2.00. |
| Severo | De 2.50 G a 3.00 G | 3.00. |
| Estrutural | Acima de 3.00 G | A nota do pouso cai para 0. |

A nota do pouso é arredondada para uma casa decimal. Por exemplo, um toque "amanteigado" de 1.00 G está na faixa Butter e perde 0.10, então o voo começa em 9.90 antes de qualquer outra penalidade.

Quando condições difíceis são detectadas no toque, a faixa Ótimo se estende até 1.50 G e a faixa Bom até 1.80 G. Veja Compensação por condições difíceis.

### Arremetidas

Se você arremeter depois de tocar a pista, o FlyHub pontua apenas o seu pouso final. O toque do qual você arremeteu não conta.

A exceção é uma queda. Se o toque anterior já atendeu às condições de queda, ele continua sendo o pouso pontuado, mesmo que você arremeta e pouse de novo. Veja Detecção de queda.

O FlyHub também verifica se o toque foi utilizável e seguro. Um toque suave não é automaticamente perfeito se causar um flutuar longo, mau posicionamento na pista, risco de saída de pista ou controle direcional fraco.

## Por que pousos butter são penalizados

Na comunidade de simuladores, um pouso "butter" (um toque tão suave que quase não se sente) costuma ser tratado como o objetivo. Pilotos de companhias aéreas reais não voam assim. Eles buscam um **toque firme e positivo** no ponto certo da pista, e o treinamento das companhias trata um flare longo e flutuante como erro. O FlyHub pontua os pousos como uma companhia aérea faria, então um toque abaixo de **1.05 G** nunca ganha 10 completo.

### O que dá errado em um pouso butter

<AccordionGroup>
  <Accordion title="Você gasta pista enquanto flutua">
    Um toque muito suave geralmente significa que você segurou o flare e deixou a aeronave flutuar logo acima da pista. Nas velocidades típicas de aproximação de aeronaves comerciais, você percorre cerca de 70 m (230 ft) a cada segundo. Alguns segundos de flutuação podem levar o toque centenas de metros além da zona de toque. As distâncias de pouso publicadas assumem um flare e um toque normais, então cada metro que você flutua sai da sua margem de segurança. Saídas de pista e excursões estão entre os tipos mais comuns de acidentes com aeronaves comerciais, e pousos longos e flutuados são uma causa bem conhecida.
  </Accordion>
  <Accordion title='A aeronave demora a "perceber" que pousou'>
    Os spoilers de solo, os freios automáticos e o empuxo reverso dependem de a aeronave detectar que está no solo (sensores de peso nas rodas e aceleração das rodas). Um toque mal perceptível pode atrasar essa detecção. Até os spoilers serem acionados, as asas ainda geram sustentação, então as rodas levam menos peso, a frenagem é mais fraca e a aeronave tem mais chance de derrapar ou quicar.
  </Accordion>
  <Accordion title="Menos aderência em pistas molhadas ou contaminadas">
    Em uma pista molhada, um toque positivo empurra os pneus através da película de água para que eles consigam aderir ao asfalto. Um toque suave deixa os pneus deslizando sobre a água, o que aumenta o risco de aquaplanagem. Os manuais de treinamento dos fabricantes de aeronaves recomendam especificamente um toque firme em pistas molhadas e contaminadas.
  </Accordion>
  <Accordion title="Controle pior com vento cruzado e rajadas">
    Flutuar com vento cruzado dá ao vento mais tempo para empurrar a aeronave para o lado ou tirá-la do eixo da pista. Colocar as rodas firmemente no chão permite que os pneus e a direção do trem do nariz assumam o controle direcional.
  </Accordion>
  <Accordion title="Maior risco de batida de cauda e quicadas">
    Esticar o flare significa puxar o nariz mais para cima enquanto a velocidade diminui. Isso aumenta o risco de batida de cauda, e um toque tardio e suave, com as asas ainda sustentando, costuma virar uma quicada.
  </Accordion>
  <Accordion title="Um pouso firme não é um pouso duro">
    Aeronaves comerciais são projetadas para aguentar toques positivos normais em todos os voos. Um pouso firme fica bem dentro dos limites de projeto da aeronave e não a danifica. Inspeções estruturais só entram em cena com impactos muito maiores, que o FlyHub pontua nas faixas Severo e Estrutural.
  </Accordion>
</AccordionGroup>

Os passageiros gostam de um pouso suave, e o FlyHub não penaliza toques suaves, mas positivos: tudo entre 1.05 G e 1.40 G ganha 10 completo. O que ele não recompensa é perseguir o número mais suave possível às custas da pista, da frenagem e do controle.

### Como o FlyHub pontua isso

- Abaixo de **1.05 G**, o toque está na faixa **Butter**. O desconto começa em 0 e aumenta conforme o toque fica mais suave, até **0.50** em **0.85 G** ou menos.
- Como a nota do pouso é arredondada para uma casa decimal, um toque logo abaixo de 1.05 G ainda pode arredondar para 10.00. Perto de 1.00 G custa 0.10.
- O desconto aparece no relatório do voo como **Touchdown (Butter)**, com um link de volta para esta seção.
- Flutuar geralmente custa mais do que apenas a linha do toque. Se você tocou além da zona de toque, a penalidade de pouso longo da seção Pontuação de pista se aplica também.
- Condições difíceis ampliam as faixas superiores, mas o limite inferior de 1.05 G continua o mesmo.

### Como pousar na faixa-alvo

<Tip>
- Faça uma aproximação estável e mire nas marcações da zona de toque, e não no toque mais suave.
- Faça o flare para parar a descida, não para impedir que a aeronave toque o solo. Depois de definir a atitude, deixe a aeronave assentar na pista.
- Não segure a aeronave acima da pista para diminuir os últimos pés por minuto.
- Em pistas molhadas, pistas curtas ou com vento cruzado e rajadas, planeje um toque deliberadamente firme.
</Tip>

## Pontuação de pista

O FlyHub analisa o comportamento na pista durante a decolagem e o pouso quando a telemetria tem dados suficientes.

### Verificações de pista no pouso

O FlyHub pode pontuar:

- Se você pousou na superfície correta da pista ou perto dela.
- Se a aeronave estava alinhada com o eixo da pista.
- Se o toque ficou dentro de uma zona de toque razoável.
- Se o pouso foi curto, longo ou além da área de toque segura.
- Se a aeronave saiu das bordas da pista durante a corrida de pouso.
- Se a aeronave ultrapassou o fim da pista.
- Se condições difíceis, como vento cruzado, afetaram o pouso.

Pousar no eixo e tocar em uma zona razoável ajuda a proteger a nota. Tocar muito adiante na pista, pousar fora do eixo, sair do pavimento ou ultrapassar o fim da pista podem gerar penalidades, mesmo que a força G do toque tenha sido baixa.

O Microsoft Flight Simulator costuma informar que uma pista termina exatamente nas suas cabeceiras, sem o pavimento de escape além delas. Quando os dados reais da pista mostram mais de 150 m de pavimento além das cabeceiras, o FlyHub usa esse pavimento para a verificação de ultrapassagem. Uma corrida normal sobre esse pavimento não é contada como ultrapassagem.

### Verificações de pista na decolagem

O FlyHub também pode analisar a corrida de decolagem.

Ele consegue detectar:

- O alinhamento da decolagem com a pista.
- Se a aeronave estava longe demais do eixo.
- Se a aeronave saiu do chão fora da superfície da pista.
- Se a aeronave saiu da pista durante a decolagem.
- O comportamento de ultrapassagem na decolagem.
- Condições difíceis durante a corrida de decolagem.

Essas verificações servem para identificar o uso inseguro da pista, não para punir correções pequenas e normais.

## Limites de decolagem e pouso específicos de cada aeronave

Quando o FlyHub consegue associar o título da aeronave do simulador a um perfil de aeronave publicado, ele aplica os limites daquela aeronave. Isso torna as verificações mais realistas do que usar um único limite genérico para todos os aviões.

A correspondência da aeronave usa as informações reportadas pelo simulador.

<Note>
Se o FlyHub não conseguir associar a aeronave com confiança, essas verificações adicionais específicas da aeronave são ignoradas. Seu voo não é penalizado por um limite que o FlyHub não consegue verificar.
</Note>

### Configuração de flaps

O FlyHub verifica a configuração de flaps usada na decolagem e no pouso quando um perfil inclui a faixa de flaps aplicável.

O relatório do voo usa estes nomes de penalidade:

| Penalidade no relatório | O que significa |
| :--- | :--- |
| Configuração de flaps na decolagem | A posição dos flaps na decolagem ficou fora da faixa publicada da aeronave para decolagem. |
| Configuração de flaps no pouso | A posição dos flaps no pouso ficou fora da faixa publicada da aeronave para pouso. |

O FlyHub converte o controle de flaps do simulador em uma posição normalizada antes de compará-la com o perfil da aeronave. Isso permite comparar de forma consistente diferentes eixos e sistemas de posições de flaps. Um perfil de aeronave ausente ou sem correspondência não gera penalidade de flaps incorretos.

### Configuração de pouso abaixo de 1,000 pés

Para perfis de aeronave que usam a verificação de configuração de pouso, o trem de pouso precisa estar estendido e a configuração de flaps exigida para o pouso precisa estar completa e estável em **1,000 pés AGL** na aproximação final.

Se a configuração estiver incompleta abaixo desse ponto, o relatório pode mostrar **Configuração de pouso tardia**. A verificação está associada à tentativa de pouso que foi de fato concluída. Uma arremetida lhe dá outra tentativa de pouso, em vez de carregar permanentemente uma tentativa anterior até o pouso final.

### Atitude de arfagem e de inclinação

O FlyHub considera a inclinação da pista ao avaliar a atitude de arfagem da aeronave. Quando a elevação confiável da pista está disponível, a arfagem é interpretada em relação à pista, em vez de tratar uma pista em aclive ou declive como plana. Se a geometria confiável da pista não estiver disponível, o FlyHub não inventa uma inclinação e usa os dados de atitude da aeronave disponíveis.

As penalidades de atitude específicas de cada aeronave usam os seguintes nomes no relatório:

| Penalidade no relatório | O que significa |
| :--- | :--- |
| Batida de cauda na decolagem | A arfagem na decolagem excedeu o limite de folga da cauda do perfil da aeronave. |
| Batida de cauda no pouso | A arfagem no toque excedeu o limite de folga da cauda do perfil da aeronave. |
| Batida de asa/nacele na decolagem | A inclinação na decolagem excedeu o limite de folga do solo do perfil da aeronave. Dependendo da aeronave, isso representa a ponta da asa, a nacele do motor ou uma peça parecida montada baixo. |
| Batida de asa/nacele no pouso | A inclinação no toque excedeu o limite de folga do solo do perfil da aeronave. |

Essas verificações são avaliadas na transição de decolagem ou pouso, e não continuamente como uma nova penalidade a cada segundo. Cada verificação reprovada aparece uma vez no relatório e tem um marcador correspondente no mapa.

### Limites de vento de cauda e de vento cruzado

O FlyHub calcula a componente do vento ao longo da pista e a componente do vento através da pista na decolagem e no pouso. Ele compara essas componentes com o perfil da aeronave correspondente.

| Penalidade no relatório | O que significa |
| :--- | :--- |
| Limite de vento de cauda na decolagem | A componente de vento de cauda na decolagem excedeu o limite publicado da aeronave. |
| Limite de vento de cauda no pouso | A componente de vento de cauda no pouso excedeu o limite publicado da aeronave. |
| Limite de vento cruzado na decolagem | A componente de vento cruzado na decolagem excedeu o limite publicado da aeronave. |
| Limite de vento cruzado no pouso | A componente de vento cruzado no pouso excedeu o limite publicado da aeronave. |

Vento de proa não é tratado como vento de cauda. O vento cruzado é medido como a componente através da pista, então tanto a direção de onde o vento vem quanto a direção da pista importam. O relatório do voo mostra o vento e os valores de componente usados na decisão.

## Pontuação de conformidade operacional

Os voos com rastreamento online também podem ser verificados contra limites e procedimentos operacionais.

Algumas verificações operacionais usam apenas a telemetria do simulador. Outras precisam de um OFP do SimBrief, porque o FlyHub precisa conhecer os limites planejados, o combustível ou o horário programado daquele voo.

A conformidade operacional pode afetar a nota final do voo. O relatório do voo mostra o nome da penalidade, o valor descontado e os valores de telemetria que o FlyHub usou na decisão.

### Quando os dados do OFP são necessários

O FlyHub só pode aplicar penalidades baseadas no OFP quando os dados necessários do SimBrief estão presentes e o FlyHub consegue ler as unidades com segurança.

O OFP pode estar em quilogramas ou libras. O FlyHub converte os valores do OFP para que correspondam à telemetria do simulador antes de comparar.

<Note>
Se o FlyHub estiver sem um campo obrigatório do OFP, se as unidades do OFP forem incertas ou se a amostra de telemetria não estiver disponível, o FlyHub ignora aquela penalidade específica em vez de adivinhar.
</Note>

As verificações baseadas no OFP incluem:

- Peso máximo sem combustível.
- Peso máximo de decolagem.
- Peso máximo de pouso.
- Divergência de combustível na decolagem.
- Reservas de combustível insuficientes.
- Pontualidade de partida na Carreira.

As verificações somente por telemetria incluem:

- Velocidade de táxi.

### Peso máximo sem combustível

A verificação de peso máximo sem combustível confere se o peso sem combustível da aeronave excedeu o máximo permitido pelo OFP do SimBrief.

O FlyHub faz essa verificação durante o voo quando a telemetria online está disponível.

A verificação usa:

- O limite de ZFW máximo do OFP.
- O peso sem combustível da aeronave informado pela telemetria.
- Se o peso sem combustível direto não estiver disponível, o FlyHub pode calculá-lo a partir do peso total menos o peso do combustível, quando esses valores estiverem disponíveis.

O relatório do voo pode mostrar:

- O ZFW máximo observado pela telemetria.
- O limite de ZFW do OFP.
- Quanto a aeronave ficou acima do limite.
- Quando a amostra máxima foi registrada.
- Quando o excesso foi detectado pela primeira vez.

Pequenas diferenças de arredondamento são ignoradas. O FlyHub usa uma tolerância antes de aplicar a penalidade.

### Peso máximo de decolagem

A verificação de peso máximo de decolagem confere se a aeronave estava pesada demais para decolar, de acordo com o OFP do SimBrief.

O FlyHub faz essa verificação antes da decolagem e durante a fase de decolagem. Ele não continua recalculando o peso de decolagem depois, no cruzeiro.

Quando o SimBrief informa um peso máximo de decolagem estrutural, o FlyHub usa o valor estrutural. Se o valor estrutural não estiver disponível, o FlyHub usa o peso máximo de decolagem regular do OFP.

O relatório do voo pode mostrar:

- O peso máximo de decolagem observado pelo FlyHub.
- O peso máximo de decolagem do OFP usado na comparação.
- Quanto ficou acima do limite.
- O horário UTC do valor máximo amostrado.
- O horário UTC em que o excesso foi disparado pela primeira vez.

### Peso máximo de pouso

A verificação de peso máximo de pouso confere se a aeronave estava pesada demais no pouso.

O FlyHub só amostra o peso de pouso depois que há evidência de toque ou de táxi de chegada. Ele não aplica penalidade de peso máximo de pouso só porque a aeronave está pesada enquanto ainda está no ar na aproximação final.

O peso de pouso pode ser amostrado quando:

- O voo já decolou.
- A aeronave pousou, está no solo ou em táxi de chegada.
- A telemetria do peso total da aeronave está disponível.

Quando o SimBrief informa um valor estrutural de peso de pouso ou de peso máximo de pouso, o FlyHub usa esse valor primeiro. Se nenhum valor estrutural estiver disponível, o FlyHub usa o peso máximo de pouso regular do OFP.

O relatório do voo pode mostrar:

- O peso máximo de pouso observado pelo FlyHub após a evidência de pouso.
- O peso máximo de pouso do OFP usado na comparação.
- Quanto ficou acima do limite.
- O horário UTC do valor máximo amostrado.
- O horário UTC em que o excesso foi disparado pela primeira vez.

### Divergência de combustível na decolagem

A verificação de divergência de combustível na decolagem confere se a aeronave decolou com menos combustível do que o planejado pelo OFP.

O FlyHub captura o combustível de decolagem na primeira evidência de decolagem, subida ou voo.

A verificação usa o peso de combustível da aeronave informado pela telemetria e compara com o melhor valor de combustível de decolagem disponível no OFP.

O FlyHub procura o valor do OFP nesta ordem:

1. Combustível mínimo de decolagem.
2. Combustível planejado de decolagem.
3. Combustível planejado no pátio menos o combustível de táxi.

<Note>
A penalidade é por abastecimento insuficiente. O FlyHub não penaliza o piloto por levar mais combustível do que o mínimo/planejado para a decolagem.
</Note>

O relatório do voo pode mostrar:

- O combustível real na decolagem.
- O combustível de decolagem exigido pelo OFP.
- A fonte do OFP usada como exigência.
- A falta de combustível.
- O horário UTC em que o combustível de decolagem foi capturado.

Pequenas diferenças de arredondamento e de unidade são ignoradas antes de aplicar uma penalidade.

### Reservas de combustível insuficientes

A verificação de reservas de combustível insuficientes confere se o voo pousou com combustível de reserva suficiente.

O FlyHub captura o combustível de pouso somente depois que a aeronave pousou, está no solo ou em táxi de chegada. Ele usa a telemetria de peso de combustível do simulador.

A verificação compara o combustível de pouso com o requisito de reserva disponível mais rigoroso:

- Pelo menos 90% da reserva final de combustível do OFP.
- Pelo menos 25 minutos de combustível, quando o tempo de reserva do OFP está disponível.

Se a reserva final do OFP estiver disponível, mas o tempo de reserva não, o FlyHub ainda pode verificar o requisito de 90% da reserva final. Se os dados de reserva necessários estiverem ausentes, esta penalidade é ignorada.

Exemplo:

```text
OFP final reserve: 1003 kg
90% reserve requirement: 903 kg
Landing fuel: 700 kg

Result: insufficient fuel reserves
```

<Warning>
Reservas de combustível insuficientes são tratadas como um problema grave de gestão de combustível. Quando se aplica, descontam 2.00 pontos da nota do voo.
</Warning>

O relatório do voo pode mostrar:

- Combustível no pouso.
- Combustível de pouso exigido.
- Reserva final de combustível do OFP.
- Minutos de reserva estimados restantes.
- O requisito de reserva que não foi cumprido.

### Velocidade de táxi

O FlyHub verifica a velocidade de táxi durante o táxi de saída e o táxi de chegada.

A verificação usa a velocidade em relação ao solo enquanto a aeronave está no chão.

A pontuação do táxi de saída também é protegida ao redor da corrida de decolagem. Se a aeronave estiver claramente acelerando para decolar, o FlyHub deixa de tratar essa velocidade como velocidade de táxi enquanto o detector de fase faz a transição do táxi de saída para a decolagem. Se uma decolagem for rejeitada e a aeronave voltar ao táxi de saída, o monitoramento normal da velocidade de táxi é retomado.

A pontuação do táxi de chegada não começa imediatamente no toque nem durante a corrida de pista em alta velocidade. Depois do pouso, o FlyHub espera até que a aeronave tenha desacelerado até a velocidade de táxi uma vez antes de poder pontuar a velocidade do táxi de chegada. Isso impede que a velocidade normal da corrida de pouso e de saída da pista seja tratada como táxi.

A violação começa quando:

- A aeronave está em táxi de saída antes da corrida de decolagem, ou em táxi de chegada depois da desaceleração pós-pouso.
- A aeronave está no solo.
- A velocidade em relação ao solo está acima de 32 nós.

A violação termina quando:

- A aeronave deixa o táxi de saída ou de chegada.
- A aeronave não está mais no solo.
- A velocidade em relação ao solo cai para 28 nós ou menos.

O limite de táxi pontuado é 30 nós. O limiar de início de 32 nós e o limiar de parada de 28 nós são usados como histerese, para evitar falsos disparos causados por variações breves de velocidade.

O FlyHub exige pelo menos 5 segundos acima do limiar de disparo antes que a penalidade de velocidade de táxi possa ser registrada.

O relatório do voo pode mostrar:

- A velocidade máxima em relação ao solo observada durante a violação de táxi.
- O tempo de violação no táxi de saída.
- O tempo de violação no táxi de chegada.
- O tempo de violação cobrável após o período de tolerância.
- O horário UTC em que a violação começou pela primeira vez.

### Pontualidade de partida na Carreira

Os voos do Modo Carreira podem ser pontuados pela pontualidade da partida.

O FlyHub compara o horário OUT planejado do SimBrief com a partida real detectada pelo FlyHub.

Esta verificação sempre usa o horário UTC real. Ela não usa o relógio do simulador, porque os pilotos podem voar intencionalmente com um horário diferente no simulador.

O horário planejado vem do horário OUT programado do OFP do SimBrief, quando disponível. Se ele não estiver disponível, o FlyHub pode usar o horário OUT estimado do OFP.

A partida real é capturada quando o FlyHub detecta que o voo saiu do portão ou começou o movimento de partida, como pushback, táxi de saída, decolagem, subida ou movimento no solo com os motores ligados.

As partidas têm uma janela de tolerância de 15 minutos para cada lado do horário OUT do OFP.

Se você sair mais de 15 minutos antes ou depois do horário OUT do OFP, o FlyHub pontua apenas os minutos completos além dessa tolerância, a 0.05 ponto por minuto.

A penalidade de pontualidade de partida é limitada a 2.50 pontos.

Exemplo:

<CodeGroup>
```text No horário
Planned OUT: 1930Z
Actual departure: 1944Z
Deviation: 14 minutes
Scored minutes: 0 minutes
Penalty: 0.00 points
```

```text Atrasado
Planned OUT: 1930Z
Actual departure: 1946Z
Late departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```

```text Adiantado
Planned OUT: 1930Z
Actual departure: 1914Z
Early departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```
</CodeGroup>

O relatório do voo pode mostrar:

- O horário OUT planejado em UTC.
- O horário real de partida em UTC.
- Se a partida foi antecipada ou atrasada.
- O total de minutos fora do cronograma.
- Os minutos pontuados após a janela de tolerância de 15 minutos.
- A penalidade por minuto.
- A penalidade máxima de pontualidade de partida.

<Info>
Esta penalidade é exclusiva do Modo Carreira. Ela não se aplica ao rastreamento regular do Voo Livre.
</Info>

### Marcadores de eventos operacionais

As penalidades operacionais podem criar marcadores de evento no mapa do diário de bordo.

Os marcadores foram criados para mostrar o primeiro ponto em que uma penalidade foi registrada. Eles não são criados repetidamente a cada amostra de telemetria.

O FlyHub pode criar estes tipos de marcador operacional:

| Marcador | Quando aparece |
| :--- | :--- |
| Excesso de peso | Primeiro excesso confirmado de ZFW, de peso de decolagem ou de peso de pouso. |
| Combustível na decolagem | Primeira falta confirmada de combustível na decolagem. |
| Velocidade de táxi | Primeira violação confirmada de velocidade de táxi após o período de tolerância. |
| Reserva de combustível | Ponto de pouso ou de táxi de chegada em que reservas insuficientes são confirmadas. |
| Horário de partida | Ponto de partida na Carreira em que o OUT planejado e a partida real diferem o suficiente para gerar penalidade. |
| Limite da aeronave | Primeira violação confirmada de limite de flaps, de configuração, de batida de cauda, de batida de asa/nacele, de vento de cauda ou de vento cruzado. |

Nas penalidades de peso, o marcador mostra quando o excesso foi registrado pela primeira vez. O relatório final do voo pode mostrar o valor máximo de telemetria que foi efetivamente pontuado. Os dois podem ser diferentes se a aeronave ficou ainda mais pesada depois do primeiro disparo.

Cada tipo de marcador operacional é emitido apenas uma vez por regra aplicável em um voo. Por exemplo, um voo pode ter um marcador de ZFW máximo, um marcador de peso máximo de decolagem e um marcador de peso máximo de pouso, mas não criará um novo marcador a cada segundo enquanto estiver acima do peso.

## Pontuação das luzes

O FlyHub verifica os procedimentos comuns de luzes da aeronave durante o rastreamento online.

| Luz | Comportamento esperado |
| :--- | :--- |
| Rotativo (beacon) | Deve estar ligado com os motores funcionando e durante o pushback. |
| Estroboscópica (strobe) | Deve estar ligada no ar e durante as operações na pista. |
| Luzes de navegação | Devem estar ligadas durante as operações da aeronave. |

Se uma luz obrigatória estiver desligada durante um período monitorado, o FlyHub registra a duração da violação e aplica uma penalidade. Violações mais longas costumam ser piores do que erros breves.

## Pontuação do trem de pouso

O procedimento do trem de pouso é pontuado durante os voos online quando os dados do trem estão disponíveis.

O FlyHub pode penalizar:

- Recolher o trem de pouso tarde demais após a decolagem.
- Voar com o trem estendido acima dos limites seguros quando há excesso de velocidade do trem.
- Pousar com o trem recolhido.

As penalidades de trem de pouso aparecem no relatório do voo quando o FlyHub detecta o problema.

## Pontuação do altímetro

O FlyHub verifica o altímetro durante o rastreamento online para confirmar que a aeronave está usando uma configuração de pressão razoável.

A verificação normalmente é feita por volta de:

- Decolagem.
- Toque final na pista.

O FlyHub compara a configuração do altímetro da aeronave com a melhor fonte de pressão ambiente disponível. Isso pode incluir o clima do simulador e os dados METAR da VATSIM, quando disponíveis.

A tolerância normal é de cerca de **2 hPa**, ou cerca de **0.059 inHg**.

Se o altímetro estiver fora da tolerância durante a janela monitorada, o FlyHub pode aplicar uma penalidade de altímetro. O relatório do voo pode mostrar a pressão ajustada, a pressão esperada, a fonte usada e o desvio.

## Pontuação da aproximação estável

O FlyHub monitora a aproximação final, principalmente abaixo de cerca de 1,000 pés AGL.

As penalidades por aproximação instável podem ser disparadas por problemas sustentados, como:

- Razão de descida excessiva.
- Inclinação excessiva.
- Arfagem excessiva.
- Desvio de velocidade.
- Instabilidade repetida ou grave perto do pouso.

Uma única correção pequena não deve ser tratada da mesma forma que uma aproximação instável sustentada. O FlyHub procura instabilidade significativa ao longo da parte monitorada da aproximação.

## Aeronaves leves

Aeronaves leves são voadas de um jeito diferente dos aviões de linha, então têm as suas próprias regras. Elas valem no Voo Livre, no Modo Carreira e nas Companhias aéreas virtuais para tipos leves como C172, PA28, SR22, DA40, DA42, DA62, Bonanza, Baron, TBM, King Air 350 e PC-6.

| Regra | Aeronaves leves | Aviões de linha |
| --- | --- | --- |
| Aproximação estável | Monitorada a partir de 500 pés acima da pista. | Monitorada a partir de 1,000 pés. |
| Melhor toque | Em qualquer ponto entre os números da pista e o primeiro terço dela, até cerca de 450 m para dentro. | Perto das marcações da zona de toque. |
| Pouso longo | Só depois da metade da pista, ou com menos de 450 m de pista restante, o que vier primeiro. | Depois da zona de toque. |

Em uma pista curta, uma aeronave leve nunca é julgada com mais rigor do que um avião de linha seria.

## Pontuação de quicadas

O FlyHub pode detectar quicadas no pouso quando a telemetria mostra a aeronave tocando, voltando a ficar no ar e tocando de novo.

As penalidades por quicada dependem de quantas quicadas foram detectadas e de quão grave foi a sequência de pouso. Uma quicada pode reduzir a nota final mesmo que o primeiro toque tenha parecido aceitável.

## Detecção de queda

<Warning>
A detecção de queda zera a nota do voo e o XP.
</Warning>

O FlyHub pode tratar um voo como queda quando os dados do pouso ou do voo mostram um comportamento grave e inseguro, como:

- Impacto extremamente forte.
- Razão de descida extrema no toque.
- Inclinação acima de 20° no contato com o solo.
- Arfagem acima de +20° ou abaixo de -3° no contato com o solo. Uma arfagem abaixo de -3° é reportada como um **Pouso de trem do nariz primeiro**.
- Razão vertical positiva no contato com o solo.
- Atitude severa da aeronave no toque.
- Sinais de queda enviados pelo simulador.
- Outras telemetrias que indiquem que a aeronave não completou um voo seguro.

Se uma queda for detectada, o relatório do voo mostrará o resultado de queda em vez de tratar o voo como um pouso normal de nota baixa.

## Trapaça e telemetria inválida

O FlyHub consegue detectar telemetria que não é fisicamente plausível.

Alguns exemplos:

- Comportamento de slew.
- Teletransporte.
- Grandes saltos de posição que não podem ser voados normalmente.
- Manipulação de telemetria que torna a rota impossível.

A detecção de trapaça pode forçar a nota a 0 e remover o XP do voo.

## Compensação por condições difíceis

Alguns voos são mais difíceis que outros. O FlyHub registra as condições presentes no toque e aplica uma tolerância limitada no pouso quando qualquer uma destas condições é detectada:

- Uma componente de vento cruzado de 10 nós ou mais.
- Uma componente de vento de proa de 15 nós ou mais.
- Uma pista molhada, com poças, nevada ou congelada, informada pelo simulador, quando ele fornece telemetria da superfície da pista.
- Uma janela ativa de tesoura de vento (windshear).

Em condições normais, a tolerância total de linha central continua sendo de 4 metros. Em condições difíceis, ela aumenta para 8 metros. As faixas de pontuação do pouso também ficam um pouco mais generosas: um pouso continua na faixa ótima até 1.50 G, em vez de 1.40 G, e na faixa Bom até 1.80 G, em vez de 1.70 G. A força G do toque medida não é alterada; apenas a faixa de pontuação é ajustada.

A penalidade de linha central é calculada somente além da tolerância aplicável e tem limite. Uma janela ativa de tesoura de vento suprime completamente a penalidade de precisão de linha central. Dados ausentes do simulador não criam um gatilho de condição difícil.

No relatório do voo, um banner de condições diz em palavras simples o que tornou o pouso mais difícil, como vento cruzado, tesoura de vento ou pista escorregadia. Quando a tolerância foi aplicada, ele mostra **Pontuação mais fácil** e exibe a tolerância maior de linha central, o toque mais firme permitido e os pontos economizados. Se o seu pouso foi limpo de qualquer forma, ele diz que nenhuma ajuda foi necessária. Os dados brutos de vento, da superfície da pista e dos gatilhos ficam em **Dados técnicos**.

<Note>
Isso não apaga voos inseguros. Saídas de pista, ultrapassagens, batidas da aeronave, quedas e violações dos limites de vento da aeronave continuam sendo avaliadas normalmente.
</Note>

## Revisão da pontuação do rastreamento online

Depois de um voo online, abra o registro do voo no seu diário de bordo para revisar a pontuação.

Você pode revisar:

- Nota final.
- Nota original do pouso.
- XP ganho.
- Força G do toque.
- Velocidade vertical no toque.
- Penalidades e bônus.
- Análise de pista na decolagem e no pouso.
- Marcadores de eventos.
- Gráficos de telemetria.
- Trajetória de voo gravada.

Veja [Seu perfil e diário de bordo](/pt-BR/profile-logbook) para saber como abrir um registro de voo.

## Pontuação offline

O Modo manual e offline é para pilotos de console, configurações de simulador sem telemetria ou usuários que escolhem não rastrear os dados do simulador em tempo real.

Os voos offline não são pontuados como os voos online com telemetria, porque o FlyHub não consegue verificar diretamente a trajetória completa do voo, o estado da aeronave, as luzes, o trem de pouso, o altímetro, a força G ou o alinhamento da pista.

Em vez disso, a pontuação offline usa:

- Check-ins obrigatórios durante o voo.
- Pontos de controle obrigatórios da rota, quando o tipo de voo os inclui.
- Informações do debrief final.
- Qualidade do pouso selecionada pelo usuário.
- Problemas informados, como aproximação instável ou outros problemas.
- Tempo de voo e plausibilidade da rota.
- Pontualidade.
- Nota de confiança.

### Os check-ins offline importam

Os voos offline não são informados apenas no final.

Espera-se que você avance pelo voo no FlyHub e conclua os check-ins obrigatórios conforme voa. Dependendo do voo, isso pode incluir:

- Pré-voo.
- Pushback ou preparação para a partida.
- Decolagem.
- Pontos de controle em rota.
- Pouso.
- Estacionado ou concluído.

Check-ins ausentes, tempos irreais ou o pulo do fluxo esperado podem reduzir a confiança e o XP.

### Debrief offline

No fim de um voo offline, o FlyHub pede as informações de debrief de que precisa para pontuar o voo.

Isso pode incluir:

- Tempo de voo real.
- Qualidade do pouso.
- Problemas operacionais.
- Qualquer informação de apoio solicitada pelo fluxo do voo.

<Warning>
O debrief deve corresponder ao que realmente aconteceu. Informar um debrief perfeito em todos os voos não protege automaticamente a nota se o tempo, os pontos de controle ou a plausibilidade da rota não fizerem sentido.
</Warning>

### Multiplicador de XP offline

Os voos offline usam um multiplicador de XP reduzido, por justiça.

O multiplicador é afetado por:

- Sua nota de confiança offline.
- Se os check-ins foram concluídos corretamente.
- Se o tempo de voo é plausível.
- Se o progresso na rota faz sentido.
- Pontualidade.
- Qualidade do debrief.

Voos offline com confiança maior podem render mais XP do que voos offline com confiança baixa, mas o XP offline continua limitado abaixo de um voo online totalmente verificado.

Veja [Modo manual e offline](/pt-BR/manual-mode) para o guia de rastreamento offline passo a passo.

## SimRate e compressão de tempo

O FlyHub pode reduzir o XP quando um voo é concluído bem mais rápido do que o esperado.

Para voos online com dados de plano suficientes, o FlyHub compara:

- Tempo planejado no ar.
- Tempo real no ar.

Se o tempo real no ar for curto demais, o FlyHub trata o voo como comprimido no tempo e reduz o XP. Quanto maior a compressão de tempo, maior a redução.

Esta verificação existe para manter o XP justo entre pilotos que voam a rota normalmente e pilotos que aceleram por ela.

## Bônus de rede

O FlyHub pode conceder um bônus de +10% de XP para voos verificados na VATSIM ou na IVAO.

Para receber o bônus:

- Adicione seu CID da VATSIM ou seu VID da IVAO nas Configurações.
- Voe online nessa rede.
- Certifique-se de que o FlyHub consegue associar sua conta de rede ao voo.
- Permaneça conectado por pelo menos 80% do voo.

Se o ID de rede estiver ausente, estiver errado ou não estiver online por tempo suficiente do voo, o bônus pode não ser aplicado.

## Ranks

O XP aumenta o seu rank de piloto no Voo Livre.

| Rank | XP necessário |
| :--- | :--- |
| Cadete | 0 |
| Primeiro oficial júnior | 2,500 |
| Primeiro oficial | 7,500 |
| Primeiro oficial sênior | 17,500 |
| Comandante júnior | 35,000 |
| Comandante | 65,000 |
| Comandante sênior | 115,000 |
| Comandante instrutor | 190,000 |
| Piloto-chefe | 300,000 |
| Comandante de frota | 475,000 |
| Lenda | 750,000+ |

Os ranks aparecem no seu perfil e também podem afetar distintivos, a exibição do perfil e o status na comunidade.

## Erros comuns de pontuação

Estes são os motivos mais comuns para um voo ser pontuado abaixo do esperado:

- Pousar suavemente, mas longe demais na pista.
- Flutuar para perseguir um toque suave.
- Tocar fora do eixo.
- Sair da pista durante a corrida de pouso.
- Esquecer o rotativo, a estroboscópica ou as luzes de navegação.
- Deixar o trem de pouso estendido por tempo demais após a decolagem.
- Partir com peso acima dos limites do OFP.
- Decolar com menos combustível do que o OFP exigia.
- Pousar abaixo da reserva de combustível exigida pelo OFP.
- Taxiar rápido demais no táxi de saída ou de chegada.
- Partir antes ou depois do horário no Modo Carreira.
- Fazer uma aproximação instável abaixo de 1,000 pés AGL.
- Quicar no pouso.
- Ajustar o altímetro errado.
- Usar SimRate ou concluir a rota de forma irrealisticamente rápida.
- Esquecer os check-ins offline.
- Informar dados de debrief offline que não correspondem à rota ou ao tempo.

<Tip>
A melhor forma de melhorar a sua nota é voar o procedimento completo com limpeza: planeje o voo, use o modo de rastreamento correto, voe de forma estável, gerencie os sistemas da aeronave, pouse na zona de toque, permaneça na pista e revise o relatório do voo depois.
</Tip>

## Relacionados

<CardGroup cols={2}>
  <Card title="Perfil e diário de bordo" icon="book-open" href="/pt-BR/profile-logbook">
    Abra um registro de voo e revise o relatório.
  </Card>
  <Card title="Modo manual e offline" icon="clipboard-check" href="/pt-BR/manual-mode">
    Rastreamento offline e check-ins passo a passo.
  </Card>
  <Card title="Ranking" icon="trophy" href="/pt-BR/leaderboard">
    Veja como o seu XP e as suas notas se classificam.
  </Card>
  <Card title="Gerar um OFP do SimBrief" icon="file-text" href="/pt-BR/simbrief-ofp-generation">
    Gere o OFP usado nas verificações de peso e combustível.
  </Card>
</CardGroup>
