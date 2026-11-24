<html><head></head><body><h2>Histórico do documento</h2>

Data | Descrição | Autor
-- | -- | --
13/10/2026 | Criação do planejamento da Sprint I | Lucas Vilarinho, Matheus Aguiar
15/10/2026 | Alinhamento com o Project (histórias de usuário, tasks, prioridades e backlog da Sprint II) | Lucas Vilarinho
17/10/2026 | Reestruturação da página conforme novas Issues | Lucas Vilarinho
26/10/2026 | Fechamento da Sprint I | Matheus Aguiar
27/10/2026 | Registro da Review e da Retrospectiva da Sprint I | Lucas Vilarinho |
03/11/2026 | Criação do planejamento da Sprint II | Felipe Gabriel|
13/11/2026 | Fechamento da Sprint II | Felipe Gabriel
17/11/2026 | Adição do Feedback da Reunião da Sprint II | Lucas Vilarinho

## Como o planejamento é acompanhado

O planejamento está no Project [[FitoSfera - Product Backlog]](https://github.com/orgs/ES2-UFPI/projects/119), e esta página resume o seu estado.

| View | O que mostra |
| ---- | ------------ | 
| **Backlog** | Histórias de usuário e a BASE, por status (Backlog, Sprint Backlog, Done), com prioridade e sprint 
| **Sprint Development** | Tasks da sprint atual, por status (Sprint Backlog, In Progress, In Review, Done) 
| **Table** | Todos os itens em lista 

Convenções:
- Cada história (USxx) e a BASE são issues com sub-issues; cada sub-issue é uma task com o prefixo da história no título, por exemplo `[US05]`.
- Uma história só é finalizada quando todas as suas tasks estão em Done.

# Sprint - 1a Iteração

## Informações da Sprint

| Descrição                  | Valor              |
| -------------------------- | ------------------ |
| Data de início             | 15/10/2026         |
| Data de término            | 27/10/2026         |
| Duração (prevista)         | 12 dias            |
| Líder da Sprint            | Matheus Aguiar     |
| Itens na Sprint            | 8 (7 histórias e a [BASE](https://github.com/lucasvilari/FitoSfera/issues/62)) |
| Tasks na Sprint            | 36                 |
| Total de pontos planejados | 112 pontos         |

## Papéis

| Papel                          | Nome            |
| ------------------------------ | --------------- |
| Product Owner                  | Lucas Vilarinho |
| Scrum Master / Líder da Sprint | Matheus Aguiar  |
| Desenvolvedor                  | Felipe Gabriel  |
| Desenvolvedor                  | Gabriel Araújo  |
| Desenvolvedor                  | Lucas Vilarinho |
| Desenvolvedor                  | Matheus Aguiar  |

## Planejamento da Sprint I

| Item | Prioridade | Tasks | Pontos | Responsável(is) | Finalizada? |
| ---- | ---------- | ----- | ------ | --------------- | ----------- |
| [BASE](https://github.com/lucasvilari/FitoSfera/issues/62) | Urgent | [[#42]](https://github.com/lucasvilari/FitoSfera/issues/42) Definir o padrão de branches, commits e pull requests; [[#43]](https://github.com/lucasvilari/FitoSfera/issues/43) Configurar CI com verificação de tipos a cada pull request; [[#44]](https://github.com/lucasvilari/FitoSfera/issues/44) Definir a Definition of Done do time; [[#51]](https://github.com/lucasvilari/FitoSfera/issues/51) Criar o catálogo de espécies e definir o seu schema; [[#52]](https://github.com/lucasvilari/FitoSfera/issues/52) Definir o formato do armazenamento local e a versão de schema | 16 | Lucas Vilarinho | ✅ |
| [[US01 — Cadastro de planta pela busca por nome]](https://github.com/lucasvilari/FitoSfera/issues/1) | High | [[#21]](https://github.com/lucasvilari/FitoSfera/issues/21) Criar a busca de espécies por nome com autocomplete; [[#22]](https://github.com/lucasvilari/FitoSfera/issues/22) Adicionar a planta selecionada ao jardim virtual; [[#23]](https://github.com/lucasvilari/FitoSfera/issues/23) Associar os valores recomendados da espécie à planta cadastrada; [[#24]](https://github.com/lucasvilari/FitoSfera/issues/24) Exibir mensagem de confirmação após o cadastro | 14 | Lucas Vilarinho (#22, #23); Felipe Gabriel (#21); Matheus Aguiar (#24) | ✅ |
| [[US03 — Painel com os dados do sensor]](https://github.com/lucasvilari/FitoSfera/issues/3) | High | [[#33]](https://github.com/lucasvilari/FitoSfera/issues/33) Criar o painel com umidade, temperatura e luz em tempo quase real; [[#34]](https://github.com/lucasvilari/FitoSfera/issues/34) Comparar o valor atual com o recomendado da espécie; [[#35]](https://github.com/lucasvilari/FitoSfera/issues/35) Destacar visualmente os valores fora do ideal; [[#36]](https://github.com/lucasvilari/FitoSfera/issues/36) Exibir o horário da última leitura | 10 | Felipe Gabriel (#33, #34, #36); Gabriel Araújo (#35) | ✅ |
| [[US04 — Notificações para aguar ou reposicionar a planta]](https://github.com/lucasvilari/FitoSfera/issues/4) | High | [[#25]](https://github.com/lucasvilari/FitoSfera/issues/25) Enviar notificação push quando a leitura sair da faixa ideal; [[#26]](https://github.com/lucasvilari/FitoSfera/issues/26) Montar o texto da notificação com a planta e a ação necessária; [[#27]](https://github.com/lucasvilari/FitoSfera/issues/27) Abrir o detalhamento da planta ao tocar na notificação; [[#28]](https://github.com/lucasvilari/FitoSfera/issues/28) Respeitar o horário configurado ao enviar lembretes | 18 | Matheus Aguiar | ✅ |
| [[US05 — Jardim virtual com todas as plantas]](https://github.com/lucasvilari/FitoSfera/issues/5) | High | [[#17]](https://github.com/lucasvilari/FitoSfera/issues/17)] Criar a tela do jardim virtual em lista ou grade; [[#18]](https://github.com/lucasvilari/FitoSfera/issues/18) Exibir nome, foto e status resumido de cada planta na lista; [[#19]](https://github.com/lucasvilari/FitoSfera/issues/19) Criar o estado vazio com convite para cadastrar a primeira planta; [[#20]](https://github.com/lucasvilari/FitoSfera/issues/20) Abrir o detalhamento ao tocar em uma planta | 11 | Lucas Vilarinho | ✅ |
| [[US08 — Registro da última rega]](https://github.com/lucasvilari/FitoSfera/issues/8) | High | [[#53]](https://github.com/lucasvilari/FitoSfera/issues/53) Definir a porta de regas e a política de retenção do histórico; [[#29]](https://github.com/lucasvilari/FitoSfera/issues/29) Criar o botão "Registrar rega" na tela da planta; [[#30]](https://github.com/lucasvilari/FitoSfera/issues/30) Criar a tela de histórico das últimas regas; [[#31]](https://github.com/lucasvilari/FitoSfera/issues/31) Usar a última rega no cálculo do próximo lembrete; [[#32](https://github.com/lucasvilari/FitoSfera/issues/32)] Exibir data e hora da última rega | 11 | Lucas Vilarinho (#53); Felipe Gabriel (#29); Matheus Aguiar (#30, #31, #32) | ✅ |
| [[US02 — Conexão do app com o sensor]](https://github.com/lucasvilari/FitoSfera/issues/2) | Medium | [[#45]](https://github.com/lucasvilari/FitoSfera/issues/45) Definir a porta de leitura de sensor no domínio; [[#46]](https://github.com/lucasvilari/FitoSfera/issues/46) Criar o adaptador simulado de sensor para desenvolvimento sem hardware; [[#47]](https://github.com/lucasvilari/FitoSfera/issues/47) Criar o fluxo de pareamento do app com o sensor via BLE; [[#48]](https://github.com/lucasvilari/FitoSfera/issues/48) Exibir o status da conexão do sensor no app; [[#49](https://github.com/lucasvilari/FitoSfera/issues/49)] Associar um sensor pareado a um jardim; [[#50]](https://github.com/lucasvilari/FitoSfera/issues/50) Tratar falhas de pareamento e perda de conexão com mensagem clara | 21 | Lucas Vilarinho (#45); Felipe Gabriel (#46, #49); Gabriel Araújo (#47, #48, #50) | ✅ |
| [[US06 — Detalhamento da planta]](https://github.com/lucasvilari/FitoSfera/issues/6) | Medium | [[#58]](https://github.com/lucasvilari/FitoSfera/issues/58) Exibir valores atuais do sensor ao lado dos recomendados; [[#59]](https://github.com/lucasvilari/FitoSfera/issues/59) Mostrar data de cadastro, última rega e histórico; [[#60]](https://github.com/lucasvilari/FitoSfera/issues/60) Concentrar as ações no detalhe (registrar rega, editar, excluir); [[#61]](https://github.com/lucasvilari/FitoSfera/issues/61) Organizar o detalhamento em uma única tela legível | 11 | Gabriel Araújo | ✅ |

## Sprint Review

### Planejado

- Base técnica e de processo do projeto: padrão de branches, commits e pull requests, CI com verificação de tipos, Definition of Done, catálogo de espécies e formato do armazenamento local;
- Cadastro de planta pela busca da espécie por nome, guardando os valores recomendados da espécie;
- Jardim virtual com todas as plantas, status resumido de cada uma e estado vazio;
- Detalhamento da planta, com os valores do sensor ao lado dos recomendados, data de cadastro e histórico;
- Painel com umidade, temperatura e luz em tempo quase real, com destaque para os valores fora do ideal;
- Conexão do app com o sensor via Bluetooth (BLE), com sensor simulado para desenvolvimento e sensor associado a cada jardim;
- Notificações quando a leitura sair da faixa ideal, respeitando o horário configurado;
- Registro de regas, histórico e cálculo da próxima rega;
- Funcionamento do incremento em celulares Android.

### Implementado

- Base do projeto concluída: `CONTRIBUTING.md` com o fluxo de branches e commits, CI no GitHub Actions em todo pull request (tipos, validação do catálogo e testes), proteção das branches `main` e `dev`, Definition of Done com template de pull request, catálogo com 33 espécies e armazenamento local versionado com migração automática;

- Cadastro de planta em três passos (busca com autocomplete, aparência e apelido), com confirmação ao salvar e cópia das faixas recomendadas da espécie para a planta;

- Jardim virtual em forma de estante, com selo de status (ok, atenção ou sem dados) em cada planta, estado vazio e suporte a vários jardins;

- Detalhamento da planta numa única tela, com painel de condições, data de cadastro, última e próxima rega, histórico e ações de registrar rega, editar e excluir;

- Painel com atualização em tempo quase real, comparação com a faixa ideal, destaque dos valores fora do ideal e horário da última leitura;

- Pareamento com o sensor físico (ESP32 com DHT11 e BH1750) via Bluetooth, status da conexão, mensagens claras para cada falha e reconexão automática; sensor simulado com cenários para testar sem hardware;

- Notificações de desvio sem repetição do mesmo aviso, dentro da janela de horários e abrindo a planta ao serem tocadas. Os avisos com o sensor real exigiram correções no fim da sprint (a verificação lia o sensor antes de a conexão abrir), e o funcionamento com o app fechado ainda está em validação no aparelho;

- Registro de regas, histórico das últimas regas e cálculo da próxima rega a partir da última;

- Incremento testado em celular Android físico por meio de um APK independente, com o sensor real. Todas as 36 tasks foram concluídas, e a versão foi publicada como release v0.1.0.

### Pontos principais da reunião

- **Data:** 27/10/2026 · **Participantes:** time completo e o professor (cliente)
- **Demonstração:** planejamento da sprint, organização, sprint backlog, telas da aplicação e release
- **Feedback recebido:**
  - priorizar boa ordem e seguimento de normas nos commits
  - ajustar pontuação das issues e story points
  - não realizar assignments inflexíveis de desenvolvedores para issues

## Retrospectiva da Sprint

### Problemas

**Processos de trabalho**
- Um pull request de feature foi integrado por engano na `main` em vez da `dev`, o que exigiu uma reversão e, depois, um merge especial para que a integração da `dev` na `main` não apagasse arquivos;
- No início da sprint, alguns pull requests foram integrados sem revisão, antes de a proteção das branches estar ativa;
- Houve sobreposição de escopo entre algumas tasks, como o sensor simulado, que já surgiu na porta do sensor antes da task dedicada a ele.

**Dinâmicas, comportamentos e práticas**
- Os testes com o celular e com o sensor físico ficaram concentrados nos últimos dias da sprint, e só então apareceram problemas de integração (notificações em segundo plano e com o sensor Bluetooth, estante vazia ao reescolher o jardim);

**Ferramentas e ambiente**
- A preparação do ambiente Android (versões do JDK, Android SDK e build nativo) consumiu tempo, já que o Bluetooth e as notificações não funcionam no Expo Go;

### O que funcionou bem

- A porta do sensor com o simulador permitiu fazer o painel e as notificações antes de a placa ficar pronta;
- O CI em todo pull request e a proteção das branches pegaram erros antes do merge;
- Os bugs do fim da sprint foram corrigidos com um teste que reproduz cada um.

### Ações de Melhoria

| Ação | Responsável | Como verificar na Sprint II |
| ---- | ----------- | --------------------------- |
| Testar cada história no celular antes de fechá-la | Todos | Nenhuma história fechada sem evidência de teste no aparelho |
| Revisar dependências e sobreposição das tasks no planejamento | PO e Scrum Master | Planejamento da Sprint II sem tasks duplicadas |
| Gerar o APK completo durante a sprint, não só no fim | PO | APK testado até 3 dias antes do fim da Sprint II |

## Avaliação de Desempenho

| Membro | Desempenho | Avaliação |
| ------ | ---------- | --------- |
| Felipe Gabriel | Busca de espécies com autocomplete (#21); painel com leituras em tempo quase real, comparação com a faixa recomendada e horário da última leitura (#33, #34, #36); sensor simulado (#46); vários jardins com sensor por jardim (#49); botão "Registrar rega" (#29) | 1.0 |
| Gabriel Araújo | Destaque dos valores fora do ideal (#35); pareamento com o sensor via Bluetooth, status da conexão e tratamento de falhas (#47, #48, #50); tela de detalhamento da planta (#58, #59, #60, #61) | 1.0 |
| Lucas Vilarinho | BASE do projeto: padrões, CI, Definition of Done, catálogo de espécies e armazenamento local (#42, #43, #44, #51, #52); jardim virtual (#17, #18, #19, #20); cadastro da planta com faixas recomendadas (#22, #23); portas do sensor e de regas (#45, #53) | 1.0 |
| Matheus Aguiar | Liderança da sprint (Scrum Master); confirmação após o cadastro (#24); notificações de desvio com texto, abertura da planta e janela de horários (#25, #26, #27, #28); histórico, próxima rega e data da última rega (#30, #31, #32) | 1.0 |


# Sprint - 2a Iteração

## Informações da Sprint

| Descrição                  | Valor              |
| -------------------------- | ------------------ |
| Data de início             | 05/11/2026         |
| Data de término            | 17/11/2026         |
| Duração (prevista)         | 12 dias            |
| Líder da Sprint            | Felipe Gabriel     |
| Itens na Sprint            | 11 histórias       |
| Tasks na Sprint            | 40                 |
| Total de pontos planejados | 92 pontos         |

## Papéis

| Papel                          | Nome            |
| ------------------------------ | --------------- |
| Product Owner                  | Lucas Vilarinho |
| Scrum Master / Líder da Sprint | Felipe Gabriel  |
| Desenvolvedor                  | Felipe Gabriel  |
| Desenvolvedor                  | Gabriel Araújo  |
| Desenvolvedor                  | Lucas Vilarinho |
| Desenvolvedor                  | Matheus Aguiar  |

## Planejamento da Sprint II

| Item | Prioridade | Tasks | Pontos | Responsável(is) | Finalizada? |
| ---- | ---------- | ----- | ------ | --------------- | ----------- |
| [[US07 — Interface simples e intuitiva]](https://github.com/lucasvilari/FitoSfera/issues/7) | Medium | [[#37]](https://github.com/lucasvilari/FitoSfera/issues/37) Revisar a navegação principal para reduzir o número de toques; [[#38]](https://github.com/lucasvilari/FitoSfera/issues/38) Revisar os textos das telas para remover jargão técnico; [[#39]](https://github.com/lucasvilari/FitoSfera/issues/39) Destacar as ações principais em cada tela; [[#40]](https://github.com/lucasvilari/FitoSfera/issues/40) Aplicar o padrão de interface em todas as telas | 13 | Gabriel Araújo | ✅ |
| [[US10 — Atualização frequente dos dados do sensor]](https://github.com/lucasvilari/FitoSfera/issues/10) | Medium | [[#112]](https://github.com/lucasvilari/FitoSfera/issues/112) Criar a atualização periódica das leituras em intervalo configurável; [[#113]](https://github.com/lucasvilari/FitoSfera/issues/113) Adicionar atualização manual por pull-to-refresh no jardim virtual; [[#114]](https://github.com/lucasvilari/FitoSfera/issues/114) Criar o cache local da última leitura para uso offline | 6 | Felipe Gabriel | ✅ |
| [[US17 — Luz acumulada e avisos conforme o horário]](https://github.com/lucasvilari/FitoSfera/issues/87) | Medium | [[#88]](https://github.com/lucasvilari/FitoSfera/issues/88) Acrescentar ao catálogo a meta diária de luz e as faixas de dia e de noite; [[#89]](https://github.com/lucasvilari/FitoSfera/issues/89) Calcular o acumulado diário de luz, com reinício diário e tratamento de dias incompletos; [[#90]](https://github.com/lucasvilari/FitoSfera/issues/90) Salvar o acumulado no armazenamento local e migrar os dados antigos; [[#91]](https://github.com/lucasvilari/FitoSfera/issues/91) Criar o aviso de falta de luz e ajustar os avisos de temperatura e umidade ao horário; [[#92]](https://github.com/lucasvilari/FitoSfera/issues/92) Mostrar o progresso de luz do dia na tela de detalhes | 12 | Lucas Vilarinho | ✅ |
| [[US18 — Sensor que guarda leituras sem conexão]](https://github.com/lucasvilari/FitoSfera/issues/93) | Medium | [[#94]](https://github.com/lucasvilari/FitoSfera/issues/94) Fazer o app usar a luz acumulada pelo sensor durante o período sem conexão; [[#95]](https://github.com/lucasvilari/FitoSfera/issues/95) Enviar as leituras acumuladas, com data e hora, assim que a conexão voltar; [[#96]](https://github.com/lucasvilari/FitoSfera/issues/96) Limitar o uso de memória do buffer e definir o que descartar quando ele encher; [[#97]](https://github.com/lucasvilari/FitoSfera/issues/97) Guardar leituras no ESP32 sem conexão, só quando mudarem de forma significativa | 10 | Lucas Vilarinho | ✅ |
| [[US09 — Horário personalizado dos lembretes]](https://github.com/lucasvilari/FitoSfera/issues/9) | Low | [[#54]](https://github.com/lucasvilari/FitoSfera/issues/54) Criar a porta e o adaptador de RepositorioDePreferencias; [[#115]](https://github.com/lucasvilari/FitoSfera/issues/115) Implementar a regra de silêncio por intervalo em dominio/ | 5 | Matheus Aguiar | ✅ |
| [[US11 — Exclusão de planta do jardim]](https://github.com/lucasvilari/FitoSfera/issues/11) | Low | [[#116]](https://github.com/lucasvilari/FitoSfera/issues/116) Criar o caso de uso ExcluirPlanta e a remoção no repositório de plantas; [[#117]](https://github.com/lucasvilari/FitoSfera/issues/117) Cancelar os lembretes e notificações agendados da planta excluída; [[#118]](https://github.com/lucasvilari/FitoSfera/issues/118) Adicionar a opção de excluir com diálogo de confirmação na tela da planta; [[#119]](https://github.com/lucasvilari/FitoSfera/issues/119) Atualizar o jardim virtual após a exclusão de uma planta | 7 | Felipe Gabriel | ✅ |
| [[US12 — Nível de dificuldade de cada espécie]](https://github.com/lucasvilari/FitoSfera/issues/12) | Low | [[#120]](https://github.com/lucasvilari/FitoSfera/issues/120) Adicionar o nível de dificuldade ao modelo e ao catálogo de espécies; [[#121]](https://github.com/lucasvilari/FitoSfera/issues/121) Exibir o selo de dificuldade nos resultados da busca; [[#122]](https://github.com/lucasvilari/FitoSfera/issues/122) Permitir ordenar e filtrar a busca por nível de dificuldade; [[#123]](https://github.com/lucasvilari/FitoSfera/issues/123) Implementar a regra de cálculo do nível de dificuldade em dominio/ | 8 | Matheus Aguiar | ✅ |
| [[US13 — Data de cadastro da planta]](https://github.com/lucasvilari/FitoSfera/issues/13) | Low | [[#124]](https://github.com/lucasvilari/FitoSfera/issues/124) Formatar as datas do app em pt-BR | 1 | Felipe Gabriel | ✅ |
| [[US14 — Expectativa de colheita]](https://github.com/lucasvilari/FitoSfera/issues/14) | Low | [[#125]](https://github.com/lucasvilari/FitoSfera/issues/125) Adicionar ao catálogo o tempo até a colheita, os estágios e a marca de espécie frutífera; [[#126]](https://github.com/lucasvilari/FitoSfera/issues/126) Exibir a expectativa de colheita e o estágio apenas para espécies frutíferas; [[#127]](https://github.com/lucasvilari/FitoSfera/issues/127) Determinar o estágio atual de desenvolvimento da planta; [[#128]](https://github.com/lucasvilari/FitoSfera/issues/128) Implementar a estimativa de colheita ajustada pelas condições do ambiente | 9 | Felipe Gabriel | ✅ |
| [[US15 — Rendimento de plantas frutíferas]](https://github.com/lucasvilari/FitoSfera/issues/15) | Low | [[#129]](https://github.com/lucasvilari/FitoSfera/issues/129) Criar o registro de colheita e o repositório de colheitas; [[#130]](https://github.com/lucasvilari/FitoSfera/issues/130) Criar o caso de uso e o formulário de registro de colheita; [[#131]](https://github.com/lucasvilari/FitoSfera/issues/131) Comparar o rendimento entre plantas; [[#132]](https://github.com/lucasvilari/FitoSfera/issues/132) Calcular o indicador de rendimento por período em dominio/; [[#133]](https://github.com/lucasvilari/FitoSfera/issues/133) Exibir o histórico de colheitas da planta | 10 | Gabriel Araújo | ✅ |
| [[US16 — Cadastro de planta por foto (IA)]](https://github.com/lucasvilari/FitoSfera/issues/16) | Low | [[#134]](https://github.com/lucasvilari/FitoSfera/issues/134) Permitir tirar foto ou escolher da galeria; [[#135]](https://github.com/lucasvilari/FitoSfera/issues/135) Criar a porta IdentificadorDeEspecie e o adaptador do serviço de reconhecimento; [[#136]](https://github.com/lucasvilari/FitoSfera/issues/136) Criar a tela de confirmação ou correção da espécie sugerida; [[#137]](https://github.com/lucasvilari/FitoSfera/issues/137) Cair para a busca por nome quando a identificação falhar | 11 | Não feita na sprint | ⬜ |
## Sprint Review

### Planejado

- Interface mais simples: menos toques nos caminhos principais, textos sem jargão técnico, ações principais em destaque e um padrão visual único em todas as telas;
- Atualização frequente dos dados do sensor, com intervalo configurável, atualização manual no jardim virtual e cache da última leitura para uso offline;
- Luz acumulada no dia, com meta diária no catálogo, progresso na tela da planta, aviso de falta de luz e avisos de temperatura e umidade que respeitam o dia e a noite;
- Sensor que continua somando a luz quando o celular está longe e entrega o total ao reconectar;
- Horário personalizado dos lembretes;
- Exclusão de planta do jardim, cancelando os avisos dela;
- Nível de dificuldade de cada espécie, com selo, filtro e ordenação na busca;
- Datas do app no formato brasileiro;
- Expectativa de colheita e estágio de desenvolvimento das plantas frutíferas;
- Registro de colheitas e comparação do rendimento entre plantas;
- Cadastro de planta por foto, com identificação da espécie por IA.

### Implementado

- Interface revisada (US07): caminhos principais mais curtos a partir do jardim, textos centralizados num único módulo e sem jargão técnico, ação principal destacada em cada tela e padrão de interface aplicado em todas elas;

- Atualização das leituras (US10): leitura periódica em intervalo configurável, puxar para atualizar no jardim virtual e cache da última leitura, que fica disponível sem conexão. O app e o firmware passaram para o novo contrato BLE, com o pacote de 19 bytes;

- Luz acumulada e avisos conforme o horário (US17): o catálogo ganhou a meta diária de luz e faixas de temperatura e umidade para a noite; o app calcula a luz recebida no dia, zerando à meia-noite e marcando como incompletos os dias com dados faltando; as plantas já cadastradas foram migradas para a versão 4 do armazenamento; a tela da planta mostra "X% da luz de hoje"; e há aviso de falta de luz no fim do dia;

- Luz acumulada sem conexão (US18): o ESP32 soma a luz num contador de tamanho fixo enquanto o celular está fora de alcance, e o app contabiliza esse total ao reconectar, sem contar a mesma luz duas vezes e marcando como incompleto o período de um reinício do sensor. Durante a sprint, o escopo da história foi reduzido à luz, e as tasks #95, #96 e #97 foram fechadas porque o contador do firmware já atendia aos critérios;

- Horário dos lembretes (US09): tela para escolher a janela de horário, guardada no aparelho, e regra de silêncio fora dela;

- Exclusão de planta (US11): excluir com confirmação na tela da planta, cancelamento dos avisos agendados, retomada de exclusões interrompidas e jardim atualizado depois da exclusão, inclusive quando a última planta sai;

- Nível de dificuldade (US12): classificação de cada espécie a partir da rega, da luz e do manejo, selo nos resultados da busca e filtro e ordenação por dificuldade;

- Datas em pt-BR (US13) em todo o app;

- Expectativa de colheita (US14): prazos e estágios de colheita das frutíferas no catálogo, estágio atual da planta e estimativa de colheita com um ajuste conservador pelas condições do ambiente, mostradas só para espécies frutíferas;

- Rendimento das frutíferas (US15): registro de colheitas, indicador de rendimento por período, comparação entre plantas e histórico de colheitas da planta;

- O cadastro por foto (US16) não foi feito nesta sprint. Foram concluídas 36 das 40 tasks e 81 dos 92 pontos planejados.

### Pontos principais da reunião

- **Data:** 17/11/2026 · **Participantes:** time completo e o professor (cliente)
- **Demonstração:** planejamento da sprint, organização, sprint backlog, telas da aplicação e release
- **Feedback recebido:**
  - Adicionar evidências do uso de Padrões de Projeto no desenvolvimento do aplicativo.

## Retrospectiva da Sprint

### Problemas

**Processos de trabalho**
- A US16 (cadastro por foto) ficou de fora sem ter sido replanejada durante a sprint.

**Dinâmicas, comportamentos e práticas**
- Parte das tasks foi fechada sem teste no celular ou com a placa. A luz acumulada, por exemplo, foi verificada só pelos testes automatizados e pelo navegador;
- Houve branch começada sem atualizar a partir da dev, o que obrigou a trazer as mudanças posteriormente.

**Ferramentas e ambiente**
- O sensor simulado não envia o contador de luz, então a luz acumulada só pode ser vista com a placa ou com dados gravados à mão no armazenamento;
- A verificação de tipos local acusava um erro nos tipos de rota que o Expo Router gera, desatualizados, sem relação com as mudanças.

### O que funcionou bem

- Todos os 31 pull requests foram revisados por outra pessoa do time antes do merge, e nenhum foi parar na main por engano;
- O CI pegou duas falhas em pull requests, que foram corrigidas antes do merge (33 das 36 execuções passaram);
- Dividir as US's em tasks que se apoiavam umas nas outras permitiu entregar uma por vez, com testes;
- O planejamento não teve tasks duplicadas.

## Avaliação de Desempenho

| Membro | Desempenho | Avaliação |
| ------ | ---------- | --------- |
| Felipe Gabriel | Liderança da sprint; atualização periódica, puxar para atualizar e cache offline (#112, #113, #114), com a adaptação do app e do firmware ao novo contrato BLE; exclusão de planta (#116, #117, #118, #119); datas em pt-BR (#124); expectativa de colheita e estágios (#125, #126, #127, #128) | 1.0 |
| Gabriel Araújo | Interface simples e intuitiva: navegação, textos sem jargão, ações em destaque e padrão de interface (#37, #38, #39, #40); registro de colheitas, rendimento e histórico (#129, #130, #131, #132, #133) | 1.0 |
| Lucas Vilarinho | Product Owner; luz acumulada no dia: catálogo, cálculo, armazenamento, progresso na tela e aviso de falta de luz (#88, #89, #90, #91, #92); luz acumulada pelo sensor sem conexão (#94) e redução do escopo da US18 (#95, #96, #97) | 1.0 |
| Matheus Aguiar | Horário dos lembretes e regra de silêncio (#54, #115); nível de dificuldade: classificação, selo, filtro e ordenação (#120, #121, #122, #123) | 1.0 |

## Evidências de Testes

Todos os 31 pull requests da sprint acrescentaram ou alteraram testes automatizados na pasta `testes/`. O CI rodou esses testes em cada pull request antes do merge. O quadro traz ao menos um exemplo por membro.

| Membro | Issue | Pull request | Testes escritos |
| ------ | ----- | ------------ | --------------- |
| Felipe Gabriel | [#114](https://github.com/lucasvilari/FitoSfera/issues/114) Cache local da última leitura para uso offline | [#139](https://github.com/lucasvilari/FitoSfera/pull/139) | `CacheDeLeiturasAsyncStorage.test.ts`, `SensorComCache.test.ts`, `FontesDosJardins.test.ts` (unidade); `painelDeCondicoes.test.tsx`, `indicadorDeConexao.test.tsx` (tela) |
| Felipe Gabriel | [#128](https://github.com/lucasvilari/FitoSfera/issues/128) Estimativa de colheita ajustada pelas condições do ambiente | [#163](https://github.com/lucasvilari/FitoSfera/pull/163) | `EstimadorDeColheitaPorCondicoes.test.ts` (unidade) |
| Gabriel Araújo | [#39](https://github.com/lucasvilari/FitoSfera/issues/39) Destacar as ações principais em cada tela | [#167](https://github.com/lucasvilari/FitoSfera/pull/167) | `acoesPrincipais.test.tsx` (tela) |
| Gabriel Araújo | [#132](https://github.com/lucasvilari/FitoSfera/issues/132) Indicador de rendimento por período | [#155](https://github.com/lucasvilari/FitoSfera/pull/155) | `RendimentoDaColheita.test.ts` (unidade) |
| Lucas Vilarinho | [#89](https://github.com/lucasvilari/FitoSfera/issues/89) Acumulado diário de luz, com reinício diário e dias incompletos | [#147](https://github.com/lucasvilari/FitoSfera/pull/147) | `LuzDoDia.test.ts` (unidade) |
| Lucas Vilarinho | [#92](https://github.com/lucasvilari/FitoSfera/issues/92) Progresso de luz do dia na tela de detalhes | [#150](https://github.com/lucasvilari/FitoSfera/pull/150) | `luzDeHoje.test.tsx` (tela); `ObterLuzDoDia.test.ts`, `SensorComCache.test.ts` (unidade) |
| Matheus Aguiar | [#54](https://github.com/lucasvilari/FitoSfera/issues/54) Porta e adaptador de RepositorioDePreferencias | [#138](https://github.com/lucasvilari/FitoSfera/pull/138) | `horarioDosLembretes.test.tsx` (tela); `AjustarPreferencias.test.ts`, `HorarioDoLembrete.test.ts` (unidade) |
| Matheus Aguiar | [#122](https://github.com/lucasvilari/FitoSfera/issues/122) Ordenar e filtrar a busca por nível de dificuldade | [#165](https://github.com/lucasvilari/FitoSfera/pull/165) | `PesquisarEspecies.test.ts`, `ClassificadorDeDificuldade.test.ts` (unidade); `cadastroBusca.test.tsx` (tela) |