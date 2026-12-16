# SQL Injection (SQLi)

Injeção de código SQL malicioso em campos de entrada de uma aplicação que se comunica com um banco de dados. Diferente do XSS (que é client-side), o SQLi é uma falha **server-side**, o código injetado é executado diretamente pelo banco de dados do servidor.

## Nessa documentação deixarei um tutorial de como é feito os ataques, utilizarei o [AMBIENTE] para testar essa vuln.
> Apenas para fins didáticos!

# Menu de navegação
- [Onde as falhas ocorrem](#onde-as-falhas-ocorrem)
- [Riscos de um SQLi](#riscos-de-um-sqli)
- [Tutorial do SQLi básico](#tutorial-do-sqli-basico)
- Tutorial prático de SQLi: do acesso ao banco ao vazamento de senha
  - [Conectando via SSH](#conectando-via-ssh)
  - [Entrando no MySQL](#entrando-no-mysql)
  - [Mapeando o banco: quais bancos existem?](#mapeando-o-banco-quais-bancos-existem)
  - [Mapeando as tabelas](#mapeando-as-tabelas)
  - [Olhando o que tem na tabela](#olhando-o-que-tem-na-tabela)
  - [Filtrando por um usuário específico](#filtrando-por-um-usuario-especifico)
  - [A query que todo mundo da área já viu (e usou)](#a-query-que-todo-mundo-da-area-ja-viu-e-usou)
## Material de apoio
[Site detalhado aqui](https://portswigger.net/web-security/sql-injection)
[Pagina com payload](https://portswigger.net/web-security/sql-injection/cheat-sheet)

---

## Onde as falhas ocorrem

A causa raiz é a mesma de outras injeções: **falta de sanitização/validação dos dados** enviados pelo usuário antes de montar a query SQL. Quando a aplicação concatena diretamente a entrada do usuário dentro do comando SQL (em vez de usar queries parametrizadas), o atacante pode alterar a lógica da consulta.

## Riscos de um SQLi
- Extração de dados sensíveis (senhas, dados pessoais)
- Bypass de autenticação (login sem senha válida)
- Modificação ou exclusão de dados no banco
- Em casos extremos, execução de comandos no servidor

---
# SQLi na prática: do acesso SSH ao vazamento de senha

Nesse tutorial vamos simular uma invasão real, passo a passo, desde conectar na máquina vulnerável até extrair credenciais direto do banco de dados usando uma das técnicas mais clássicas (e mais usadas até hoje) de SQL Injection.

Ambiente: Metasploitable2.

---

## Conectando via SSH

O primeiro passo é acessar a máquina alvo via SSH, com o comando padrão:

```
ssh msfadmin@192.168.201.10
```

![image](images/acessandoBD-forSquli-1.png)

Só que, como você pode ver no print acima, esse comando deu erro: `no matching host key type found`. Isso acontece porque versões modernas do SSH desativaram, por padrão, algoritmos de chave considerados fracos, como `ssh-rsa` e `ssh-dss`, por segurança. O problema é que o Metasploitable2 é uma máquina propositalmente antiga e desatualizada (feita justamente pra servir de alvo de treino), e ela só sabe se comunicar usando esses algoritmos "velhos". Quando o cliente SSH novo tenta falar com o servidor antigo, eles simplesmente não conseguem "se entender".

A solução é forçar o cliente a aceitar esses algoritmos antigos só pra essa conexão específica:

```
ssh -oHostKeyAlgorithms=+ssh-rsa,ssh-dss msfadmin@192.168.201.10
```

![image](images/acessandoBD-forSquli-2.png)

Conexão estabelecida. Agora estamos dentro da máquina.

---

## Entrando no MySQL

Com acesso à máquina, o próximo passo é entrar no banco de dados. Rodamos:

```
sudo mysql -p
```

Esse comando abre o cliente de linha de comando do MySQL com privilégios elevados, pedindo a senha de acesso ao banco. É a partir daqui que a mágica (ou melhor, a investigação) começa.

---

## Mapeando o banco: quais bancos existem?

Dentro do MySQL, o primeiro instinto de qualquer atacante (ou pentester) é descobrir o que tem disponível. Pra isso, usamos:

```
SHOW DATABASES;
```

![image](images/acessandoBD-forSquli-3.png)

Esse comando lista todos os bancos de dados presentes no servidor. É tipo abrir o armário de uma casa que você acabou de invadir, só pra ver quantos cômodos (bancos) tem ali dentro.

---
## Selecionando o banco de dados

Depois de ver a lista de bancos disponíveis, precisamos "entrar" em um deles antes de poder ver suas tabelas. Pra isso, usamos:

```
USE owasp10;
```

![image](images/acessandoBD-forSquli-4.png)

O comando `USE` funciona como um "entrar na pasta certa antes de mexer nos arquivos". Sem ele, o MySQL não sabe em qual banco você quer trabalhar, então os próximos comandos (como o `SHOW TABLES` que vem a seguir) não teriam contexto de onde procurar.

> O nome `owasp10` não é coincidência: faz referência direta ao **OWASP Top 10**, a lista das dez vulnerabilidades mais críticas em aplicações web, mantida pela OWASP (a mesma organização que já citamos lá no início do tutorial de XSS). É bem comum ambientes de treino usarem esse nome justamente pra deixar claro que aquele banco foi montado pra treinar explorações ligadas a essa lista.

## Mapeando as tabelas

Agora que já estamos "dentro" do banco certo, podemos ver o que ele guarda:

```
SHOW TABLES;
```

![image](images/acessandoBD-forSquli-5.png)


Agora sabemos exatamente quais tabelas existem dentro daquele banco. Alguma delas tem nome bem sugestivo, tipo `accounts`. Já dá pra imaginar o que tem lá dentro.

---

## Olhando o que tem na tabela

Chegou a hora de abrir a tabela inteira e ver tudo que ela guarda:

```
SELECT * FROM accounts;
```

![image](images/acessandoBD-forSquli-6.png)

O `*` (asterisco) aqui significa "todas as colunas". É o jeito mais direto de pedir ao banco: me mostra tudo que você tem aí dentro, sem filtro nenhum.

---

## Filtrando por um usuário específico

Agora, em vez de pedir tudo, vamos ser mais cirúrgicos e buscar só o registro de um usuário específico:

```
SELECT username FROM accounts WHERE username = 'john';
```

![image](images/acessandoBD-forSquli-7.png)

Essa é uma query normal, do tipo que qualquer sistema de login real faz por trás dos panos quando você digita seu usuário: o banco procura, na tabela inteira, a linha onde o valor da coluna `username` é exatamente igual a `john`.

---

## A query que todo mundo da área já viu (e usou)

E agora chegamos na parte boa. Essa aqui é, sem exagero, uma das queries mais icônicas de toda a história do hacking de aplicações web. Se você já viu algum filme, documentário ou meme sobre hackers, as chances de já ter cruzado com essa lógica são enormes:

```
SELECT username, password FROM accounts WHERE username = 'john' OR 1=1;
```

![image](images/acessandoBD-forSquli-8.png)

Repara na mágica: `1=1` é uma condição que é **sempre verdadeira**, sempre, não importa o contexto. Não existe cenário em que `1` seja diferente de `1`. E como usamos o operador `OR` (ou), a lógica da cláusula `WHERE` vira: "me retorna a linha onde o usuário é john, OU (e aqui está o pulo do gato) me retorna literalmente qualquer linha, porque essa segunda condição é sempre verdadeira de qualquer jeito."

Resultado: o banco ignora completamente o filtro de usuário e devolve **a tabela inteira**, usuário e senha de todo mundo, de uma vez só.

Esse é o coração conceitual de boa parte dos ataques de SQL Injection usados pra burlar telas de login (o clássico `' OR 1=1 --`, que você provavelmente vai ver em todo material sério sobre o assunto). A diferença é que aqui estamos rodando direto no console do banco pra entender a lógica por dentro, mas em um ataque real esse mesmo raciocínio é injetado através de um campo de formulário vulnerável, tipo o campo de senha de um site.

> Curiosidade: o `1=1` é só o exemplo mais famoso. Qualquer expressão que sempre resulte em verdadeiro funciona igual, tipo `'a'='a'` ou `2>1`. O nome bonito pra isso é "condição tautológica".

> ⚠️ Testar isso só em ambientes próprios e autorizados (Metasploitable, DVWA, labs oficiais). Fazer isso contra sistemas reais sem autorização é crime.

