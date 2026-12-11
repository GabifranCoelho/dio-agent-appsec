# Registro de experimento: análise inicial de SQL Injection

**Status:** análise inicial; correção proposta, ainda sem validação.  
**Escopo:** revisão estática do código apresentado. Nenhum teste de exploração foi executado e nenhum arquivo original foi alterado.

## 1. Objetivo do experimento

Documentar a análise de segurança do código de login, registrar a vulnerabilidade observada, avaliar seu risco e descrever uma proposta de correção. O objetivo não inclui executar ataques nem validar a correção nesta etapa.

## 2. Arquivo analisado e vulnerabilidade identificada

O arquivo analisado foi `agent/app.py` (não havia `app.py` na raiz do projeto). A função `fazer_login`, especialmente nas linhas 7–9, constrói uma consulta SQL interpolando diretamente os valores de `usuario` e `senha` e a executa com `cursor.execute(query)`.

**Fato observado:** os dados recebidos são inseridos na string SQL sem parâmetros.  
**Vulnerabilidade identificada:** SQL Injection (injeção de SQL), com potencial de alterar a lógica da consulta de autenticação.

## 3. Explicação técnica da SQL Injection

SQL Injection ocorre quando dados controláveis pelo usuário são incorporados à sintaxe de uma consulta SQL, em vez de serem tratados exclusivamente como valores. Assim, caracteres e operadores da entrada podem ser interpretados pelo banco como parte do comando.

Neste código, a consulta é montada por interpolação de strings. Em um ambiente de laboratório e usando uma cópia isolada do banco, uma entrada cuidadosamente construída no campo de usuário poderia modificar a condição `WHERE` e, dependendo da consulta efetivamente formada, fazer com que a verificação aceite uma condição diferente da pretendida. Isso descreve um cenário possível, não um resultado de teste: nenhum payload foi executado nesta análise.

## 4. Impacto, probabilidade e severidade

- **Impacto potencial:** alto. Se a função for alcançável por um usuário não confiável, a falha pode permitir contornar a autenticação e obter acesso não autorizado. O trecho analisado não demonstra acesso ou extração de outras tabelas, portanto não se afirma esse impacto.
- **Probabilidade de exploração:** alta sob a condição de que entradas controláveis por terceiros cheguem à função. A consulta não parametriza nem neutraliza os valores. A exposição da função e os controles ao redor não foram inspecionados; por isso, a probabilidade no sistema completo não pode ser determinada apenas por este arquivo.
- **Classificação de severidade:** alta, considerando o impacto potencial sobre autenticação e a facilidade de construir a consulta com entrada controlada. A classificação é uma avaliação do trecho e depende de sua exposição e contexto de implantação, que não foram verificados.

## 5. MITRE ATT&CK

A técnica considerada foi **T1190 — Exploit Public-Facing Application**, de forma condicional. Ela é aplicável se esta função fizer parte de uma aplicação acessível publicamente e a vulnerabilidade puder ser explorada por meio dessa aplicação. O trecho isolado não comprova que exista uma aplicação web, que o serviço esteja exposto à internet ou que haja uma rota até a função. Sem essas condições confirmadas, a associação à técnica não pode ser afirmada como fato.

## 6. Possível armazenamento inseguro de senhas — não confirmado

A consulta compara a coluna `password` diretamente com a senha recebida. Isso pode indicar armazenamento de senhas em texto puro, mas o código analisado não inclui o esquema do banco nem o processo de cadastro e armazenamento de usuários.

Portanto, **o armazenamento em texto puro é uma hipótese não confirmada**, e não uma vulnerabilidade comprovada por este trecho. Caso se confirme, deve-se migrar para armazenamento de hashes de senha com uma função apropriada para senhas, como Argon2, e não guardar as senhas originais.

## 7. Proposta de correção apresentada

A correção proposta substitui a interpolação de strings por uma consulta parametrizada do SQLite. Os marcadores `?` mantêm os valores de `usuario` e `senha` separados da instrução SQL. A proposta preserva a estrutura e a lógica original da função, sem alterar o banco ou adicionar bibliotecas.

```python
import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()

    query = "SELECT * FROM usuarios WHERE username = ? AND password = ?"

    cursor.execute(query, (usuario, senha))
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado."
```

Essa proposta trata especificamente a SQL Injection. A proteção das senhas com hashes apropriados, por exemplo Argon2, é uma melhoria adicional que depende da confirmação de como as senhas são armazenadas e não faz parte desta correção.

**Validação pendente:** a proposta não foi aplicada nem testada. Não houve execução de payload, teste de autenticação, inspeção do banco ou confirmação de comportamento em caso de falha. A correção deve ser validada em ambiente de laboratório, sem usar dados de produção.
