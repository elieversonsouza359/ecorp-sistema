# Sistema ECORP

MVP de website para uma construtora pequena montar orcamentos com base SINAPI SP.

## Base carregada

- Referencia: SINAPI SP 12/2024, nao desonerado.
- Composicoes extraidas: 7.692.
- Insumos extraidos: 4.839.
- Total de itens na base: 12.531.

## Como abrir

Abra o arquivo `index.html` no navegador.

## O que ja faz

- Consulta de composicoes e insumos SINAPI SP.
- Cadastro manual de servicos e precos.
- Importacao de CSV com colunas de codigo, descricao, unidade e preco.
- Montagem de orcamento por quantidade.
- Calculo de custo direto, BDI e total final.
- Salvamento automatico do orcamento no navegador.
- Historico local de orcamentos salvos, com abertura para edicao, duplicacao e exclusao.
- Banco local de orcamentos com busca, contador, backup JSON e importacao de backup.
- Exportacao do orcamento em CSV.
- Impressao da proposta.

## Proximos passos recomendados

- Criar login e usuarios.
- Usar banco de dados para compartilhar orcamentos entre computadores.
- Criar filtros por tipo: composicao, insumo, etapa da obra e palavra-chave.
- Gerar PDF com identidade visual da construtora.
