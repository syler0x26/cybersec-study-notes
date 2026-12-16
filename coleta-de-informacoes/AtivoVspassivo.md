# Ativo vs Passivo: a primeira decisão de todo pentest

Antes de rodar um único comando, todo atacante (ético ou não) enfrenta a mesma escolha: ser visto ou não ser visto. Essa escolha define se a técnica que você vai usar é **passiva** ou **ativa**, e entender essa diferença é o alicerce de tudo que vem depois na fase de reconhecimento.

## A pergunta que separa os dois mundos

Existe uma pergunta simples que resolve 100% dos casos: **meu alvo sabe que eu estou aqui?**

- Se a resposta é **não**, a técnica é **passiva**.
- Se a resposta é **sim** (ou pelo menos, "ele tem como saber"), a técnica é **ativa**.

## Passivo: o espião que nunca aparece

Imagine observar a casa de alguém usando só informações públicas: o nome no interfone, o carro na garagem, os horários de entrega. Você não tocou a campainha, não conversou com ninguém, não deixou rastro. É exatamente isso que acontece em um `whois`, uma consulta `nslookup`, ou uma busca avançada no Google. Você está usando **fontes de terceiros**, nunca interagindo direto com o alvo.

Curiosidade: boa parte de um pentest profissional sério começa inteiramente no modo passivo, às vezes por dias, justamente porque não deixa log nenhum no sistema alvo. Um bom atacante pode saber mais sobre sua infraestrutura do que você mesmo, sem você jamais perceber que foi investigado.

## Ativo: bater na porta e ver quem atende

Agora imagine tocar a campainha, perguntar diretamente "quantos cômodos tem essa casa?" e esperar a resposta. Isso é o `Nmap` escaneando portas, o `Nikto` testando vulnerabilidades, o `Dirb` forçando URLs. Toda essa interação **gera tráfego real**, aparece em logs, pode disparar alarmes em um firewall ou IDS.

Curiosidade: é justamente por isso que, em testes de invasão profissionais, a fase ativa costuma ser cronometrada e autorizada por contrato, porque a qualquer momento o time de segurança do alvo pode te detectar no meio da ação.

## Por que isso importa tanto

A escolha entre passivo e ativo não é só técnica, é estratégica. Um atacante que entende essa diferença sabe dosar: juntar o máximo de informação possível no silêncio do modo passivo, antes de arriscar qualquer interação direta que possa soar o alarme.

| | Passivo | Ativo |
|---|---|---|
| Interação direta com o alvo | Não | Sim |
| Risco de detecção | Baixo | Alto |
| Exemplos | Whois, Nslookup, Google Hacking, Sublist3r | Nmap, Dirb/Dirbuster, Nikto |

esse é o primeiro passo real contra qualquer sistema.
