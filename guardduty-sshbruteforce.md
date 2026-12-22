# Desafio DIO - Do Alerta à Resposta: Prompt para Investigar um Achado do Amazon GuardDuty

Prompt final:

```text
Preciso de ajuda para investigar um alerta do GuardDuty. Quem vai ler é a pessoa de plantão da infra: manja bem de Linux, mas está começando agora em segurança na AWS.

O alerta é um UnauthorizedAccess:EC2/SSHBruteForce, severidade baixa (2.0). Na terça, entre 02h10 e 03h40 (horário de Brasília), um único IP externo ficou tentando logar por SSH na porta 22 de uma instância nossa. Se o console mostrar severidade alta de verdade, trate como possível instância comprometida e diga isso antes das hipóteses.

Essa instância fica numa sub-rede pública e roda a API de homologação do e-commerce. Se ela cair, o QA para, mas nenhum cliente sente. Só o time de dev acessa, do escritório ou pela VPN. O problema é que o security group ainda libera a 22 para o mundo todo, herança da criação do ambiente. O login é só por chave, sem senha. CloudTrail e VPC Flow Logs estão ativos.

O que eu ainda não olhei: se alguma tentativa deu certo e se esse IP aparece em outros alertas.

No fim, preciso decidir: corto o acesso agora ou investigo mais antes?

Me responde nesta ordem:
1. O que o alerta quer dizer, em português claro.
2. O que pode estar acontecendo, do mais ao menos provável.
3. Para cada hipótese, o que confirma, o que descarta e onde eu olho - com o nome do serviço e do log (CloudTrail, VPC Flow Logs, auth.log, CloudWatch...).
4. Como conter, separando o que dá para desfazer do que não dá.
5. O que falta para fechar o caso.

Umas coisas importantes: use só os dados que eu dei, não invente nada (IP, ID, conta, horário, regra). Se for suposição sua, avise e marque como hipótese. Só chame de falso positivo se mostrar a evidência. Antes de sugerir algo que derrube acesso, apague recurso ou revogue credencial, diga o impacto em uma linha. Se faltar informação, diga qual é e siga até onde der; só pare para perguntar se sem ela não der para decidir.
```
