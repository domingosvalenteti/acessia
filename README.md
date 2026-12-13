# noc-term

Cliente de terminal para NOC no Linux: sessões **SSH, Telnet, SFTP, RDP, VNC e console serial** em abas,
organizadas por empresa e pasta. Este repositório serve só para baixar o instalador (`.deb`).

**Funcionalidades**
- Abas e workspaces: vários hosts lado a lado e "digitar em todos".
- Túneis SSH, jump host e SSH legado para equipamentos antigos.
- Macros que esperam o prompt do equipamento.
- Log de cada sessão, separado por empresa.
- Painel inicial com indicadores das conexões.
- Senhas no chaveiro do sistema ou no Bitwarden (com cópia cifrada local para funcionar sem internet).
- Importação do NetBox e do Ásbru.

## Requisitos

- **Ubuntu 24.04**, **Linux Mint 22** ou **Pop!_OS 24.04** (ou outro sistema baseado no Ubuntu 24.04).
- Funciona em sessão X11 ou Wayland. No Wayland, o noc-term roda pelo XWayland sozinho.

Versões mais antigas, como o Ubuntu 22.04, não servem: o noc-term precisa de Python 3.12 e VTE 0.76.

## Instalar

1. Baixe o arquivo `.deb` da versão mais nova na página [Releases](../../releases/latest).
2. No terminal, dentro da pasta onde o arquivo foi salvo, rode:

```sh
sudo apt install ./noc-term_1.0.0_all.deb
```

O `apt` instala junto tudo de que o noc-term precisa. Depois, abra pelo menu (procure **noc-term**) ou
pelo comando `noc-term`.

Para baixar e instalar direto pelo terminal:

```sh
cd /tmp
wget https://github.com/domingosvalenteti/noc-term-deb/releases/download/v1.0.0/noc-term_1.0.0_all.deb
wget https://github.com/domingosvalenteti/noc-term-deb/releases/download/v1.0.0/SHA256SUMS
sha256sum -c SHA256SUMS          # deve responder "noc-term_1.0.0_all.deb: SUCESSO" (ou "OK")
sudo apt install ./noc-term_1.0.0_all.deb
```

## Atualizar

Baixe o `.deb` novo e instale do mesmo jeito. Suas sessões, pastas e configurações continuam onde estão.

Para ver qual versão está instalada: `noc-term --version`.

## Desinstalar

```sh
sudo apt remove noc-term
```

Isso remove o programa, mas mantém suas sessões e configurações em `~/.config/noc-term`. Apague essa
pasta só se quiser zerar tudo.

## Onde ficam seus dados

Tudo fica no seu computador. O noc-term não envia nada para fora.

| O quê | Onde |
|---|---|
| Sessões, pastas, macros, workspaces | `~/.config/noc-term/` |
| Senhas | chaveiro do sistema ou Bitwarden; com o Bitwarden, a cópia cifrada local fica em `~/.config/noc-term/cofre.enc` |
| Histórico do cadastro (botão ↶) | `~/.config/noc-term/historico/` |
| Logs das sessões | `~/Documentos/Logs NOC/<empresa>/<dia>/` |

As senhas nunca ficam no arquivo de sessões e nunca aparecem na linha de comando.

## Primeiros passos

1. Crie uma pasta para cada empresa com o botão de **nova pasta** (canto superior esquerdo). Clique com o
   botão direito na pasta para marcá-la como empresa.
2. Crie as sessões com o botão **+**: nome, protocolo, host, porta e usuário.
   - Sem o Bitwarden, a senha de cada sessão fica guardada no chaveiro do sistema.
   - Com o Bitwarden configurado (veja **Opcionais**), dá para definir a credencial **na pasta**. Isso
     ajuda quando vários equipamentos usam a mesma senha, por exemplo a do RADIUS: as sessões dentro da
     pasta herdam.
3. Dê duplo clique na sessão para conectar.

Se você já usa o **Ásbru**, rode `noc-term import-asbru` para trazer as sessões. Se a empresa tem
**NetBox**, clique com o botão direito na empresa e escolha **Importar do NetBox…**.

### Atalhos

| Atalho | Ação |
|---|---|
| Ctrl+Shift+F | buscar host (ou buscar texto, dentro do terminal) |
| Ctrl+Shift+E / Ctrl+Shift+O | abrir outro host ao lado / abaixo |
| Ctrl+Shift+A | digitar em todos os painéis da aba |
| Ctrl+Shift+S | arquivos (SFTP) |
| Ctrl+Shift+M | macros (comandos prontos) |
| Ctrl + / Ctrl − / Ctrl 0 | zoom do terminal |
| Alt+1…9 | ir para a aba |

Selecionar texto copia; o botão direito cola.

## Opcionais

Nenhum destes itens é obrigatório. Sem eles, o resto funciona normalmente.

- **RDP:** precisa do pacote `freerdp3-x11`. O `apt` já instala junto, porque vem como recomendado.
- **Bitwarden:** o noc-term usa o `bw`, a linha de comando oficial do Bitwarden. Baixe em
  [bitwarden.com/help/cli](https://bitwarden.com/help/cli/), coloque em `~/.local/bin/bw` e rode
  `bw login` uma vez. Sem o `bw`, as senhas ficam no chaveiro do sistema, uma por sessão.
- **WinBox (MikroTik):** coloque o WinBox para Linux em `~/.local/bin/winbox` ou em
  `~/.local/opt/winbox/WinBox`. Por segurança, o noc-term passa para ele só o IP e o usuário; a senha é
  digitada no próprio WinBox.
- **Console serial (cabo USB):** dê permissão uma vez com o comando abaixo e depois saia e entre de novo
  na sessão do sistema:

```sh
sudo usermod -aG dialout $USER
```

## Problemas e sugestões

Abra uma [issue](../../issues) descrevendo:

- o que aconteceu;
- a saída de `noc-term --version`;
- a distribuição que você usa.

**Não cole senhas, IPs internos nem trechos de log com dados de cliente.**
