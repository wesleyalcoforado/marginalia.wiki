# Anotar

Você anota de duas maneiras que se combinam: **grifos** (marcações sobre a imagem) e **notas rápidas** (texto). Tudo é guardado no vault, e as imagens originais ficam intactas.

![Um grifo retangular e uma seta sobre a imagem, e a nota rápida embaixo](imagens/anotar.png)

## Grifos

| Tipo | Como fazer |
|---|---|
| **Retângulo** | Segure **Shift** e arraste sobre o trecho (ou ligue a ferramenta "Grifo caixa" na barra de ferramentas e arraste) |
| **Seta** | Segure **Option** (Alt no Windows) e arraste da cauda até a ponta; um clique simples faz uma seta curta |

- **Selecionar** um grifo: clique nele. Clique fora para tirar a seleção.
- **Apagar**: com o grifo selecionado, `Delete` ou `Backspace`. `Cmd-Z` devolve o último grifo apagado.
- **Cor**: o ícone de paleta na barra de ferramentas abre 6 cores (amarelo é a padrão). A cor vale para os grifos novos e, com um grifo selecionado, muda a dele.
- **Ferramenta ligada**: clicando em "Grifo caixa" ou "Grifo seta" na barra, a ferramenta fica ligada depois de cada grifo, até você clicar de novo ou apertar `Esc`. Com ela ligada, mova a imagem com `W` `A` `S` `D`.

## Nota rápida

A caixa na parte de baixo da janela. **Não existe botão "salvar"**: a **primeira letra** que você digita já cria a nota no vault, ligada à imagem em que você está (e ao grifo que acabou de fazer). Daí em diante o texto se grava sozinho, meio segundo depois de você parar de digitar.

- Para dar foco à caixa: `Cmd-K` (ou a tecla `/` com a imagem em foco). Para voltar à imagem: `Cmd-Shift-K` ou `Esc`.
- `Enter` ou `Shift-Enter` fazem **nova linha**. `Cmd-Enter` **finaliza** a nota: limpa a caixa e devolve o foco à imagem, pronta para a próxima.
- Mudar de imagem, página, fonte ou vault **termina** a nota atual; a próxima letra cria uma nota nova no lugar novo.
- Se a gravação falhar (por exemplo, o NAS caiu), o texto fica na caixa, o app avisa e tenta de novo. Se você sair no meio, o texto é guardado e volta na próxima abertura.

![Depois de finalizar, a barra de status mostra "nota salva" com o nome do arquivo](imagens/nota-rapida-salva.png)

### Tarefas

Comece o texto com `[]` e a anotação vira uma **tarefa** (algo a fazer, como "procurar o batismo de Ana em 1822") em vez de uma nota. Tarefas podem ser marcadas como feitas na gaveta de Tarefas.

### Etiquetas

Escreva `#palavra` em qualquer ponto do texto (por exemplo `#batismo` ou `#família-silva`) e ela vira uma **etiqueta**. Depois você filtra as notas por etiqueta na gaveta. A regra é a mesma do Obsidian, que também mostra as etiquetas.

### Editar uma nota que já existe

Na gaveta, clique na nota. O app abre a imagem dela, **carrega o texto na caixa** e você continua editando. É assim que se fazem transcrições longas, que atravessam várias páginas.

Ajustes úteis em **Configurações**: **Salvamento da nota** (rápido, normal ou espaçado) e **Tamanho da letra da nota**.
