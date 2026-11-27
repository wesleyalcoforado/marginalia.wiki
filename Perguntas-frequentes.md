# Perguntas frequentes

## O app altera ou copia minhas imagens?
Não. As imagens originais só são **lidas**. Tudo o que você produz (notas, tarefas, grifos) fica no vault. Veja [Onde ficam seus dados](Onde-ficam-seus-dados).

## Preciso clicar em "salvar"?
Não. A nota rápida se grava sozinha enquanto você digita. Os grifos e os ajustes de imagem também são guardados na hora.

## O macOS ou o Windows bloqueou o app. É seguro?
O bloqueio acontece porque o app ainda não tem a assinatura paga que a Apple e a Microsoft exigem para evitar esse aviso. O código-fonte é aberto e está em [github.com/wesleyalcoforado/marginalia](https://github.com/wesleyalcoforado/marginalia). Veja [Como instalar](Como-instalar) para o passo a passo de liberar.

## Os PDFs não abrem.
O app precisa da biblioteca PDFium, que acompanha o zip (`pdfium.dll` no Windows, dentro do `.app` no Mac). Se você moveu só o `.exe` para outra pasta, leve o `pdfium.dll` junto. Sem a biblioteca, o app abre normalmente e só os PDFs mostram um erro.

## Uma foto aparece de lado.
O app ignora a orientação gravada pela câmera. Gire a imagem com `Cmd-L` ou `Cmd-R` (`Ctrl` no Windows). A rotação fica guardada.

## Um TIFF não abre ("formato não suportado").
TIFFs em fax (CCITT Group 3/4) e TIFFs com paleta de cores não são suportados. Converta a imagem para JPEG, PNG ou TIFF comum.

## O zoom de um PDF não traz mais detalhe.
PDFs são desenhados numa resolução fixa, então aproximar ao máximo amplia os pixels. Se precisar de mais definição, use as imagens originais da digitalização.

## Meu NAS é lento e o app trava um instante ao gravar.
Algumas gravações no vault (apagar, marcar tarefa, gravar grifos) acontecem na janela principal e podem parar por um instante num NAS lento. A abertura de fontes, a leitura das gavetas e a nota rápida rodam em segundo plano. Para zips grandes num NAS, escolha **"Copiar para cache"** ao abrir.

## Posso usar o vault no Obsidian?
Sim. Notas e tarefas são arquivos `.md` comuns, com as `#etiquetas` no próprio texto. Abra a pasta do vault como um *vault* do Obsidian. Evite renomear ou mover arquivos de dentro das pastas do app (`notas/`, `tarefas/`, `fontes/`, `grifos/`, `registros/`), porque o Marginalia depende desses nomes.

## Como mudo o tema, a letra ou a largura do painel?
Em **Configurações** (`Cmd-,`): tema (escuro, claro ou sépia), tamanho da letra da nota, largura do painel, ritmo do salvamento da nota e reabrir a última fonte. Cada opção vale na hora, e **Restaurar padrões** volta tudo ao original.

## Como desligo o aviso de versão nova?
**Configurações → "Avisar sobre versão nova ao abrir" → Não.** A verificação manual continua em **Ajuda → Buscar atualizações…**. O app só consulta se há versão nova; ele não envia nenhum dado seu.

## Tenho um vault de uma versão antiga (com a pasta `pistas/`).
O app se recusa a abrir e pede para rodar uma migração uma vez. Faça uma **cópia do vault** antes e peça ajuda na página do projeto se precisar.

## Encontrei um erro ou tenho uma sugestão.
Abra uma *issue* em [github.com/wesleyalcoforado/marginalia/issues](https://github.com/wesleyalcoforado/marginalia/issues), dizendo o sistema (macOS ou Windows), a versão (janela **Sobre**: menu Marginalia no Mac, Ajuda no Windows) e o que aconteceu.
