# Geradores e medidores

## Geradores de sinais

![Gerador de Sinais Vintage com visor, tipo de sinal e frequência](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/gerador-vintage.png)

Os geradores permitem experimentar sem depender de uma música. Conecte suas saídas de linha a um equipamento adequado, mantenha o nível baixo e inicie a reprodução.

- **Senoide:** concentra o teste em uma frequência. Altere a frequência para explorar a resposta da cadeia.
- **Varredura:** percorre uma faixa de frequências ao longo do tempo. É útil para observar mudanças nos medidores e no espectro.
- **Ruído rosa:** distribui energia de uma forma útil para observar o equilíbrio em diferentes regiões.

Selecione o canal L, R ou ambos para conferir o caminho estéreo. Ajuste o nível no gerador e o volume na etapa de escuta; um sinal de teste pode ser desconfortável em volume alto.

Sons muito graves ou agudos podem não ser percebidos. Isso depende da audição e dos equipamentos reais usados para ouvir o computador, além da simulação.

## Medidores de bancada e visores dos aparelhos

Os medidores incorporados aos aparelhos ajudam a acompanhar nível, canais e espectro. Observe a mudança ao ajustar um equalizador ou trocar a fonte. Compare a mesma passagem musical ou o mesmo sinal de teste.

**CLIP**, sobrecarga ou nível elevado indicam que vale reduzir o sinal da etapa anterior. A posição de um ponteiro e o brilho de um visor não devem ser tratados como volume acústico real.

Os ponteiros têm inércia: sobem suavemente com o sinal e retornam mais devagar quando o nível cai. Por isso, uma agulha pode levar um breve intervalo para repousar após pausar a fonte. Com movimento reduzido ativado no sistema ou navegador, a indicação acompanha o nível sem essa transição visual.

## Espectro e correlação

O espectro mostra a distribuição do conteúdo por frequência. Uma região com pouca energia pode estar ausente na fonte; não significa necessariamente falha na caixa.

A correlação ajuda a observar a relação entre L e R. Valores próximos de +1 indicam sinais mais semelhantes; valores negativos podem indicar oposição entre canais. Ela não substitui uma avaliação completa da montagem e da escuta.

Os medidores de linha observam o sinal nesse ponto. O visor de potência observa a etapa amplificada correspondente. Leituras em pontos diferentes não são diretamente equivalentes.

## Um teste que pode ser repetido

![Diagrama de Geradores e medidores](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/geradores-e-medidores-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    G["Gerador: senoide ou varredura"] -->|"Linha L/R"| EQ["EQ ou processamento em teste"]
    EQ -->|"Linha L/R"| M["Medidor de bancada"]
    M -->|"Linha L/R"| A["Amplificação e escuta"]
```

</details>

1. Comece com nível baixo; a configuração inicial do gerador é **2/10**.
2. Em **Senoide**, selecione uma frequência e teste **Somente L**, depois **Somente R**.
3. Em **Varredura**, escolha 10, 20, 30 ou 60 segundos: o percurso é logarítmico de 20 Hz a 20 kHz e se repete.
4. Observe os níveis antes e depois do processamento, mantendo os ajustes de escuta iguais.

O medidor de bancada oferece passagem de linha para continuar a cadeia; confira IN/OUT L/R. A prévia de onda do gerador é ilustrativa. O espectro do medidor observa o sinal; a [Assinatura sonora](Assinatura-sonora) observa o perfil tonal do modelo, mesmo sem música.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
