Estudo de Caso – Blue Team (Hackers do Bem)
Visão Geral
Este repositório apresenta um estudo de caso em Cibersegurança com especialidade em Blue Team, desenvolvido como avaliação final do programa Hackers do Bem. O projeto consiste no planejamento e implementação de uma infraestrutura de TI segura para a transportadora fictícia Wheels-Brazil.

Alinhamento com Boas Práticas de Segurança (SANS/CIS)
✅ 1. Segmentação de Rede (Network Segmentation)
Sub-redes IPv4 por departamento usando máscaras /26, /27 e /28

VLANs separadas por função (Telefones IP, Wi-Fi Corporativo, BYOD, Visitantes, Impressoras, Servidores)

Redução da superfície de ataque lateral

📌 Alinhamento: SANS – Isolamento de ativos críticos e separação por função

✅ 2. Arquitetura em Camadas (Defensive Architecture)
Firewall/Perímetro

Core Switch L3 (roteamento entre VLANs)

Access Layer para usuários e dispositivos

📌 Alinhamento: Defense in Depth (Defesa em Profundidade)

✅ 3. Controle de Tráfego entre Segmentos
Roteamento Inter-VLAN controlado via Core L3

Aplicação de ACLs e políticas de tráfego (implícito no design)

📌 Alinhamento: SANS – Controle de tráfego entre segmentos

✅ 4. Separação por Tipo de Dispositivo (Zero Trust básico)
VLAN	Finalidade
Telefones IP	VoIP corporativo
Wi-Fi Corporativo	Equipamentos da empresa
BYOD	Dispositivos pessoais
Visitantes	Acesso restrito à internet
Impressoras	Dispositivos de rede
Servidores	Ativos críticos
📌 Alinhamento: Zero Trust Network Architecture (ZTNA) + Least Privilege Networking

✅ 5. Mapeamento com CIS Controls
CIS Control	Descrição	Implementação
Control 3	Proteção de dados	Segmentação de rede
Control 12	Boundary Defense	Firewall no perímetro
Control 13	Network Monitoring	Graylog + dashboard
Control 14	Access Control	LDAP + sudoers + ACLs
Tecnologias Implementadas
Componente	Tecnologia
DNS	NSD (autoritativo) + Unbound (recursivo)
Autenticação	OpenLDAP + nslcd
Automação	Ansible (role sudoers)
Logs centralizados	Graylog + GROK + NTP
Rede	Sub-redes IPv4, VLANs, Core L3
Segurança	Firewall, ACLs, least privilege
Entregáveis
Diagrama de topologia de rede (draw.io)

Tabela de VLANs completa

Configurações de DNS (primário/secundário)

Configuração LDAP (nslcd.conf, ldapscripts.conf)

Playbooks Ansible (.yml)

Role sudoers personalizada

Dashboard Graylog com:

Somatório de falhas de login SSH

Gráfico de barras diário

Últimos 10 logs capturados

Como usar este repositório
Este estudo de caso serve como referência para:

Projetos de segmentação de rede corporativa

Implementação de arquitetura Defense in Depth

Automação de configurações com Ansible

Centralização de logs e monitoramento

Portfólio profissional em Blue Team

Autor
Desenvolvido como avaliação final do programa Hackers do Bem – Formação em Cibersegurança com especialização em Blue Team.

Tags: blue-team cibersegurança segmentação-de-rede vlan ansible ldap graylog zero-trust sans cis-controls
