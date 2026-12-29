# Prompt
Treinamento de Prompts

Gere casos de teste para a funcionalidade descrita abaixo.

## Contexto
- **Funcionalidade:** Consulta e alteração de disponibilidade de itens em estoque.
- **Produto:** Sistema de gerenciamento de estoque, onde o gerente confere, edita, audita e solicita produtos da loja cadastrada.
- **Quem executa essa ação:** Usuário já cadastrado, utilizando a versão desktop durante o horário comercial.

## Caminho principal, passo a passo
1. O usuário faz login e seleciona no menu do sistema a opção de estoque.
2. O sistema abre uma listagem exibindo todos os produtos em estoque, com filtros por quantidade, nome e lote.
3. O usuário seleciona um produto específico na listagem.
4. O sistema exibe as informações do produto: nome, descrição, quantidade em estoque e status de disponibilidade atual.
5. O usuário seleciona um novo status de disponibilidade (ex.: Disponível ou Indisponível) e confirma a alteração.
6. O sistema salva a alteração e exibe o status atualizado na tela do produto.

## Regras de negócio
- A consulta e a alteração de disponibilidade só podem ser realizadas por um usuário com perfil ADMIN.
- A alteração de disponibilidade só pode ser feita até 5 vezes por dia (limite diário para controle de inventário).
- Usuário com cadastro de armazém incompleto não consegue realizar pedidos de produtos (considere esta regra apenas se houver ação de solicitação de pedido vinculada à tela do produto; caso contrário, liste-a como ambiguidade ou fora de escopo).

## Tipos de caso obrigatórios
- **Caminho feliz:** execução completa da consulta e da alteração de disponibilidade, sem erro.
- **Caminho alternativo:** tentativa de alteração de disponibilidade do produto para o mesmo status em que ele já se encontra; uso dos filtros da listagem (quantidade, nome e lote).
- **Erro e validação:** uma tentativa que viola cada regra de negócio listada acima.
- **Borda:** valor no limite exato (5ª alteração no dia) e valor logo fora do limite (6ª tentativa de alteração no dia), além de filtro por quantidade no limite (ex.: quantidade igual a 0 ou negativa, se aplicável).

## Formato de saída
Quero receber 12 casos de teste distintos, em tabela Markdown com as colunas:

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
| --- | --- | --- | --- | --- | --- |

## O que evitar
- Não invente campo, botão, tela ou mensagem de erro exata que não apareça na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago (ex.: "funciona corretamente"). Descreva o que deve ser exibido ou bloqueado na tela.

---

Antes da tabela, liste em tópicos qualquer ponto da descrição que ainda considere ambíguo ou insuficiente para teste.
