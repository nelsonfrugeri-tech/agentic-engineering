Status: In Design
Owner: @[responsável]
Last updated: YYYY-MM-DD

### Goal

[Descreva o resultado esperado, quem se beneficia e qual problema será resolvido.
Explique como o resultado será observado e a quais usuários, páginas ou cenários
ele se aplica.]

### Acceptance criteria

Cada critério deve ser discreto, observável e verificável individualmente.
Substitua os exemplos abaixo por condições concretas da funcionalidade.

- [ ] [Dada uma condição inicial, quando o usuário executa uma ação, o sistema
produz o resultado esperado.]
- [ ] [A funcionalidade está disponível para todos os usuários e cenários
elegíveis definidos no objetivo.]
- [ ] [A funcionalidade fica indisponível quando uma condição de habilitação
não é atendida.]
- [ ] [As permissões existentes são respeitadas em cada caminho de acesso.]
- [ ] [Ao atingir um limite mensurável, o sistema apresenta o comportamento
alternativo ou de erro especificado.]

### Invariants

Estas condições devem permanecer verdadeiras durante e após a mudança.
Registre limites de segurança, compatibilidade e regras existentes que a
implementação deve preservar.

- [Nenhum usuário pode acessar dados ou ações fora de suas permissões.]
- [O contrato existente de uma API ou integração permanece compatível.]
- [Uma condição que desabilita a funcionalidade impede seu uso em todos os
caminhos de acesso.]
- [Outra condição do sistema que não pode ser violada.]

### In scope

Liste as entregas necessárias para atingir o objetivo e satisfazer os critérios.

- [Comportamento ou componente a criar ou alterar.]
- [Integração, endpoint ou fluxo incluído.]
- [Usuários, páginas ou cenários atendidos.]

### Out of scope

Liste exclusões explícitas, especialmente trabalhos próximos que poderiam ser
confundidos com parte desta entrega.

- [Funcionalidade ou fluxo que não será implementado.]
- [Configuração ou administração que não será alterada.]
- [Decisão ou melhoria que ficará para outro trabalho.]

### Definition of done

- [ ] Todos os critérios de aceitação foram verificados, com evidências
registradas no PR.
- [ ] Os testes novos e existentes aplicáveis passam.
- [ ] A verificação de tipos e as demais verificações exigidas pelo projeto
passam, quando aplicáveis.
- [ ] A documentação de [API, fluxo ou configuração afetada] está atualizada.
- [ ] [Demonstração, captura ou gravação aplicável] está anexada ao PR e mostra
[cenário] no ambiente [ambiente e conjunto de dados].

### Notes and prior art

Registre referências, padrões reutilizáveis, limitações conhecidas e dependências.
Inclua links para as fontes. Separe fatos verificados de hipóteses e informações
que ainda precisam ser confirmadas.

- [Padrão ou implementação existente que pode ser reutilizado — referência.]
- [Limitação ou comportamento atual verificado — evidência.]
- [Hipótese a confirmar e como verificá-la.]
- [Dependência ou trabalho prévio necessário — issue ou PR relacionado.]

### Open questions

Liste decisões pendentes. Para cada pergunta, indique quem deve respondê-la e
se a resposta bloqueia a implementação. Ao resolver uma pergunta, incorpore a
decisão à seção correspondente do plano.

- [Pergunta sobre comportamento ou regra do produto? Responsável: @pessoa.
Bloqueia: sim/não.]
- [Pergunta sobre restrições ou abordagem técnica? Responsável: @pessoa.
Bloqueia: sim/não.]
- [Como acompanhar uma dependência ou trabalho prévio? Responsável: @pessoa.
Bloqueia: sim/não.]
