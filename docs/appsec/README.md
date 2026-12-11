# Especialização em Segurança de Aplicações (AppSec)

Esta pasta reúne a documentação da especialização em segurança de aplicações adicionada ao DIO Agent como parte de um projeto de aprendizado.

A proposta é ajudar estudantes iniciantes a fazer uma análise básica de código e aplicações, identificando possíveis problemas, entendendo seus riscos e conhecendo formas simples de correção.

## O que foi acrescentado

- Uma skill chamada `vulnerability-analysis`, com um roteiro de análise organizado em cinco camadas: aplicação e código; autenticação e controle de acesso; dados e banco de dados; configuração e ambiente; infraestrutura e exposição.
- Uma base de conhecimento introdutória sobre AppSec em `agent/knowledge/security-basics.md`.
- Orientações complementares na persona e no arquivo `AGENTS.md` do agente.

## Experimentos realizados

1. [SQL Injection](experimentos/registro-experimento-sql-injection.md): análise de uma consulta de login que montava o comando SQL por interpolação de valores.
2. [Controle de acesso por unidade](experimentos/registro-experimento-controle-acesso.md): análise de uma função que permitia ao operador receber solicitações sem verificar se pertenciam à sua unidade.

Os registros apresentam o código analisado, os pontos identificados e propostas de correção.

## Observação

Os exemplos foram usados para estudar o funcionamento da skill. As análises foram estáticas: não foram executados testes de exploração e as correções registradas são propostas, ainda não validadas por testes.

Este material tem finalidade educacional e não representa uma auditoria completa de segurança.
