O achado:
- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: instância EC2 em uma sub-rede Corporativa, que hospeda a API de homologação de Cadastramento publico
- Severidade: 9.0, alta
- Quando: entre 18h10 e 19h40 de uma Sexta-feira, horário de Brasília
- O que o GuardDuty descreve: tentativas repetidas de login por SSH na porta 22, partindo de um único endereço IP externo, durante cerca de noventa minutos

Quem vai ler sua resposta: a pessoa de plantão da equipe de infraestrutura, que conhece bem Linux e está começando agora em segurança na AWS.

O que eu preciso ao final: derrube o acesso à instância agora.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A instância hospeda a API de homologação. Se ela sair do ar, o time de QA para, mas nenhum cliente é afetado.
- Quem acessa é só o time de desenvolvimento, por SSH, a partir do escritório e da VPN da empresa.
- O security group libera a porta 22 para qualquer origem, herdado de quando o ambiente foi criado. CloudTrail está habilitado na região e os VPC Flow Logs estão ativos nessa VPC. A instância usa par de chaves, sem autenticação por senha.
- Ainda não verifiquei se alguma tentativa de login teve sucesso, nem se o endereço de origem aparece em outros achados.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP de origem, número de conta, horário ou regra de security group.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.


conversa com a IA Saída após a texto enviado: 

Antes da análise, uma observação: não tenho acesso à sua conta AWS nesta sessão. Os comandos abaixo são para você executar, com os placeholders substituídos pelos valores reais.

1. O que esse achado indica

O GuardDuty viu muitas tentativas de login por SSH na porta 22, vindas de um único IP externo, durante cerca de 90 minutos. Isso é um padrão de força bruta. Ele mostra que alguém tentou entrar, mas não mostra se conseguiu. A severidade 9.0 reflete o tipo de achado, não um comprometimento confirmado.

Pelos seus dados, a porta 22 está aberta para 0.0.0.0/0, então qualquer IP da internet consegue fazer essas tentativas. A autenticação por chave já reduz o risco, porque senha não é aceita. Ainda assim, o que define o caso é se houve algum login aceito.

Horário convertido para UTC, que é o que costuma aparecer nos logs da instância: 18h10–19h40 de Brasília equivalem a 21h10–22h40 UTC.

2. Hipóteses, da mais provável para a menos provável

H1. Varredura automatizada (bot de força bruta). É a mais provável, porque a porta 22 está exposta e o padrão é de um IP só com tentativas repetidas.

• Confirma: tentativas com usuários genéricos (root, admin, ubuntu, ec2-user) e nenhum login aceito; IP que pertence a provedor de nuvem ou VPS, não à empresa.
• Descarta: se o IP for de rede conhecida da empresa ou de um colaborador, esta hipótese cai.

H2. Erro legítimo de alguém da equipe. Um dev ou uma automação (CI, script) tentou entrar com a chave errada ou por uma rede fora do escritório/VPN.

• Confirma: o IP de origem é de uma rede que a equipe usa, e os nomes de usuário são os esperados.
• Descarta: IP fora de todas as faixas da empresa e usuários que ninguém da equipe usa.

H3. Scanner autorizado. Uma ferramenta de auditoria ou de inventário interno pode ter gerado o padrão.

• Confirma: o IP ou a ferramenta aparece em uma lista aprovada pela equipe de segurança.
• Descarta: se ninguém reconhecer o IP, a hipótese não se sustenta.

H4. Login bem-sucedido após as tentativas (comprometimento). É a menos provável dado o uso de chave, mas é a mais grave e precisa ser descartada com evidência.

• Confirma: uma linha de "Accepted publickey" no período e vindo do IP de origem.
• Descarta: nenhuma linha de "Accepted" no intervalo, e nenhum login de origem externa nos logs.

3. Evidências e onde encontrar

No log da instância (Ubuntu/Debian: journalctl -u ssh; Amazon Linux: journalctl -u sshd, ou /var/log/secure):

sudo journalctl -u ssh --since "2026-11-27 21:00" --until "2026-11-27 23:00" --utc | grep -E "Accepted|Failed|Invalid user"
sudo last -i | head -50
• Se houver Accepted, H4 está em aberto. Se houver só Failed e Invalid user, H4 cai.
• Os usuários tentados ajudam a separar H1 de H2.

VPC Flow Logs (no CloudWatch Logs Insights, se o log group estiver lá):

fields @timestamp, srcaddr, dstaddr, dstport, action
| filter srcaddr = "IP-DE-ORIGEM" and dstport = 22
| stats count() by action
• Mostra quantos pacotes foram aceitos ou rejeitados. Como a regra é aberta, o esperado é ver ACCEPT; isso não prova login, só conexão.

CloudTrail (para mudanças, não para SSH):

• Procure AuthorizeSecurityGroupIngress, ModifyInstanceAttribute, RunInstances e SendSSHPublicKey, no mesmo intervalo e no mesmo recurso.
• Se a equipe usa SSM Session Manager, procure StartSession também. Ele não aparece no SSH.

GuardDuty: filtre todos os achados pelo IP de origem. Outros achados do mesmo IP mudam a leitura do caso.

4. Contenção sugerida

Antes de qualquer ação, faça snapshot dos volumes. Não tem impacto e preserva evidência:

aws ec2 create-snapshots --instance-specification InstanceId=i-XXXX --description "Preservacao GuardDuty SSH"

Reversível, com impacto baixo:

• Bloquear só o IP de origem na NACL da sub-rede. Impacto: nenhum para os outros IPs. Atenção: a NACL vale para a sub-rede inteira, então confira quais outros recursos estão lá. A regra precisa ter número menor que a regra de allow.
aws ec2 create-network-acl-entry --network-acl-id acl-XXXX --ingress --rule-number 50 --protocol 6 --port-range From=22,To=22 --cidr-block IP-DE-ORIGEM/32 --rule-action deny
• Restringir a porta 22 aos ranges da empresa e da VPN. Impacto: quem acessa de fora desses ranges perde SSH. A API continua no ar, se ela usar outra porta. Desfazer é só adicionar a regra de volta.
aws ec2 revoke-security-group-ingress --group-id sg-XXXX --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id sg-XXXX --protocol tcp --port 22 --cidr CIDR-DO-ESCRITORIO-OU-VPN

Esta é a ação que mais se aproxima de "derrubar o acesso" sem parar o QA. Ela fecha a exposição da internet.

• Quarentena: trocar o security group por um sem regras de entrada. Impacto: derruba a API de homologação e todo acesso SSH. Só faça se H4 não puder ser descartada. Reversível, mas o QA para.
aws ec2 modify-instance-attribute --instance-id i-XXXX --groups sg-QUARENTENA

Não reversível ou com perda:

• Parar a instância: perde a memória (processos e conexões ativas que podem ser evidência). Se não houver Elastic IP, o IP público muda ao iniciar de novo. Impacto: derruba a API.
• Trocar ou remover chaves autorizadas: os devs perdem acesso até a redistribuição. Só faça após H4 descartada, ou se ela se confirmar, e salve as chaves atuais antes.
• Terminar a instância: irreversível. Não recomendo agora.
• Apagar ou editar logs: não faça, mesmo que pareça limpeza.

Recomendação: snapshot, depois a regra de bloqueio do IP, depois a restrição da porta 22. Se os logs mostrarem Accepted do IP de origem, passe para a quarentena e trate como comprometimento: troque as chaves e investigue o que foi feito na sessão.

5. O que ainda falta para fechar o caso

• IP de origem (e confirmar se ele é o mesmo em outros achados).
• Instance ID e região.
• Sistema operacional da instância, para saber o caminho do log.
• Resultado do journalctl no intervalo: há Accepted?
• Resultado do Flow Logs para o IP de origem.
• Lista de faixas de IP do escritório e da VPN, para montar a regra de restrição.
• Se a API está exposta publicamente: o nome "Cadastramento público" sugere isso. Confirme se existe ALB, API Gateway ou regra liberando a porta da API para a internet. Se existir, o risco é maior do que o SSH e precisa ser avaliado à parte.
• Quem tem chaves autorizadas nessa instância.
• Se a sub-rede "Corporativa" tem outros recursos, antes de mexer na NACL.
• Se a equipe usa SSM, para saber se há sessões fora do SSH.


Logo após Fiz o pedido do IP e o pais, mesmo não ter mencionado, está foi a resposta saída da IA: 

Não tenho o endereço IP de origem nem o país. Você não me passou esses dados, e não consigo consultar sua conta AWS daqui, então qualquer IP ou país que eu mostrasse seria inventado.

Para obter as duas informações, você pode:

1. No console do GuardDuty: abra o achado UnauthorizedAccess:EC2/SSHBruteForce, vá em Detalhes do ator ou Action, e o IP remoto e o país aparecem ali.
2. Pela CLI, substituindo o ID do detector e o ID do achado:
aws guardduty get-findings --detector-id DETECTOR-ID --finding-ids FINDING-ID --query 'Findings[0].Service.Action.NetworkConnectionAction.RemoteIpDetails'

O campo Country dentro de RemoteIpDetails traz o país.

Quando tiver o IP, me passe aqui. Com ele, eu consigo montar a consulta do Flow Logs e a regra de bloqueio na NACL, que já apareceram na resposta anterior com o IP ainda como placeholder.

Um detalhe: o país do IP de origem diz pouco sobre quem está por trás. Ele aponta para a infraestrutura usada, não para o responsável. Para o caso, o que pesa mais é se o IP pertence a um provedor de nuvem, a uma VPS ou a uma rede da empresa.
