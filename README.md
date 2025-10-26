# Infraestrutura-Automatizada-com-AWS- significa sar ferramentas e serviços da Amazon Web Services (AWS) para definir, provisionar, configurar e gerenciar sua infraestrutura de TI (como servidores, redes, bancos de dados e segurança) de forma automática e programática
Infraestrutura como Código (IaC):  descrição do estado desejado da infraestrutura em arquivo de código
Template IaC é capaz de criar m ambiente completo (servidores, banco de dados, firewall, etc.)
  Tarefas que podem ser automatizadas

   A)Configuração de Software pelo	AWS Systems Manager	para instalar patches configura agentes em instâncias EC2 recém-criadas.
   B) Escalabilidade	de Auto Scaling Groups	adiciona ou remover automaticamente instâncias EC2 com base na demanda (uso de CPU, tráfego).
   C) Monitoramento e Resposta no	Amazon CloudWatch / AWS Lambda	aciona uma função Lambda para reiniciar um serviço quando o CloudWatch detecta um erro.
   D) Segurança e Conformidade	na AWS Config	 para alertar ou remediar automaticamente recursos que não estejam em conformidade com as regras de segurança da empresa.

  Vantagens:

  Consistência	Elimina erros manuais e o risco de "desvio de configuração" (drift), garantindo que todos os ambientes (Desenvolvimento, Teste, Produção) sejam idênticos.
Velocidade e Agilidade	Reduz o tempo de lançamento de novos recursos ou a implantação de um ambiente completo, acelerando o ciclo de desenvolvimento (DevOps).
Custo Otimizado	Permite desligar automaticamente os recursos quando não estão em uso (ex: ambientes de Desenvolvimento à noite ou fins de semana) e dimensioná-los com precisão.
Segurança	As políticas de segurança e acesso (IAM) são definidas no código e aplicadas de forma uniforme, garantindo o princípio do menor privilégio.
Recuperação de Desastres	Facilita a reconstrução rápida de um ambiente em uma nova região ou zona de disponibilidade usando o mesmo código de IaC.
