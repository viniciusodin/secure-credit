# Secure Credit

Protótipo de um painel de BI com assistente em português para acompanhar a carteira de crédito de bancos, cooperativas e financeiras.

Projeto de conclusão do **MBA em Business Intelligence** (Descomplica Faculdade Digital).

**Demonstração online:** https://viniciusodin.github.io/secure-credit/

## O problema

Em muitas instituições de crédito, cada área calcula a inadimplência de um jeito, o dado fica espalhado e o gestor depende da TI para cada nova pergunta. O resultado são decisões atrasadas e números que não batem em reunião.

## A proposta

Três peças trabalhando juntas:

- **Dado único:** uma só definição para cada indicador da carteira.
- **Painel:** os indicadores certos, em segundos.
- **Assistente:** perguntas em português, respostas na hora.

## O que este protótipo faz

- Mostra a carteira total, a inadimplência (saldo com atraso acima de 90 dias dividido pelo saldo total), o número de contratos com atraso acima de 30 dias e o total de contratos.
- Exibe a carteira por faixa de atraso e a inadimplência por produto.
- Permite filtrar por região e por produto.
- Responde perguntas como "Quais clientes estão com mais de 30 dias de atraso?" e "Qual produto tem a maior inadimplência?".

## Limites deste protótipo

- **Todos os dados são fictícios.** Os 800 contratos, os nomes e os valores são gerados aleatoriamente no navegador a cada carregamento.
- **O assistente não usa inteligência artificial.** Ele reconhece palavras-chave e calcula as respostas com regras sobre os dados da própria página.
- Não há banco de dados nem conexão com sistemas reais.

## Como executar

É uma página única, sem dependências. Baixe o arquivo `index.html` e abra no navegador.

## Estrutura proposta para a versão completa

- **Modelagem:** esquema estrela, com tabela de fatos de contratos e dimensões de cliente, produto, região e tempo.
- **Governança:** cada indicador com dono e definição única, qualidade de dados e adequação à LGPD.
- **Visualização:** painel com foco em leitura rápida.
- **Assistente:** agente de linguagem natural conectado ao banco de dados, para substituir as regras do protótipo.

## Fonte dos dados de contexto

Os números de mercado usados na apresentação (inadimplência e juros do crédito livre das famílias, quantidade de instituições) vêm de publicações do Banco Central do Brasil.

## Autor

Vinicius Vasconcelos Pereira
