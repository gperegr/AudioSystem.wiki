# Seletores e adaptadores

## Seletores RCA e de caixas

Um seletor muda o caminho do áudio. O **seletor RCA** trabalha com os sinais recebidos em suas conexões de interligação. O **seletor de caixas** encaminha uma saída amplificada para o par A ou B de caixas.

Os botões iluminados indicam a seleção: verde nos modelos modernos e âmbar nos vintage. Escolher outra saída muda o caminho; o seletor não cria potência nem corrige um nível inadequado.

## Matrizes RCA

![Matriz RCA com seleção de entradas e saídas](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/seletor-rca.png)

A matriz permite escolher uma das três entradas e ativar as saídas desejadas entre quatro destinos. Há seleção de entrada e habilitação de saídas: acompanhe as luzes de ambos os grupos.

Uma aplicação é comparar a mesma fonte em diferentes cadeias. Se várias escutas estiverem ativas, o resultado ouvido pode incluir mais de um destino. Isole a cadeia que deseja avaliar.

## Adaptar plugues não é converter níveis

| Recurso | O que faz | O que não faz |
| --- | --- | --- |
| RCA ↔ P2 ou P10 estéreo | Adapta a apresentação dos canais L/R. | Não acrescenta amplificação nem correção Phono. |
| P2 ↔ P10 | Adapta o formato do conector. | Não aumenta a capacidade da saída para alimentar fones. |
| PHONO → LINHA | Aplica preparação de phono e entrega linha. | Não serve como amplificador de caixas. |
| AMPLIFICADO → LINHA | Atenua potência para um sinal de linha adequado à simulação. | Não é um adaptador direto para fones. |

Um cabo que encaixa pode transportar o sinal errado para a entrada. Confira a origem antes e depois dos adaptadores; eles não escondem o risco de uma ligação incompatível.

Leia também [Sinais e conexões](Sinais-e-conexoes).

## Escolher a peça pelo trecho da cadeia

![Diagrama de Seletores e adaptadores](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/seletores-e-adaptadores-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F["Fonte de linha"] --> S["Seletor RCA A/B"]
    S -->|"A · linha"| A["Cadeia de amplificação A"]
    S -->|"B · linha"| B["Cadeia de amplificação B"]
    P["Saída SPEAKERS"] --> SC["Seletor de caixas"]
    SC -->|"A · amplificado"| CA["Par de caixas A"]
    SC -->|"B · amplificado"| CB["Par de caixas B"]
```

</details>

O seletor não converte o nível recebido: use o RCA no trecho de interligação e o seletor de caixas no trecho amplificado. Na matriz, habilitar várias saídas pode tornar várias escutas audíveis; use SOLO/MUTE para isolar a comparação.

Para organizar uma cadeia maior, nomeie e colore os cabos em [Configurações e projetos](Configuracoes-e-projetos). Ocultar um cabo não desliga a ligação.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
