# Como instalar

Baixe a versão mais recente na página de [Releases](https://github.com/wesleyalcoforado/marginalia/releases) e escolha o arquivo do seu sistema:

| Sistema | Arquivo | Requisito |
|---|---|---|
| macOS | `Marginalia-macos-arm64.zip` | Mac com chip Apple (M1 ou mais novo) |
| Windows | `Marginalia-<versão>-win-x64.zip` | Windows 10 ou 11, 64 bits |

![Os arquivos de uma release no GitHub](imagens/releases.png)

## macOS

1. Dê dois cliques no zip para descompactar e arraste **Marginalia** para a pasta **Aplicativos** (ou deixe onde preferir).
2. Na **primeira vez**, o macOS bloqueia com a mensagem *"A Apple não pôde verificar se Marginalia está livre de malware"* (em inglês: *"Apple could not verify Marginalia is free of malware…"*). Isso acontece porque o app ainda não é assinado pela Apple, e não porque haja algo errado. **Não clique em "Mover para o Lixo"**: clique em **Concluído** (*Done*).

   <img src="imagens/macos_privacy_01.png" alt="O aviso do macOS ao abrir o Marginalia pela primeira vez" width="340">

3. Agora libere o app: abra **Ajustes do Sistema → Privacidade e Segurança**, role até a seção **Segurança**, onde aparece *"Marginalia" foi bloqueado para proteger o seu Mac*, e clique em **Abrir Mesmo Assim** (*Open Anyway*). Confirme com sua senha ou Touch ID.

   <img src="imagens/macos_privacy_02.png" alt="Privacidade e Segurança, com o botão Abrir Mesmo Assim" width="480">

   Alternativa pelo Terminal: `xattr -dr com.apple.quarantine /Applications/Marginalia.app` (ajuste o caminho se o app estiver em outro lugar).
4. Depois disso o app abre normalmente.

## Windows

1. Clique com o botão direito no zip → **Extrair tudo…** e escolha uma pasta (por exemplo `C:\Marginalia`). O app é **portátil**: não precisa instalar.
2. Dê dois cliques em `marginalia.exe`. Mantenha o `pdfium.dll` na mesma pasta, pois é ele que abre PDFs.
3. Na **primeira vez** o Windows mostra *"O Windows protegeu o computador"* (em inglês: *"Windows protected your PC"*, do SmartScreen), porque o programa ainda não é assinado. Clique em **Mais informações** (*More info*).

   <img src="imagens/windows-smartscreen-01.png" alt="A primeira tela do SmartScreen, com o link Mais informações" width="520">

4. Aparece o botão **Executar assim mesmo** (*Run anyway*). Clique nele para abrir o app. Das próximas vezes o aviso não volta.

   <img src="imagens/windows-smartscreen-02.png" alt="A segunda tela do SmartScreen, com o botão Executar assim mesmo" width="520">

## Atualizar

Quando sair uma versão nova, o app mostra um aviso com **Baixar**, **Agora não** e **Pular esta versão**. "Baixar" só abre a página da versão no navegador: você baixa o zip e substitui o app antigo pelo novo. Seus dados não ficam dentro do app, então nada se perde. Para conferir na hora: menu **Ajuda → Buscar atualizações…**. Para desligar o aviso automático: **Configurações → "Avisar sobre versão nova ao abrir"**.

## Desinstalar

Apague a pasta ou o app. Se também quiser apagar as preferências do app, veja [Onde ficam seus dados](Onde-ficam-seus-dados). O seu vault (as anotações) é uma pasta sua e continua onde está.
