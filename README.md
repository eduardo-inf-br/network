# Network Lab

## Administração e diagnóstico de redes Linux

O **Network Lab** é um material de referência e aprendizado sobre
administração, configuração e diagnóstico de redes em ambientes Linux.
Apresenta conceitos, comandos de terminal e exemplos práticos que
auxiliam na compreensão do funcionamento das interfaces de rede, da
conectividade entre dispositivos, do roteamento e da resolução de nomes.

O conteúdo é direcionado a estudantes, profissionais de Tecnologia da
Informação, administradores de sistemas e administradores de redes que
desejam consultar ferramentas utilizadas no gerenciamento de ambientes
conectados.

## Objetivos

-   Apresentar comandos essenciais para diagnóstico e administração de
    redes Linux.
-   Demonstrar como consultar interfaces, endereços IP e endereços MAC.
-   Verificar a conectividade entre computadores e servidores.
-   Compreender o caminho percorrido pelos pacotes em uma rede.
-   Consultar tabelas de roteamento e resolução de nomes DNS.
-   Conhecer parâmetros de funcionamento de interfaces Ethernet.
-   Introduzir conceitos de redes virtuais.

## Conteúdo do laboratório

### 1. `ifconfig` --- configuração de interfaces

Apresenta a consulta e a configuração de interfaces de rede. Permite
visualizar endereços IP e MAC, máscara de rede, MTU, estatísticas de
tráfego e estado das interfaces. O material também demonstra operações
de ativação, desativação e alteração de parâmetros.

Exemplos:

``` bash
ifconfig
ifconfig ens33
ifconfig -a
```

### 2. `ping` --- teste de conectividade

Utiliza mensagens ICMP para verificar se um destino está acessível e
observar o tempo de resposta e a perda de pacotes.

``` bash
ping 192.168.100.10
ping -c 5 exemplo.com
```

### 3. `traceroute` --- rastreamento de rota

Exibe os saltos intermediários percorridos pelos pacotes até um destino.
É útil para investigar caminhos de rede e identificar possíveis pontos
de interrupção ou lentidão.

``` bash
traceroute exemplo.com
```

### 4. `netstat` --- estatísticas de rede

Permite consultar conexões, estatísticas de protocolos e tabelas de
roteamento.

``` bash
netstat -r
```

### 5. `nslookup` --- consultas DNS

Consulta servidores DNS para obter informações relacionadas a nomes de
domínio e seus respectivos endereços IP.

``` bash
nslookup exemplo.com
```

### 6. `dig` --- diagnóstico DNS

Realiza consultas detalhadas ao DNS e permite analisar registros e
respostas, sendo útil para investigar problemas de resolução de nomes.

``` bash
dig exemplo.com
dig exemplo.com MX
```

### 7. `route` --- tabela de roteamento

Exibe e permite manipular rotas IP, incluindo rotas de rede e gateway
padrão.

``` bash
route
route -n
```

Exemplos de operações de rota:

``` bash
sudo route add -net 192.168.1.0/24 gw 192.168.100.10
sudo route del -net 192.168.1.0/24 gw 192.168.100.10
```

### 8. `host` --- consulta de informações DNS

Permite localizar endereços IP associados a nomes de domínio e consultar
tipos específicos de registros DNS.

``` bash
host exemplo.com
host -t MX exemplo.com
```

### 9. `arp` --- resolução de endereços

Consulta a tabela ARP (Address Resolution Protocol), que relaciona
endereços IPv4 a endereços físicos MAC na rede local.

``` bash
arp -e
```

### 10. `ethtool` --- parâmetros Ethernet

Apresenta informações sobre interfaces Ethernet, como velocidade,
duplex, negociação automática e detecção do link físico.

``` bash
sudo ethtool ens33
```

### 11. `hostname` --- identificação do computador

Exibe o nome de host utilizado para identificar o computador no ambiente
de rede.

``` bash
hostname
```

### 12. Conexão de rede --- configuração gráfica

Apresenta a configuração de parâmetros de rede por meio da interface
gráfica do sistema operacional, incluindo endereço IP, gateway e
servidores DNS.

## Conceitos de redes virtuais

Além dos comandos Linux, o conteúdo apresenta conceitos importantes
relacionados à virtualização de redes:

-   **vSwitch (Virtual Switch):** comutador virtual que controla e
    direciona a comunicação entre máquinas e redes virtuais.
-   **VLAN (Virtual Local Area Network):** tecnologia que permite
    segmentar logicamente uma rede local, organizando dispositivos e
    domínios de comunicação.
-   **VPN (Virtual Private Network):** tecnologia que estabelece
    conexões privadas e protegidas sobre uma infraestrutura de rede,
    como a Internet.

## Tecnologias e ambiente

O laboratório utiliza exemplos de comandos executados em ambiente Linux
e apresenta conceitos aplicáveis à administração de redes de
computadores.

Ferramentas e tecnologias abordadas:

-   Linux e terminal de linha de comando.
-   Protocolos TCP/IP, ICMP, ARP e DNS.
-   Interfaces Ethernet.
-   Endereçamento IPv4 e IPv6.
-   Roteamento IP.
-   Redes virtuais: vSwitch, VLAN e VPN.

## Observações sobre os comandos

Alguns comandos apresentados, como `ifconfig`, `netstat`, `route` e
`arp`, fazem parte do conjunto tradicional de ferramentas `net-tools`.
Em distribuições Linux atuais, ferramentas mais recentes são
frequentemente utilizadas como alternativas:

  Ferramenta tradicional   Alternativa atual
  ------------------------ -----------------------
  `ifconfig`               `ip addr` e `ip link`
  `netstat`                `ss`
  `route`                  `ip route`
  `arp`                    `ip neigh`

A disponibilidade dos comandos pode variar conforme a distribuição Linux
e os pacotes instalados. Algumas operações de configuração exigem
privilégios administrativos.

## Público-alvo

-   Estudantes de redes de computadores.
-   Profissionais de suporte técnico e infraestrutura.
-   Administradores de sistemas Linux.
-   Administradores de redes.
-   Profissionais interessados em virtualização e conectividade.

## Acesso ao laboratório

Acesse a versão publicada do projeto:

**[Network Lab ---
Eduardo.Inf.Br](https://eduardo-inf-br.github.io/network/)**

Repositório do projeto:

**[GitHub ---
eduardo-inf-br/network](https://github.com/eduardo-inf-br/network)**

## Finalidade educacional

Este laboratório tem como finalidade apoiar o estudo e a consulta de
ferramentas utilizadas na administração de redes Linux. Os exemplos
podem ser utilizados como referência em atividades de aprendizado,
suporte técnico e diagnóstico de conectividade.

Antes de executar comandos que alterem interfaces, endereços IP ou
rotas, verifique os parâmetros do ambiente. Alterações incorretas podem
interromper a conectividade do próprio sistema.

------------------------------------------------------------------------

**`Informática para Internet`**

O suporte fornecido por corporações permite-nos o desenvolvimento e implementação de programas, projetos e recursos para Eduardo.Inf.Br. Através dessas parcerias é possível que empreendedores e proprietários de pequenas empresas, recebam ampla variedade de conteúdos e ferramentas por meio de sistemas e suporte. "[Eduardo.Inf.Br](https://informatizar.netlify.app/)".

---

<img 
    align="left" 
    alt="HTML"
    title="HTML" 
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" 
/>
<img 
    align="left" 
    alt="CSS" 
    title="CSS"
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" 
/>
<img 
    align="left" 
    alt="JavaScript" 
    title="JavaScript"
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" 
/>
<img 
    align="left" 
    alt="Bootstrap"
    title="Bootstrap" 
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bootstrap/bootstrap-original.svg" 
/>
<img 
    align="left" 
    alt="Git" 
    title="Git"
    width="30px" 
    style="padding-right: 10px;" 
    src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" 
/>
