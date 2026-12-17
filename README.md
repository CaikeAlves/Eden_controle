# Eden_controle

Sistema de controle de material da microempresa, feito para os dois sócios
registrarem o que entra e o que sai do estoque.

## O que o sistema controla

- **Produtos para vender**: mercadoria com preço de custo e preço de venda.
- **Material de uso**: ferramentas, peças e insumos usados no dia a dia da empresa.

## Primeira versão (planejada)

- Acesso dos dois sócios, cada um identificado pela própria conta.
- Cadastro de materiais e quantidade em estoque.
- Registro de entradas e saídas, com data, hora e quem fez.

## Tecnologias

- **Telas**: HTML, CSS e JavaScript.
- **Onde roda**: como um artefato do Claude. É uma página guardada na conta do
  Claude, que os sócios abrem pelo link, no computador ou no celular, sem
  hospedagem própria.
- **Banco de dados**: o banco de documentos do próprio artefato. Os dados ficam
  salvos nos servidores do Claude e os dois sócios veem as mesmas informações.

### Organização dos dados

- Coleção `materiais`: um documento por material (nome, tipo, unidade,
  quantidade, preço de custo, preço de venda).
- Coleção `movimentacoes`: um documento por entrada ou saída (material, tipo,
  quantidade, data e hora, quem fez).

Exemplo de uma saída:

```json
{ "material": "Cimento", "tipo": "saida", "quantidade": 2,
  "data": "2026-12-17 14:30", "usuario": "Sócio" }
```

## Situação

Primeira tela pronta (`index.html`): tela inicial com o resumo e a lista do estoque. Os cadastros, as entradas e as saídas são os próximos passos.
