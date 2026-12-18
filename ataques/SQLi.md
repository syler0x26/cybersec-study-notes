# SQL Injection (SQLi)

Injeção de código SQL malicioso em campos de entrada de uma aplicação que se comunica com um banco de dados. Diferente do XSS (que é client-side), o SQLi é uma falha **server-side**, o código injetado é executado diretamente pelo banco de dados do servidor.

## Nessa documentação deixarei um tutorial de como é feito os ataques, utilizarei o [AMBIENTE] para testar essa vuln.
> Apenas para fins didáticos!

# Menu de navegação

- **Fundamentos**
  - [Onde as falhas ocorrem](#onde-as-falhas-ocorrem)
  - [Riscos de um SQLi](#riscos-de-um-sqli)

- **Tutorial prático: extração de credenciais via SQLi**
  - [Conectando via SSH](#conectando-via-ssh)
  - [Entrando no MySQL](#entrando-no-mysql)
  - [Mapeando o banco: quais bancos existem?](#mapeando-o-banco-quais-bancos-existem)
  - [Selecionando o banco de dados](#selecionando-o-banco-de-dados)
  - [Mapeando as tabelas](#mapeando-as-tabelas)
  - [Olhando o que tem na tabela](#olhando-o-que-tem-na-tabela)
  - [Filtrando por um usuário específico](#filtrando-por-um-usuario-especifico)
  - [A query que todo mundo da área já viu (e usou)](#a-query-que-todo-mundo-da-area-ja-viu-e-usou)

- **Entendendo o bypass de login por dentro: de AND para OR**
  - [Conectando na máquina via SSH](#conectando-na-maquina-via-ssh)
  - [Localizando o arquivo de login do DVWA](#localizando-o-arquivo-de-login-do-dvwa)
  - [Trazendo o arquivo pra sua máquina](#trazendo-o-arquivo-pra-sua-maquina)
  - [Abrindo e editando o arquivo](#abrindo-e-editando-o-arquivo)
  - [Salvando a alteração](#salvando-a-alteracao)
  - [Testando o resultado](#testando-o-resultado)

- **Tipos de teste em SQLi**
  - [Teste baseado em erro (Error-based)](#teste-baseado-em-erro-error-based)
  - [Teste booleano (Boolean-based)](#teste-booleano-boolean-based)

- **[SQL Blind (Cego)](#sql-blind-cego)**
  - [Automatizando com o ZAP (Fuzzer)](#automatizando-com-o-zap-fuzzer)
    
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

## Entendendo o bypass de login por dentro: de AND para OR

Até agora vimos SQL Injection sempre pelo lado de fora, testando payloads direto no campo de entrada de uma aplicação. Nessa seção vamos fazer o caminho inverso: abrir o código-fonte real do DVWA e ver, linha por linha, o motivo exato pelo qual aquele payload funciona.

> ⚠️ Atenção importante: isso é um exercício **didático**. Em um cenário real de pentest ou ataque, você **não tem acesso ao código-fonte da aplicação**. O que você faz na prática é testar hipóteses direto pelo campo de login, sem nunca ver o código por trás. Aqui, como estamos em um ambiente de laboratório que é nosso, vamos abrir o código só pra entender o "porquê" por trás do que já exploramos de fora.

### Conectando na máquina via SSH

Mesmo processo que já vimos antes:

```
ssh -oHostKeyAlgorithms=+ssh-rsa,ssh-dss msfadmin@192.168.201.10
```

### Localizando o arquivo de login do DVWA

Dentro da máquina, navegamos até a pasta onde o DVWA está instalado:

```
cd /var/www/
cd dvwa/
ls
```

Se aparecer o arquivo `login.php` na listagem, achamos o lugar certo.

### Trazendo o arquivo pra sua máquina

Em vez de editar diretamente dentro da máquina alvo, vamos copiar o arquivo pra nossa máquina (Kali) usando `scp`. Abra um **novo terminal** (deixe o SSH anterior aberto) e rode:

```
scp -oHostKeyAlgorithms=+ssh-rsa,ssh-dss msfadmin@192.168.201.10:/var/www/dvwa/login.php /home/kali/Downloads
```

O `scp` funciona como um "copiar e colar" entre máquinas diferentes via SSH. Nesse comando, estamos dizendo: pegue o arquivo `login.php` que está lá na máquina `192.168.201.10`, dentro daquele caminho, e traga ele pra cá, salvando na pasta `/home/kali/Downloads` da minha própria máquina.

### Abrindo e editando o arquivo

Com o arquivo já na sua máquina, voltamos pro terminal do Kali e abrimos ele com o editor `vim`:

```
sudo vim login.php
```

Dentro do arquivo, vamos encontrar uma linha parecida com esta:

```php
$qry = "SELECT * FROM users WHERE user = '$user' AND password = '$pass'";
```

Essa é a query que o sistema monta por trás dos panos toda vez que alguém tenta fazer login. Repara na lógica: ela exige que **as duas condições sejam verdadeiras ao mesmo tempo** (usuário certo **E** senha certa), por causa do operador `AND`.

![image](images/editarArqDVWA.png)

Agora vamos trocar o `AND` por `OR`:

```php
$qry = "SELECT * FROM users WHERE user = '$user' OR password = '$pass'";
```

Com `OR`, basta que **uma das duas condições** seja verdadeira pra a query retornar um resultado. Ou seja, se você souber (ou adivinhar) só o nome de um usuário válido, nem precisa saber a senha dele, o banco já devolve o registro mesmo assim.

> Isso é literalmente a mesma lógica da query `WHERE username = 'john' OR 1=1` que já vimos antes, só que agora aplicada direto numa tela de login real, em vez de rodar no console do MySQL.

### Salvando a alteração

No `vim`, pra salvar e sair:
1. Pressione `Esc`
2. Digite `:wq`
3. Pressione `Enter`

### Testando o resultado

Agora é só abrir o navegador, acessar o DVWA e tentar logar preenchendo **apenas o campo de usuário** (ex: `admin`), deixando a senha em branco ou com qualquer valor incorreto.

Como a query agora usa `OR`, o simples fato do usuário `admin` existir no banco já é suficiente pra autenticação passar, mesmo sem a senha correta.

![image](images/telaDVWA.png)

## Tipos de teste em SQLi

Nem todo sistema vulnerável se comporta igual quando recebe um payload malicioso. Dependendo de como a aplicação reage, usamos estratégias diferentes pra confirmar e explorar a falha. Dois dos métodos mais conhecidos são o teste baseado em erro e o teste booleano.

### Teste baseado em erro (Error-based)

Esse é o cenário dos sonhos de qualquer atacante, só que também o mais raro de encontrar em sistemas bem configurados: a própria aplicação entrega, de bandeja, a mensagem de erro do banco de dados. É basicamente o sistema confessando como a query foi montada por dentro.

No DVWA, na seção de SQL Injection em modo **Low**, se você digitar uma aspas simples (`'`) no campo de User ID, o sistema quebra e exibe um erro de sintaxe SQL na tela. Essa mensagem de erro é ouro: ela revela a estrutura real da query.

Vamos supor que, por trás dos panos, a aplicação monta algo assim:
```sql
SELECT * FROM coluna WHERE id = 'var';
```

Ao testarmos com o valor `1'`, a aspas simples do nosso input se junta com as aspas que já existem na query, e o banco recebe algo deformado. É aqui que a contagem de aspas vira uma ferramenta de investigação:

- Input `1'` → a query fica com as aspas desencontradas: `'1'''`
- Input `'1` → outra combinação de aspas aparece: `'1''`

Ajustando esse joguinho de aspas aos poucos, e lendo a mensagem de erro retornada a cada tentativa, conseguimos reconstruir exatamente como a query original está estruturada, o que abre caminho pra montar um payload funcional de verdade.

### Teste booleano (Boolean-based)

Quando o sistema não devolve nenhuma mensagem de erro útil (o cenário mais comum em aplicações mais bem protegidas), a abordagem muda: em vez de ler erros, a gente lê **comportamentos**. É um jogo de perguntas de sim ou não.

No DVWA, na mesma seção de SQLi, o campo pede um User ID. Testando valores de 1 até 8, descobrimos que o sistema só retorna resultado pra IDs entre **1 e 5**, ou seja, só existem 5 usuários cadastrados. Toda vez que buscamos um ID fora desse intervalo e a página não retorna nada, isso é, na prática, um `false`.

A partir daí, começamos a testar condições lógicas diretamente, tipo:
```sql
' OR '1' = '1
```

Se a página responder de forma diferente (retornando dados, mudando de comportamento visual, etc.), sabemos que a condição foi avaliada como verdadeira. Repetindo isso com perguntas cada vez mais específicas (uma por uma, caractere por caractere, em ataques mais avançados), é possível extrair informação do banco **sem nunca ver um único erro na tela**, só observando se a resposta é "sim" ou "não".

> Essa seção de teste booleano ainda está em construção, mais conteúdo por vir.

## SQL Blind (Cego)

Esse é o cenário mais desafiador e também o mais comum na vida real: o sistema não devolve nenhuma mensagem de erro, nem nenhuma pista visível sobre o que está acontecendo por trás. É por isso que o nome é "blind" (cego): você está literalmente no escuro, sem feedback direto do banco de dados.

Diferente do teste baseado em erro, aqui não dá pra simplesmente ler uma mensagem e ajustar o payload. O trabalho vira um processo de tentativa e observação: fazemos alterações sucessivas no payload e analisamos mudanças sutis na resposta da aplicação (tempo de resposta, conteúdo da página, presença ou ausência de algum elemento), até conseguirmos confirmar, pedaço por pedaço, informações do banco.

Na prática, é o tipo de injeção que exige paciência e automação, testar cada possibilidade manualmente, caractere por caractere, levaria uma eternidade. É exatamente aqui que ferramentas de automação entram em cena.

### Automatizando com o ZAP (Fuzzer)

O OWASP ZAP tem uma funcionalidade chamada **Fuzzer**, feita exatamente pra isso: testar várias variações de payload de forma automática contra um campo específico, sem precisar digitar cada tentativa manualmente.

O processo começa assim:

1. Entramos na aba **Ataque Manual** do ZAP
2. Inserimos a URL do alvo que queremos testar
3. A partir daí, selecionamos o ponto exato da requisição onde o payload vai entrar (o parâmetro vulnerável), e o Fuzzer se encarrega de testar uma lista inteira de variações naquele ponto, uma atrás da outra

Essa abordagem transforma um processo manual e repetitivo em algo escalável, permitindo testar centenas de combinações de payload em questão de minutos, exatamente o tipo de força necessária pra "enxergar no escuro" de um SQL Blind.

> ⚠️ Lembrando sempre: isso só deve ser testado em ambientes próprios e autorizados (DVWA, labs locais). Fazer isso contra sistemas reais sem autorização é crime.
