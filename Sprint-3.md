# Sprint 3

[Voltar para a página inicial](Home)

## Scrum Master e Product Owner

| Papel | Responsável |
|---|---|
| Scrum Master | |
| Product Owner | |

## 1. Resumo das Métricas (Antes × Depois)

| Métrica / Ferramenta | Antes da Refatoração | Depois da Refatoração | Meta da Sprint |
| :--- | :---: | :---: | :---: |
| **Flog Total (`app/`)** | `1794,9` | `1711,1` | Redução contínua |
| **Maior Flog / ABC Score por método** | `136,8` (`RelatorioGlobalPdf#render`) | `14,4` (`InscricoesFastpassController#create` / `TurnosController#configurar_time_frames`) | `< 20` (e sem métodos próximos a 20) |
| **Score Geral RubyCritic** | — | `80,68` | Sem métodos $\ge 20$ |
| **Cobertura Global RSpec (`SimpleCov`)** | `91,87%` (196 exemplos) | `99,33%` (242 exemplos) | `> 90%` por arquivo |
| **Menor cobertura entre Models/Controllers** | `0,0%` (`cartao.rb`, `turnos_controller.rb`, `users_controller.rb`, `paginas_controller.rb`) | `92,3%` (`admin/restaurantes_controller.rb`) | `> 90%` em todos |
| **Cucumber (BDD)** | 66 cenários (66 passando) | 66 cenários (66 passando) | Nenhuma `.feature` alterada |
| **Minitest / RuboCop** | 10 testes passando | 10 testes passando / 0 ofensas em 156 arquivos | Suíte íntegra |
| **Documentação (`RDoc` em `app/`)** | `32,57%` (`89/268` métodos) | `100,0%` (`268/268` métodos) | Documentação completa com RDoc |

---

## 2. Análise de Complexidade e Refatorações (RubyCritic / Flog < 20)

Antes de iniciar as alterações, o grupo registrou o baseline de complexidade por método em `docs/sprint-03/flog-antes.txt`. Havia **19 métodos** com pontuação $\ge 20$ (chegando a `136,8` e `109,9`) e outros métodos na faixa de alerta (`15` a `19,9`).

Após as refatorações, **todos os métodos da aplicação ficaram abaixo de 15** (teto atual de `14,4`), com score geral de **80,68** no `RubyCritic`.

### Tabela Comparativa das Refatorações Realizadas

| Arquivo / Método | Flog Antes | Flog Depois | Técnica de Refatoração Aplicada |
| :--- | :---: | :---: | :--- |
| `RelatorioGlobalPdf#render` (`app/services/relatorio_global_pdf.rb`) | `136,8` | `< 14` | **Extract Module & Extract Method:** extração da base comum de PDF para o módulo `DocumentoPdf` e divisão da renderização em blocos menores. |
| `ValidacaoDeAcesso::processar!` (`app/services/validacao_de_acesso.rb`) | `109,9` | `12,0` | **Service Object:** conversão para objeto de serviço com estado de instância, separando busca, validação de turno/saldo e persistência transacional. |
| `ExtratoPdf#render` (`app/services/extrato_pdf.rb`) | `81,6` | `13,6` | **Extract Module & Extract Method:** reutilização de `DocumentoPdf` e extração de `escrever_transacao`. |
| `Estudante::RecargasController#create` (`app/controllers/estudante/recargas_controller.rb`) | `48,2` | `11,9` | **Extract Method:** separação da verificação da chave de idempotência e da criação da recarga em métodos privados. |
| `Operador::ValidacoesController#create` (`app/controllers/operador/validacoes_controller.rb`) | `45,5` | `12,4` | **Extract Method:** extração da leitura/geração da chave da catraca e delegação direta ao serviço `ValidacaoDeAcesso`. |
| `RegraFastpass::motivo_bloqueio` (`app/services/regra_fastpass.rb`) | `43,3` | `11,2` | **Decompose Conditional:** quebra das condições de bloqueio em métodos predicados semânticos. |
| `Recarga#confirmar!` (`app/models/recarga.rb`) | `38,4` | `13,8` | **Extract Method:** separação entre aplicação do resultado do provedor e efetivação do crédito (`creditar!`). |
| `Estudante::InscricoesFastpassController#create` (`app/controllers/estudante/inscricoes_fastpass_controller.rb`) | `28,3` | `14,4` | **Extract Method:** extração da montagem das mensagens de feedback ao estudante. |
| `Operador::PontosDeAcessoController#update` (`app/controllers/operador/pontos_de_acesso_controller.rb`) | `28,3` | `10,3` | **Extract Method:** separação entre seleção do ponto, emissão de alerta e início da operação na catraca. |
| `TipoRefeicao` (`sem_sobreposicao`, `recriar_time_frames`, `granularidade_valida`) | `27,4` / `27,3` / `26,8` | `14,2` | **Extract Method:** simplificação das validações de sobreposição de horários, janelas e divisibilidade da granularidade. |
| `Estudante::FastpassController#show` (`app/controllers/estudante/fastpass_controller.rb`) | `24,8` | `9,5` | **Extract Method:** extração das consultas auxiliares da tela de acompanhamento do FastPass. |
| `RelatorioGlobalPdf#descricao_dos_filtros` (`app/services/relatorio_global_pdf.rb`) | `24,2` | `13,8` | **Extract Method:** decomposição da montagem textual dos filtros aplicados. |
| `RelatorioGlobal` (`consultar` e `somar_por`) | `23,1` / `16,2` | `10,2` / `< 10` | **Extract Method:** separação dos filtros de local/período e das somas parciais de consolidação. |
| `Admin::RelatoriosController#exportar` (`app/controllers/admin/relatorios_controller.rb`) | `22,5` | `9,8` | **Extract Method:** extração da validação de filtros e geração/envio do PDF. |
| `Extrato#initialize` (`app/models/extrato.rb`) | `21,7` | `< 11` | **Extract Method:** extração da resolução de período e filtros iniciais. |
| `Refeicao` (`opcoes_estruturadas` e `categorias_detalhadas`) | `21,6` / `18,4` | `9,0` | **Replace Conditional with Constant:** montagem do cardápio orientada pela constante `OPCOES`. |
| `Admin::RelatoriosHelper#opcoes_de_catraca` (`app/helpers/admin/relatorios_helper.rb`) | `20,7` | `10,9` | **Extract Method:** extração do agrupamento de catracas por restaurante/piso. |
| `SessionsController#create` (`app/controllers/sessions_controller.rb`) | `19,9` | `12,3` | **Extract Method:** extração da autenticação e listagem de usuários de exemplo. |
| `InscricaoFastpass#uma_por_turno_no_dia` (`app/models/inscricao_fastpass.rb`) | `18,2` | `< 15` | **Extract Method:** extração da consulta de inscrições concorrentes no mesmo turno. |
| `ProcessamentoAcesso#enviar_comando!` (`app/models/processamento_acesso.rb`) | `18,2` | `< 15` | **Extract Method:** separação entre verificação de elegibilidade e registro de envio do comando. |
| `Admin::CatracasController#disponibilidade` (`app/controllers/admin/catracas_controller.rb`) | `17,3` | `< 15` | **Extract Method:** extração do estado desejado e mensagem de aviso. |
| `Estudante::HomeController#index` (`app/controllers/estudante/home_controller.rb`) | `16,6` | `< 15` | **Extract Method:** extração da seleção do restaurante e da refeição vigente. |
| `Catraca#numero_unico_no_restaurante` (`app/models/catraca.rb`) | `15,1` | `< 15` | **Extract Method:** extração da busca de numeração duplicada no restaurante. |
| `PaginasController` + view `em_construcao` | — | Removido | **Dead Code Removal:** remoção de controller e view provisórios sem rota ou referência ativa. |

---

## 3. Cobertura de Testes Automatizados (`SimpleCov` > 90%)

A gema `SimpleCov` foi configurada no topo de `spec/rails_helper.rb` com o perfil `rails`, adicionando o grupo `Services` e ignorando `app/jobs` e `app/mailers` (que contêm apenas as classes base padrão do Rails). No CI, a suíte falha se algum arquivo ficar abaixo de 90%. A trava é `coverage(:line) { minimum 90, per: :file }` e só é ativada quando a variável `CI` existe, o que o GitHub Actions já faz. Para testar localmente, basta rodar `CI=1 bundle exec rspec`.

A cobertura total de `app/` subiu de **91,87%** (196 exemplos) para **99,33%** (242 exemplos), com **100% dos models, controllers, services e helpers acima de 90%**.

### 3.1. Cobertura dos Models

| Arquivo | Antes | Depois |
| :--- | :---: | :---: |
| `cartao.rb` | **0,0% (0/5)** | **100,0% (5/5)** |
| `transacao.rb` | **87,5% (21/24)** | **100,0% (24/24)** |
| `tipo_refeicao.rb` | 98,7% (75/76) | **100,0% (76/76)** |
| `application_record.rb` | 100,0% (2/2) | 100,0% (2/2) |
| `campus.rb` | 100,0% (4/4) | 100,0% (4/4) |
| `catraca.rb` | 100,0% (27/27) | 100,0% (27/27) |
| `current.rb` | 100,0% (2/2) | 100,0% (2/2) |
| `extrato.rb` | 100,0% (44/44) | 100,0% (44/44) |
| `historico_catraca.rb` | 100,0% (11/11) | 100,0% (11/11) |
| `inscricao_fastpass.rb` | 100,0% (28/28) | 100,0% (28/28) |
| `processamento_acesso.rb` | 100,0% (23/23) | 100,0% (23/23) |
| `recarga.rb` | 100,0% (28/28) | 100,0% (28/28) |
| `refeicao.rb` | 100,0% (29/29) | 100,0% (29/29) |
| `relatorio_global.rb` | 100,0% (60/60) | 100,0% (60/60) |
| `restaurante.rb` | 100,0% (22/22) | 100,0% (22/22) |
| `tarifa_refeicao.rb` | 100,0% (6/6) | 100,0% (6/6) |
| `time_frame.rb` | 100,0% (4/4) | 100,0% (4/4) |
| `universidade.rb` | 100,0% (3/3) | 100,0% (3/3) |
| `user.rb` | 100,0% (18/18) | 100,0% (18/18) |

### 3.2. Cobertura dos Controllers

| Arquivo | Antes | Depois |
| :--- | :---: | :---: |
| `admin/turnos_controller.rb` | **0,0% (0/26)** | **100,0% (26/26)** |
| `paginas_controller.rb` | **0,0% (0/4)** | *Removido* |
| `users_controller.rb` | **0,0% (0/14)** | **100,0% (14/14)** |
| `sessions_controller.rb` | **77,3% (17/22)** | **100,0% (22/22)** |
| `estudante/inscricoes_fastpass_controller.rb` | 92,0% (23/25) | **100,0% (25/25)** |
| `admin/restaurantes_controller.rb` | 92,3% (24/26) | 92,3% (24/26) |
| `estudante/fastpass_controller.rb` | 94,7% (18/19) | **100,0% (19/19)** |
| `estudante/recargas_controller.rb` | 95,1% (39/41) | 95,1% (39/41) |
| `operador/validacoes_controller.rb` | 96,6% (28/29) | 96,6% (28/29) |
| `admin/catracas_controller.rb` | 96,8% (30/31) | 96,8% (30/31) |
| `admin/base_controller.rb` | 100,0% (12/12) | 100,0% (12/12) |
| `admin/relatorios_controller.rb` | 100,0% (18/18) | 100,0% (18/18) |
| `application_controller.rb` | 100,0% (3/3) | 100,0% (3/3) |
| `concerns/authentication.rb` | 100,0% (33/33) | 100,0% (33/33) |
| `estudante/base_controller.rb` | 100,0% (7/7) | 100,0% (7/7) |
| `estudante/extratos_controller.rb` | 100,0% (14/14) | 100,0% (14/14) |
| `estudante/home_controller.rb` | 100,0% (14/14) | 100,0% (14/14) |
| `operador/base_controller.rb` | 100,0% (14/14) | 100,0% (14/14) |
| `operador/historicos_controller.rb` | 100,0% (5/5) | 100,0% (5/5) |
| `operador/pontos_de_acesso_controller.rb` | 100,0% (21/21) | 100,0% (21/21) |

### 3.3. Cobertura dos Services e Helpers

| Grupo | Arquivo | Antes | Depois |
| :--- | :--- | :---: | :---: |
| **Service** | `validacao_de_acesso.rb` | 98,5% (67/68) | 98,5% (67/68) |
| **Service** | `catracas.rb` | 100,0% (11/11) | 100,0% (11/11) |
| **Service** | `documento_pdf.rb` | 100,0% (17/17) | 100,0% (17/17) |
| **Service** | `extrato_pdf.rb` | 100,0% (35/35) | 100,0% (35/35) |
| **Service** | `pagamentos.rb` | 100,0% (7/7) | 100,0% (7/7) |
| **Service** | `regra_fastpass.rb` | 100,0% (28/28) | 100,0% (28/28) |
| **Service** | `relatorio_global_pdf.rb` | 100,0% (45/45) | 100,0% (45/45) |
| **Helper** | `turnos_helper.rb` | **38,5% (5/13)** | **100,0% (13/13)** |
| **Helper** | `extratos_helper.rb` | **68,8% (11/16)** | **100,0% (16/16)** |
| **Helper** | `fastpass_helper.rb` | **83,3% (5/6)** | **100,0% (6/6)** |
| **Helper** | `admin/relatorios_helper.rb` | 100,0% (8/8) | 100,0% (8/8) |
| **Helper** | `application_helper.rb` | 100,0% (6/6) | 100,0% (6/6) |

---

## 4. Garantia de Happy Path e Sad Path (RSpec e Cucumber)

Nenhum arquivo `.feature` do Cucumber foi modificado durante a Sprint 3, preservando os **66 cenários** existentes como contrato de regressão funcional para validar que as refatorações não alteraram o comportamento esperado pelo usuário.

Para cobrir tanto **Happy Path** quanto **Sad Path** em todas as unidades do sistema, foram adicionados os seguintes specs no RSpec:

* **`spec/requests/admin_turnos_spec.rb`:** listagem, edição e atualização de horários (Happy Path) e bloqueios por sobreposição, fim antes do início, registro inexistente (`404`), granularidade inválida/não divisível e acesso não autorizado por perfil (Sad Path).
* **`spec/requests/autenticacao_spec.rb` e `spec/requests/cadastro_spec.rb`:** login por perfil, retorno à página original, cadastro válido e logout (Happy Path) vs. senha/matrícula inválida, senhas divergentes e matrícula duplicada (Sad Path).
* **`spec/requests/inscricoes_fastpass_spec.rb` e `spec/requests/resultado_fastpass_spec.rb`:** tratamento de inscrição duplicada barrada pelo índice único do banco em envios simultâneos e emissão de alerta de duplicidade no log.
* **`spec/models/transacao_spec.rb`, `cartao_spec.rb` e `tipo_refeicao_spec.rb`:** validações de presença, unicidade, saldo negativo, detalhes de extrato e formatação de turno sem horário definido.
* **`spec/helpers/extratos_helper_spec.rb` e `fastpass_helper_spec.rb`:** formatação de datas relativas, etiquetas de refeição e mensagens de resultado do sorteio (incluindo exceção para status inválido).

---

## 5. Documentação do Código com RDoc

Foram adicionadas a gema `rdoc` e a task `lib/tasks/rdoc.rake` (`RDoc::Task`), disponibilizando os comandos `bin/rails rdoc` (gera a documentação HTML completa em `doc/app`, incluindo métodos privados) e `bin/rails rdoc:coverage` (exibe o percentual documentado).

Todos os **50 arquivos** de `app/` (controllers, models, helpers, services, job e mailer) foram documentados seguindo os quatro critérios exigidos:
1. **Descrição:** resumo objetivo da responsabilidade da classe, módulo, constante ou método.
2. **Argumentos:** identificação dos parâmetros recebidos e seus papéis.
3. **Retorno:** valor(es) retornado(s) e possíveis variações em casos de sucesso ou falha.
4. **Efeitos colaterais:** indicação explícita de redirecionamentos (`redirect_to`), renderizações (`render`) ou alterações no banco de dados.

### Cobertura do RDoc (`rdoc -C`)

| Elemento (`app/`) | Antes (`sprint-03`) | Depois |
| :--- | :---: | :---: |
| **Classes** | `18/48` | `48/48` |
| **Módulos** | `2/12` | `12/12` |
| **Constantes** | `5/15` | `15/15` |
| **Atributos** | `0/7` | `7/7` |
| **Métodos** | `89/268` | `268/268` |
| **Total Documentado** | **`32,57%`** | **`100,0%`** |

## Uso de IA

| Integrante | Ferramenta | Uso e estratégia |
|---|---|---|
| Arthur | Claude (Claude Code) | Usei como apoio na tarefa de cobertura: para entender a configuração do SimpleCov, identificar as linhas sem teste e sugerir specs com caminho feliz e triste. Revisei os specs, conferi a cobertura de cada arquivo e rodei as três suítes antes de cada commit. |
| Davi | Gemini (Google) | Geração das tabelas da Sprint 3 em Markdown, para inserção na Wiki. |
| Hendrick | `A PREENCHER` | `A PREENCHER` |
| Lucas | Claude (Claude Code) | Apoio na documentação dos métodos dos arquivos de app/ com comentários RDoc, incluindo descrições, argumentos e retornos. Auxílio no diagnóstico de falhas em jobs e na atualização do Ruby e de dependências apontadas por ferramentas de análise de segurança. |
| Pedro | `A PREENCHER` | `A PREENCHER` |
