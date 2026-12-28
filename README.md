# Painel de demonstração para agências de publicidade

Painel em Power BI com 12 telas para três setores de uma agência: mídia, produção e financeiro. Ele responde em que etapa está cada processo, quanto já foi faturado e quanto falta receber.

**[Abrir o painel](https://movedata.com.br/agencias/dashboard)** (funciona melhor no computador)

> Valores, clientes, campanhas e profissionais são fictícios. A estrutura das telas é a que usamos em projeto real.

![Análise de faturamento: total aprovado, faturado, repasse, lucro e evolução por mês](imagens/financeiro-analise-de-faturamento.jpg)

## O problema

O sistema de gestão da agência registra o job, mas a resposta do dia a dia costuma sair de uma planilha montada à mão: o que está em correção, o que foi entregue e não foi faturado, quanto sobra depois do repasse. O painel lê esses registros e mostra a resposta pronta.

## As telas

| Setor | Visão geral | Análise | Acompanhamento | Detalhe |
|---|---|---|---|---|
| **Mídia** | Processos e valor por etapa | Compras por meio, veículo e campanha | Semana atual contra a anterior | Lista de processos |
| **Produção** | Processos e valor por etapa | Compras por tipo e fornecedor | Semana atual contra a anterior | Lista de processos |
| **Financeiro** | Processos e valor por etapa | Aprovado, faturado, repasse e lucro por mês | Faturado, recebido e a receber por etapa | Lista de processos |

![Visão ampla da mídia: processos e valor total em cada etapa](imagens/midia-visao-ampla.jpg)

## As etapas

Os três setores usam as mesmas etapas, e o financeiro soma mídia e produção em cada uma delas.

1. Aprovado
2. Enviado para assinar
3. Em correção
4. Documento assinado e liberado
5. Faturado

Suspenso e cancelado ficam fora do caminho principal e aparecem nas listas.

## As contas

| Indicador | Conta | No painel |
|---|---|---|
| Total aprovado | mídia + produção | R$ 2.518.688.039,34 |
| A faturar | aprovado − faturado | R$ 12.601.939,60 |
| A receber | faturado − recebido | R$ 742.861.654,91 |
| Receita da agência | aprovado − repasse | R$ 360.089.590,75 |
| Lucro | faturado − repasse | R$ 347.487.651,15 |

Receita e lucro usam o mesmo repasse. A diferença entre os dois é exatamente o que falta faturar.

![Compras realizadas na produção: valor por tipo de produção e cinco maiores fornecedores](imagens/producao-compras-realizadas.jpg)

## O que há neste repositório

A apresentação do painel e as imagens. O arquivo do Power BI não é distribuído aqui.

## Quem fez

[Move Data](https://movedata.com.br), consultoria de tecnologia em Salvador, Bahia. Para ver o painel com os dados da sua agência, [fale com Vitor Mendes](https://movedata.com.br/vitor).
