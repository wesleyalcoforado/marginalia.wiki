# Gavetas e busca

As **gavetas** ficam num painel ao lado da imagem e servem para **rever, buscar, editar e excluir** o que você anotou. Na barra da esquerda há três ícones, que também abrem com `Cmd-1`, `Cmd-2` e `Cmd-3` (`Ctrl` no Windows):

| Gaveta | O que mostra |
|---|---|
| **Notas** (1) | Todas as suas notas |
| **Fontes** (2) | As fontes que você já abriu neste vault |
| **Tarefas** (3) | Suas tarefas, abertas e feitas |

Clicar no mesmo ícone de novo fecha o painel. Dá para **arrastar a borda direita** do painel para deixá-lo mais largo ou mais estreito; o app lembra a largura.

![A gaveta de Notas, com busca, filtros e a árvore de fontes e registros](imagens/gaveta-notas.png)

## Notas

As notas ficam numa árvore: cada **fonte** é um cabeçalho (a setinha ▾/▸ recolhe e mostra o total), seguida dos **registros** dela e das notas na ordem das imagens. Cada linha mostra o arquivo e a página.

No alto da gaveta há três **filtros**, que se combinam (todos precisam valer):

- **Busca**: procura no texto inteiro da nota, sem diferenciar maiúsculas de minúsculas. O ✕ limpa.
- **Fontes**: um menu com caixas de marcar. Nenhuma marcada significa todas.
- **Etiquetas**: os botões `#etiqueta` ligam e desligam. Ligando várias, aparecem só as notas que têm **todas**.

O título mostra o contador ("2 de 4" com filtro, "4 notas" sem). Trocar de vault limpa os filtros.

**Clicar numa nota** abre a imagem dela e carrega o texto na caixa para editar. A nota que estava na caixa é salva antes.

## Tarefas

Filtros **abertas** e **feitas**. O quadradinho à esquerda do texto marca a tarefa como feita (ou a reabre). Se a nota de origem for excluída, a tarefa continua e fica marcada "nota excluída".

## Fontes

Clicar numa fonte a abre. Dois botões em cada linha:

- **Renomear** (lápis): troca o nome da fonte e atualiza todas as notas, tarefas e grifos que a citam. Se algo interromper no meio, nada se perde: renomeie de novo com o mesmo nome para terminar.
- **Apontar nova localização…** (seta circular): use quando você moveu a pasta ou o zip, ou o NAS está montado em outro lugar.

## Excluir

A lixeira da linha, ou `Backspace` com a gaveta em foco, **apaga o arquivo de verdade e não dá para desfazer**, por isso o app pede confirmação. A janela abre com o foco em **Cancelar**; para excluir, clique em "Excluir" ou use `Tab` até ele e aperte Enter. Tarefas que citam a nota excluída continuam, e o grifo ligado a ela permanece na imagem.
