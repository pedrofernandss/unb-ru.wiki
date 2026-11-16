# UnB RU: Grupo 09

Engenharia de Software, UnB, 2026.2. Fork: [pedrofernandss/unb-ru](https://github.com/pedrofernandss/unb-ru)

| Integrante | Matrícula | GitHub |
|---|---|---|
| Arthur Fernandes Vargas | 231013171 | [@aarthurv77](https://github.com/aarthurv77) |
| Davi Dias da Silva Cruz | 180063251 | [@DaviDias21](https://github.com/DaviDias21) |
| Hendrick Henrique Moreno Quevedo | 231025510 | [@Hendrickhmq](https://github.com/Hendrickhmq) |
| Lucas Adeodato de Oliveira | 231013645 | [@HimeakLucas](https://github.com/HimeakLucas) |
| Pedro Fernandes de Oliveira | 231006177 | [@pedrofernandss](https://github.com/pedrofernandss) |

## Sprint 1

### Scrum Master e Product Owner

| Papel | Responsável |
|---|---|
| Scrum Master | Arthur Fernandes Vargas |
| Product Owner | Pedro Fernandes de Oliveira |

### Funcionalidades, responsáveis e pontos

Pontos em escala Fibonacci, medindo complexidade relativa.

| # | Funcionalidade | Responsável | Prioridade | Pontos |
|---|---|---|---|---:|
| 1 | Cadastro de Usuário | @pedrofernandss | MVP | 3 |
| 2 | Recarga de Saldo | @Hendrickhmq | MVP | 5 |
| 3 | Extrato e Histórico | @pedrofernandss | | 5 |
| 4 | Autenticação do Funcionário | @pedrofernandss | MVP | 3 |
| 5 | Configuração de Ponto de Acesso | @Hendrickhmq | | 3 |
| 6 | Validação de Entrada | @DaviDias21 | MVP | 5 |
| 7 | Histórico Local da Catraca | @DaviDias21 | | 2 |
| 8 | Gestão de Restaurantes e Catracas | @HimeakLucas | MVP | 8 |
| 9 | Relatório Global de Acessos | @HimeakLucas | | 8 |
| 10 | Cardápio da Refeição Atual | @DaviDias21 | | 3 |
| 11 | Exportação em PDF do Histórico | @Hendrickhmq | | 3 |
| 12 | Exportação em PDF do Relatório | @HimeakLucas | | 2 |
| 13 | Inscrição Única no FastPass | @pedrofernandss | BONUS | 5 |
| 14 | Notificação de Sorteio | @DaviDias21 | BONUS | 3 |
| 15 | Validação Rigorosa FastPass | @Hendrickhmq | BONUS | 5 |
| 16 | Gestão de Turnos e Time-Frames | @HimeakLucas | BONUS | 8 |

**Velocity: 71 de 71 pontos.** As 16 histórias foram especificadas em BDD (15 features, 52 cenários, todas com caminho feliz e triste).

### Regras de negócio

**Estudante**
- **#1 Cadastro:** nome, matrícula (SIGAA ou SIAPE), senha e confirmação; senhas diferentes impedem o cadastro.
- **#2 Recarga:** pacote ou quantidade de 1 a 50 refeições, tarifa de R$ 4,50, via PIX ou cartão; o saldo só muda se o pagamento for aprovado.
- **#3 Extrato:** totais do mês (gasto, refeições e recarga) e tabela de lançamentos; sem histórico, mostra tudo zerado.
- **#10 Cardápio:** mostra a refeição em serviço com as opções padrão, ovolactovegetariana e vegetariana estrita.
- **#11 PDF do extrato:** exporta o período filtrado; período sem lançamentos não gera arquivo.
- **#13 Inscrição FastPass:** gratuita, um único time-frame por turno; para trocar é preciso cancelar a inscrição atual.
- **#14 Notificação:** o resultado sai 1 hora antes do turno; antes disso o estudante vê um aviso.

**Funcionário**
- **#4 Autenticação:** login por matrícula e senha; o erro não revela qual dos dois está errado.
- **#5 Ponto de acesso:** após o login, escolhe restaurante e catraca; catraca offline não pode ser operada.
- **#6 Validação de entrada:** verifica o saldo antes de liberar; sem saldo, bloqueia e não debita.
- **#7 Histórico local:** lista só os acessos da catraca em operação, liberados e bloqueados.
- **#15 Validação FastPass:** libera apenas dentro da janela sorteada e com saldo; fora disso, bloqueia sem debitar.

**Administrador** (funcionalidades restritas a este perfil)
- **#8 Restaurantes e catracas:** nome do restaurante único; catraca com nome único no restaurante e piso entre 1 e o número de pisos; restaurante com catracas não pode ser removido.
- **#9 Relatório global:** filtros por restaurante, catraca e período; só acessos liberados entram nos totais.
- **#12 PDF do relatório:** exporta com os filtros aplicados; período sem acessos não gera arquivo.
- **#16 Turnos e time-frames:** turnos sem sobreposição; a granularidade precisa dividir a duração do turno.

### Commits, branching e revisão

- **Commits:** Conventional Commits (`feat`, `fix`, `test`, `refactor`, `docs`, `chore`).
- **Branching:** `main` ← `sprint-01` ← `feat/<escopo>` ou `fix/<escopo>`. No fim da sprint, release e PR de `sprint-01` para o repositório principal.
- **Revisão:** todo PR vai para `sprint-01` e é aprovado por outro integrante antes do merge.

### Uso de IA

| Integrante | Ferramenta | Uso e estratégia |
|---|---|---|
| Arthur | Claude (Claude Code) | Spike das views (ponto extra da Etapa 2): comparação das telas do Figma com os steps e redação da seção em LaTeX. |
| Davi | Gemini | Pesquisa sobre simulação de horário, formatos do `expect` (múltiplos resultados com `or`) e escopos do `login_as`, nos step definitions. |
| Hendrick | Claude (Claude Code) | Cenários e steps das histórias #2, #5, #11 e #15 e redação da wiki. Rótulos tirados do Figma, steps existentes reaproveitados, `cucumber --dry-run` e RuboCop a cada alteração. |
| Lucas | Claude (Claude Code) | Revisões pontuais, identificação de erros nos testes, análise de divergências entre branches e apoio na revisão de PRs. Antes dos merges, simulou a integração das branches com `cucumber --dry-run` para achar steps duplicados, steps sem definição e divergências entre models. |
| Pedro | `⟨A PREENCHER⟩` | `⟨A PREENCHER⟩` |

## Sprint 2

### Scrum Master e Product Owner

### Funcionalidades, responsáveis e pontos

### Funcionalidades implementadas

#### Estudante

#### Funcionário

#### Administrador

### Commits, branching e revisão

### Uso de IA
