# Exemplos de montagem

Os diagramas identificam o sinal em cada trecho. Um bloco com L/R representa o par de canais; conecte as portas correspondentes separadamente quando forem RCA. Comece com todos os níveis baixos. Em cada montagem, preserve L/R, selecione a entrada correspondente e ligue os aparelhos antes de iniciar a reprodução.

## 1. Sistema estéreo com integrado

![Diagrama de Exemplos de montagem](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/exemplos-de-montagem-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F["CD Player ou Streamer"] -->|"RCA L/R · linha"| I["Integrado · LINE"]
    I -->|"SPEAKERS L"| L["Caixa passiva L"]
    I -->|"SPEAKERS R"| R["Caixa passiva R"]
```

</details>

![Montagem real: CD Player, integrado e duas caixas passivas](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/visao-geral.png)


É a melhor primeira montagem. O integrado reúne seleção e volume. Cada caixa recebe um canal amplificado; ela não deve ser conectada diretamente ao CD.

## 2. Sistema com caixas ativas

![Diagrama de Exemplos de montagem](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/exemplos-de-montagem-02.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F["Fonte de linha"] --> PRE["Pré-amplificador"]
    PRE -->|"LINE OUT L"| L["Caixa ativa · canal L"]
    PRE -->|"LINE OUT R"| R["Caixa ativa · canal R"]
```

</details>

O pré permite controle centralizado. As caixas têm amplificação própria e precisam estar ligadas. Quando a entrada da caixa é mono, encaminhe um canal para cada unidade.

## 3. Toca-discos e Phono

Escolha um dos caminhos:

- **Toca-discos em LINE → entrada LINE do integrado.**
- **Toca-discos em PHONO → entrada PHONO do integrado.**
- **Toca-discos em PHONO → conversor PHONO → LINHA → entrada LINE.**

Não aplique novamente a preparação Phono a um sinal que já está em LINE. Compare os caminhos mantendo a entrada correta em cada caso.

## 4. Equalização antes da amplificação

![Diagrama de Exemplos de montagem](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/exemplos-de-montagem-03.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F["Fonte"] -->|"Linha"| EQ["Equalizador"]
    EQ -->|"Linha L/R"| I["Integrado"]
    I -->|"Amplificado L/R"| C["Caixas passivas"]
```

</details>

Coloque os faders inicialmente no centro. Reproduza uma música conhecida e altere uma banda por vez. Ajuste LEVEL se os reforços deixarem o sinal excessivo.

## 5. Mixagem de duas fontes

![Diagrama de Exemplos de montagem](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/exemplos-de-montagem-04.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F1["Fonte 1"] -->|"Linha · canal 1"| M["Mixer"]
    F2["Fonte 2"] -->|"Linha · canal 2"| M
    M -->|"LINE OUT L/R"| I["Integrado"]
    I -->|"Amplificado"| C["Caixas"]
```

</details>

Comece com os faders baixos e aumente cada canal aos poucos. A soma pode saturar a próxima etapa mesmo sem problemas quando cada fonte é ouvida isoladamente.

## 6. Fones com amplificação própria

![Diagrama de Exemplos de montagem](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/exemplos-de-montagem-05.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F["Fonte de linha"] --> A["Amplificador de fones"]
    A -->|"PHONES · estéreo"| H["Fones com entrada compatível"]
```

</details>

Ajuste o volume antes de ouvir. Use o adaptador adequado caso o formato do plugue seja diferente; ele não substitui o amplificador de fones.

## 7. Adicionar subwoofer ativo

![Diagrama de Exemplos de montagem](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/exemplos-de-montagem-06.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F["Fonte de linha"] --> I["Integrado com SUB OUT"]
    I -->|"SPEAKERS L/R"| C["Caixas passivas principais"]
    I -->|"SUB OUT · linha mono"| S["Subwoofer ativo"]
```

</details>

Mantenha a cadeia das caixas principais e acrescente o sub. Ajuste volume e corte gradualmente. Sem saída SUB apropriada, reveja os recursos do pré ou crossover escolhido; não use SPEAKERS como se fosse LINE.

## 8. Comparar caminhos com um seletor

Encaminhe uma fonte para um seletor RCA e conecte as saídas a duas cadeias de linha. Alterne A/B e mantenha níveis semelhantes para que a comparação não seja dominada pela diferença de volume.

Para comparar caixas passivas, use o seletor de caixas no trecho amplificado. Observe a carga e os avisos do amplificador.

## Como investigar uma montagem

1. Confirme o som na cadeia mais simples.
2. Adicione apenas um equipamento.
3. Confira as duas pontas de cada cabo e a entrada selecionada.
4. Observe os indicadores antes de aumentar o volume.
5. Exporte uma cópia quando encontrar uma configuração que queira preservar.

## Conferência antes de comparar

- Ganho inicial das potências: **5/10**, sem equivalência direta com watts.
- Compare a mesma passagem e mantenha volumes próximos.
- Use SOLO/MUTE para ouvir uma saída de cada vez; eles não removem a carga do amplificador.
- Consulte [Assinatura sonora](Assinatura-sonora) para interpretar curvas e indicadores sem confundi-los com o espectro da música.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
