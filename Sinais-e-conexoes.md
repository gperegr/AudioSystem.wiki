# Sinais e conexões

## A regra principal

**Identifique o tipo de sinal, depois escolha a entrada e o conector.** O encaixe físico do plugue não garante compatibilidade elétrica.

| Sinal | Origem típica | Destino apropriado |
| --- | --- | --- |
| Linha | CD, streamer, pré, EQ ou saída LINE. | LINE, processadores e caixas ativas. |
| Phono | Toca-discos em modo PHONO. | Entrada PHONO ou conversor PHONO → LINHA. |
| Fones | Saída PHONES. | Fones compatíveis; outras ligações exigem atenção ao nível. |
| Amplificado | Saída SPEAKERS de uma potência ou integrado. | Caixa passiva, sub passivo ou seletor de caixas apropriado. |

## Preserve L e R

RCA esquerdo e direito são conexões separadas. Leve L à entrada L e R à entrada R. Trocar esses canais muda a imagem estéreo.

Conectores P2/P10 estéreo podem reunir os dois canais. Existem entradas mono: a P10 da Caixa Ativa Precisão é um exemplo. Observe a identificação do equipamento, não apenas o formato.

## Fluxo de uma montagem

![Diagrama de Sinais e conexoes](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/sinais-e-conexoes-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F[Fonte de áudio] --> P[Controle ou processamento de linha]
    P --> A[Amplificação]
    A --> C[Caixas passivas]
    P --> AT[Caixas ativas]
```

</details>

A etapa de controle ou processamento pode estar reunida com a amplificação em um integrado ou receiver. Nem toda montagem precisa de aparelhos separados para cada bloco.

## Ligações que merecem atenção

- **PHONO em LINE:** sinal fraco e resposta tonal incorreta sem a preparação adequada.
- **LINE em PHONO:** risco de sobrecarga e distorção pela sensibilidade da entrada.
- **LINE direto em fones:** pode faltar capacidade para a carga, mesmo com um adaptador.
- **SPEAKERS em entrada sensível:** ligação incompatível, com risco simulado de dano.
- **Saída em saída, entrada em entrada ou realimentação:** caminho incorreto; o programa bloqueia conexões incompatíveis.

Ao aparecer um aviso, leia a explicação antes de confirmar. A simulação explícita de dano pode inutilizar o equipamento virtual; para recuperá-lo, substitua-o por outro do catálogo.

No mundo físico, faça as conexões conforme o manual dos aparelhos. Os avisos do simulador não substituem instruções de instalação.

## Refazer e identificar cabos

Arraste a partir de uma porta ocupada para refazer a ligação. Com a ajuda habilitada, os realces indicam portas livres e compatíveis. Selecionar um cabo abre seu painel de organização; o resumo informa o sinal transportado e o esperado no destino.

![Painel Organizar cabo, incluindo o resumo de compatibilidade](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/organizar-cabo.png)

A porta de entrada e a de saída já ocupadas não devem ser usadas como um distribuidor improvisado. Para encaminhar uma fonte a destinos alternativos, use os seletores ou matrizes apropriados.

Fones → LINE pode ser aceito com aviso e ajuste de volume. LINE → fones pode ter nível reduzido pela carga; adaptar o plugue não cria a capacidade de corrente de uma saída PHONES. [Potência e impedância](Potencia-e-impedancia) explica a interação com a carga.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
