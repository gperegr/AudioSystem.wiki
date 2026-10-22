# Equalizadores, mixers e crossovers

Estes equipamentos modificam ou organizam o sinal entre a fonte e a escuta. As conexões de linha entram antes da amplificação de potência.

## Equalizadores

![Equalizador Vintage com sete faders e rótulos de frequência](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/equalizador-vintage.png)

Os dois equalizadores têm sete bandas: **63, 160 e 400 Hz; 1, 2,5, 6,3 e 16 kHz**. Cada fader reforça ou reduz a região indicada. No centro, o ajuste da banda é neutro; isso não garante neutralidade de toda a cadeia.

| Região | O que observar ao experimentar |
| --- | --- |
| 63 Hz | Peso dos graves, conforme a capacidade das caixas ou fones. |
| 160 Hz | Corpo e calor; excesso pode deixar o som carregado. |
| 400 Hz | Médios baixos e sensação de espessura. |
| 1 kHz | Região central de vozes e instrumentos. |
| 2,5 kHz | Presença e definição. |
| 6,3 kHz | Brilho, ataque e possível aspereza. |
| 16 kHz | Agudos mais altos; a percepção depende do conteúdo, escuta e reprodução. |

Comece com todos os faders no centro e altere uma banda por vez. Reforçar várias bandas aumenta o nível e pode causar saturação; reduzir o controle **LEVEL** pode ajudar a preservar a margem.

## Mixers

![Mixer com três canais de entrada e saída estéreo](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/mixer.png)

Os mixers reúnem três entradas estéreo de linha. Conecte uma fonte por canal, ajuste cada fader e leve a saída LINE OUT à próxima etapa.

A soma de fontes pode ultrapassar o nível confortável da etapa seguinte mesmo quando cada fonte isolada parece adequada. Comece com os canais baixos e acrescente-os gradualmente.

## Crossovers

Um crossover divide o sinal em regiões de frequência. Cada saída deve seguir para a amplificação ou caixa ativa correspondente. Ele não substitui um amplificador para caixas passivas.

Confira os nomes das saídas e os ajustes no painel lateral. Frequência de corte é uma transição, não uma separação perfeitamente abrupta entre graves e agudos.

Para um exemplo com equalizador, veja [Exemplos de montagem](Exemplos-de-montagem).

## Onde inserir o processamento

![Diagrama de Processadores de audio](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/processadores-de-audio-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    A["Fonte 1"] -->|"Linha · canal 1"| M["Mixer"]
    B["Fonte 2"] -->|"Linha · canal 2"| M
    M -->|"Linha L/R"| EQ["Equalizador"]
    EQ -->|"Linha L/R"| I["Integrado"]
    I -->|"Amplificado"| C["Caixas passivas"]
```

</details>

Não coloque uma saída SPEAKERS na entrada do EQ ou mixer: esses equipamentos trabalham em linha. O ganho de um fader de EQ não é o ganho da potência. Ao somar fontes ou reforçar frequências, confira os níveis antes da etapa seguinte.

Nos crossovers, as saídas **GRAVES**, **MÉDIOS** e **AGUDOS** são caminhos de linha separados. A divisão indicada no painel é abaixo de 250 Hz, entre 250 Hz e 2,5 kHz e acima de 2,5 kHz. Cada caminho exige amplificação ou caixa ativa compatível; as transições de filtro não são cortes abruptos. Não confunda esse processador com o crossover passivo interno de uma caixa de três vias.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
