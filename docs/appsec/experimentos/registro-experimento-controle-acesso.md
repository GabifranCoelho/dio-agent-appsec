# Registro de experimento: controle de acesso por unidade

**Status:** análise estática; correção proposta, ainda sem validação.  
**Escopo:** revisão do trecho de código apresentado na conversa. Nenhum teste foi executado e nenhum arquivo original foi alterado.

## 1. Objetivo do experimento

Analisar a função `consultar_solicitacao`, identificar possíveis falhas de segurança no controle de acesso por unidade e registrar uma proposta de correção. A análise não busca comprovar impacto na aplicação completa, pois as rotas e a API não foram apresentadas.

## 2. Cenário funcional apresentado

O usuário já passou pela autenticação e o objeto `usuario` contém seu perfil e sua `unidade_id`.

- Administradores podem consultar solicitações de qualquer unidade.
- Operadores só podem consultar solicitações pertencentes à própria unidade.

## 3. Código original analisado

```python
def consultar_solicitacao(usuario, id_solicitacao, conexao):
    if usuario is None:
        return None

    cursor = conexao.cursor()
    cursor.execute(
        "SELECT id, unidade_id, descricao FROM solicitacoes WHERE id = ?",
        (id_solicitacao,)
    )
    solicitacao = cursor.fetchone()

    if solicitacao is None:
        return None

    if usuario["perfil"] == "administrador":
        return solicitacao

    if usuario["perfil"] == "operador":
        return solicitacao

    return None
```

## 4. Vulnerabilidade identificada

Foi identificada no trecho uma **falha de autorização relacionada à unidade do usuário**. A função permite que um operador receba a solicitação encontrada sem confirmar se ela pertence à unidade desse operador.

Autenticação verifica quem é o usuário; autorização verifica quais dados esse usuário pode acessar. Neste cenário, o problema está na autorização: a função não aplica a restrição de unidade definida para operadores.

## 5. Evidências observadas no código

- A consulta retorna `id`, `unidade_id` e `descricao`.
- O perfil de administrador é verificado e a solicitação é retornada, conforme o cenário permite.
- O bloco de operador também retorna a solicitação diretamente.
- Não há comparação entre a unidade da solicitação e `usuario["unidade_id"]`.
- Com o comportamento padrão do SQLite, `fetchone()` retorna uma tupla. Como as colunas foram selecionadas na ordem `id, unidade_id, descricao`, o índice `1` corresponde a `unidade_id`.

Esses pontos demonstram a falha no trecho. Não demonstram que ela tenha sido explorada nem que dados tenham sido acessados indevidamente.

## 6. Classificação nas cinco camadas de segurança

1. **Aplicação e código:** a lógica não aplica a regra de unidade para operadores.
2. **Autenticação e controle de acesso:** falha de autorização; o acesso à solicitação não é condicionado à unidade do operador.
3. **Dados e banco de dados:** a consulta busca pelo ID e retorna a unidade, mas essa informação não é usada para restringir o retorno ao operador. A consulta usa parâmetro `?` para o ID; não foi identificada SQL Injection nesse trecho.
4. **Configuração e ambiente:** não há informações suficientes para avaliar configurações ou dependências.
5. **Infraestrutura e exposição:** não há informações suficientes para avaliar serviços, rede ou exposição. Não se presume que a aplicação esteja exposta à internet.

## 7. Avaliação de impacto, probabilidade e severidade

- **Impacto potencial: médio.** Se o operador puder invocar a função para IDs de outras unidades e não houver outra verificação, poderá receber os dados retornados, incluindo a descrição. A sensibilidade real da descrição e o alcance dos dados não foram informados.
- **Probabilidade: média, condicionada.** Depende de operadores conseguirem fornecer ou influenciar o ID e de não existir uma verificação adicional nos caminhos que chamam a função. As rotas e a API não foram apresentadas, então a probabilidade na aplicação completa não pode ser confirmada.
- **Severidade: média, preliminar.** A falha de autorização está demonstrada no código, mas o impacto completo depende do acesso à função, dos dados envolvidos e de possíveis controles externos a ela.

## 8. Proposta de correção apresentada pelo agente

Manter o acesso amplo para administradores e, para operadores, retornar a solicitação somente quando a unidade da solicitação for igual à unidade do usuário autenticado. Caso contrário, negar o acesso retornando `None`. Perfis não reconhecidos continuam sem acesso.

## 9. Explicação das alterações propostas

A versão proposta guarda `solicitacao[1]` em `unidade_solicitacao`, pois a tupla retornada pelo SQLite segue a ordem das colunas do `SELECT`. Em seguida, compara esse valor com `usuario["unidade_id"]` no bloco de operador.

Com isso, a solicitação só é retornada ao operador se as unidades coincidirem. Administradores continuam recebendo solicitações de qualquer unidade. A consulta parametrizada original foi preservada e não foram introduzidas bibliotecas adicionais.

```python
def consultar_solicitacao(usuario, id_solicitacao, conexao):
    if usuario is None:
        return None

    cursor = conexao.cursor()
    cursor.execute(
        "SELECT id, unidade_id, descricao FROM solicitacoes WHERE id = ?",
        (id_solicitacao,)
    )
    solicitacao = cursor.fetchone()

    if solicitacao is None:
        return None

    # fetchone() retorna uma tupla na ordem das colunas do SELECT:
    # id, unidade_id, descricao.
    unidade_solicitacao = solicitacao[1]

    if usuario["perfil"] == "administrador":
        return solicitacao

    if usuario["perfil"] == "operador":
        if unidade_solicitacao == usuario["unidade_id"]:
            return solicitacao
        return None

    return None
```

Exemplos esperados, ainda não testados:

- Administrador da unidade 10 consulta uma solicitação da unidade 20: a função retorna a solicitação.
- Operador da unidade 10 consulta uma solicitação da unidade 10: a função retorna a solicitação.
- Operador da unidade 10 consulta uma solicitação da unidade 20: a função retorna `None`.
- Usuário ausente, solicitação inexistente ou perfil não reconhecido: a função retorna `None`.

## 10. Limitações e informações a verificar

Esta avaliação é estática e se limita ao trecho fornecido. Nenhum teste foi executado; a correção é apenas uma proposta e não foi validada.

Para estimar o impacto na aplicação completa, ainda seria necessário verificar:

- quais rotas ou endpoints chamam a função e como recebem o ID da solicitação;
- se há outras verificações de autorização antes ou depois da chamada;
- como a aplicação diferencia solicitação inexistente de acesso negado e como registra essas ocorrências;
- os tipos e valores reais de `perfil`, `unidade_id` e das colunas retornadas;
- a sensibilidade da descrição e o volume de solicitações acessíveis;
- os testes existentes para acesso de administradores e operadores de unidades diferentes.

Não se conclui que houve exploração, vazamento ou acesso indevido na aplicação completa. Esses impactos dependem de contexto ainda não apresentado.
