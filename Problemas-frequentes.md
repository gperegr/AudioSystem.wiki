# Problemas frequentes

## Não há som

1. Clique ou toque na aplicação e inicie a reprodução. O navegador pode bloquear áudio até a primeira interação.
2. Confira a saída de áudio e o volume de mídia do dispositivo, além de verificar se a aba está silenciada.
3. Veja se fonte, amplificador e caixas ativas estão ligados.
4. Confira volume, ganho, mute e entrada selecionada.
5. Siga o percurso da fonte à escuta. Procure conexões ausentes, sinais inadequados e avisos de proteção.

## Safari no iPhone ou iPad

Toque em **Reproduzir** na fonte para ativar o áudio. O desbloqueio responde ao fim do toque, clique e teclado e funciona mesmo com os sons de interação desligados. A aplicação solicita uma sessão de reprodução de mídia no Safari compatível; versões antigas usam um áudio silencioso local para selecionar a mesma rota de mídia, sem alterar o circuito de som da montagem.

Ao voltar de outra aba ou desbloquear a tela, a aplicação tenta retomar a sessão se ela já tinha sido ativada. Se o sistema mantiver o áudio bloqueado, toque novamente em Reproduzir. Confira o volume de mídia e se a saída selecionada está nos alto-falantes, fones ou em outro dispositivo Bluetooth/AirPlay. As fontes de um projeto restaurado começam pausadas.

## Só um lado toca

Confira os cabos L e R, o balanço e os ganhos por canal. Uma caixa com entrada mono deve receber o canal destinado a ela. Use um sinal de teste em L e depois R para investigar separadamente.

## O toca-discos está muito baixo ou com som estranho

Confira se a saída está em LINE ou PHONO e se o destino corresponde. PHONO exige a preparação adequada; LINE não deve passar novamente por uma entrada Phono.

## O som distorce ou fica carregado

Reduza o nível na fonte ou etapa anterior. Confira ganho, volume, reforços do EQ e soma dos canais do mixer. Verifique alertas de carga e distorção antes de compensar aumentando outro controle.

## Há um cabo compatível com o plugue, mas a ligação é recusada

O formato do conector não define o nível do sinal. Verifique o sentido de entrada/saída e se o destino aceita linha, phono, fones ou sinal amplificado. Adaptadores passivos não convertem esses níveis.

## Um aparelho aparece danificado

O dano simulado pode ocorrer após confirmar uma ligação incompatível no aviso. Substitua o equipamento pelo catálogo e refaça o caminho correto. Abrir e fechar o projeto não elimina esse estado.

## A música própria não abre

Tente outro formato aceito pelo navegador, como MP3 ou WAV. Confira se o arquivo está íntegro e observe a mensagem no painel da fonte.

## Minha montagem desapareceu

O armazenamento é local e depende do navegador e endereço usados. Confira se abriu a aplicação no mesmo lugar. Para preservar e transferir montagens, use Exportar projeto e guarde o arquivo baixado.

## A tela está sem formatação

Verifique o acesso à internet e se as pastas da aplicação foram mantidas juntas ao extrair o ZIP. A interface usa recursos externos de estilo, enquanto as fontes dos equipamentos e as texturas também dependem dos arquivos que acompanham o programa.

## Posso usar os números como medição de um aparelho real?

Não. As leituras pertencem ao simulador. Elas ajudam a entender relações e comportamentos; não substituem medições, especificações do fabricante ou projeto de instalação.

## Diagnóstico visual de falta de som

![Diagrama de Problemas frequentes](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/problemas-frequentes-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart TD
    A{"Fonte em reprodução?"} -->|"Não"| B["Clique/toque e inicie a fonte"]
    A -->|"Sim"| C{"Medidores mostram sinal?"}
    C -->|"Não"| D["Confira entrada, energia, cabos e arquivo"]
    C -->|"Sim"| E{"Escuta sem mute e sem proteção?"}
    E -->|"Não"| F["Revise SOLO/MUTE, carga e avisos"]
    E -->|"Sim"| G["Confira volume, saída do dispositivo e aba"]
```

</details>

## O menu direito sumiu ou mudou de título

A seta ao lado de **Configurações** recolhe/reabre o painel no desktop. O topo usa o nome do aparelho selecionado; não procure um cartão separado chamado Equipamento. No celular, use o ícone de Propriedades. O painel usa espaçamento compacto fixo.

## As bolinhas parecem diferentes de um pico do gráfico

Em **Assinatura sonora**, cada bolinha representa a média de uma faixa, não seu pico. Graves usam 60–200 Hz, médios 300–2.500 Hz e agudos 5.000–12.000 Hz. A linha e as bolinhas compartilham a referência de 0 dB, sem compensação global de volume. Consulte os [exemplos visuais](Assinatura-sonora).

## Os botões de ruído não têm texto

Os desenhos escolhem o nível: quatro ícones de ruído, do silencioso ao alto, e três ondas de oscilação, da baixa à alta. Passe o mouse ou navegue pelo teclado para identificar cada botão; o ativo fica iluminado.

## Desfazer não restaura um ajuste de áudio

O histórico da barra é **Desfazer/Refazer movimento**. Ele restaura posições, incluindo grupos apoiados em móveis. Para voltar ajustes de um aparelho ao padrão, use **Restaurar Configurações**; para preservar a montagem inteira, exporte uma cópia.

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)
