# Wiki do Audio System Simulator

Monte sistemas virtuais, compare equipamentos e acompanhe o caminho do áudio da fonte até caixas ou fones. Os guias abaixo usam a interface atual e capturas do próprio programa.

![Interface atual com catálogo, sistema estéreo conectado e painel do integrado](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/visao-geral.png)

## Comece por aqui

1. [Primeiros passos](Primeiros-passos): abrir, navegar e ouvir sua primeira montagem.
2. [Sinais e conexões](Sinais-e-conexoes): identificar níveis, canais e conectores.
3. [Exemplos de montagem](Exemplos-de-montagem): percursos completos com diagramas.

![Diagrama de Home](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/home-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    F["Fonte"] -->|"Linha"| I["Integrado ou receiver"]
    I -->|"Amplificado L/R"| C["Caixas passivas"]
    F -->|"Linha"| H["Amplificador de fones"]
    H -->|"PHONES"| O["Fones"]
```

</details>

## Equipamentos

| Guia | Conteúdo |
| --- | --- |
| [Fontes de áudio](Fontes-de-audio) | Toca-discos, CD, streamer, tape, FM e Bluetooth virtual |
| [Amplificação](Amplificacao) | Prés, integrados, receivers, potências e amplificadores de fones |
| [Caixas, subwoofers e fones](Caixas-subwoofers-e-fones) | Ativos/passivos, conexões, grades e modelos de fones |
| [Processadores de áudio](Processadores-de-audio) | Equalizadores de sete bandas, mixers e crossovers |
| [Seletores e adaptadores](Seletores-e-adaptadores) | A/B, matriz RCA, adaptação de plugues e conversão de níveis |
| [Geradores e medidores](Geradores-e-medidores) | Sinais de teste, espectro, níveis e canais |

## Interface e conceitos

- [Assinatura sonora: indicadores e gráficos](Assinatura-sonora)
- [Potência, impedância e limites](Potencia-e-impedancia)
- [Configurações, móveis e projetos](Configuracoes-e-projetos)
- [Problemas frequentes](Problemas-frequentes)
- [Glossário](Glossario)

O painel direito tem largura fixa, usa o nome do aparelho no topo e recolhe pela seta ao lado de Configurações. Os guias incluem os ícones atuais de ruído/oscilação, o ganho inicial de 5/10 das potências e a referência comum entre indicadores e curvas de assinatura.

O fundo **Cenário** oferece três salas em imagens ilustradas: Estúdio, Sala de audição e Loft industrial. Cada sala inclui seu piso e iluminação para Nascer do dia, Fim de tarde e Noite. Equipamentos e móveis conservam a vista frontal, com profundidade nos controles e sombras. O cenário responde ao deslocamento e ao zoom do canvas com paralaxe. Consulte [Configurações e projetos](Configuracoes-e-projetos).

## Como interpretar a simulação

Os aparelhos têm comportamentos aproximados. Os números não medem equipamentos físicos nem preveem o volume acústico da sala. Comece com o volume do computador baixo e use as especificações dos fabricantes ao montar um sistema real.

As imagens são capturas da interface em **22 de outubro de 2026** e podem mostrar o visual anterior aos cenários. Os diagramas representam caminhos de sinal, não instruções de fiação de equipamentos físicos. Para voltar ao projeto, abra o [README](https://github.com/gperegr/AudioSystem#readme).
