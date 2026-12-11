# Adaptação do DIO Agent para estudos de AppSec

Este repositório documenta uma adaptação experimental do [DIO Agent](https://github.com/digitalinnovationone/dio-agent), projeto originalmente desenvolvido pela Digital Innovation One (DIO).

O trabalho teve como objetivo explorar a personalização de um agente de IA para apoiar o aprendizado de Application Security (AppSec), utilizando a estrutura e os recursos do projeto original.

## O que foi desenvolvido

- **Skill de análise de vulnerabilidades:** roteiro de análise organizado em cinco camadas: aplicação e código, autenticação e controle de acesso, dados e banco de dados, configuração e ambiente, infraestrutura e exposição.
- **Base de conhecimento:** inclusão de conceitos básicos de segurança da informação e vulnerabilidades.
- **Personalização do agente:** ajustes nas instruções e na persona para orientar análises de segurança com linguagem didática.
- **Experimentos práticos:** exercícios envolvendo SQL Injection e falhas de controle de acesso, com análise dos problemas e propostas de correção.

## Estrutura das contribuições

| Diretório ou arquivo | Descrição |
|---|---|
| `skills/vulnerability-analysis/` | Skill de análise de vulnerabilidades |
| `agent/knowledge/security-basics.md` | Base de conhecimento sobre segurança |
| `agent/persona.md` | Personalização das instruções do agente |
| `agent/app.py` | Exemplo de código utilizado no experimento de SQL Injection |
| `AGENTS.md` | Referência à nova skill e à base de conhecimento |
| `docs/appsec/` | Documentação dos experimentos |

## Escopo

Esta adaptação tem finalidade educacional e experimental. As correções documentadas são propostas de solução e não foram aplicadas nem validadas em uma aplicação real.

## Créditos e referência

**Projeto original:** [DIO Agent - Digital Innovation One](https://github.com/digitalinnovationone/dio-agent).

A autoria do projeto-base e de sua estrutura original é da DIO e dos respectivos contribuidores. Este repositório reúne adaptações e experimentos desenvolvidos no contexto do estudo de AppSec. Não se trata de uma publicação oficial nem de um projeto afiliado à DIO.
