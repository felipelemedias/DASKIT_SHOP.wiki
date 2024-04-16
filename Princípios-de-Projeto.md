3. Princípios de Projeto
● Descreva cada princípio de projeto utilizado no contexto do software
● Para cada princípio de projeto utilizado, forneça um snippet (trecho de
código) que o utiliza

1. Princípio da Responsabilidade Única: Cada classe tem uma única responsabilidade e uma única razão para mudar. Isso é evidente na separação entre a fabricação de celulares, o gerenciamento do carrinho de compras e o processamento de pagamentos.
2. Princípio Aberto/Fechado: As entidades de software devem ser abertas para extensão, mas fechadas para modificação. O uso do padrão Factory e Decorator segue este princípio, permitindo que novos tipos de celulares e funcionalidades sejam adicionados sem alterar o código existente.
3. Princípio da Substituição de Liskov: Objetos em um programa devem ser substituíveis por instâncias de suas subclasses sem alterar a correção do programa. O sistema provavelmente aplica isso ao permitir que diferentes estratégias de pagamento sejam substituídas dinamicamente.
