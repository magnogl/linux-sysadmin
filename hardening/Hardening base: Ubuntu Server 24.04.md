# Hardening base: Ubuntu Server 24.04 (lab Proxmox)

Nov 28, 2026 · @Magnum

## Objetivo e premissas

Baseline aplicado em toda VM Linux nova do lab, logo após a instalação e antes de qualquer serviço (Docker, Kubernetes etc.). Leva cerca de 15 minutos e deixa a VM sem login root, SSH só por chave, firewall ativo e atualizações de segurança automáticas.

| Item | Valor no lab |
| --- | --- |
| Sistema | Ubuntu Server 24.04 LTS |
| Hypervisor | Proxmox VE, bridge `vmbr0` |
| Rede | 10.10.0.0/24, gateway e DNS 10.10.0.1 |
| Usuário administrativo | `labadm` (grupo `sudo`) |
| Acesso | mRemoteNG via SSH com chave (Pageant) |
| Fuso horário | America/Sao\_Paulo |

O escopo é um lab: os controles foram escolhidos para não quebrar Docker e Kubernetes. Itens de ambiente corporativo (auditd, AIDE, CIS completo) estão em Opcionais.

## Pré-requisitos

- VM instalada com OpenSSH server e usuário `labadm` com sudo
- IP fixo configurado e SSH funcionando pelo mRemoteNG
- Chave SSH do PC já autorizada em `/home/labadm/.ssh/authorized_keys`
- Senha local forte para o `labadm`: é ela que entra pelo Console do Proxmox se o SSH falhar
- Console do Proxmox aberto em outra aba durante o Passo 4

Regra para não perder acesso: antes de desligar o login por senha, entre por SSH usando a chave e confirme no log `Accepted publickey`. Ao mexer no SSH ou no firewall, mantenha a sessão atual aberta e teste em uma sessão nova antes de fechar a antiga.

Para confirmar que a chave funciona:

```bash
sudo grep 'Accepted publickey' /var/log/auth.log | tail -n 3
```

## Passos

### Passo 1: Atualizar e ligar updates automáticos de segurança

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo apt update` | `sudo` (superuser do) executa como root. `apt` (Advanced Package Tool) com `update` baixa dos repositórios a lista atual de pacotes e versões | sem a lista nova o apt não enxerga as correções publicadas depois da ISO |
| `&&` | operador do shell: só roda o próximo comando se o anterior terminar sem erro | se o `update` falhar (rede, DNS), o upgrade não roda em cima de uma lista velha |
| `sudo apt full-upgrade -y` | instala todas as atualizações, inclusive as que precisam instalar ou remover pacotes (como um kernel novo); `-y` responde sim | o `upgrade` simples retém essas atualizações, e o kernel costuma ser justamente a correção de segurança |
| `sudo apt install -y unattended-upgrades` | garante que o pacote está instalado (no Server ele já vem) | mantém o passo válido numa imagem mínima que não o traga |
| `sudo dpkg-reconfigure -plow unattended-upgrades` | `dpkg` (Debian package) refaz as perguntas de configuração do pacote; `-plow` mostra todas, inclusive as de prioridade baixa. Responda **Yes** | é o que grava o `20auto-upgrades` e liga a execução diária |
| `cat /etc/apt/apt.conf.d/20auto-upgrades` | `cat` (concatenate) imprime o arquivo na tela | confirmar `Update-Package-Lists "1"` (atualiza a lista todo dia) e `Unattended-Upgrade "1"` (instala todo dia) |

Por padrão o `unattended-upgrades` instala só o que vem de `noble-security`. Correções de segurança entram sozinhas; mudanças de versão funcional continuam passando por você.

### Passo 2: Hostname, fuso e sincronismo de hora

```bash
sudo hostnamectl set-hostname lab-docker01
sudo sed -i 's/^127.0.1.1.*/127.0.1.1 lab-docker01/' /etc/hosts
sudo timedatectl set-timezone America/Sao_Paulo
timedatectl
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo hostnamectl set-hostname lab-docker01` | `hostnamectl` (host name control, do systemd) grava o nome em `/etc/hostname` e aplica na hora | o nome aparece no prompt, nos logs e no Proxmox; no Kubernetes ele vira o nome do nó e precisa ser único |
| `sudo sed -i 's/^127.0.1.1.*/127.0.1.1 lab-docker01/' /etc/hosts` | `sed` (stream editor) com `-i` (in place) edita o arquivo direto. `s/antigo/novo/` substitui; `^127.0.1.1.*` casa a linha inteira que começa com 127.0.1.1 | o Ubuntu resolve o próprio nome por essa linha; com o nome antigo, todo `sudo` demora e avisa `unable to resolve host` |
| `sudo timedatectl set-timezone America/Sao_Paulo` | `timedatectl` (time and date control) ajusta o fuso horário | logs no horário local facilitam cruzar eventos com o relógio do PC e do Proxmox |
| `timedatectl` | sem argumentos, mostra o status do relógio | confirmar `System clock synchronized: yes` e `NTP service: active` (serviço `systemd-timesyncd`) |

Hora errada invalida a correlação de logs e quebra certificados TLS e o etcd do Kubernetes.

### Passo 3: Root bloqueado e sudo auditado

```bash
sudo passwd -S root
sudo passwd -l root
id labadm
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo passwd -S root` | `passwd` (password) com `-S` (status) mostra o estado da conta: `L` = travada (locked), `P` = senha válida, `NP` = sem senha | confirmar que não existe senha de root utilizável |
| `sudo passwd -l root` | `-l` (lock) põe um `!` na frente do hash da senha em `/etc/shadow`, o que invalida qualquer senha | no Ubuntu o root já vem travado; o comando garante isso mesmo que alguém tenha definido uma senha antes |
| `id labadm` | mostra UID, GID e os grupos do usuário | o grupo `sudo` dá poder administrativo ao `labadm`; sem ele, travar o root deixa a VM sem administrador |

Com o root travado, toda ação administrativa passa pelo sudo e fica registrada com o nome de quem executou. Uma conta root compartilhada não deixa esse rastro.

Crie a política do sudo num arquivo à parte em `/etc/sudoers.d/`:

```bash
sudo visudo -f /etc/sudoers.d/90-hardening
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo visudo -f /etc/sudoers.d/90-hardening` | `visudo` (vi + sudo) abre o arquivo num editor (no Ubuntu, o nano) e valida a sintaxe ao salvar; `-f` (file) indica qual arquivo | um sudoers com erro tira o sudo de todo mundo, e com o root travado isso trancaria a VM. Um arquivo separado em `sudoers.d` não é sobrescrito quando o pacote `sudo` atualiza o `/etc/sudoers` |

Conteúdo do arquivo:

```
Defaults use_pty
Defaults logfile="/var/log/sudo.log"
Defaults timestamp_timeout=5
```

- `use_pty`: o comando roda em um terminal próprio, o que impede um processo executado como root de injetar comandos no seu terminal depois que termina
- `logfile`: todo uso de sudo vai para `/var/log/sudo.log`, além do `auth.log`
- `timestamp_timeout=5`: o sudo volta a pedir senha após 5 minutos (o padrão é 15)

Valide com `sudo visudo -c`: o `-c` (check) relê o `/etc/sudoers` e tudo em `sudoers.d` sem abrir editor. O esperado é `parsed OK` em cada arquivo.

### Passo 4: SSH só por chave, sem root

Crie um grupo que define quem pode entrar por SSH. Depois é só incluir a conta `ansible` nele, sem mexer no sshd:

```bash
sudo groupadd sshusers
sudo usermod -aG sshusers labadm
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo groupadd sshusers` | `groupadd` (group add) cria o grupo local `sshusers` | a diretiva `AllowGroups` do sshd vai liberar só quem estiver nele |
| `sudo usermod -aG sshusers labadm` | `usermod` (user modify): `-G` define grupos suplementares e `-a` (append) acrescenta sem remover os atuais | sem o `-a`, o `labadm` sairia do grupo `sudo` e a VM ficaria sem administrador |
| `sudo nano /etc/ssh/sshd_config.d/00-hardening.conf` | abre (ou cria) o arquivo no editor nano | arquivo separado: atualizações do `openssh-server` não o sobrescrevem, e desfazer é só mover o arquivo |

Conteúdo do arquivo:

```
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
AllowGroups sshusers
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowAgentForwarding no
```

O nome começa com `00` por um motivo: o `sshd` usa o **primeiro** valor que encontra para cada diretiva, e os arquivos de `sshd_config.d/` são lidos em ordem alfabética antes do `sshd_config`. Um `99-hardening.conf` perderia para o `50-cloud-init.conf` que o instalador cria (que pode ter `PasswordAuthentication yes`).

| Diretiva | Efeito |
| --- | --- |
| `PermitRootLogin no` | root não entra por SSH nem com chave |
| `PasswordAuthentication no` + `KbdInteractiveAuthentication no` | fecha as duas formas de login por senha |
| `AllowGroups sshusers` | só membros do grupo autenticam; qualquer outra conta é recusada |
| `MaxAuthTries 3` | derruba a conexão após 3 tentativas |
| `LoginGraceTime 30` | 30 s para concluir o login |
| `ClientAliveInterval 300` + `CountMax 2` | encerra sessão sem resposta após cerca de 10 min |
| `X11Forwarding no`, `AllowAgentForwarding no` | remove canais que não são usados no lab |

`AllowTcpForwarding` ficou liberado de propósito: túnel SSH é útil para abrir dashboards do Kubernetes sem expor portas.

Teste a sintaxe, reinicie e confira a configuração efetiva:

```bash
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|allowgroups|maxauthtries)'
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo sshd -t` | `sshd` (SSH daemon) com `-t` (test) valida a sintaxe de todos os arquivos e sai sem alterar nada | um erro de sintaxe impede o sshd de subir no restart e derruba o acesso remoto |
| `&& sudo systemctl restart ssh` | `systemctl` (system control) reinicia o serviço `ssh`, só se o teste passou | aplica a configuração nova; sessões já abertas continuam vivas |
| `sudo sshd -T \| grep -Ei '...'` | `-T` (test extended) imprime a configuração efetiva depois de juntar todos os arquivos. `grep` (global regular expression print) filtra as linhas: `-E` ativa regex estendida para usar `(a\|b)`, `-i` ignora maiúsculas | confere o valor que vale de fato, e não o que está escrito num arquivo que pode ter sido sobreposto |

**Sem fechar a sessão atual**, abra uma nova no mRemoteNG. Se a nova entrar, a configuração está certa. Se falhar, a sessão antiga é sua saída para corrigir. Depois, do PowerShell, confirme que a senha foi recusada:

```powershell
ssh -o PubkeyAuthentication=no labadm@10.10.0.50
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `ssh -o PubkeyAuthentication=no labadm@10.10.0.50` | o cliente OpenSSH do Windows conecta com `-o` (option) desligando o uso de chave, então só resta tentar senha | prova, pelo lado de fora, que o servidor recusa senha |

Esperado: `Permission denied (publickey)`. A mensagem lista `publickey` como único método aceito.

### Passo 5: Firewall UFW

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp comment 'SSH'
sudo ufw logging low
sudo ufw enable
sudo ufw status verbose
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo ufw default deny incoming` | `ufw` (Uncomplicated Firewall, interface simples sobre o nftables) define a política padrão de entrada como descartar | tudo que não for liberado explicitamente fica fechado; um serviço instalado depois não fica exposto por acidente |
| `sudo ufw default allow outgoing` | define a política padrão de saída como permitir | a VM precisa sair para apt, NTP, DNS e registries de imagens |
| `sudo ufw limit 22/tcp comment 'SSH'` | libera a porta 22/TCP com limitação de taxa; `comment` grava o motivo na regra | o `limit` bloqueia temporariamente o IP que abrir 6 ou mais conexões em 30 s, o que corta força bruta |
| `sudo ufw logging low` | registra pacotes bloqueados em `/var/log/ufw.log`, em nível baixo | dá visibilidade de varreduras sem encher o disco |
| `sudo ufw enable` | ativa o firewall agora e no boot. Avisa que pode derrubar sessões SSH; responda `y` | a regra da 22 já existe, então a sessão atual continua. Por isso a ordem: regra antes do `enable` |
| `sudo ufw status verbose` | mostra as políticas padrão, o nível de log e as regras | conferir `Status: active`, `deny (incoming)` e a 22/tcp em `LIMIT IN` |

### Passo 6: Parâmetros de kernel (sysctl)

```bash
sudo nano /etc/sysctl.d/90-hardening.conf
```

```
# Não aceitar nem enviar redirecionamentos ICMP
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.secure_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv6.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
# Recusar pacotes com rota definida pela origem
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0
# Registrar pacotes com endereço de origem impossível
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1
# Esconder endereços do kernel e restringir dmesg e core dumps de SUID
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
fs.suid_dumpable = 0
```

```bash
sudo sysctl --system
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo nano /etc/sysctl.d/90-hardening.conf` | cria o arquivo de parâmetros do kernel | tudo em `/etc/sysctl.d/` é carregado a cada boot. Aqui vale o **último** arquivo lido (o inverso do sshd), por isso o prefixo `90`, que vence os padrões do sistema |
| `sudo sysctl --system` | `sysctl` (system control) relê todos os arquivos de configuração em ordem e aplica os valores no kernel em execução | aplica sem reboot e imprime cada valor carregado, o que já serve de conferência |

| Parâmetro | O que faz | Por quê |
| --- | --- | --- |
| `accept_redirects = 0` | ignora mensagens ICMP Redirect, que pedem para o host trocar a rota | um atacante na mesma rede usaria redirect para passar o tráfego por ele (man-in-the-middle) |
| `secure_redirects = 0` | ignora redirects mesmo quando parecem vir do gateway | o endereço do gateway pode ser forjado |
| `send_redirects = 0` | a VM não envia redirects | quem anuncia rota é roteador; Docker e Kubernetes roteiam internamente e não devem anunciar nada na LAN |
| `accept_source_route = 0` | recusa pacotes que trazem o caminho definido pela origem | source routing permite contornar firewall e filtros de rota |
| `log_martians = 1` | registra pacotes com origem impossível (ex.: 127.x chegando pela rede) | é sinal de spoofing ou de rede mal configurada |
| `kernel.kptr_restrict = 2` | esconde endereços de memória do kernel em `/proc` para todos, inclusive root | esses endereços ajudam exploits a contornar o KASLR (aleatorização do kernel na memória) |
| `kernel.dmesg_restrict = 1` | só root lê o buffer do kernel (`dmesg`) | o buffer vaza endereços e detalhes de hardware. Já é o padrão do Ubuntu; fica explícito para auditoria |
| `fs.suid_dumpable = 0` | programas SUID não geram core dump | o dump de um processo privilegiado pode conter senhas e chaves que estavam na memória |

Cada parâmetro de rede aparece duas vezes: `all` vale para as interfaces que já existem, e `default`, para as criadas depois (como `docker0` e as `veth` dos containers). Ficam de fora de propósito `net.ipv4.ip_forward` e `rp_filter`: Docker e Kubernetes dependem de forwarding ligado, e `rp_filter` estrito quebra plugins CNI.

### Passo 7: Serviços e portas desnecessários

```bash
sudo ss -tulpn
systemctl list-unit-files --type=service --state=enabled
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo ss -tulpn` | `ss` (socket statistics) lista os sockets: `-t` TCP, `-u` UDP, `-l` só os que escutam, `-p` processo dono, `-n` números em vez de nomes | cada porta escutando é superfície de ataque; o inventário mostra o que realmente precisa existir |
| `systemctl list-unit-files --type=service --state=enabled` | lista os serviços configurados para subir no boot | serviço habilitado e sem uso consome RAM e pode ser explorado |

Numa VM recém-instalada só deve haver a 22 (sshd) e a 53 em 127.0.0.53, o resolvedor local do `systemd-resolved`, acessível só de dentro da VM. Na VM do lab dá para remover dois itens com segurança:

```bash
sudo apt purge -y snapd && sudo apt-mark hold snapd
sudo systemctl disable --now multipathd.service multipathd.socket
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo apt purge -y snapd` | `purge` remove o pacote junto com os arquivos de configuração (o `remove` deixaria a configuração) | o snapd é um daemon que roda como root e atualiza pacotes snap sozinho; nada do lab usa snap |
| `&& sudo apt-mark hold snapd` | `apt-mark` marca o pacote como retido (hold) | impede que outro pacote traga o snapd de volta como dependência num upgrade |
| `sudo systemctl disable --now multipathd.service multipathd.socket` | `disable` tira do boot e `--now` também para agora. O `.socket` sai junto para o serviço não ser religado por ativação via socket | o multipathd gerencia múltiplos caminhos para storage SAN, o que não existe num disco virtual do Proxmox |

### Passo 8: AppArmor e limite de logs

```bash
sudo aa-status | head -n 4
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo aa-status \| head -n 4` | `aa-status` (AppArmor status) mostra se o módulo está carregado e quantos perfis estão em modo enforce ou complain. O `\|` (pipe) passa a saída para o `head`, que mostra só as `-n 4` primeiras linhas | o AppArmor confina programas (sshd, containers Docker) ao que o perfil permite: mesmo invadido, o processo fica limitado. Já vem ativo, o passo só confere |

Esperado: `apparmor module is loaded` e perfis em `enforce mode`.

O journal do systemd é persistente no Ubuntu. Limite o tamanho para não encher o disco de 32 GB:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=500M\n' | sudo tee /etc/systemd/journald.conf.d/90-limit.conf
sudo systemctl restart systemd-journald
journalctl --disk-usage
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo mkdir -p /etc/systemd/journald.conf.d` | `mkdir` (make directory) cria a pasta; `-p` (parents) não dá erro se ela já existir | o journald lê ajustes de arquivos nessa pasta, sem precisar editar o `journald.conf` original |
| `printf '[Journal]\nSystemMaxUse=500M\n' \| sudo tee .../90-limit.conf` | `printf` (print formatted) gera o texto, com `\n` virando quebra de linha; `tee` grava o que recebe no arquivo, rodando como root | um `sudo printf ... > arquivo` falharia, porque o redirecionamento `>` é feito pelo seu shell sem root. `SystemMaxUse` limita o journal a 500 MB |
| `sudo systemctl restart systemd-journald` | reinicia o serviço de logs | aplica o limite novo |
| `journalctl --disk-usage` | `journalctl` (journal control) mostra quanto disco o journal ocupa | confirma que ficou abaixo de 500 MB |

### Passo 9: Reboot e snapshot

```bash
sudo reboot
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo reboot` | reinicia a VM | carrega o kernel novo do Passo 1 e prova que SSH, firewall e sysctl sobem sozinhos no boot, sem depender de nada feito à mão |

Depois que a VM voltar e o SSH por chave funcionar, no Proxmox: **Snapshots > Take Snapshot** com o nome `base-hardening`. É o ponto de retorno de todos os labs dessa VM.

## Ajustes por função da VM

### Host Docker

Porta publicada pelo Docker ignora o UFW. O Docker grava as próprias regras de NAT e FORWARD, que são avaliadas antes das cadeias do UFW. Um `docker run -p 8080:80` fica acessível da rede inteira mesmo com `default deny incoming`. Para publicar só localmente, use bind em loopback e acesse por túnel SSH:

```bash
docker run -d -p 127.0.0.1:8080:80 nginx
ssh -L 8080:127.0.0.1:8080 labadm@10.10.0.50   # no PC, depois abra http://localhost:8080
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `docker run -d -p 127.0.0.1:8080:80 nginx` | `run` cria e inicia um container; `-d` (detached) roda em segundo plano; `-p IP:porta_host:porta_container` publica a porta 80 do container só no loopback da VM | o Docker não publica na rede, então o desvio do UFW não expõe nada |
| `ssh -L 8080:127.0.0.1:8080 labadm@10.10.0.50` | rodado no PC: `-L` (local forward) abre a 8080 do PC e encaminha pelo túnel SSH até 127.0.0.1:8080 da VM | acesso pelo navegador sem abrir porta no firewall, com o tráfego cifrado dentro do SSH |

Padrões do daemon em `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" },
  "live-restore": true,
  "no-new-privileges": true
}
```

```bash
sudo systemctl restart docker
docker info | grep -Ei 'logging driver|live restore'
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo systemctl restart docker` | reinicia o daemon `dockerd` | o `daemon.json` só é lido na inicialização |
| `docker info \| grep -Ei 'logging driver\|live restore'` | `docker info` mostra a configuração do daemon; o `grep` filtra as duas linhas de interesse | confirma `Logging Driver: json-file` e `Live Restore Enabled: true` |

O `log-opts` impede que um container verboso encha o disco. O `live-restore` mantém os containers rodando durante um restart do daemon. O `no-new-privileges` bloqueia ganho de privilégio via SUID dentro do container; imagens que dependem de `sudo` internamente param de funcionar com ele.

O grupo `docker` equivale a root no host. Só o `labadm` entra nele.

### Nó Kubernetes (kubeadm)

O kubelet não sobe com swap ativo, e o Ubuntu instalado pela ISO cria `/swap.img`:

```bash
sudo swapoff -a
sudo sed -i '/swap.img/ s/^/#/' /etc/fstab
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo swapoff -a` | desliga agora todas (`-a`, all) as áreas de swap | o kubelet recusa iniciar com swap ativo, porque o agendamento de pods conta com a RAM real do nó |
| `sudo sed -i '/swap.img/ s/^/#/' /etc/fstab` | na linha que contém `swap.img`, troca o início da linha (`^`) por `#`, comentando a linha | o `fstab` (file systems table) é lido no boot; sem comentar, o swap volta no próximo reboot |

Os parâmetros exigidos pelo Kubernetes (`br_netfilter`, `ip_forward = 1`) ficam num arquivo próprio, `/etc/sysctl.d/99-kubernetes.conf`. Ele é lido depois do `90-hardening.conf` e não conflita com ele.

Portas a liberar no UFW, sempre restritas à rede do lab (`sudo ufw allow from 10.10.0.0/24 to any port <porta> proto <proto>`):

| Nó | Porta | Proto | Componente |
| --- | --- | --- | --- |
| Control plane | 6443 | TCP | kube-apiserver |
| Control plane | 2379-2380 | TCP | etcd |
| Control plane | 10257 | TCP | kube-controller-manager |
| Control plane | 10259 | TCP | kube-scheduler |
| Todos | 10250 | TCP | kubelet |
| Todos | 10256 | TCP | kube-proxy (health) |
| Workers | 30000-32767 | TCP | Services NodePort |
| Todos | 179 | TCP | Calico (BGP) |
| Todos | 4789 | UDP | Calico (VXLAN) |

No comando de liberação, `allow from 10.10.0.0/24` aceita só origem na rede do lab, `to any port` vale para qualquer IP da VM e `proto` fixa TCP ou UDP. A restrição importa porque essas portas dão controle do cluster: o kubelet na 10250, por exemplo, executa comandos dentro dos pods.

Se pods em nós diferentes não se comunicarem, o primeiro suspeito é a política de FORWARD do UFW (`DEFAULT_FORWARD_POLICY` em `/etc/default/ufw`). O tutorial do kubeadm detalha esse ajuste.

## Verificação final

Rode após o reboot do Passo 9. Todos os itens precisam bater antes do snapshot `base-hardening`.

| Controle | Comando | Esperado |
| --- | --- | --- |
| Updates automáticos | `systemctl is-enabled unattended-upgrades` | `enabled` |
| Hora sincronizada | `timedatectl show -p NTPSynchronized` | `NTPSynchronized=yes` |
| Root bloqueado | `sudo passwd -S root` | segundo campo `L` |
| Sudo válido | `sudo visudo -c` | `parsed OK` |
| Root fora do SSH | `sudo sshd -T \| grep permitrootlogin` | `permitrootlogin no` |
| SSH sem senha | `sudo sshd -T \| grep passwordauthentication` | `passwordauthentication no` |
| Grupo do SSH | `sudo sshd -T \| grep allowgroups` | `allowgroups sshusers` |
| Firewall | `sudo ufw status` | `Status: active`, só a 22/tcp em LIMIT |
| Kernel | `sysctl net.ipv4.conf.all.accept_redirects kernel.kptr_restrict` | `0` e `2` |
| Portas | `sudo ss -tulpn` | só 22 e 127.0.0.53:53 |
| AppArmor | `sudo aa-status --enabled && echo ok` | `ok` |
| Journal | `journalctl --disk-usage` | abaixo de 500M |

Os comandos novos da tabela são versões de conferência dos que você já usou. `systemctl is-enabled` responde só `enabled` ou `disabled`, sem a saída longa do `status`. `timedatectl show -p NTPSynchronized` imprime uma única propriedade (`-p`, property) em formato chave=valor, fácil de usar em script. `aa-status --enabled` não imprime nada e só devolve código de saída 0 se o AppArmor estiver ativo; o `&& echo ok` transforma esse código em texto visível. Esse formato é o mesmo que um script de automação usa para validar o hardening.

Para uma nota objetiva, rode o Lynis, auditor de hardening da CISOfy que está no repositório do Ubuntu:

```bash
sudo apt install -y lynis
sudo lynis audit system --quick
sudo grep -E 'hardening_index|warning\[\]' /var/log/lynis-report.dat
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo apt install -y lynis` | instala o Lynis | auditor open source que testa centenas de controles de hardening e gera um índice de 0 a 100 |
| `sudo lynis audit system --quick` | `audit system` roda a auditoria do host; `--quick` não pausa entre as seções | mede o resultado de forma objetiva e repetível, em vez de depender de conferência visual |
| `sudo grep -E 'hardening_index\|warning\[\]' /var/log/lynis-report.dat` | filtra do relatório só o índice e os avisos; o `\[\]` escapa os colchetes, que na regex teriam outro significado | o relatório completo é longo; essas linhas dizem a nota e o que ainda falta corrigir |

Anote o `hardening_index` da VM limpa e do baseline. A diferença mede o efeito deste procedimento, e os `warning[]` restantes indicam o próximo passo.

## Rollback

Se o SSH parar de aceitar a conexão, entre pelo **Console do Proxmox** com `labadm` e senha. O `PasswordAuthentication no` vale só para o sshd; o login local continua usando a senha. Depois desfaça a última mudança:

```bash
sudo mv /etc/ssh/sshd_config.d/00-hardening.conf /root/
sudo systemctl restart ssh
sudo ufw disable
```

| Comando | O que faz | Por quê |
| --- | --- | --- |
| `sudo mv /etc/ssh/sshd_config.d/00-hardening.conf /root/` | `mv` (move) tira o arquivo da pasta lida pelo sshd e guarda em `/root` | o sshd volta à configuração anterior, e o arquivo continua disponível para correção |
| `sudo systemctl restart ssh` | reinicia o sshd | aplica a remoção |
| `sudo ufw disable` | desativa o firewall agora e no boot, mantendo as regras salvas | descarta o firewall como causa; `sudo ufw enable` reativa com as mesmas regras |

Corrija o problema e volte os arquivos. Se a VM ficar inconsistente, use **Snapshots > Rollback** para a `base-limpa`.

## Opcionais

| Item | Função | Quando usar |
| --- | --- | --- |
| `fail2ban` | bane IPs com falhas repetidas lidas do log | SSH exposto fora da rede do lab; com login só por chave e `ufw limit` o ganho na LAN é pequeno |
| `auditd` | registra chamadas de sistema e acessos a arquivos sensíveis | estudos de detecção e forense da pós em segurança |
| AIDE | detecta alteração em arquivos do sistema por hash | VMs de longa duração, não as de lab descartável |
| Ubuntu Security Guide (`usg`) | aplica e audita o CIS Benchmark Level 1 ou 2 | comparar este baseline com o CIS; exige Ubuntu Pro, gratuito para até 5 máquinas pessoais |
