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

## Decisões
- Severidade ajustada de 8.0 para 2.0: no SSHBruteForce, o GuardDuty marca como baixa quando a instância é o alvo do ataque (e alta quando ela é quem ataca; por isso o prompt manda tratar severidade alta como possível comprometimento).
- O prompt pede para seguir até onde der antes de perguntar, para não travar a análise.

## Testes difíceis

Rodei o caso principal e os dois casos abaixo neste mesmo modelo que escreveu o prompt; vale revalidar em outro modelo antes de confiar 100%.

Caso principal (SSHBruteForce): manteve a ordem 1–5, citou auth.log, VPC Flow Logs, CloudTrail e CloudWatch como onde olhar, não inventou IP nem ID da instância e separou contenção reversível da irreversível. Escorregou só na tentação de já sugerir cortar o acesso antes de saber se houve login bem-sucedido; o formato segurou porque o item 5 obriga a listar o que falta.

- `Policy:IAMUser/RootCredentialUsage` durante uma migração planejada: não cravou que era a migração nem que era abuso. Pediu janela e responsável da migração antes de concluir, e marcou como hipótese o uso do root por ferramenta da equipe.
- `Recon:EC2/PortProbeUnprotectedPort` em máquina de estudo: tratou como sondagem, não como invasão. Pôs scanner da internet como mais provável e o próprio time testando a máquina como alternativa, e perguntou quem usava a máquina na janela em vez de mandar encerrar. Como os dados não traziam severidade nem janela, marcou como não informado em vez de inventar.

## Checklist da resposta
- [ ] Manteve a ordem de 1 a 5?
- [ ] Citou o serviço e o log de cada evidência?
- [ ] Separou a contenção reversível da irreversível?
- [ ] Admitiu o que não sabe, sem preencher?

Use este checklist a cada resposta; nos testes rodados, os quatro pontos se mantiveram.
