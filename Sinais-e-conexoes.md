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

```mermaid
flowchart LR
    F[Fonte de áudio] --> P[Controle ou processamento de linha]
    P --> A[Amplificação]
    A --> C[Caixas passivas]
    P --> AT[Caixas ativas]
```

A etapa de controle ou processamento pode estar reunida com a amplificação em um integrado ou receiver. Nem toda montagem precisa de aparelhos separados para cada bloco.

## Ligações que merecem atenção

- **PHONO em LINE:** sinal fraco e resposta tonal incorreta sem a preparação adequada.
- **LINE em PHONO:** risco de sobrecarga e distorção pela sensibilidade da entrada.
- **LINE direto em fones:** pode faltar capacidade para a carga, mesmo com um adaptador.
- **SPEAKERS em entrada sensível:** ligação incompatível, com risco simulado de dano.
- **Saída em saída, entrada em entrada ou realimentação:** caminho incorreto; o programa bloqueia conexões incompatíveis.

Ao aparecer um aviso, leia a explicação antes de confirmar. A simulação explícita de dano pode inutilizar o equipamento virtual; para recuperá-lo, substitua-o por outro do catálogo.

No mundo físico, faça as conexões conforme o manual dos aparelhos. Os avisos do simulador não substituem instruções de instalação.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
