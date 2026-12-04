# Sprint 2

[Voltar para a página inicial](Home)

## Scrum Master e Product Owner

| Papel | Responsável |
|---|---|
| Scrum Master | Lucas Adeodato de Oliveira |
| Product Owner | Davi Dias da Silva Cruz |

## Funcionalidades, responsáveis e pontos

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
| 13 | Inscrição Única no FastPass | @aarthurv77 | BONUS | 5 |
| 14 | Notificação de Sorteio | @aarthurv77 | BONUS | 3 |
| 15 | Validação Rigorosa FastPass | @Hendrickhmq | BONUS | 5 |
| 16 | Gestão de Turnos e Time-Frames | @aarthurv77 | BONUS | 8 |

**Velocity: 71 de 71 pontos.** As 16 histórias foram implementadas e estão na `sprint-02`, com os 66 cenários do Cucumber passando. Correções de bugs, como a #39, não contam pontos.

## Funcionalidades implementadas

Cada perfil entra pela mesma tela de login (`/login`) e é levado à sua área. As regras abaixo são as que o código aplica; quando mudaram em relação à Sprint 1, a mudança está anotada.

### Estudante

| # | Tela | Regras | Testes |
|---|---|---|---|
| 1 | `/signup` | Nome, matrícula (SIGAA ou SIAPE, só números), senha de 8 caracteres ou mais e confirmação. Matrícula repetida ou senhas diferentes impedem o cadastro. | `cadastro.feature`, `spec/models/user_spec.rb` |
| 2 | `/recarga` | De 1 a 50 refeições, pagas por PIX ou cartão. O saldo só muda quando o pagamento é confirmado, e confirmar duas vezes a mesma recarga não credita de novo. | `recarga.feature`, `spec/requests/recargas_spec.rb` |
| 3 | `/extrato` | Totais do mês (gasto, refeições e recarga) e tabela de lançamentos, com comprovante de cada um. Sem histórico, mostra tudo zerado. | `extrato.feature`, `spec/requests/extratos_spec.rb` |
| 10 | `/home` | Mostra o cardápio da refeição em serviço no horário atual, com as opções padrão, ovolactovegetariana e vegetariana estrita. Fora dos turnos, avisa que não há cardápio. | `cardapio_atual.feature`, `spec/requests/cardapio_atual_spec.rb` |
| 11 | `/extrato/exportar` | Exporta em PDF o período filtrado no extrato. Período sem lançamentos não gera arquivo. | `exportacao_pdf.feature`, `spec/requests/exportacao_pdf_spec.rb` |
| 13 | `/fastpass-home` | Inscrição gratuita em um único time-frame por turno no dia. Para trocar, é preciso cancelar a inscrição atual. | `fastpass.feature`, `spec/requests/inscricoes_fastpass_spec.rb` |
| 14 | `/fastpass-home` | O resultado do sorteio aparece 1 hora antes do início do turno. Antes disso, o estudante vê que o sorteio ainda está sendo processado. A partir desse horário, o turno não aceita novas inscrições. | `notificacao_fastpass.feature`, `spec/requests/resultado_fastpass_spec.rb` |

### Funcionário

| # | Tela | Regras | Testes |
|---|---|---|---|
| 4 | `/login` | Login por matrícula (SIAPE) e senha. A mensagem de erro não diz qual dos dois está errado. | `login.feature`, `spec/requests/autenticacao_spec.rb` |
| 5 | `/configuracao-de-ponto` | Depois do login, o funcionário escolhe restaurante e catraca. Catraca offline é recusada com aviso. Se a catraca sair do ar, o vínculo cai e ele volta para esta tela. | `ponto_de_acesso.feature`, `spec/requests/pontos_de_acesso_spec.rb` |
| 6 | `/terminal-de-validacao` | Lê o QR Code ou a matrícula, confere turno e saldo e debita a tarifa do turno. Sem saldo, fora do turno ou com catraca offline, bloqueia sem debitar. Toda leitura, liberada ou bloqueada, vai para o histórico com o motivo. | `validacao_saldo.feature`, `spec/requests/validacao_spec.rb` |
| 7 | `/historico-local` | Lista só os acessos da catraca em operação, com data e hora, matrícula, modo, tarifa, status e motivo. | `historico_catraca.feature`, `spec/requests/historico_local_spec.rb` |
| 15 | `/terminal-de-validacao` (modo FastPass) | Libera só dentro do time-frame sorteado, no restaurante e no turno da inscrição, e com saldo. Início e fim da janela contam. Fora disso, bloqueia sem debitar. | `validacao_fastpass.feature`, `spec/requests/fastpass_spec.rb` |

### Administrador

| # | Tela | Regras | Testes |
|---|---|---|---|
| 8 | `/admin/restaurantes` | Nome do restaurante único. A catraca é identificada por número (ex.: "Catraca 04"), único no restaurante, e o piso vai de 1 até o número de pisos. O número e o piso da catraca podem ser editados. Restaurante com catracas não pode ser removido, e catraca que já registrou acessos também não: para tirá-la de operação, o administrador a coloca offline. As remoções pedem confirmação. | `restaurantes_catracas.feature`, `spec/requests/admin_restaurantes_spec.rb` |
| 9 | `/admin/relatorio` | Filtros por restaurante, catraca e período, com totais consolidados por restaurante e por catraca. O total de acessos inclui os bloqueados; refeições servidas e arrecadação contam só os liberados. A tela mostra 50 acessos por página. | `relatorio_global.feature`, `spec/requests/admin_relatorios_spec.rb` |
| 12 | `/admin/relatorio/exportar` | Exporta o relatório em PDF com os filtros aplicados e todos os acessos do período, sem paginação. Período sem acessos não gera arquivo. | `relatorio_global.feature`, `spec/models/relatorio_global_spec.rb` |
| 16 | `/admin/turnos` | Turnos sem sobreposição. A granularidade dos time-frames precisa dividir a duração do turno. | `turnos_timeframes.feature`, `spec/models/tipo_refeicao_spec.rb` |

Mudanças em relação à Sprint 1:

- #6 e #15: a tarifa deixou de ser fixa em R$ 4,50 e passou a ser a do turno da leitura.
- #8: a catraca passou a ser identificada por número em vez de nome, e o administrador ganhou o controle de online e offline. Catraca com acessos registrados não pode ser removida, para não apagar o histórico usado no relatório.
- #14: as inscrições do FastPass fecham quando o resultado sai, 1 hora antes do turno.
- #16: a tela grava a tolerância do turno, mas a validação da catraca ainda não usa esse valor.

## Uso de IA

| Integrante | Ferramenta | Uso e estratégia |
|---|---|---|
| Arthur | Claude (Claude Code) | Usei como apoio na implementação das funcionalidades #13, #14 e #16: para tirar dúvidas de Rails, sugerir trechos de código e testes e ajudar nas correções pedidas nas revisões. Também usei para conferir conflitos entre branches antes dos merges. Revisei, ajustei e testei o código antes de cada commit. |
| Davi | Gemini (Google) | Usado para auxiliar na implementação das funcionalidades #6, #7 e #10, principalmente na resolução de conflitos, na correção de bugs no código, na assimilação com as outras features e na integração com as interfaces front-end, além da realização de testes no servidor fora do horário de refeição.|
| Hendrick | `A PREENCHER` | `A PREENCHER` |
| Lucas | Claude (Claude Code) | Apoio na implementação das funcionalidades #8, #9 e #12, incluindo revisões pontuais, identificação e correção de erros e análise de divergências entre branches. Nas interfaces front-end, geração de grande parte das telas a partir dos designs disponibilizados no Figma, seguida de ajustes pontuais e revisão da implementação. |
| Pedro | `A PREENCHER` | `A PREENCHER` |
