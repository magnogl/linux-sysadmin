# Hardening base: Ubuntu Server 24.04 (lab Proxmox)

Nov 28, 2026 · 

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

`unattended-upgrades` ("atualizações sem supervisão") instala sozinho os patches do repositório `noble-security`. `dpkg-reconfigure` (Debian package) refaz as perguntas de configuração do pacote; `-plow` mostra todas, inclusive as de prioridade baixa. Responda **Yes**. O arquivo final precisa ter `Update-Package-Lists "1"` e `Unattended-Upgrade "1"`.

### Passo 2: Hostname, fuso e sincronismo de hora

```bash
sudo hostnamectl set-hostname lab-docker01
sudo sed -i 's/^127.0.1.1.*/127.0.1.1 lab-docker01/' /etc/hosts
sudo timedatectl set-timezone America/Sao_Paulo
timedatectl
```

`hostnamectl` e `timedatectl` são os "control" do systemd para nome do host e data/hora. Esperado: `System clock synchronized: yes` e `NTP service: active`. Hora errada invalida correlação de logs e quebra certificados TLS (e o etcd do Kubernetes).

### Passo 3: Root bloqueado e sudo auditado

```bash
sudo passwd -S root
sudo passwd -l root
id labadm
```

`passwd -S` (status) deve mostrar `L` (locked): no Ubuntu o root já vem sem senha, o `-l` (lock) só garante. `id labadm` precisa listar o grupo `sudo`.

Crie a política do sudo com o `visudo` (vi + sudo: editor que valida a sintaxe antes de salvar; um sudoers quebrado tira o sudo de todo mundo):

```bash
sudo visudo -f /etc/sudoers.d/90-hardening
```

```
Defaults use_pty
Defaults logfile="/var/log/sudo.log"
Defaults timestamp_timeout=5
```

- `use_pty`: o comando roda em um terminal próprio, o que impede um processo executado como root de injetar comandos no seu terminal depois que termina
- `logfile`: todo uso de sudo vai para `/var/log/sudo.log`, além do `auth.log`
- `timestamp_timeout=5`: o sudo volta a pedir senha após 5 minutos (o padrão é 15)

Valide com `sudo visudo -c`; o esperado é `parsed OK` em todos os arquivos.

### Passo 4: SSH só por chave, sem root

Crie um grupo que define quem pode entrar por SSH. Depois é só incluir a conta `ansible` nele, sem mexer no sshd:

```bash
sudo groupadd sshusers
sudo usermod -aG sshusers labadm
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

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

`sshd -t` (test) só valida; `-T` (test extended) imprime a configuração que está valendo depois de juntar todos os arquivos. **Sem fechar a sessão atual**, abra uma nova no mRemoteNG. Do PowerShell, confirme que a senha foi recusada:

```powershell
ssh -o PubkeyAuthentication=no labadm@10.10.0.50
```

Esperado: `Permission denied (publickey)`.

### Passo 5: Firewall UFW

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp comment 'SSH'
sudo ufw logging low
sudo ufw enable
sudo ufw status verbose
```

`ufw` = Uncomplicated Firewall, uma interface simples sobre o nftables. A regra de SSH entra **antes** do `enable`; caso contrário, você se tranca para fora. `limit` bloqueia temporariamente o IP que abrir 6 ou mais conexões em 30 s. O `enable` avisa que pode derrubar sessões SSH; responda `y`.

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

`sysctl` = system control, ajusta parâmetros do kernel em tempo de execução. Aqui a ordem é a inversa do sshd: em `/etc/sysctl.d/` o **último** arquivo lido vence, por isso o prefixo `90`. Ficam de fora de propósito `net.ipv4.ip_forward` e `rp_filter`: Docker e Kubernetes dependem de forwarding ligado, e `rp_filter` estrito quebra plugins CNI.

### Passo 7: Serviços e portas desnecessários

```bash
sudo ss -tulpn
systemctl list-unit-files --type=service --state=enabled
```

`ss` = socket statistics (`-t` TCP, `-u` UDP, `-l` escutando, `-p` processo, `-n` numérico). Numa VM recém-instalada só deve haver a 22 (sshd) e a 53 em 127.0.0.53 (resolvedor local). Na VM do lab dá para remover dois itens com segurança:

```bash
sudo apt purge -y snapd && sudo apt-mark hold snapd
sudo systemctl disable --now multipathd.service multipathd.socket
```

O `multipathd` gerencia múltiplos caminhos para storage SAN, o que não existe num disco virtual do Proxmox.

### Passo 8: AppArmor e limite de logs

```bash
sudo aa-status | head -n 4
```

`aa` = AppArmor. Esperado: `apparmor module is loaded` e perfis em `enforce mode`. Ele já vem ativo no Ubuntu; o passo é só conferir.

O journal do systemd é persistente no Ubuntu. Limite o tamanho para não encher o disco de 32 GB:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=500M\n' | sudo tee /etc/systemd/journald.conf.d/90-limit.conf
sudo systemctl restart systemd-journald
journalctl --disk-usage
```

### Passo 9: Reboot e snapshot

```bash
sudo reboot
```

Depois que a VM voltar e o SSH por chave funcionar, no Proxmox: **Snapshots > Take Snapshot** com o nome `base-hardening`. É o ponto de retorno de todos os labs dessa VM.

## Ajustes por função da VM

### Host Docker

Porta publicada pelo Docker ignora o UFW. O Docker grava as próprias regras de NAT e FORWARD, que são avaliadas antes das cadeias do UFW. Um `docker run -p 8080:80` fica acessível da rede inteira mesmo com `default deny incoming`. Para publicar só localmente, use bind em loopback e acesse por túnel SSH:

```bash
docker run -d -p 127.0.0.1:8080:80 nginx
ssh -L 8080:127.0.0.1:8080 labadm@10.10.0.50   # no PC, depois abra http://localhost:8080
```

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

O `log-opts` impede que um container verboso encha o disco. O `live-restore` mantém os containers rodando durante um restart do daemon. O `no-new-privileges` bloqueia ganho de privilégio via SUID dentro do container; imagens que dependem de `sudo` internamente param de funcionar com ele.

O grupo `docker` equivale a root no host. Só o `labadm` entra nele.

### Nó Kubernetes (kubeadm)

O kubelet não sobe com swap ativo, e o Ubuntu instalado pela ISO cria `/swap.img`:

```bash
sudo swapoff -a
sudo sed -i '/swap.img/ s/^/#/' /etc/fstab
```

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

Para uma nota objetiva, rode o Lynis, auditor de hardening da CISOfy que está no repositório do Ubuntu:

```bash
sudo apt install -y lynis
sudo lynis audit system --quick
sudo grep -E 'hardening_index|warning\[\]' /var/log/lynis-report.dat
```

Anote o `hardening_index` da VM limpa e do baseline. A diferença mede o efeito deste procedimento, e os `warning[]` restantes indicam o próximo passo.

## Rollback

Se o SSH parar de aceitar a conexão, entre pelo **Console do Proxmox** com `labadm` e senha. O `PasswordAuthentication no` vale só para o sshd; o login local continua usando a senha. Depois desfaça a última mudança:

```bash
sudo mv /etc/ssh/sshd_config.d/00-hardening.conf /root/
sudo systemctl restart ssh
sudo ufw disable
```

Corrija o problema e volte os arquivos. Se a VM ficar inconsistente, use **Snapshots > Rollback** para a `base-limpa`.

## Opcionais

| Item | Função | Quando usar |
| --- | --- | --- |
| `fail2ban` | bane IPs com falhas repetidas lidas do log | SSH exposto fora da rede do lab; com login só por chave e `ufw limit` o ganho na LAN é pequeno |
| `auditd` | registra chamadas de sistema e acessos a arquivos sensíveis | estudos de detecção e forense da pós em segurança |
| AIDE | detecta alteração em arquivos do sistema por hash | VMs de longa duração, não as de lab descartável |
| Ubuntu Security Guide (`usg`) | aplica e audita o CIS Benchmark Level 1 ou 2 | comparar este baseline com o CIS; exige Ubuntu Pro, gratuito para até 5 máquinas pessoais |
