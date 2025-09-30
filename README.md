# Automação de Infraestrutura com AWS CloudFormation

## O que foi feito nesse proejto :)

Neste desafio, criei um **template mínimo em JSON para AWS CloudFormation** que provisiona um **bucket S3** com algumas configurações importantes:

- **Criação do bucket S3**: o bucket recebe um nome baseado no nome do stack que criamos, garantindo que seja único.
- **Versionamento habilitado**: todas as alterações nos arquivos dentro do bucket são versionadas automaticamente, permitindo recuperação de versões antigas.
- **Bloqueio de acesso público**: o bucket foi configurado para **bloquear qualquer acesso público**, garantindo maior segurança aos dados.
- **Saída (Output) do bucket**: adicionei uma saída que retorna o nome do bucket criado, facilitando a visualização no console ou em scripts automáticos.

Com isso, o template garante **padronização, segurança e replicação**, servindo como um exemplo prático de infraestrutura como código (IaC) na AWS.  

## Imagens do projeto

![Validate](img/validate.png)
![stac-complete](img/stack-complete.png)
![bucket criado no console](img/bucket.png)
