# Configurações e projetos

## Apresentação e navegação

Em **Configurações**, ajuste o tema e a grade da área de montagem. Ao arrastar, o equipamento acompanha o cursor com uma sombra discreta. A roda do mouse aproxima ou afasta mantendo o ponto sob o cursor. **Centralizar** e **Ajustar para exibir tudo** usam transições suaves, interrompidas por um novo gesto.

No desktop, recolha o catálogo pela seta no seu cabeçalho e reabra pela alça. Para o painel direito, use a seta **ao lado de Configurações, na barra superior**. Ele desliza para fora da tela sem comprimir o conteúdo e mantém largura fixa ao alternar equipamentos. No celular, os painéis abrem como gavetas com botão de fechar e toque fora para dispensar. A busca do catálogo encontra equipamentos por nome, função, conector ou sinal. Em dispositivos de toque, pressione e segure um equipamento para movê-lo, ou ative **Modo Touch** para arrastar imediatamente. O controle também aparece em computadores com tela sensível ao toque: o ícone fica aceso quando ativo e apagado quando desligado.

Os menus mantêm a rolagem nativa por toque e também oferecem suavidade e inércia com a roda do mouse. Nas extremidades, os itens acompanham um leve recuo elástico antes de retornar ao lugar.

Novas montagens usam **Cenário** como fundo, **Estúdio** como ambiente, **Fim de tarde** como hora do dia, piso de **Carpete** e grade de **Pontos**. Em **Configurações → Fundo**, os outros fundos são **Claro**, **Grafite**, **Azul noturno** e **Sépia**. Ao escolher **Cenário**, aparecem os menus **Cenário**, **Piso** e **Hora do dia**. Há três ambientes: **Estúdio**, **Sala de audição** e **Loft**. Cada um pode usar **Nascer do dia**, **Fim de tarde** ou **Noite**. O piso acompanha a sala por padrão: carpete no estúdio, concreto no loft e madeira na sala de audição. Ao selecionar **Madeira**, **Carpete**, **Concreto** ou **Sem piso** manualmente, essa escolha é preservada quando o cenário muda. Projetos antigos com Sala verde-oliva passam para Sala de audição; Sala noturna passa para Loft com hora Noite.

Cada ambiente ilustrado é vetorial. Paredes, madeira, painéis acústicos, tijolos, arte abstrata, janelas e luminárias são objetos reutilizáveis em três planos de profundidade. Não há móveis nem objetos de áudio nos cenários; eles são adicionados pelo usuário ao canvas. A cidade e a paisagem natural das janelas compartilham geometria, com paletas próprias para cada hora do dia. As vistas combinam céu ou paisagem distante, construções ou vegetação próximas e vidro ou moldura à frente. As camadas distantes recebem mais desfoque e se deslocam mais na paralaxe. Cada luminária e janela iluminada gera um ponto de luz virtual invisível, em barra ou área, com posição, cor e altura próprias; essas fontes participam do cálculo dinâmico de luz e sombra dos equipamentos. A incidência luminosa alcança a borda do painel voltada para a fonte mesmo quando ela está distante. Ao amanhecer predomina a luz das janelas; no fim de tarde ela é quente e se mistura às luminárias; à noite, as luminárias prevalecem. Knobs, teclas, sliders e plugues usam alturas distintas e uma pequena sombra de contato. Prateleiras e laterais escurecem o interior dos móveis adicionados ao canvas; aparelhos colocados nos vãos permanecem visualmente à frente do fundo do rack. Móveis e equipamentos próximos do piso projetam sombras suaves sobre ele, com direção e extensão calculadas pela altura e pela luz incidente. Peças que bloqueiam a luz ou apoiam equipamentos impedem sombras diretas indevidas no chão. O efeito é visual e mantém a vista frontal e as conexões de áudio.

O visual combina materiais mid-century com desenho vetorial de jogo indie, iluminação âmbar e profundidade discreta. O fundo mantém contraste e nitidez ligeiramente menores que os equipamentos para destacar knobs, botões e displays.

Ao deslocar ou ampliar o canvas, o cenário, os detalhes da sala e o piso acompanham a navegação em velocidades diferentes dos equipamentos. O movimento do cursor sozinho não altera essa paralaxe. A arte da sala e do piso cobre uma área maior para permitir zoom-out de 50% em telas amplas, sem alterar as dimensões dos móveis e equipamentos. O piso encontra a parede sem desaparecer em um degradê; os equipamentos podem avançar um pouco sobre ele, mas permanecem dentro dos limites da área de montagem.

O ponto de luz móvel é opcional: adicione **Ponto de luz · Teste** na categoria **DEBUG**, ao lado de **Modelo · Controles**. Arraste-o, ajuste cor e intensidade no próprio objeto e use clique duplo para alternar a comparação visual. Os pontos de luz do cenário continuam disponíveis sem esse objeto. Fundo, cenário, hora do dia, piso, grade, zoom e posição do canvas também ficam lembrados para a próxima visita no mesmo navegador e endereço; projetos salvos preservam essas escolhas.

Em **Configurações**, desative **Orientação de conexões** para experimentar conexões incompatíveis sem dicas ou realces. Isso não remove a barreira física que impede conectar plugues diferentes. Com a ajuda ativa, as explicações de mouseover aparecem após um segundo sobre o item; ao navegar pelo teclado, elas aparecem ao focar o controle.

## Controles dos aparelhos

Os knobs de ajuste mantêm dez passos fixos. A rotação entre os passos tem uma transição curta e suave; o valor numérico aparece durante o ajuste. A marca de centro ajuda a reconhecer o ponto neutro dos controles de tonalidade e balanço. Seletores de entrada e sintonia preservam seus passos específicos.

**RESTAURAR CONFIGURAÇÕES** aparece apenas nos equipamentos com ajustes restauráveis. Caixas passivas e outros modelos sem ajustes próprios não exibem esse botão. Os controles de escuta **SOLO**, **MUTE** e **LIMPAR SOLO E MUTE** continuam disponíveis nas saídas compatíveis.

O painel direito usa **espaçamento compacto fixo**, inclusive em telas menores. O topo mostra o nome do equipamento selecionado; alimentação e estado ligado/desligado ficam identificados no botão do aparelho. Não há seletor de espaçamento no cabeçalho.

## Móveis e bancadas

Na categoria **Móveis**, adicione um rack, nicho ou a **Mesa de Áudio**. Posicione os equipamentos nas prateleiras ou no tampo. Não há atração magnética dos móveis: mantenha o espaço desejado para os pés, respeitando a grade. Os aparelhos compatíveis exibem pezinhos automáticos somente quando há um pequeno espaço entre a base do equipamento e a superfície de apoio. A altura dos pezinhos acompanha esse espaço, sempre atrás do aparelho. Ao encostar na superfície, os pezinhos automáticos desaparecem imediatamente. O posicionamento ocorre sem animação de descida. Nos toca-discos, os pés originais reaparecem; quando o apoio automático é necessário, ele começa no gabinete, sem deixar um vão entre o aparelho e os pés.

**Rack de Áudio** e **Rack com 6 Prateleiras** oferecem vãos livres de 194 px, adequados para equipamentos baixos e médios. **Rack com Vãos Altos** tem quatro vãos livres de 244 px, e **Rack com Vãos Altos · 6 Prateleiras** oferece seis vãos dessa altura para equipamentos médios e altos. Os racks aparecem juntos no catálogo.

Ao arrastar um móvel, todos os aparelhos inteiramente dentro dos vãos ou apoiados nas superfícies acompanham o grupo, incluindo contato direto e espaços de até 20 px. As pilhas sobre esses aparelhos também acompanham o movimento, mesmo com vários níveis. Nichos apoiados em outro móvel levam seu próprio conteúdo. As distâncias relativas são preservadas ao mover e nos limites da área de trabalho; aparelhos próximos sem vínculo de apoio ficam no lugar.

Para personalizar a bancada:

1. Selecione a **Mesa de Áudio** e abra **Ambiente da bancada** no painel lateral.
2. Em **Superfície**, escolha **Madeira**, **Feltro** ou **Estúdio**. O controle **Material** continua disponível para a estrutura do móvel.
3. Marque **Painel acústico** se quiser adicioná-lo; a mesa começa sem esse painel.
4. Ative separadamente **Discos**, **Capas**, **CDs** e **Luminária**; é possível combinar os objetos ou deixar a bancada sem decoração.

O acessório **Discos** mostra um LP, e **Capas** traz capas de tamanho correspondente. **CDs** mostra um disco menor em estojo transparente; a **Luminária** tem base e haste articulada. Os objetos ficam apoiados visualmente no tampo. Ao ativar a Luminária, ela emite uma luz amarela intensa que acompanha a mesa e afeta reflexos e sombras dos equipamentos; ao removê-la, a fonte de luz desaparece.

A decoração acompanha o móvel e não captura os cliques ou arrastes destinados aos equipamentos. As escolhas da bancada são incluídas no salvamento automático e na exportação do projeto. **RESTAURAR CONFIGURAÇÕES** retorna à superfície de madeira, sem painel acústico nem objetos decorativos.

Na categoria **Móveis**, os painéis acústicos **Horizontal** e **Vertical** medem **760 × 760 px**, seguindo a largura padrão dos equipamentos. A espuma grafite tem frisos em relevo; na Mesa de Áudio, o painel combina módulos com orientações alternadas. Os painéis ficam atrás dos aparelhos e suas posições acompanham o projeto salvo.

## Movimentos dos aparelhos

Os movimentos ficam concentrados nos componentes dos aparelhos: ponteiros com inércia, rolos de fita em reprodução e prato do toca-discos com partida e parada graduais. Os LEDs usam brilho discreto e a interface inteira não pulsa com a música.

A preferência de **movimento reduzido** do sistema ou navegador é respeitada: a rotação decorativa é suspensa e os ponteiros continuam indicando o nível, sem a transição de inércia.

## Som e ambiente

O controle **Sons de interação** ajusta os efeitos de botões, encaixes e movimentos ou os silencia. Ao rolar o catálogo com mouse ou toque, um som leve de engrenamento acompanha a velocidade: os cliques aceleram com a lista e se espaçam e suavizam durante a desaceleração e a inércia. O efeito para quando a lista para e fica silencioso com o volume de interação em zero. O nível inicial desses efeitos foi elevado. O volume geral de reprodução também foi aumentado; use o volume e os ganhos dos equipamentos para ajustar a escuta da montagem.

O **Ambiente sonoro** acrescenta reverberação à escuta final. Com intensidade zero, esse efeito fica ausente. Ele não é uma previsão acústica de uma sala real.

## Salvamento automático

Quando o navegador permite, a montagem é guardada localmente. Confira a mensagem de salvamento. Os dados pertencem ao navegador e ao endereço usado para abrir a aplicação; não há sincronização automática entre navegadores ou computadores.

Limpar dados de navegação, usar uma sessão privada ou abrir arquivos locais pode limitar a persistência. Guarde cópias exportadas dos projetos importantes.

## Exportar projeto

Use **Exportar projeto** para baixar uma cópia da montagem. Ela inclui posições, conexões, ajustes e os arquivos de áudio carregados que estiverem disponíveis. Músicas grandes aumentam o tamanho do arquivo.

Antes de compartilhar, considere que a exportação pode conter suas músicas. Compartilhe apenas conteúdo que você tem permissão para distribuir.

## Abrir projeto

Use **Abrir projeto** e escolha uma cópia exportada. A montagem aberta substitui a atual: exporte antes o que desejar preservar. Depois da restauração, as fontes ficam pausadas; retome a reprodução quando estiver pronto.

Se aparecer um aviso sobre áudio ou conexões, confira a fonte, os cabos e o nome do arquivo carregado. Uma cópia que não contém um áudio necessário pode exigir que você o carregue novamente.

## Cabos e histórico de posições

Selecione um cabo para abrir **Organizar cabo**: atribua uma etiqueta e uma cor, escolha visibilidade e selecione folga **Esticado**, **Normal** ou **Solto**. Ocultar muda apenas a aparência; a ligação continua transportando áudio. Os ajustes acompanham o projeto.

![Controles reais de etiqueta, cor, visibilidade e folga do cabo](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/organizar-cabo.png)

As setas **Desfazer movimento** e **Refazer movimento** da barra superior restauram posições, incluindo o grupo transportado por um móvel. Atalhos: **Ctrl/Cmd + Z**, **Ctrl/Cmd + Shift + Z**; **Ctrl + Y** também refaz. Esse histórico não desfaz ajustes de áudio, remoções ou todas as edições do projeto.

## Escolher onde guardar a montagem

![Diagrama de Configuracoes e projetos](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/diagramas/configuracoes-e-projetos-01.png)

<details>
<summary>Ver o código Mermaid do diagrama</summary>

```mermaid
flowchart TD
    M["Montagem e ajustes"] -->|"Salvamento automático"| N["Mesmo navegador e endereço"]
    M -->|"Exportar projeto"| F["Arquivo de projeto e áudios disponíveis"]
    F -->|"Abrir projeto"| R["Substitui a montagem atual"]
    R --> P["Fontes pausadas: iniciar manualmente"]
```

</details>

O status de salvamento informa quando não foi possível confirmar o áudio armazenado. A exportação é a cópia que você pode guardar fora do navegador; mudar apenas o endereço da aplicação não transfere o armazenamento local.

![Menu atual de Configurações e ações de projeto](https://raw.githubusercontent.com/wiki/gperegr/AudioSystem/imagens/configuracoes.png)

---

[Início da Wiki](Home) · [Exemplos de montagem](Exemplos-de-montagem) · [Problemas frequentes](Problemas-frequentes)

A **Luminária pendente** fica na categoria Móveis. Arraste-a pela cúpula; o cabo se estende automaticamente até o teto do cenário. A lâmpada de filamento emite luz amarela intensa, e a cúpula bloqueia a incidência acima e fora da abertura inferior. A posição é salva com o projeto.
