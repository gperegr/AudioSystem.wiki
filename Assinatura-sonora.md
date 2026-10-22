# Assinatura sonora: indicadores e gráficos

Em caixas e fones com este painel, a curva mostra o perfil tonal aplicado pelo modelo da simulação. Os indicadores de graves, médios e agudos resumem **a mesma curva**, com a mesma referência de 0 dB.

## Como ler

- O eixo horizontal vai de **20 Hz a 20 kHz**, em escala logarítmica.
- O eixo vertical mostra ganho relativo em **dB**; confira seus limites, que podem variar por modelo.
- Acima de **0 dB** há reforço; abaixo há atenuação; a linha de zero é neutra.
- **L = R** significa que o mesmo perfil é aplicado aos dois canais. Não significa que a música dos dois canais seja idêntica.
- O gráfico é o perfil do modelo, não um espectro da música em reprodução e nem a resposta medida de um produto físico.

## O que cada bolinha resume

| Indicador | Faixa usada na média |
| --- | --- |
| Graves | 60–200 Hz |
| Médios | 300–2.500 Hz |
| Agudos | 5.000–12.000 Hz |

A média é calculada em dB nos pontos da curva distribuídos em frequência logarítmica dentro da faixa. Não é a altura do maior pico. Uma queda abaixo de 60 Hz, por exemplo, pode aparecer claramente no gráfico sem deslocar o indicador de graves na mesma proporção.

| Posição, da esquerda para a direita | Média da faixa |
| --- | --- |
| Recuo forte | Menor ou igual a −4 dB |
| Recuo leve | Acima de −4 e abaixo de −1 dB |
| Neutro | De −1 a +1 dB, inclusive |
| Realce leve | Acima de +1 e abaixo de +4 dB |
| Realce forte | Maior ou igual a +4 dB |

![Diagrama de Assinatura sonora](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/assinatura-sonora-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart TD
    F["Filtros tonais do modelo"] --> C["Resposta em frequência · referência 0 dB"]
    C --> G["Curva do gráfico"]
    C --> M["Média em dB de cada faixa"]
    M --> I["Uma bolinha ativa: recuo, neutro ou realce"]
```

</details>

A redução global de volume para reservar headroom fica fora dessa resposta e não deve ser compensada outra vez nos indicadores. Volume, mute e equalizadores externos da cadeia também não aparecem nesta curva.

## Exemplos da interface

### Perfil neutro

![Kuba Disco 2: curva plana em 0 dB e as três bolinhas centrais neutras](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/assinatura-neutra.png)

O Kuba Disco 2 não acrescenta coloração tonal: a curva é plana e os três indicadores ficam no centro.

### Presença nos médios

![Aberto · Cúpula: médios e agudos com realce leve na média](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/assinatura-medios.png)

O Aberto · Cúpula apresenta picos localizados. As bolinhas consideram a faixa inteira; por isso, a altura de um pico não determina sozinha o estado do indicador.

### Realce forte dos agudos

![Bookshelf · Tweeter Superior: indicador de agudos à direita, acompanhando o reforço da curva](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/assinatura-agudos.png)

Na Bookshelf · Tweeter Superior, o reforço se estende pela faixa de agudos e a média ultrapassa +4 dB. A queda dos graves mais profundos aparece na curva sem tornar forte o recuo médio em 60–200 Hz.

## Comparar com outros painéis

| Painel | O que representa |
| --- | --- |
| Assinatura sonora | Perfil tonal fixo de caixa ou fone; cinco posições por faixa |
| Comportamento sonoro | Resumo do modelo de amplificação; sete posições para graves/agudos, saturação e harmônicos |
| Espectro | Energia do sinal em reprodução por frequência no ponto observado |
| Medidores L/R | Nível instantâneo/eficaz conforme o instrumento, com resposta visual própria |

Compare com a mesma fonte e volumes semelhantes. Valores próximos ao limite entre dois estados podem variar ligeiramente com a taxa de amostragem dos filtros.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
