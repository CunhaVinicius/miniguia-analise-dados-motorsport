# Miniguia de Análise de Dados no Motorsport

## Sobre o projeto

Este projeto foi desenvolvido para um Desafio de Projeto da DIO utilizando o NotebookLM como ferramenta de estudo.

Escolhi estudar **Análise de Dados aplicada ao Motorsport**, pois tenho interesse em entender como os dados podem ser utilizados para analisar o carro, o piloto e ajudar nas decisões durante uma sessão de pista.

A ideia foi reunir algumas fontes, estudar os conceitos e utilizar o NotebookLM para tirar dúvidas e organizar o conhecimento.

---

## Objetivos

* Entender os conceitos básicos de análise de dados no Motorsport;
* Entender o que é DAQ e telemetria;
* Aprender a diferença entre sensor, sinal e canal;
* Entender como os canais são utilizados para analisar uma volta;
* Estudar o conceito de Delta-T;
* Entender como os dados podem ajudar na análise do piloto;
* Utilizar IA como ferramenta de estudo.

---

## Fontes utilizadas

### Sites e artigos

* [Race Engineer Brasil](https://raceengineer.com.br/)
* [OptimumG](https://optimumg.com/)
* [Dewesoft - Motorsport Testing & Data Acquisition](https://dewesoft.com/blog/motorsport-testing-data-acquisition)
* [Your Data Driven - Race Engineering Advice](https://www.yourdatadriven.com/race-engineering-advice/)

### Vídeos

* [High Performance Academy - HPA 101](https://www.youtube.com/@hpa101)
* [Full Time Sports](https://www.youtube.com/@fulltimesports1)

Também foram utilizados vídeos do Bootcamp de Análise de Dados disponíveis no canal Full Time Sports.

---

# O que aprendi

## DAQ

DAQ significa **Data Acquisition**, ou aquisição de dados.

É o sistema responsável por receber os sinais dos sensores, fazer a aquisição e registrar os dados que serão utilizados posteriormente pelos engenheiros.

Por exemplo, sensores podem fornecer informações sobre:

* Temperatura;
* Pressão;
* Velocidade;
* RPM;
* Aceleração;
* Posição do acelerador.

---

## Telemetria

A telemetria está relacionada à transmissão dos dados do carro para os engenheiros enquanto o carro está na pista.

A diferença que consegui entender foi:

**DAQ → coleta e registra os dados**

**Telemetria → transmite os dados**

Quando existe telemetria, os engenheiros conseguem acompanhar algumas informações durante a sessão. Sem ela, os dados ainda podem ser registrados no carro e analisados depois.

---

## Sensores, sinais e canais

Uma das partes que mais tive dúvida foi entender o que exatamente é um canal de telemetria.

O fluxo que consegui entender foi:

```text
Grandeza física
      ↓
    Sensor
      ↓
     Sinal
      ↓
     DAQ
      ↓
    Canal
      ↓
Software de análise
```

O sensor mede uma grandeza física, como pressão ou temperatura.

O sinal gerado pelo sensor é adquirido pelo sistema DAQ e depois aparece como um canal que pode ser analisado no software.

Existem também canais calculados, que são criados utilizando outros canais e fórmulas matemáticas.

---

## Análise do piloto

Os canais podem ser utilizados para entender como o piloto está conduzindo o carro.

Alguns exemplos:

* Pressão de freio → ajuda a identificar o ponto e a intensidade da frenagem;
* Throttle → mostra quando o piloto acelera e como faz a retomada;
* Velocidade → mostra a velocidade durante cada trecho;
* RPM → permite analisar o funcionamento do motor e as trocas de marcha;
* G-Lateral → ajuda a analisar o comportamento do carro em curvas;
* G-Longitudinal → ajuda a analisar aceleração e frenagem.

Comparando esses canais, é possível investigar situações como:

* Frear muito cedo;
* Frear muito tarde;
* Entrar muito rápido em uma curva;
* Demorar para acelerar na saída;
* Perder velocidade no meio da curva.

---

## Delta-T

O **Delta-T** foi um dos conceitos que mais me ajudou a entender como a telemetria pode ser utilizada.

Ele mostra a diferença de tempo entre uma volta analisada e uma volta de referência.

Por exemplo:

```text
Volta de referência: 1:40.000
Volta analisada:     1:40.300

Diferença: +0.300s
```

O mais interessante é que o Delta-T pode mostrar em qual parte da pista essa diferença apareceu.

Porém, ele não mostra sozinho o motivo da perda.

Por isso é necessário comparar o Delta-T com outros canais, como:

* Velocidade;
* Freio;
* Acelerador;
* G-Lateral;
* G-Longitudinal.

Dessa forma, o engenheiro consegue criar uma hipótese sobre o que aconteceu.

---

# Engenharia de Prompts

Durante o estudo, comecei fazendo perguntas mais gerais e depois fui criando perguntas específicas conforme apareciam novas dúvidas.

Alguns dos prompts utilizados foram:

### Mapeamento

> Com base nas fontes fornecidas, faça um mapeamento dos principais conhecimentos sobre análise de dados aplicada ao Motorsport.

### DAQ e Telemetria

> Explique a diferença entre DAQ e telemetria no Motorsport e mostre como os dois sistemas trabalham juntos.

### Sensores e canais

> Explique a relação entre sensor, sinal e canal de dados no Motorsport.

### Análise do piloto

> Como um engenheiro pode utilizar os canais de telemetria para analisar frenagem, entrada de curva e retomada do acelerador?

### Delta-T

> Explique o que é Delta-T e como ele pode ser utilizado para descobrir onde um piloto ganhou ou perdeu tempo.

---

# Cicatrizes do aprendizado

Durante o estudo algumas coisas que eu achava inicialmente estavam erradas ou incompletas.

### DAQ e telemetria

No começo eu entendia o DAQ apenas como o hardware e a telemetria como um software.

Depois entendi que são funções diferentes dentro do sistema:

**DAQ → aquisição e registro**

**Telemetria → transmissão**

### Canais

No começo eu entendia um canal apenas como uma linha aparecendo no software.

Depois entendi que ele representa uma série de dados ao longo do tempo, podendo ser um dado medido diretamente ou um dado calculado.

### Delta-T

Também aprendi que o Delta-T não explica sozinho o problema.

Ele mostra onde existe uma diferença de tempo, mas precisamos olhar outros canais para tentar descobrir a causa.

---

# Glossário

| Termo               | Significado                                                    |
| ------------------- | -------------------------------------------------------------- |
| **DAQ**             | Sistema de aquisição de dados                                  |
| **Telemetria**      | Transmissão de dados do carro para os engenheiros              |
| **Sensor**          | Dispositivo utilizado para medir uma grandeza física           |
| **Canal**           | Série de dados utilizada para análise                          |
| **Canal calculado** | Canal criado através de cálculos utilizando outros dados       |
| **Delta-T**         | Diferença de tempo entre duas voltas                           |
| **Throttle**        | Posição do acelerador                                          |
| **RPM**             | Rotações por minuto do motor                                   |
| **G-Lateral**       | Aceleração lateral                                             |
| **G-Longitudinal**  | Aceleração longitudinal                                        |
| **Friction Circle** | Representação da utilização das forças de aderência do veículo |

---

# Conclusão

O estudo me ajudou a entender melhor como os dados são utilizados no Motorsport.

O principal aprendizado foi perceber que o engenheiro não olha apenas para um número. É necessário comparar vários canais e entender o que aconteceu com o carro e com o piloto.

Também percebi que ferramentas de IA como o NotebookLM podem ajudar bastante no aprendizado, principalmente para organizar fontes, fazer perguntas e encontrar novas dúvidas.

Este projeto representa o início dos meus estudos em **Análise de Dados aplicada ao Motorsport**.

## Próximos passos

Pretendo continuar estudando:

* Telemetria;
* Análise de voltas;
* Python aplicado aos dados de Motorsport;
* Visualização de dados;
* Dinâmica veicular;
* Análise de pneus;
* Estratégia de corrida.


