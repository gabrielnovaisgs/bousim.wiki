Primeiro questionamento é o que eu gostaria que fosse possivel fazer no bousim?
Requisitos que eu imagino (enquanto escrevo estou divdindo pelas entidades que eu imagino serem responsaveis):


**Conta**
- Um usuário tem uma conta e só é possivel acessa-la através de um login e senha
- Uma conta é dona de diversos cartões pessoais
- Uma conta deve ser capaz de gerar relatórios
- Uma conta tem metadados relacionados a ela
  - Nome do dono
  - Email 
  - senha
  - imagem

**Cartão**
- O dono de um cartão pode compartilhar ele com outras contas no aplicativo
- Todo cartão possui transações, essas transações podem ser de deposito, retirada ou transferencia entre outros cartões
- Um cartão pode ser de crédito ou débito
- Um cartão tem metadados relacionados e ele:
  - Nome do cartão
  - Número do cartão
  - Banco

- A definição de mês será quando o valor efetivamente sair da conta bancaria real, então no caso das contas de crédito, as contas do "mês" são acumuladas até o pagamento da fatura, mesmo que a data seja do mês anterior, no caso de débito quando o valor saiu ou entrou na conta
- Um cartão do tipo crédito possui uma data de fechamento e uma data de pagamento

**Transacao**
- Uma transação representa uma transação no mundo real (Uma transação no cartão da nubank por exemplo)
- Uma transação pode ser dividida em sub-transações (ou transações virtuais)
- Uma transação ou sub-transação pode ser atribuida a outras contas
- Uma transação ou sub-transação pode possuir categorias
- Existem categorias pré definidas, mas uma conta pode criar categorias personalizadas

**Orcamento**
- Uma conta pode gerar um orçamento por categoria
- Uma conta pode ter orçamentos pessoais e compartilhados
- O dono do orçamento que pode edita-lo
- o orçamento reseta todo periodo de mês
- um orçamento possui os seguites metadados
    - Nome do orçamento
    - categoria
    - Valor do orçamento

**Relatório**
- Um relatório pode ser gerado com base em periodos definidos pelo usuario
- um periodo mensal segue a definição de "mês" na parte de cartões
- Um relatório pode ser gerado por:
    - categoria
    - Pessoa (quem esta devendo)
    - orcamento

**Objetivo** (a se pensar em como fazer isso ainda)
- Toda conta pode ter um objetivo pessoal
- Um objetivo pode ser compartilhado
- Um Objetivo pode virar uma categoria


Com isso comecei a pensar um pouco na arquitetura e nas entidades do bousim