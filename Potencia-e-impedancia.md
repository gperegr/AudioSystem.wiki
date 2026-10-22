# Potência, impedância e limites

## O que significam os números?

- **Tensão (V):** ajuda a expressar o nível elétrico do sinal.
- **Potência (W):** representa energia entregue à carga ao longo do tempo.
- **Impedância (Ω):** descreve a carga apresentada ao amplificador. O simulador usa valores nominais simplificados.
- **Ganho:** altera o nível entre a entrada e a saída de uma etapa.

A potência nominal de um amplificador não é o que ele entrega o tempo todo. O sinal reproduzido, o ajuste de nível e a carga influenciam a potência efetiva.

## Impedância menor exige mais corrente

Uma carga menor costuma exigir mais corrente para a mesma tensão. Se a carga ficar abaixo do mínimo aceito pelo amplificador, o programa pode avisar e representar a atuação da proteção, silenciando o canal.

Duas caixas de **8 Ω em paralelo no mesmo canal** resultam em uma carga nominal de **4 Ω** na aproximação resistiva. Isso é diferente de uma caixa de 8 Ω no canal L e outra no R: os canais são avaliados separadamente.

Essa comparação explica a carga; não é uma recomendação para unir saídas ou improvisar fiação.

## Potência maior não significa dano automático

Um amplificador com mais potência nominal pode ter reserva. O esforço real depende do nível entregue à caixa. Da mesma forma, aumentar ganho e volume indiscriminadamente pode causar saturação e distorção.

A recomendação de amplificação de uma caixa não deve ser interpretada como uma previsão exata do instante em que ela falhará. A simulação não calcula aquecimento de bobinas nem desgaste térmico acumulado.

## Distorção, proteção e dano são coisas diferentes

| Situação | Como interpretar |
| --- | --- |
| Distorção ou clipping | A etapa chegou a um limite; reduza o nível e reveja os ajustes. |
| Proteção por carga | O amplificador pode silenciar um canal diante de uma carga inadequada. |
| Dano simulado | Representa uma ligação deliberadamente incompatível confirmada no aviso; pode exigir substituir o aparelho virtual. |

Uma saída sem caixa conectada não tem uma carga de caixa fictícia. Modelos como o valvulado podem apresentar alertas próprios de operação sem carga adequada.

## Limites da representação

Caixas reais têm impedância que varia com a frequência. Sensibilidade, sala, posição, distância, resposta direcional e muitos outros fatores influenciam a escuta real. Os valores em W e Ω do programa não permitem prever sozinhos o volume acústico no seu ambiente.

Para comparar dentro do simulador, mantenha a fonte e o nível semelhantes e altere um elemento por vez.

## Os controles não são uma leitura em watts

O ganho padrão das potências é **5/10**, mas essa posição não equivale a 50% dos watts nominais. A potência depende do sinal, dos níveis na cadeia e da carga. O painel mostra características fixas do modelo e o estado de carga por canal.

![Diagrama de Potencia e impedancia](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/potencia-e-impedancia-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart TD
    E["Sinal de entrada"] --> G["Volume e ganho"]
    G --> S["Tensão de saída dentro dos limites do modelo"]
    C["Carga nominal por canal"] --> P["Potência estimada: tensão RMS² / carga"]
    S --> P
    C --> V{"Carga abaixo do mínimo?"}
    V -->|"Sim"| R["Proteção pode silenciar o canal"]
    V -->|"Não"| N["Operação conforme os limites simulados"]
```

</details>

**SOLO** e **MUTE** alteram o que é ouvido, mas não desconectam a carga. Não conclua que uma caixa deixou de exigir corrente apenas porque foi silenciada. Saída sem carga corresponde a circuito aberto, com potência entregue zero; não é uma caixa fictícia de 8 Ω.

Nos fones, tensão máxima, corrente disponível e resistência de saída interagem com a impedância nominal. Um adaptador de plugue não modifica esses limites.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
