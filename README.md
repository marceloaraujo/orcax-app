<img src="docs/img/icon.png" alt="" width="96" align="left">

# OrcaX

**Envie do OrcaSlicer direto para a sua Anycubic Kobra X — pela rede local, sem nuvem.**
<br clear="left">

O OrcaSlicer não tem um jeito de enviar arquivos para a Kobra X. O OrcaX resolve isso: ele roda no seu computador, se apresenta ao Orca como uma impressora OctoPrint e repassa o arquivo para a Kobra X pelo **Modo LAN**.

![Painel do OrcaX na aba Dispositivo do OrcaSlicer](docs/img/painel.png)

## O que ele faz

- **Fica na barra de menus** (novo na 0.2.0): fechar a janela não encerra. Quando chega um arquivo do Orca, um painel abre no ícone para escolher a Kobra, as cores e imprimir.
- **"Enviar" no Orca → arquivo na memória da Kobra X** que você escolher (ele mostra quais estão livres).
- **Confere o arquivo antes de enviar:** bloqueia se foi fatiado para outra impressora ou para outro bico.
- **"Enviar e imprimir"** abre a tela de cores: você liga cada cor do arquivo a um slot do **ACE**. A impressão **só começa quando você clica**.
- **Aba Dispositivo do Orca** vira um painel com todas as suas Kobra X: progresso, tempo restante, temperaturas e as cores do ACE.
- **Purga certa nas trocas de cor** (novo na 0.1.3): a Kobra X purga o volume definido no Orca, com os rolos em qualquer slot do ACE.
- **Acha as impressoras sozinho** na rede (as que estão com o Modo LAN ligado).
- Aceita `.gcode` e `.gcode.3mf`.

<img src="docs/img/enviar.png" alt="Escolha da Kobra X para enviar" width="520">

## Download

| Sistema | Arquivo | |
|---|---|---|
| **macOS** 12 ou mais novo (Intel e Apple Silicon) | [⬇︎ OrcaX-macos.dmg](https://github.com/marceloaraujo/orcax-app/releases/latest/download/OrcaX-macos.dmg) | |
| **Windows** 10/11 (64 bits) | [⬇︎ OrcaX-windows.zip](https://github.com/marceloaraujo/orcax-app/releases/latest/download/OrcaX-windows.zip) | beta |
| **Linux** x64 | [⬇︎ OrcaX-linux.tar.gz](https://github.com/marceloaraujo/orcax-app/releases/latest/download/OrcaX-linux.tar.gz) | beta |

As versões de **Windows e Linux são beta**: compilam e abrem, mas ainda não foram testadas com uma Kobra X de verdade. Se testar, conte como foi numa [issue](https://github.com/marceloaraujo/orcax-app/issues).

Todas as versões ficam em [Releases](https://github.com/marceloaraujo/orcax-app/releases).

## Instalação (macOS)

1. Abra o `.dmg` e arraste o **OrcaX** para **Aplicativos**.
2. Abra o OrcaX. Na primeira vez aparece **"OrcaX não foi aberto"** (o app ainda não é assinado pela Apple).
3. Clique em **Concluído**. ⚠️ **Não** clique em *Mover para o Lixo* — isso apaga o app.
4. Vá em **Ajustes do Sistema → Privacidade e Segurança**, role até o fim e, ao lado de "OrcaX foi bloqueado", clique em **Abrir Mesmo Assim**. Confirme com a sua senha.
5. Quando o OrcaX perguntar se pode **encontrar dispositivos na rede local**, clique em **Permitir** — sem isso ele não enxerga as impressoras.

Nas próximas vezes ele abre direto.

## Instalação (Windows, beta)

1. Descompacte o `OrcaX-windows.zip` numa pasta (ex.: `C:\OrcaX`) e abra o **OrcaX.exe**.
2. Na primeira vez aparece a tela azul **"O Windows protegeu o computador"** (o app ainda não é assinado).
3. Clique no link **Mais informações** e depois em **Executar assim mesmo**. ⚠️ O botão *Não executar* só fecha o aviso.
4. Se o Firewall do Windows perguntar, permita o acesso às **redes privadas** — é como o OrcaX fala com as impressoras.

## Instalação (Linux, beta)

1. Descompacte: `tar xzf OrcaX-linux.tar.gz` e rode `./OrcaX/orcax`.
2. Precisa do GTK 3 (já vem na maioria das distribuições; no Ubuntu/Debian: `sudo apt install libgtk-3-0`).

## Como usar

### 1. Ligue o Modo LAN na Kobra X

Na tela da impressora: **Configurações (engrenagem) → Rede → Modo LAN**. Com o Modo LAN ligado, a impressora sai da nuvem da Anycubic (o app Anycubic deixa de controlá-la de fora de casa); o Anycubic Slicer Next continua funcionando pela rede local.

### 2. Adicione as impressoras no OrcaX

Abra o OrcaX → **Configuração** → **Procurar na rede**. Se alguma não aparecer, use **Adicionar pelo IP** (o IP aparece na mesma tela do Modo LAN).

### 3. Configure o OrcaSlicer

1. Selecione o seu perfil da Kobra X (ex.: *Anycubic Kobra X 0.4 nozzle*).
2. Clique no ícone de rede ao lado do nome da impressora.
3. **Tipo de host:** OctoPrint · **Hostname, IP ou URL:** `127.0.0.1:5880` · **Chave da API:** qualquer texto (ex.: `orcax`).
4. Clique em **Testar** — deve conectar.

Pronto: fatie e use **Enviar** ou **Enviar e imprimir**. A aba **Dispositivo** mostra o painel das impressoras (se aparecer "Not found", troque de impressora e volte, ou reabra o Orca).

## Purga nas trocas de cor (novo na 0.1.3)

A Kobra X faz a purga sozinha a cada troca de cor, mas depende de informações que só o Anycubic Slicer Next escreve no arquivo. Sem elas, as trocas vindas do OrcaSlicer podiam sair manchadas. Agora o OrcaX acrescenta essas informações antes de enviar.

- **A purga é a do Orca:** a impressora usa os *Volumes de purga* que você define no OrcaSlicer.
- **Qualquer slot do ACE:** os rolos não precisam estar na ordem dos filamentos do Orca. Basta escolher o slot certo de cada cor no OrcaX.
- **Vale depois do envio:** a correção vai dentro do arquivo. Imprimir mais tarde pela tela da impressora também usa a purga certa.
- **Só comentários:** antes de trocar o arquivo, o OrcaX confere que nenhum comando de impressão mudou.

**Exporta para pendrive ou pasta?** Em **Configuração › Purga nas trocas de cor**, copie a linha do pós-processador e cole no Orca em *Processo › Outros › Scripts de pós-processamento* (modo Avançado). Não precisa de Python. No Mac, por enquanto, só funciona com Apple Silicon.

## Perguntas frequentes

**Preciso colocar os rolos na mesma ordem dos filamentos do Orca?** Não. Testamos com a ordem invertida e a Kobra X usou a purga certa. Só escolha, no OrcaX, o slot onde cada cor está.

**As trocas de cor saem manchadas.** Use a versão 0.1.3 ou mais nova e envie o arquivo de novo pelo OrcaX: os enviados antes não têm a correção. Se ainda manchar, aumente os *Volumes de purga* no OrcaSlicer.

**Preciso deixar o OrcaX aberto?** Sim, enquanto estiver enviando do Orca. Desde a 0.2.0 basta o ícone na barra de menus (ou na bandeja): fechar a janela não encerra. Para sair, use *Sair do OrcaX* no menu do ícone.

**Funciona com outras Anycubic?** Por enquanto só a Kobra X foi testada (firmware 2.0.2.x). O OrcaX bloqueia arquivos fatiados para outros modelos.

**É seguro?** O OrcaX só aceita conexões do próprio computador (`127.0.0.1`), não guarda senhas nem tokens da impressora e nunca inicia uma impressão sem um clique seu. Nada passa pela internet.

**Posso usar junto com outros apps que acompanham a Kobra?** Sim. A impressora aceita poucas conexões ao mesmo tempo; o OrcaX só se conecta enquanto o painel está aberto ou durante um envio.

**Eu usava a porta 5000.** Desde a 0.1.2 o OrcaX usa a `5880` (no Mac, a 5000 também é do Receptor AirPlay). No OrcaSlicer, troque o endereço para `127.0.0.1:5880` e clique em **Testar**.

**Encontrei um problema.** Abra uma [issue](https://github.com/marceloaraujo/orcax-app/issues) contando o que aconteceu (o conteúdo da aba **Registro** do OrcaX ajuda bastante).

## Aviso

O OrcaX é gratuito e independente. Não é afiliado, patrocinado nem aprovado pela Anycubic nem pelo projeto OrcaSlicer. "Anycubic", "Kobra" e "OrcaSlicer" são marcas de seus respectivos donos. O app usa um protocolo de rede não documentado oficialmente, que pode mudar com atualizações de firmware. Use por sua conta e risco e acompanhe as primeiras impressões.

Obrigado à comunidade que documentou o Modo LAN: [stribor/anycubic_kobrax](https://github.com/stribor/anycubic_kobrax), [eduardobittencourt/kobra-lan-cli](https://github.com/eduardobittencourt/kobra-lan-cli) e [Rec0iL/AnycubicGcodeFix](https://github.com/Rec0iL/AnycubicGcodeFix).

---

**English:** OrcaX is a free desktop app (macOS; Windows and Linux in beta) that lets OrcaSlicer send files to Anycubic Kobra X printers over LAN mode. It poses as an OctoPrint host on `127.0.0.1:5880`, checks the file (printer model and nozzle), uploads it to the Kobra X you pick, lets you map file colors to ACE slots before starting, and turns OrcaSlicer's Device tab into a live dashboard of your printers. The app UI is in Portuguese for now.
