# Fundamentos de segurança de aplicações (AppSec)

Este material apresenta ideias básicas de segurança de aplicações para quem está começando. Os exemplos usam o registro `docs/appsec/experimentos/registro-experimento-sql-injection.md`, que documenta uma análise inicial de `agent/app.py`. A análise foi feita por leitura do código; não houve execução de payload nem validação da correção proposta.

## O que é AppSec?

AppSec é a prática de pensar em segurança durante a criação, configuração e manutenção de uma aplicação. A ideia é reduzir riscos antes que um problema seja usado para acessar contas ou dados sem autorização.

## O que é uma vulnerabilidade?

É uma falha em código, configuração ou desenho que pode permitir um comportamento inseguro. Encontrar uma condição vulnerável não significa que alguém já a explorou. Ao analisar um programa, separe o que o código mostra do que depende de contexto ainda desconhecido.

No experimento, foi observado que a consulta de login é montada com valores recebidos do usuário. Isso sustenta a identificação de risco de SQL Injection no código. Não demonstra que a aplicação esteja exposta na internet nem que um ataque tenha sido executado.

## O que é SQL Injection?

SQL Injection (injeção de SQL) acontece quando uma entrada fornecida pelo usuário é incorporada à sintaxe de uma consulta, permitindo que seja interpretada como parte do comando em vez de somente como dado.

No exemplo analisado, a função de login insere `usuario` e `senha` diretamente numa string SQL. Se a entrada puder alterar a condição da consulta, a lógica de autenticação pode ser afetada. Essa é uma explicação do risco identificado por inspeção; nenhum payload foi executado no experimento registrado.

## Por que usar consultas parametrizadas?

Consultas parametrizadas mantêm o comando SQL separado dos valores. O banco recebe cada entrada como dado, não como parte da sintaxe da consulta. Para SQLite, o padrão é usar `?` como marcador:

```python
cursor.execute(
    "SELECT * FROM usuarios WHERE username = ? AND password = ?",
    (usuario, senha),
)
```

O objetivo desta correção é demonstrar a prevenção de SQL Injection: os marcadores `?` mantêm `usuario` e `senha` como valores, separados da instrução SQL. Ela preserva a estrutura original da consulta de login e não altera a estrutura do banco nem introduz bibliotecas adicionais. Esta é a correção proposta para o experimento, ainda não aplicada nem validada.

## Autenticação e controle de acesso

Autenticação verifica quem está tentando entrar, por exemplo, por meio de uma conta e uma senha. Controle de acesso determina o que essa conta pode fazer. Uma aplicação deve verificar a identidade e também conferir a permissão necessária para cada ação; estar autenticado não deve dar acesso automático a todos os dados.

No experimento, a função analisada realiza uma verificação de login. O trecho disponível não permite avaliar as permissões do restante da aplicação.

## Proteção de senhas

Senhas não devem ser guardadas em texto puro. Em geral, sistemas armazenam um hash produzido por uma função própria para senhas e verificam a senha informada contra esse hash. Um hash não é a senha original; a função é projetada para dificultar a recuperação da senha caso o banco seja exposto.

No experimento, o código compara a coluna `password` com a senha recebida. Isso pode sugerir armazenamento em texto puro, mas o esquema do banco e o cadastro de usuários não foram examinados. Portanto, essa possibilidade continua **não confirmada**. Argon2 é um exemplo de algoritmo apropriado para gerar hashes de senhas; essa melhoria não faz parte da correção atual de SQL Injection.

## Configurações e dependências inseguras

Configurações inseguras podem expor arquivos, credenciais ou detalhes internos. Dependências desatualizadas ou vulneráveis também podem criar riscos. Para avaliar esses pontos, é preciso examinar arquivos de configuração, dependências e o modo como a aplicação é executada. O trecho do experimento não fornece essas informações; não é possível afirmar que haja problemas nessas áreas.

## Segurança em camadas

Uma análise organizada observa diferentes partes do sistema, porque uma única correção não cobre todos os riscos:

1. **Aplicação e código:** lógica, implementação e entradas.
2. **Autenticação e controle de acesso:** login, senhas e permissões.
3. **Dados e banco de dados:** consultas, exposição e tratamento dos dados.
4. **Configuração e ambiente:** arquivos, configurações, dependências e informações sensíveis.
5. **Infraestrutura e exposição:** serviços, portas, rede e acesso à aplicação, quando houver dados disponíveis.

No caso registrado, há evidência no código para avaliar a construção da consulta SQL. A correção proposta é utilizar consultas parametrizadas do SQLite, preservando a consulta de login; ela ainda não foi aplicada nem validada. Não há dados suficientes para concluir sobre exposição de rede, infraestrutura ou armazenamento efetivo das senhas. A proposta de correção deve ser distinguida de uma correção implementada e testada.
