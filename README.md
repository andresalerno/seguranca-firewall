## Exercícios UFW vs. iptables

Para cada exercício abaixo, forneça os dois comandos:

1. O comando usando UFW
2. O comando (ou comandos) equivalente usando iptables

## Conceitos iniciais

Os comandos UFW e iptables são ferramentas de firewall no Linux, mas elas têm abordagens e funcionalidades diferentes. Ambos são usados para gerenciar as regras de filtragem de tráfego de rede no sistema, mas com uma diferença significativa na facilidade de uso e flexibilidade.

### 1. UFW (Uncomplicated Firewall)

**Função principal:** O **UFW** é uma ferramenta de gerenciamento de firewall simplificada para o iptables, projetada para ser fácil de usar, especialmente em sistemas que não exigem configurações complexas. Ele oferece uma interface simplificada para configurar regras de firewall, permitindo que o usuário gerencie de maneira simples quais conexões de rede são permitidas ou bloqueadas.

**Objetivo:** Tornar o uso de iptables mais acessível e fácil de entender para os administradores de sistemas que não precisam de configurações avançadas de firewall.

#### Características principais:

- Regras básicas de permitir/negociar tráfego de entrada e saída.

- Simplicidade na configuração de regras para serviços comuns (como SSH, HTTP, etc.).

- Configuração por linha de comando com comandos simples como sudo ufw allow ssh ou sudo ufw deny 80.

### iptables

**Função principal:** O iptables é uma ferramenta de filtragem de pacotes mais poderosa e flexível, oferecendo um controle detalhado e avançado sobre o tráfego de rede. Com ele, o administrador pode definir regras de firewall mais complexas, controlando o tráfego em vários níveis, como o protocolo, a interface, o endereço IP, o tipo de tráfego e muito mais.

**Objetivo:** Proporcionar controle granular sobre as conexões de rede, com regras complexas, incluindo manipulação de pacotes de entrada, saída e encaminhados, controle de NAT (Network Address Translation), e muito mais.

#### Características principais:

- Alta flexibilidade e granularidade: Você pode configurar regras específicas com base em endereços IP, portas, protocolos, interfaces de rede, etc.

- Suporta regras de tráfego de entrada, saída e encaminhamento.

- Controle de NAT, mascaramento de IP, e encaminhamento de pacotes.

- Requer mais conhecimento técnico para configurar as regras de forma eficiente.


Parte 1: Verificação e Políticas Padrão (Exercícios 1-4)

1. Verificar Status:
Como verificar o status atual do firewall e quais regras estão ativas? (em UFW e
iptables).


```python
# No UFW (Uncomplicated Firewall)
!sudo ufw status
```

    Status: active
    
    To                         Action      From
    --                         ------      ----
    22/tcp                     ALLOW       Anywhere                  
    80/tcp                     ALLOW       Anywhere                  
    8080/tcp                   ALLOW       Anywhere                  
    53/udp                     ALLOW       Anywhere                  
    22/tcp (v6)                ALLOW       Anywhere (v6)             
    80/tcp (v6)                ALLOW       Anywhere (v6)             
    8080/tcp (v6)              ALLOW       Anywhere (v6)             
    53/udp (v6)                ALLOW       Anywhere (v6)             
    


2. Habilitar e Desabilitar:
Como habilitar o UFW? E como desabilitar?
Por que iptables não tem um comando enable/disable simples? O que fazer em vez
disso?



```python
# habilitar
!sudo ufw enable
```

    Firewall is active and enabled on system startup



```python
!sudo ufw status
```

    Status: active



```python
!sudo ufw disable
```

    Firewall stopped and disabled on system startup



```python
!sudo ufw status
```

    Status: inactive



```python
!sudo ufw enable
```

    Firewall is active and enabled on system startup



```python
# iptables
!sudo iptables -L
```

    Chain INPUT (policy DROP)
    target     prot opt source               destination         
    ufw-before-logging-input  all  --  anywhere             anywhere            
    ufw-before-input  all  --  anywhere             anywhere            
    ufw-after-input  all  --  anywhere             anywhere            
    ufw-after-logging-input  all  --  anywhere             anywhere            
    ufw-reject-input  all  --  anywhere             anywhere            
    ufw-track-input  all  --  anywhere             anywhere            
    
    Chain FORWARD (policy DROP)
    target     prot opt source               destination         
    ufw-before-logging-forward  all  --  anywhere             anywhere            
    ufw-before-forward  all  --  anywhere             anywhere            
    ufw-after-forward  all  --  anywhere             anywhere            
    ufw-after-logging-forward  all  --  anywhere             anywhere            
    ufw-reject-forward  all  --  anywhere             anywhere            
    ufw-track-forward  all  --  anywhere             anywhere            
    
    Chain OUTPUT (policy ACCEPT)
    target     prot opt source               destination         
    ufw-before-logging-output  all  --  anywhere             anywhere            
    ufw-before-output  all  --  anywhere             anywhere            
    ufw-after-output  all  --  anywhere             anywhere            
    ufw-after-logging-output  all  --  anywhere             anywhere            
    ufw-reject-output  all  --  anywhere             anywhere            
    ufw-track-output  all  --  anywhere             anywhere            
    
    Chain ufw-after-forward (1 references)
    target     prot opt source               destination         
    
    Chain ufw-after-input (1 references)
    target     prot opt source               destination         
    ufw-skip-to-policy-input  udp  --  anywhere             anywhere             udp dpt:netbios-ns
    ufw-skip-to-policy-input  udp  --  anywhere             anywhere             udp dpt:netbios-dgm
    ufw-skip-to-policy-input  tcp  --  anywhere             anywhere             tcp dpt:netbios-ssn
    ufw-skip-to-policy-input  tcp  --  anywhere             anywhere             tcp dpt:microsoft-ds
    ufw-skip-to-policy-input  udp  --  anywhere             anywhere             udp dpt:bootps
    ufw-skip-to-policy-input  udp  --  anywhere             anywhere             udp dpt:bootpc
    ufw-skip-to-policy-input  all  --  anywhere             anywhere             ADDRTYPE match dst-type BROADCAST
    
    Chain ufw-after-logging-forward (1 references)
    target     prot opt source               destination         
    LOG        all  --  anywhere             anywhere             limit: avg 3/min burst 10 LOG level warn prefix "[UFW BLOCK] "
    
    Chain ufw-after-logging-input (1 references)
    target     prot opt source               destination         
    LOG        all  --  anywhere             anywhere             limit: avg 3/min burst 10 LOG level warn prefix "[UFW BLOCK] "
    
    Chain ufw-after-logging-output (1 references)
    target     prot opt source               destination         
    
    Chain ufw-after-output (1 references)
    target     prot opt source               destination         
    
    Chain ufw-before-forward (1 references)
    target     prot opt source               destination         
    ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
    ACCEPT     icmp --  anywhere             anywhere             icmp destination-unreachable
    ACCEPT     icmp --  anywhere             anywhere             icmp time-exceeded
    ACCEPT     icmp --  anywhere             anywhere             icmp parameter-problem
    ACCEPT     icmp --  anywhere             anywhere             icmp echo-request
    ufw-user-forward  all  --  anywhere             anywhere            
    
    Chain ufw-before-input (1 references)
    target     prot opt source               destination         
    ACCEPT     all  --  anywhere             anywhere            
    ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
    ufw-logging-deny  all  --  anywhere             anywhere             ctstate INVALID
    DROP       all  --  anywhere             anywhere             ctstate INVALID
    ACCEPT     icmp --  anywhere             anywhere             icmp destination-unreachable
    ACCEPT     icmp --  anywhere             anywhere             icmp time-exceeded
    ACCEPT     icmp --  anywhere             anywhere             icmp parameter-problem
    ACCEPT     icmp --  anywhere             anywhere             icmp echo-request
    ACCEPT     udp  --  anywhere             anywhere             udp spt:bootps dpt:bootpc
    ufw-not-local  all  --  anywhere             anywhere            
    ACCEPT     udp  --  anywhere             mdns.mcast.net       udp dpt:mdns
    ACCEPT     udp  --  anywhere             239.255.255.250      udp dpt:1900
    ufw-user-input  all  --  anywhere             anywhere            
    
    Chain ufw-before-logging-forward (1 references)
    target     prot opt source               destination         
    
    Chain ufw-before-logging-input (1 references)
    target     prot opt source               destination         
    
    Chain ufw-before-logging-output (1 references)
    target     prot opt source               destination         
    
    Chain ufw-before-output (1 references)
    target     prot opt source               destination         
    ACCEPT     all  --  anywhere             anywhere            
    ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
    ufw-user-output  all  --  anywhere             anywhere            
    
    Chain ufw-logging-allow (0 references)
    target     prot opt source               destination         
    LOG        all  --  anywhere             anywhere             limit: avg 3/min burst 10 LOG level warn prefix "[UFW ALLOW] "
    
    Chain ufw-logging-deny (2 references)
    target     prot opt source               destination         
    RETURN     all  --  anywhere             anywhere             ctstate INVALID limit: avg 3/min burst 10
    LOG        all  --  anywhere             anywhere             limit: avg 3/min burst 10 LOG level warn prefix "[UFW BLOCK] "
    
    Chain ufw-not-local (1 references)
    target     prot opt source               destination         
    RETURN     all  --  anywhere             anywhere             ADDRTYPE match dst-type LOCAL
    RETURN     all  --  anywhere             anywhere             ADDRTYPE match dst-type MULTICAST
    RETURN     all  --  anywhere             anywhere             ADDRTYPE match dst-type BROADCAST
    ufw-logging-deny  all  --  anywhere             anywhere             limit: avg 3/min burst 10
    DROP       all  --  anywhere             anywhere            
    
    Chain ufw-reject-forward (1 references)
    target     prot opt source               destination         
    
    Chain ufw-reject-input (1 references)
    target     prot opt source               destination         
    
    Chain ufw-reject-output (1 references)
    target     prot opt source               destination         
    
    Chain ufw-skip-to-policy-forward (0 references)
    target     prot opt source               destination         
    DROP       all  --  anywhere             anywhere            
    
    Chain ufw-skip-to-policy-input (7 references)
    target     prot opt source               destination         
    DROP       all  --  anywhere             anywhere            
    
    Chain ufw-skip-to-policy-output (0 references)
    target     prot opt source               destination         
    ACCEPT     all  --  anywhere             anywhere            
    
    Chain ufw-track-forward (1 references)
    target     prot opt source               destination         
    
    Chain ufw-track-input (1 references)
    target     prot opt source               destination         
    
    Chain ufw-track-output (1 references)
    target     prot opt source               destination         
    ACCEPT     tcp  --  anywhere             anywhere             ctstate NEW
    ACCEPT     udp  --  anywhere             anywhere             ctstate NEW
    
    Chain ufw-user-forward (1 references)
    target     prot opt source               destination         
    
    Chain ufw-user-input (1 references)
    target     prot opt source               destination         
    
    Chain ufw-user-limit (0 references)
    target     prot opt source               destination         
    LOG        all  --  anywhere             anywhere             limit: avg 3/min burst 5 LOG level warn prefix "[UFW LIMIT BLOCK] "
    REJECT     all  --  anywhere             anywhere             reject-with icmp-port-unreachable
    
    Chain ufw-user-limit-accept (0 references)
    target     prot opt source               destination         
    ACCEPT     all  --  anywhere             anywhere            
    
    Chain ufw-user-logging-forward (0 references)
    target     prot opt source               destination         
    
    Chain ufw-user-logging-input (0 references)
    target     prot opt source               destination         
    
    Chain ufw-user-logging-output (0 references)
    target     prot opt source               destination         
    
    Chain ufw-user-output (1 references)
    target     prot opt source               destination         


3. Política Padrão (Entrada):
Como configurar a política padrão para negar (DROP/DENY) todo o tráfego que entra
(INPUT)?


```python
!sudo ufw default deny incoming
```

    Default incoming policy changed to 'deny'
    (be sure to update your rules accordingly)


4. Política Padrão (Saída):
Como configurar a política padrão para permitir (ALLOW) todo o tráfego que sai (OUTPUT)?


```python
!sudo ufw default allow outgoing
```

    Default outgoing policy changed to 'allow'
    (be sure to update your rules accordingly)



```python
!sudo iptables -P OUTPUT ACCEPT
```

Parte 2: Liberação Básica por Porta/Protocolo (Exercícios 5-9)

5. Liberar SSH (TCP):
Como permitir conexões de entrada na porta 22/tcp (SSH)?


```python
# ufw
!sudo ufw allow 22/tcp
```

    Skipping adding existing rule
    Skipping adding existing rule (v6)



```python
# iptables
!sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

6. Liberar HTTP (TCP):
Como permitir conexões de entrada na porta 80/tcp (HTTP)?


```python
!sudo ufw allow 80/tcp
```

    Rule added
    Rule added (v6)



```python
!sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
```

7. Liberar TCP Porta Alta:
Como permitir conexões de entrada na porta 8080/tcp (uma porta comum para aplicações web/API)?


```python
!sudo ufw allow 8080/tcp
```

    Rule added
    Rule added (v6)



```python
!sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
```

8. Liberar DNS (UDP): Como permitir conexões de entrada na porta 53/udp (DNS)?


```python
!sudo ufw allow 53/udp
```

    Rule added
    Rule added (v6)



```python
!sudo iptables -A INPUT -p udp --dport 53 -j ACCEPT
```

9. Regras Essenciais (iptables):
Como permitir todo o tráfego na interface de loopback (lo)?
Como permitir o tráfego de conexões já estabelecidas (ESTABLISHED,RELATED)?


```python
!sudo ufw allow in on lo
```

    Rule added
    Rule added (v6)



```python
!sudo iptables -A INPUT -i lo -j ACCEPT
```


```python
!sudo iptables -A OUTPUT -o lo -j ACCEPT
```

Parte 3: Bloqueio e Rejeição (Exercícios 10-12)

10. Bloquear Porta (Deny/Drop):
Como negar (DENY/DROP) explicitamente o tráfego de entrada na porta 3306/tcp (MySQL), fazendo o pacote desaparecer?


```python
!sudo ufw deny 3306/tcp
```

    Rule added
    Rule added (v6)



```python
!sudo iptables -A INPUT -p tcp --dport 3306 -j DROP
```

11. Rejeitar Porta (Reject):
Como rejeitar (REJECT) explicitamente o tráfego de entrada na porta 5432/tcp
(PostgreSQL), informando ativamente ao remetente que a porta está fechada?


```python
!sudo ufw reject 5432/tcp
```

    Rule added
    Rule added (v6)



```python
!sudo iptables -A INPUT -p tcp --dport 5432 -j REJECT --reject-with tcp-reset
```

12. Bloquear um IP:
Como bloquear todo o tráfego de entrada vindo do endereço IP 1.2.3.4?
Parte 4: Regras Contextuais (IP, Interface) (Exercícios 13-15)


```python
!sudo ufw deny from 1.2.3.4
```

    Rule added



```python
!sudo iptables -A INPUT -s 1.2.3.4 -j DROP
```

Parte 3: Bloqueio e Rejeição (Exercícios 10-12)

13. Liberar Porta para um IP Específico:
Como permitir o acesso à porta 22/tcp (SSH) apenas para o endereço IP
192.168.1.100?


```python
!sudo ufw allow from 192.168.1.100 to any port 22 proto tcp
```

    Rule added



```python
!sudo iptables -A INPUT -p tcp --dport 22 -s 192.168.1.100 -j ACCEPT
```

14. Liberar Porta para uma Interface Específica:
Como permitir o acesso à porta 3306 (MySQL) apenas se a conexão vier da sua rede
interna (interface eth1)?

O ufw não oferece uma maneira direta de associar uma regra de firewall a uma interface de rede, então a solução ideal seria usar iptables para isso.


```python

!sudo iptables -A INPUT -i eth1 -p tcp --dport 3306 -j ACCEPT
```

15. Bloquear Pacotes Inválidos (iptables):
Como bloquear pacotes que são considerados INVALID 


```python
!sudo iptables -A INPUT -m state --state INVALID -j DROP
```

Parte 5: Gerenciamento de Regras (Exercícios 16-18)

16. Listar Regras com Números: 
Como listar todas as regras de entrada (INPUT) com seus respectivos números de 
linha? 



```python
!sudo iptables -L INPUT --line-numbers
```

    Chain INPUT (policy DROP)
    num  target     prot opt source               destination         
    1    ufw-before-logging-input  all  --  anywhere             anywhere            
    2    ufw-before-input  all  --  anywhere             anywhere            
    3    ufw-after-input  all  --  anywhere             anywhere            
    4    ufw-after-logging-input  all  --  anywhere             anywhere            
    5    ufw-reject-input  all  --  anywhere             anywhere            
    6    ufw-track-input  all  --  anywhere             anywhere            
    7    ACCEPT     tcp  --  192.168.1.100        anywhere             tcp dpt:ssh


17. Deletar uma Regra por Número: 
Usando a lista numerada do exercício anterior, como deletar a regra de número 5 da 
cadeia de entrada? 



```python
!sudo iptables -D INPUT 8
```

18. Resetar Tudo (Flush): 
Como resetar o firewall ao seu estado original (limpa todas as regras, contadores e 
zera as políticas)? 


```python
!sudo iptables -F         # Flushes todas as regras
!sudo iptables -X         # Exclui todas as cadeias personalizadas
!sudo iptables -t nat -F  # Limpa as regras NAT
!sudo iptables -t mangle -F  # Limpa as regras mangle
!sudo iptables -P INPUT ACCEPT    # Zera a política de entrada para ACCEPT
!sudo iptables -P FORWARD ACCEPT  # Zera a política de encaminhamento para ACCEPT
!sudo iptables -P OUTPUT ACCEPT   # Zera a política de saída para ACCEPT
```

Parte 6: Nível Intermediário (Relevante para Devs) (Exercícios 19-21)

19. Rate Limiting (Proteção contra Força Bruta): 
Como proteger o SSH (porta 22) limitando o número de novas tentativas de conexão 
de um mesmo IP? 



```python
!sudo ufw limit ssh
```

    ERROR: problem running



```python
!sudo iptables -A INPUT -p tcp --dport 22 -i eth0 -m state --state NEW -m recent --set
!sudo iptables -A INPUT -p tcp --dport 22 -i eth0 -m state --state NEW -m recent --update --seconds 60 --hitcount 5 -j DROP
```

20. Logging (Registro de Tentativas): 
Como criar uma regra que registra (LOG) todas as tentativas de conexão na porta do 
seu banco de dados (ex: 5432/tcp) antes de bloqueá-las? 


```python
!sudo iptables -A INPUT -p tcp --dport 5432 -j LOG --log-prefix "PostgreSQL connection attempt: "
```


```python
!sudo tail -f /var/log/syslog
```

    2026-03-12T17:30:22.052219-03:00 salerno-VirtualBox anacron[6321]: Normal exit (0 jobs run)
    2026-03-12T17:30:22.053180-03:00 salerno-VirtualBox systemd[1]: anacron.service: Deactivated successfully.
    2026-03-12T17:30:22.070369-03:00 salerno-VirtualBox systemd[1]: sysstat-collect.service: Deactivated successfully.
    2026-03-12T17:30:22.070466-03:00 salerno-VirtualBox systemd[1]: Finished sysstat-collect.service - system activity accounting tool.
    2026-03-12T17:31:58.259922-03:00 salerno-VirtualBox systemd[4368]: launchpadlib-cache-clean.service - Clean up old files in the Launchpadlib cache was skipped because of an unmet condition check (ConditionPathExists=/home/salerno/.launchpadlib/api.launchpad.net/cache).
    2026-03-12T17:32:03.392066-03:00 salerno-VirtualBox PackageKit: daemon quit
    2026-03-12T17:32:03.397538-03:00 salerno-VirtualBox systemd[1]: packagekit.service: Deactivated successfully.
    2026-03-12T17:34:29.796532-03:00 salerno-VirtualBox gnome-shell[4621]: libinput error: event6  - VirtualBox mouse integration: client bug: event processing lagging behind by 32ms, your system is too slow
    2026-03-12T17:35:01.612921-03:00 salerno-VirtualBox CRON[6404]: (root) CMD (command -v debian-sa1 > /dev/null && debian-sa1 1 1)
    2026-03-12T17:35:03.713843-03:00 salerno-VirtualBox tracker-miner-fs-3[6407]: (tracker-extract-3:6407): GLib-GIO-WARNING **: 17:35:03.713: Error creating IO channel for /proc/self/mountinfo: Invalid argument (g-io-error-quark, 13)
    2026-03-12T17:37:52.833474-03:00 salerno-VirtualBox gnome-shell[4621]: libinput error: event6  - VirtualBox mouse integration: client bug: event processing lagging behind by 25ms, your system is too slow
    2026-03-12T17:38:58.267056-03:00 salerno-VirtualBox systemd[1]: Starting fwupd-refresh.service - Refresh fwupd metadata and update motd...
    2026-03-12T17:38:58.335213-03:00 salerno-VirtualBox dbus-daemon[705]: [system] Activating via systemd: service name='org.freedesktop.fwupd' unit='fwupd.service' requested by ':1.127' (uid=989 pid=6481 comm="/usr/bin/fwupdmgr refresh" label="unconfined")
    2026-03-12T17:38:58.344330-03:00 salerno-VirtualBox systemd[1]: Starting fwupd.service - Firmware update daemon...
    2026-03-12T17:38:58.525318-03:00 salerno-VirtualBox dbus-daemon[705]: [system] Activating via systemd: service name='org.bluez' unit='dbus-org.bluez.service' requested by ':1.128' (uid=0 pid=6487 comm="/usr/libexec/fwupd/fwupd" label="unconfined")
    2026-03-12T17:38:58.529072-03:00 salerno-VirtualBox systemd[1]: bluetooth.service - Bluetooth service was skipped because of an unmet condition check (ConditionPathIsDirectory=/sys/class/bluetooth).
    2026-03-12T17:39:00.091846-03:00 salerno-VirtualBox fwupd[6487]: 20:39:00.091 FuMain               fwupd 1.9.33 ready for requests (locale en_US.UTF-8)
    2026-03-12T17:39:00.093444-03:00 salerno-VirtualBox dbus-daemon[705]: [system] Successfully activated service 'org.freedesktop.fwupd'
    2026-03-12T17:39:00.094664-03:00 salerno-VirtualBox systemd[1]: Started fwupd.service - Firmware update daemon.
    2026-03-12T17:39:00.136320-03:00 salerno-VirtualBox fwupdmgr[6481]: Updating lvfs
    2026-03-12T17:39:01.611313-03:00 salerno-VirtualBox fwupdmgr[6481]: Successfully downloaded new metadata: 0 local devices supported
    2026-03-12T17:39:01.626558-03:00 salerno-VirtualBox systemd[1]: fwupd-refresh.service: Deactivated successfully.
    2026-03-12T17:39:01.627016-03:00 salerno-VirtualBox systemd[1]: Finished fwupd-refresh.service - Refresh fwupd metadata and update motd.
    ^C


21. NAT / Redirecionamento de Porta (Port Forwarding): 
(Cenário de Dev: rodar app na porta 8080, expor na 80) 
Como direcionar todo o tráfego que chega na porta 80 do servidor para a porta 8080 
local? (Dica: iptables usa a tabela nat).


```python
!sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```
