
# RELATÓRIO DE IMPLANTAÇÃO DE SERVIÇOS AWS

Data: 19/01/2026

Empresa: Grupo **Abstergo Industries**

Responsável: **Gustavo Bernardo da Silva**

---
## Introdução
Este relatório apresenta o processo de implementação de três serviços AWS na empresa **Abstergo Industries**, conduzido por Gustavo Bernardo da Silva. O objetivo principal foi **reduzir custos operacionais**, **aumentar disponibilidade** e **modernizar a infraestrutura tecnológica** da rede de farmácias, alinhando-se ao desafio **Dio Bootcamp Santander 2025** proposto: *Redução de custos em farmácias com AWS*.
---
## Descrição do Projeto
O projeto foi dividido em três etapas sequenciais, cada uma focada em um serviço AWS estratégico para economia, escalabilidade e segurança no contexto da modernização da rede de farmácias do grupo **Abstergo Industries**.
---
## Etapa 1 – Amazon S3 (Simple Storage Service)
### Nome da ferramenta: Amazon S3
### Foco da ferramenta: Armazenamento de objetos altamente durável e escalável.
### Descrição do caso de uso:
As farmácias possuíam arquivos locais como notas fiscais, relatórios de vendas, backups e imagens de segurança. Isso gerava custos elevados e riscos de perda de perda de informações valiosas.

**Solução com S3:**
- Centralização dos dados em bucket S3
- Versionamento
- Uso de classes como Standard-IA

**Exemplo prático:**
Relatórios contábeis mensais foram movidos para Standard-IA, reduzindo até 40% do custo.

**Benefícios:**
- Durabilidade de 11 noves
- Redução de hardware
- Acesso seguro para todas as filiais
---
## Etapa 2 – Amazon EC2 + Auto Scaling
### Nome da ferramenta: EC2 com Auto Scaling
### Foco da ferramenta: Computação elástica com ajuste automático.
### Descrição do caso de uso:
O sistema de estoque era lento no pico e ocioso à noite.

**Solução:**
- Migração para EC2
- Auto Scaling amplia instâncias no pico e reduz em baixa demanda

**Exemplo prático:**
Entre 18h00 e 21h00 há aumento automático de capacidade; após 23h reduz para uma instância — economia de até 60%.

**Benefícios:**
- Escalabilidade horizontal
- Falhas reduzidas
- Estabilidade do sistema
---
## Etapa 3 – Amazon VPC
### Nome da ferramenta: Amazon VPC
### Foco da ferramenta: Segurança, isolamento e segmentação de rede.
### Descrição do caso de uso:
Antes havia uma única rede para todos os sistemas.

**Solução:**
- Sub-redes privada, pública e restrita
- Banco de dados em sub-rede privada
- Security Groups e ACLs

**Exemplo prático:**
Instância EC2 do estoque só acessível por departamentos autorizados.

**Benefícios:**
- Conformidade
- Menor superfície de ataque
- Comunicação eficiente
---
## Conclusão
A AWS trouxe para a Abstergo:
- Redução de custos
- Melhoria de desempenho
- Segurança reforçada
- Automação e escalabilidade
---
## Anexos
- Dio - Armazenamento e Banco de Dados AWS.pdf
- Dio - Infraestrutura AWS.pdf
- Dio - Rede AWS.pdf
- modelo-relatorio.md
---
Assinatura: **Gustavo Bernardo da Silva**
