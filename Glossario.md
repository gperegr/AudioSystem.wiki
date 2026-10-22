# Glossário

| Termo | Significado para usar o simulador |
| --- | --- |
| Assinatura sonora | Perfil tonal do modelo; curva e indicadores por faixa compartilham a referência de 0 dB. |
| Comportamento sonoro | Resumo relativo de graves, agudos, saturação e harmônicos do modelo de amplificação. |
| dBFS | Nível digital relativo à escala completa; não é uma leitura de pressão sonora da sala. |
| Espectro | Distribuição por frequência do sinal observado em um ponto da cadeia. |
| Mute | Silencia a escuta de uma saída sem desconectar sua carga elétrica. |
| Neutro | Referência de 0 dB; nos indicadores de assinatura, média entre −1 e +1 dB. |
| Oscilação da fita | Variação simulada da estabilidade temporal da reprodução; diferente do ruído de fita. |
| Solo | Restringe a escuta às saídas marcadas, respeitando os demais controles. |
| A/B | Identificação de caminhos ou saídas alternativas em seletores. |
| Ativa | Caixa com amplificação própria; recebe o sinal apropriado à sua entrada de linha. |
| Balanço | Ajuste da relação entre os canais esquerdo e direito. |
| Clipping | Distorção associada ao limite de uma etapa. |
| Coaxial | Arranjo em que transdutores compartilham um eixo; não descreve um tipo de entrada elétrica da caixa. |
| Crossover | Divide o sinal em faixas de frequência. |
| dB | Unidade de relação de nível. Um aumento em dB não é uma quantidade fixa de watts. |
| EQ | Equalizador; ajusta regiões de frequência. |
| Estéreo | Dois canais, L e R, que podem carregar informações diferentes. |
| Ganho | Relação de nível entre entrada e saída de uma etapa. |
| Headroom | Margem disponível antes de uma etapa atingir seu limite. |
| Hz / kHz | Frequência: ciclos por segundo; 1 kHz corresponde a 1.000 Hz. |
| Impedância | Carga elétrica apresentada à saída, indicada em ohms. |
| Integrado | Aparelho que combina controle e amplificação para caixas. |
| L / R | Left e Right: canais esquerdo e direito. |
| LFE / SUB | Identificação de função de graves; confira o nível e a entrada de destino. |
| Linha / LINE | Nível usado entre fontes, prés, processadores e entradas de caixas ativas. |
| Mono | Um canal de áudio. |
| Passiva | Caixa que precisa receber sinal amplificado. |
| PHONES | Saída destinada a fones. |
| Phono | Sinal de toca-discos que exige ganho e preparação tonal adequados antes da linha. |
| Potência | Etapa que entrega energia a caixas passivas; também é a grandeza indicada em W. |
| Pré-amplificador | Controla ou prepara o sinal antes da etapa seguinte. |
| RCA, P2 e P10 | Formatos de conectores; não definem sozinhos o tipo de sinal. |
| Receiver | Amplificação e seleção de fontes com recursos de rádio. |
| RIAA | Preparação tonal associada à reprodução de discos de vinil. |
| RMS | Forma de expressar um valor eficaz de um sinal variável, útil em leituras de tensão e potência. |
| Saturação | Região em que uma etapa já não reproduz aumentos de nível de forma proporcional. |
| Tweeter | Transdutor destinado principalmente às frequências altas. |
| Varredura | Sinal cuja frequência percorre uma faixa ao longo do tempo. |
| Woofer | Transdutor destinado principalmente às frequências baixas. |

## Da fonte à escuta

![Diagrama de Glossario](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/glossario-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F["Fonte: origina o sinal"] --> P["Pré ou processamento: controla linha"]
    P --> A["Amplificação: atende a carga"]
    A --> E["Escuta: caixas ou fones"]
```

</details>

Um integrado reúne etapas; caixas ativas já têm amplificação própria. Para escolher portas e sinais, veja [Sinais e conexões](Sinais-e-conexoes).

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
