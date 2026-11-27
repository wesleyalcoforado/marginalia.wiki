# Onde ficam seus dados

O Marginalia guarda informação em **dois lugares separados**, que nunca se misturam.

## 1. O vault (o resultado da sua pesquisa)

É a pasta que você escolheu. Tudo aqui é seu e legível por pessoas (e pelo [Obsidian](https://obsidian.md)). Pode ficar no seu computador, no Google Drive, num NAS ou num repositório git.

| Pasta | O que tem |
|---|---|
| `notas/` | Uma nota por arquivo `.md`. As `#etiquetas` ficam no próprio texto |
| `tarefas/` | Uma tarefa por arquivo `.md` |
| `fontes/` | Um arquivo `.md` por fonte (nome e tipo) |
| `registros/` | Um arquivo `.md` por registro (nome, fonte, início e fim). A pasta só aparece quando você cria o primeiro |
| `grifos/` | Um arquivo `.json` por fonte, com a posição e a cor de cada grifo |

**Suas imagens originais não ficam aqui**: o app nunca as copia nem altera. O vault só guarda *sobre* elas.

**Fazer cópia de segurança do vault é copiar a pasta.** Você pode editar as notas no Obsidian ou em qualquer editor de texto; o app relê o vault quando a janela volta ao foco.

## 2. Os dados do app (por computador)

São as coisas que só fazem sentido **neste computador**, num arquivo chamado `appdata.json`:

- o **caminho de cada fonte** (onde a pasta ou o zip está *nesta* máquina);
- os **ajustes de imagem** e a **rotação** de cada imagem;
- a **cor dos grifos**, o último vault e a lista dos vaults conhecidos;
- as suas **configurações** (tema, tamanho da letra etc.) e o estado do aviso de versão.

| Sistema | Onde fica |
|---|---|
| macOS | `~/Library/Application Support/Marginalia/` |
| Windows | `%APPDATA%\Marginalia\` |

Na mesma pasta pode haver o `recuperacao.json` (texto de nota que ainda não tinha chegado ao vault quando o app foi fechado) e uma pasta `cache/` com cópias de zips, apagada ao sair.

**Apagar os dados do app não perde nada da pesquisa**: suas notas e grifos continuam no vault. O que se perde são só os caminhos das fontes (o app pede para apontar de novo), os ajustes de imagem e as configurações.

## Usando em dois computadores

Aponte os dois para o **mesmo vault** (por exemplo, numa pasta sincronizada). Como o caminho das fontes é por computador, na segunda máquina o app pede para indicar onde estão as imagens, uma vez por fonte, usando **Apontar nova localização…** na gaveta de Fontes.

## Se uma fonte some

Se o NAS não está montado ou o zip foi movido, o app mostra **"Fonte indisponível"** ou **"Fonte não encontrada"**, com **Tentar de novo** e **Apontar nova localização…**. O vault não muda. Ao apontar um lugar novo, o app confere se ele parece mesmo a mesma fonte (mesmo tipo e pelo menos metade das imagens que as suas notas citam) antes de aceitar.
