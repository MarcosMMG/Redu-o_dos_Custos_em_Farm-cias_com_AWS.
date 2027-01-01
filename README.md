# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 01/01/2027
**Empresa:** Abstergo Industries
**Responsável:** Marcos Moura Guedes

> Projeto de estudo do desafio "Redução dos Custos em Farmácias com AWS", da DIO. A empresa e o cenário são fictícios.

## Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Marcos Moura Guedes. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto

O cenário considerado é o de uma distribuidora de medicamentos que atende farmácias e mantém servidores próprios ligados o tempo todo, mesmo quando há pouco movimento.

O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1: Amazon EC2 Auto Scaling

- **Nome da ferramenta:** Amazon EC2 Auto Scaling
- **Foco da ferramenta:** ajustar automaticamente a quantidade de servidores virtuais conforme a demanda.
- **Descrição de caso de uso:** o sistema de pedidos das farmácias recebe muitos acessos no horário comercial e poucos de madrugada. Com o Auto Scaling, novos servidores são ligados nos horários de pico e desligados quando o movimento cai. Assim, a empresa deixa de pagar por máquinas ociosas.

### Etapa 2: Amazon S3 com regras de ciclo de vida

- **Nome da ferramenta:** Amazon S3 (Simple Storage Service)
- **Foco da ferramenta:** armazenar arquivos com custo menor para os que são pouco acessados.
- **Descrição de caso de uso:** notas fiscais, laudos e relatórios de estoque são guardados no S3. Os arquivos recentes ficam na classe S3 Standard. Após 90 dias, uma regra de ciclo de vida os move para a S3 Standard-IA (acesso pouco frequente) e, após 1 ano, para a S3 Glacier Flexible Retrieval (arquivamento). Os documentos são mantidos pelo prazo exigido na legislação.

### Etapa 3: AWS Lambda

- **Nome da ferramenta:** AWS Lambda
- **Foco da ferramenta:** executar código sem manter um servidor ligado, pagando pelo uso.
- **Descrição de caso de uso:** uma função é executada uma vez por dia, agendada pelo Amazon EventBridge, para verificar medicamentos com estoque baixo ou próximos do vencimento e avisar a equipe de compras. A tarefa dura pouco tempo e dispensa um servidor exclusivo. O aviso também ajuda a reduzir perdas de produtos vencidos.

### Resumo

| Etapa | Serviço | Problema | Como reduz o custo |
|---|---|---|---|
| 1 | EC2 Auto Scaling | Servidores ociosos | Liga e desliga máquinas conforme a demanda |
| 2 | Amazon S3 | Arquivos antigos em armazenamento caro | Move arquivos para classes mais baratas |
| 3 | AWS Lambda | Servidor ligado para tarefas curtas | Cobra pelo uso |

### Pontos de atenção

- Definir um limite máximo de servidores no Auto Scaling, para evitar gastos inesperados.
- Considerar que recuperar arquivos das classes S3 Standard-IA e Glacier pode gerar cobrança, e que no Glacier Flexible Retrieval o acesso não é imediato.
- Manter os arquivos do S3 privados e dar a cada usuário apenas as permissões necessárias.
- Comparar a fatura de antes e depois da implementação para medir a economia real.

## Conclusão

A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução de gastos com servidores ociosos, o armazenamento mais barato de documentos antigos e a automação do controle de estoque, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

- [Amazon EC2 Auto Scaling](https://aws.amazon.com/ec2/autoscaling/)
- [Amazon S3](https://aws.amazon.com/s3/)
- [AWS Lambda](https://aws.amazon.com/lambda/)

**Assinatura do Responsável pelo Projeto:**

Marcos Moura Guedes
