# Network Lab

Material de consulta e laboratório sobre **administração e diagnóstico
de redes em ambientes Linux**. O projeto reúne explicações e exemplos
práticos de comandos utilizados para verificar interfaces, testar
conectividade, analisar rotas, consultar informações DNS e examinar
parâmetros de hardware de rede.

## Objetivo

Apresentar ferramentas de linha de comando que auxiliam administradores
de sistemas e redes na configuração, inspeção e resolução de problemas
de conectividade em computadores Linux.

## Conteúdo

O material aborda os seguintes comandos e recursos:

1.  **`ifconfig`** --- consulta e configuração de interfaces de rede,
    incluindo endereços IP e MAC, MTU e estado da interface.
2.  **`ping`** --- teste de conectividade entre o computador local e um
    destino, observando as respostas e o tempo de ida e volta dos
    pacotes.
3.  **`traceroute`** --- identificação dos saltos intermediários
    percorridos pelos pacotes até um destino.
4.  **`netstat`** --- consulta de conexões de rede, estatísticas e
    tabelas de roteamento.
5.  **`nslookup`** --- consulta a servidores DNS para obter informações
    associadas a nomes de domínio.
6.  **`dig`** --- ferramenta de consulta detalhada de registros DNS,
    útil para análise e diagnóstico de resolução de nomes.
7.  **`route`** --- visualização e manipulação da tabela de roteamento
    IP.
8.  **`host`** --- consulta de informações DNS, incluindo a resolução de
    nomes para endereços IP e a consulta de tipos de registros.
9.  **`arp`** --- consulta da tabela ARP, que relaciona endereços IPv4 a
    endereços físicos (MAC) na rede local.
10. **`ethtool`** --- inspeção de parâmetros da interface Ethernet, como
    velocidade, duplex, negociação automática e estado do link.
11. **`hostname`** --- identificação do nome atribuído ao computador na
    rede.
12. **Configuração de conexão de rede** --- visão geral da configuração
    de parâmetros como endereço IP, gateway e DNS por meio da interface
    gráfica do Linux.

## Organização do repositório

``` text
network/
├── css/        # Folhas de estilo
├── fonts/      # Arquivos de fontes
├── images/     # Imagens e recursos gráficos
├── js/         # Scripts JavaScript do site
├── scripts/    # Bibliotecas e scripts auxiliares
├── index.html  # Página principal com o conteúdo do laboratório
└── README.md   # Documentação do projeto
```

## Tecnologias e recursos

-   **HTML5** para estruturar o conteúdo.
-   **CSS3** para apresentação visual.
-   **JavaScript** para recursos e interações da página.
-   **Bootstrap** e bibliotecas auxiliares utilizadas pelo template do
    site.

## Exemplos de uso

Os comandos abaixo ilustram consultas comuns em sistemas Linux:

``` bash
# Exibir informações das interfaces de rede
ifconfig

# Testar conectividade com um destino
ping -c 4 exemplo.com

# Consultar o caminho até um destino
traceroute exemplo.com

# Consultar informações DNS
nslookup exemplo.com
dig exemplo.com
host exemplo.com

# Exibir a tabela de roteamento
route -n

# Consultar entradas ARP
arp -e

# Consultar parâmetros de uma interface Ethernet
ethtool eth0

# Exibir o nome do computador
hostname
```

> **Nota:** alguns comandos podem não estar instalados por padrão ou
> podem ter sido substituídos por ferramentas mais recentes em
> determinadas distribuições. Em sistemas Linux atuais, `ip` (pacote
> `iproute2`) é frequentemente utilizado no lugar de `ifconfig` e
> `route`; `ss` é uma alternativa moderna ao `netstat`. A
> disponibilidade e a sintaxe podem variar conforme a distribuição.

## Requisitos

-   Um navegador web atualizado para visualizar a página.
-   Para executar os exemplos, um ambiente Linux com terminal.
-   Permissões administrativas (`sudo` ou usuário `root`) para operações
    que alterem configurações de rede.

## Como visualizar

Abra o arquivo `index.html` em um navegador ou publique o conteúdo em um
serviço de hospedagem de páginas estáticas.

## Repositório

-   GitHub: https://github.com/eduardo-inf-br/network

## Aviso

Os comandos e exemplos são destinados a fins educacionais e
administrativos. Antes de alterar interfaces, rotas ou parâmetros de
rede em um ambiente em produção, avalie o impacto e mantenha uma forma
de acesso alternativo ao sistema.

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
