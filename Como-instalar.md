# Como instalar

Baixe a versão mais recente na página de [Releases](https://github.com/wesleyalcoforado/marginalia/releases) e escolha o arquivo do seu sistema:

| Sistema | Arquivo | Requisito |
|---|---|---|
| macOS | `Marginalia-macos-arm64.zip` | Mac com chip Apple (M1 ou mais novo) |
| Windows | `Marginalia-<versão>-win-x64.zip` | Windows 10 ou 11, 64 bits |

> 📷 *Screenshot: a lista de arquivos de uma release no GitHub, com os dois zips.*

## macOS

1. Dê dois cliques no zip para descompactar e arraste **Marginalia** para a pasta **Aplicativos** (ou deixe onde preferir).
2. Na **primeira vez**, o macOS bloqueia com a mensagem *"A Apple não pôde verificar se Marginalia está livre de malware"*. Isso acontece porque o app ainda não é assinado pela Apple, e não porque haja algo errado. Para liberar:
   - Tente abrir o app e clique em **Concluído**;
   - Abra **Ajustes do Sistema → Privacidade e Segurança**, role até a parte de segurança e clique em **Abrir Mesmo Assim**; confirme com sua senha.
   - Alternativa pelo Terminal: `xattr -dr com.apple.quarantine /Applications/Marginalia.app` (ajuste o caminho se o app estiver em outro lugar).
3. Depois disso o app abre normalmente.

> 📷 *Screenshot: o botão "Abrir Mesmo Assim" em Privacidade e Segurança.*

## Windows

1. Clique com o botão direito no zip → **Extrair tudo…** e escolha uma pasta (por exemplo `C:\Marginalia`). O app é **portátil**: não precisa instalar.
2. Dê dois cliques em `marginalia.exe`. Mantenha o `pdfium.dll` na mesma pasta, pois é ele que abre PDFs.
3. Na **primeira vez** o Windows mostra *"O Windows protegeu o computador"* (SmartScreen), porque o programa ainda não é assinado. Clique em **Mais informações → Executar assim mesmo**.

> 📷 *Screenshot: a tela do SmartScreen com "Mais informações" e "Executar assim mesmo".*

## Atualizar

Quando sair uma versão nova, o app mostra um aviso com **Baixar**, **Agora não** e **Pular esta versão**. "Baixar" só abre a página da versão no navegador: você baixa o zip e substitui o app antigo pelo novo. Seus dados não ficam dentro do app, então nada se perde. Para conferir na hora: menu **Ajuda → Buscar atualizações…**. Para desligar o aviso automático: **Configurações → "Avisar sobre versão nova ao abrir"**.

## Desinstalar

Apague a pasta ou o app. Se também quiser apagar as preferências do app, veja [Onde ficam seus dados](Onde-ficam-seus-dados). O seu vault (as anotações) é uma pasta sua e continua onde está.
