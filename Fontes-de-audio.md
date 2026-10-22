# Fontes de áudio

Uma fonte origina o som. Ela precisa de um caminho adequado até uma caixa ativa, amplificador ou sistema de fones.

![CD Player do simulador, com saídas de áudio](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/cd-player.png)

## Escolha a fonte

| Equipamento | Uso e cuidados |
| --- | --- |
| CD Player | Fonte de linha estéreo para ligar a LINE de um integrado, receiver, pré ou processador. |
| Streamer | Fonte digital com saídas de linha. As opções RCA e AUX mantêm funções de conexão indicadas no aparelho. |
| Toca-discos | Permite comparar LINE com PHONO. A escolha muda a entrada de destino adequada. |
| Tape Deck | Oferece reprodução e ajustes característicos do modelo, como nível e efeitos de fita. |
| Receiver com FM | Selecione FM e ajuste a sintonia. Selecionar uma entrada de linha muda a origem ouvida. |
| Receptor Bluetooth | Recebe o pareamento virtual compatível e encaminha sinal de linha. |

## Música própria

Selecione uma fonte musical e abra **Música própria → CARREGAR ÁUDIO**. Escolha um arquivo do seu dispositivo e inicie a reprodução. Formatos como MP3 e WAV são boas opções; a compatibilidade depende do navegador.

Se houver um arquivo carregado, o painel mostra seu nome. Use **REMOVER ARQUIVO** para retirá-lo. O arquivo precisa estar disponível para ser incluído na exportação do projeto.

## Toca-discos: LINE ou PHONO?

- **LINE:** use uma entrada de linha. O pré de phono interno já prepara o sinal.
- **PHONO:** use uma entrada Phono ou um conversor **PHONO → LINHA** antes de chegar a LINE.

PHONO em LINE tende a produzir áudio fraco e tonalidade inadequada. LINE em PHONO pode sobrecarregar a entrada. Um adaptador de plugue não corrige essa diferença.

## Vista e tampa dos toca-discos

Os modelos de braço articulado são vistos totalmente de frente: o prato e o disco aparecem em perfil, com o braço visível acima deles. O slider **PITCH** fica no painel frontal, junto aos botões; as saídas RCA também ficam na frente.

O **PITCH** ajusta a velocidade de reprodução entre −8% e +8%. Arraste o cursor ou use as setas do teclado com o controle em foco. Um duplo clique retorna a 0%.

Use o botão **Abrir tampa**, no canto superior direito do aparelho, para levantar a tampa de acrílico para trás, a partir das dobradiças na borda traseira. O mesmo botão passa a indicar **Fechar tampa**. A posição da tampa acompanha o projeto salvo.

## Toca-discos Tangencial

![Toca-discos Tangencial em vista totalmente frontal](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/toca-discos-tangencial-frontal.png)

A vista totalmente frontal mostra o prato e o disco em perfil, o carro sobre a guia horizontal e as extremidades dos dois braços paralelos: leitura e detecção. Os comandos e os ajustes finos ficam na face vertical de alumínio escovado, com moldura de madeira. O aro do prato indica a rotação discretamente, sem girar o perfil do disco. Escolha **30 cm · LP**, **17 cm · Single** ou **Sem disco** no painel lateral. INICIAR detecta o diâmetro simulado, escolhe 33⅓ ou 45 rpm e baixa a agulha antes de liberar áudio. Sem disco, o braço retorna sem tocar.

As teclas de velocidade alteram a rotação; os ajustes finos frontais guardam correções independentes de até ±3%. Elevar a agulha pausa a leitura, mantendo o prato girando. Segure as setas para mover o carro; Shift acelera. Baixar retoma a escuta. PARAR ou o fim da faixa eleva e retorna o braço e para o motor. A tampa abre para trás. Disco, velocidade, ajustes e tampa são salvos; a restauração mantém o aparelho em repouso.

## Streamer com amplificação

O **Streamer Integrado** fica em **Amplificadores integrados**. Usa demonstração ou arquivo próprio e pode alimentar caixas passivas diretamente. A tela exibe metadados e capa de MP3/FLAC quando presentes, progresso, tempo e volume. Consulte [Amplificação](Amplificacao) para entradas, saídas e operação.

## Movimento do prato e dos rolos

O prato do toca-discos acelera ao iniciar e desacelera gradualmente ao parar. Esse breve movimento após a parada é visual; não significa que a fonte continua reproduzindo áudio.

No tape deck, os rolos giram durante a reprodução e acompanham o avanço da fita. A preferência de movimento reduzido do sistema ou navegador suspende a rotação decorativa.

## Bluetooth e rádio

O pareamento Bluetooth ocorre entre os equipamentos virtuais compatíveis. Não é o pareamento do computador com um dispositivo físico. A sintonia FM faz parte da experiência simulada; não pressupõe a recepção de emissoras reais pelo computador.

Para sons de teste, consulte [Geradores e medidores](Geradores-e-medidores).

## Ícones de ruído e oscilação

Nos três toca-discos, **Ruído do vinil** oferece quatro botões: sem ruído, baixo, médio e alto. A densidade do desenho aumenta com o nível. O padrão é médio; ele controla a textura de ruído da reprodução.

![Quatro ícones de ruído do vinil com o nível médio selecionado](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/vinil-ruido.png)

No tape deck, **Ruído de fita** usa quatro ícones equivalentes. **Oscilação da fita** oferece três ondas de amplitude crescente: baixa, média e alta. Oscilação altera a estabilidade da reprodução e não é o mesmo controle que o ruído. Os níveis iniciais de ambos são médios. O nível de saída tem ajuste próprio e começa em 80%.

![Tape deck: nível de saída e grupos de ícones de ruído e oscilação](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/tape-controles.png)

O botão ativo fica iluminado. Passe o mouse ou navegue pelo teclado para identificar o nome de cada nível. Os ajustes acompanham o projeto e podem ser restaurados pelo painel.

## Dois caminhos corretos para vinil

![Diagrama de Fontes de audio](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/fontes-de-audio-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart LR
    L["Toca-discos em LINE"] -->|"Linha"| IL["Entrada LINE"]
    P["Toca-discos em PHONO"] -->|"Phono"| IP["Entrada PHONO com RIAA"]
    P -->|"Phono"| C["Conversor PHONO → LINHA"]
    C -->|"Linha"| IL
```

</details>

Ao abrir um projeto, a reprodução volta pausada. No tangencial, disco, tampa e ajustes são preservados, mas o transporte é restaurado em repouso.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
