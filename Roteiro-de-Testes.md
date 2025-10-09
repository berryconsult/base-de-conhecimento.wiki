# 🧪 Guia de Testes QA - Commits de João Pacheco

**Desenvolvedor:** João Pacheco (jao.pacheco1@gmail.com)
**Período de Desenvolvimento:** 06/10/2025 a 08/10/2025
**Total de Features:** 5 branches / 20 commits
**Prioridade de Testes:** 🔴 Alta | 🟡 Média | 🟢 Baixa

---

## 📋 Sumário de Testes

| # | Feature | Branch | Prioridade | Testes |
|---|---------|--------|------------|--------|
| 1 | Filtros de Data - Reuniões Closers | `fix/filter-date-inbound-meetings` | 🔴 Alta | 15 casos |
| 2 | Arquivamento de Cenários | `fix/new-roleplay` | 🟡 Média | 8 casos |
| 3 | Melhorias no Chat/Maia | `feat/maia` | 🟡 Média | 6 casos |
| 4 | Navegação de Cursos | `feat/redirect-back-create-course` | 🟢 Baixa | 4 casos |
| 5 | Resiliência do Banco de Dados | `fix/dashboard-feedback` | 🔴 Alta | 5 casos |

**Total de Casos de Teste:** 38

---

## 🔴 PRIORIDADE ALTA

### 1. Filtros de Data - Reuniões de Closers (CRM Inbound)

**Branch:** `fix/filter-date-inbound-meetings`
**Módulo:** CRM > Inbound > Reuniões de Closers
**Impacto:** Alto - Funcionalidade crítica de filtragem
**Commits:** 8 commits (refatoração completa)

#### 📍 Onde Testar
- Navegue para: **CRM > Inbound > Reuniões de Closers**
- URL esperada: `/crm/inbound/closer-meetings` ou similar
- Permissões necessárias: Acesso ao módulo de CRM Inbound

#### ✅ Casos de Teste

##### TC-001: Filtro por Data Única
**Objetivo:** Validar filtragem de reuniões em uma data específica

**Passos:**
1. Acesse a página de Reuniões de Closers
2. Clique no seletor de data
3. Selecione uma data única (ex: 08/10/2025)
4. Clique em "Filtrar" ou aguarde filtro automático

**Resultado Esperado:**
- ✅ Exibe apenas reuniões marcadas para 08/10/2025
- ✅ A data exibida no filtro mostra "08/10/2025"
- ✅ Não há duplicatas de reuniões
- ✅ Reuniões de outros dias NÃO aparecem

**Dados de Teste:**
- Data: 08/10/2025
- Timezone: Horário de Brasília (UTC-3)

---

##### TC-002: Filtro por Intervalo de Datas
**Objetivo:** Validar filtragem entre duas datas diferentes

**Passos:**
1. Acesse a página de Reuniões de Closers
2. Clique no seletor de data
3. Selecione data inicial: 06/10/2025
4. Selecione data final: 08/10/2025
5. Confirme a seleção

**Resultado Esperado:**
- ✅ Exibe todas as reuniões entre 06/10 e 08/10 (inclusive)
- ✅ Reuniões do dia 05/10 NÃO aparecem
- ✅ Reuniões do dia 09/10 NÃO aparecem
- ✅ O intervalo é exibido corretamente no componente de filtro

---

##### TC-003: Validação de Timezone Brasileiro
**Objetivo:** Garantir que horários estão corretos para o timezone brasileiro

**Passos:**
1. Filtre reuniões para uma data específica
2. Observe o horário de uma reunião marcada para 00:00 (meia-noite)
3. Observe o horário de uma reunião marcada para 23:59

**Resultado Esperado:**
- ✅ Reunião às 00:00 de 08/10 APARECE no filtro do dia 08/10
- ✅ Reunião às 23:59 de 08/10 APARECE no filtro do dia 08/10
- ✅ Não há deslocamento de horário (ex: reunião de 08/10 aparecendo em 07/10)

**Nota Técnica:**
O código configura UTC-3 corretamente:
- Início do dia: 00:00 BR = 03:00 UTC
- Fim do dia: 23:59 BR = 02:59 UTC (dia seguinte)

---

##### TC-004: Formato de Data no Backend
**Objetivo:** Validar que o formato enviado ao backend está correto

**Passos:**
1. Abra DevTools > Network
2. Filtre por data: 08/10/2025
3. Observe a requisição GraphQL enviada

**Resultado Esperado:**
- ✅ Campo `startDate` deve ser: `"2025-10-08"` (formato YYYY-MM-DD)
- ✅ Campo `endDate` deve ser: `"2025-10-08"`
- ✅ NÃO deve enviar formato ISO completo (não deve ter `T` ou timezone)

**Exemplo de Payload Correto:**
```json
{
  "filter": {
    "startDate": "2025-10-08",
    "endDate": "2025-10-08"
  }
}
```

---

##### TC-005: Limpeza de Filtro
**Objetivo:** Validar que é possível remover o filtro de data

**Passos:**
1. Aplique um filtro de data
2. Clique no botão de limpar/remover filtro de data
3. Observe a lista de reuniões

**Resultado Esperado:**
- ✅ Todas as reuniões são exibidas (sem filtro de data)
- ✅ O campo de data volta ao estado inicial
- ✅ Não há erro de console

---

##### TC-006: Paginação com Filtro
**Objetivo:** Validar que paginação funciona com filtro ativo

**Passos:**
1. Aplique um filtro de data que retorne mais de 1 página de resultados
2. Role até o final da lista
3. Observe se carrega mais resultados (infinite scroll)

**Resultado Esperado:**
- ✅ Próxima página carrega automaticamente
- ✅ Filtro de data permanece aplicado nos resultados da página 2
- ✅ Não há duplicatas entre páginas

---

##### TC-007: Filtro + Outros Filtros Combinados
**Objetivo:** Validar compatibilidade com outros filtros do sistema

**Passos:**
1. Aplique filtro de data: 08/10/2025
2. Aplique outro filtro disponível (ex: status, responsável, etc.)
3. Observe os resultados

**Resultado Esperado:**
- ✅ Ambos os filtros são aplicados corretamente (AND logic)
- ✅ Resultados correspondem a AMBOS os critérios
- ✅ Ao remover um filtro, o outro permanece ativo

---

##### TC-008: Performance com Grande Volume
**Objetivo:** Validar performance em cenário de muitos dados

**Passos:**
1. Selecione um intervalo de 30 dias ou mais
2. Observe o tempo de resposta
3. Monitore console para erros

**Resultado Esperado:**
- ✅ Resposta em menos de 3 segundos
- ✅ Não há travamento da interface
- ✅ Spinner/loading é exibido durante carregamento

---

##### TC-009: Validação de Estado Inicial
**Objetivo:** Garantir que o estado inicial está correto

**Passos:**
1. Acesse a página de Reuniões de Closers pela primeira vez
2. Observe o estado do filtro de data

**Resultado Esperado:**
- ✅ Filtro de data inicia vazio/limpo (sem data pré-selecionada)
- ✅ Todas as reuniões são exibidas
- ✅ Não há erro de `undefined` no console

---

##### TC-010: Compatibilidade com Navegadores
**Objetivo:** Validar funcionamento em diferentes navegadores

**Passos:**
1. Teste os cenários TC-001 e TC-002 em:
   - Chrome
   - Firefox
   - Safari (se disponível)
   - Edge

**Resultado Esperado:**
- ✅ Comportamento idêntico em todos os navegadores
- ✅ Date picker funciona corretamente
- ✅ Formato de data é consistente

---

##### TC-011: Responsividade Mobile
**Objetivo:** Validar experiência em dispositivos móveis

**Passos:**
1. Abra DevTools > Device Toolbar
2. Selecione iPhone ou Android
3. Teste filtro de data

**Resultado Esperado:**
- ✅ Date picker é utilizável no mobile
- ✅ Layout não quebra
- ✅ Funcionalidade completa mantida

---

##### TC-012: Validação de Borda (Edge Cases)

**Cenário A: Data Futura**
- Selecione uma data futura (ex: 31/12/2025)
- ✅ Deve funcionar normalmente (ou exibir "sem resultados" se não houver reuniões)

**Cenário B: Data Muito Antiga**
- Selecione uma data de 2020
- ✅ Deve funcionar ou exibir mensagem apropriada

**Cenário C: Ano Bissexto**
- Teste com 29/02 em ano bissexto
- ✅ Data deve ser aceita

---

##### TC-013: Mudança de Filtro Rápida
**Objetivo:** Validar comportamento ao mudar filtro rapidamente

**Passos:**
1. Selecione data: 08/10
2. Imediatamente (antes de carregar) mude para: 07/10
3. Imediatamente mude para: 06/10

**Resultado Esperado:**
- ✅ Somente a última seleção (06/10) é aplicada
- ✅ Não há requisições duplicadas ou conflitantes
- ✅ Resultado final corresponde a 06/10

---

##### TC-014: Persistência de Filtro
**Objetivo:** Validar se filtro persiste ao navegar

**Passos:**
1. Aplique filtro de data: 08/10
2. Navegue para outra página do sistema
3. Volte para Reuniões de Closers

**Resultado Esperado:**
- ⚠️ Verificar requisito: Filtro deve ou não persistir?
- Se SIM: ✅ Filtro permanece com 08/10
- Se NÃO: ✅ Filtro volta ao estado inicial

---

##### TC-015: Mensagens de Erro/Vazio
**Objetivo:** Validar mensagens quando não há resultados

**Passos:**
1. Filtre por uma data que sabidamente não tem reuniões

**Resultado Esperado:**
- ✅ Exibe mensagem "Nenhuma reunião encontrada" ou similar
- ✅ Não exibe lista vazia sem explicação
- ✅ Sugere limpar filtro ou tentar outra data

---

### 🐛 Bugs Conhecidos para Validar

**BUG-001: Inconsistência undefined vs null**
- **Descrição:** Durante desenvolvimento, houve mudança entre `undefined` e `null`
- **Como Testar:** Limpe o filtro e observe console para erros relacionados a `null` ou `undefined`
- **Esperado:** Nenhum erro, comportamento consistente

---

## 🔴 PRIORIDADE ALTA

### 5. Resiliência do Banco de Dados

**Branch:** `fix/dashboard-feedback`
**Módulo:** Infraestrutura - ArangoDB
**Impacto:** CRÍTICO - Afeta toda a aplicação
**Commits:** 1 commit (mudanças significativas)

#### 📍 Onde Testar
- **Backend:** Toda a aplicação (infraestrutura)
- **Foco:** Dashboards, relatórios, queries pesadas
- **Ambiente:** Idealmente em staging/produção com carga real

#### ✅ Casos de Teste

##### TC-016: Recuperação Automática de Erros de Lock
**Objetivo:** Validar retry em situações de lock do banco

**Passos:**
1. Simule carga alta no banco (múltiplas queries simultâneas)
2. Execute uma operação que cause lock (ex: atualização em massa)
3. Observe logs do backend

**Resultado Esperado:**
- ✅ Sistema retenta automaticamente até 3 vezes
- ✅ Logs mostram: "Retrying query (attempt X/3)"
- ✅ Operação completa com sucesso após retry
- ✅ Usuário não percebe o erro (transparente)

**Como Simular:**
```bash
# No backend, verifique logs durante operações pesadas
tail -f logs/app.log | grep -i "retry"
```

---

##### TC-017: Timeout Aumentado
**Objetivo:** Validar que queries lentas não falham prematuramente

**Passos:**
1. Execute uma query conhecida por ser lenta (ex: relatório complexo)
2. Aguarde o resultado (máximo 2 minutos)
3. Observe se completa ou dá timeout

**Resultado Esperado:**
- ✅ Queries que levam até 2 minutos são bem-sucedidas
- ✅ Não há erro de timeout antes de 2 minutos
- ✅ Após 2 minutos, erro apropriado é exibido

**Nota:** Timeout foi aumentado de 60s para 120s

---

##### TC-018: Pool de Conexões
**Objetivo:** Validar que o pool de conexões funciona adequadamente

**Passos:**
1. Simule 60+ requisições simultâneas ao backend
2. Observe comportamento e logs

**Resultado Esperado:**
- ✅ Sistema mantém máximo de 50 conexões simultâneas (maxSockets)
- ✅ Requisições aguardam na fila se pool estiver cheio
- ✅ 10 conexões permanecem ativas para reutilização (maxFreeSockets)
- ✅ Não há erro de "too many connections"

---

##### TC-019: Socket Hang Up Recovery
**Objetivo:** Validar recuperação de erros de socket

**Passos:**
1. Em ambiente de dev, desconecte e reconecte o banco rapidamente
2. Execute queries durante/após reconexão
3. Observe comportamento

**Resultado Esperado:**
- ✅ Sistema retenta até 2 vezes em caso de "socket hang up"
- ✅ Delay entre retries: 2s, 4s
- ✅ Logs mostram: "Socket hang up detected, retrying..."
- ✅ Operação completa após reconexão

---

##### TC-020: Monitoramento de Logs
**Objetivo:** Validar que logs estão adequados para debugging

**Passos:**
1. Durante uso normal do sistema, observe logs do backend
2. Force um erro de conexão (desligue ArangoDB temporariamente)
3. Observe logs

**Resultado Esperado:**
- ✅ Logs de retry são claros e informativos
- ✅ Incluem número da tentativa (attempt X/Y)
- ✅ Erros finais (após todas as tentativas) são logados com stack trace
- ✅ Não há poluição excessiva de logs

---

## 🟡 PRIORIDADE MÉDIA

### 2. Arquivamento de Cenários de Roleplay

**Branch:** `fix/new-roleplay`
**Módulo:** Roleplay > Cenários
**Impacto:** Médio - Melhoria de manutenibilidade e UX
**Commits:** 5 commits

#### 📍 Onde Testar
- Navegue para: **Roleplay > Cenários** ou **Cenários de Treinamento**
- URL esperada: `/roleplay/scenarios` ou similar
- Permissões necessárias: Criar/editar/deletar cenários

#### ✅ Casos de Teste

##### TC-021: Arquivar Cenário (Deletar)
**Objetivo:** Validar funcionalidade de arquivamento de cenário

**Passos:**
1. Acesse lista de cenários
2. Selecione um cenário existente
3. Clique no botão de deletar/arquivar
4. Confirme a ação

**Resultado Esperado:**
- ✅ Toast de sucesso: "Cenário excluído com sucesso!"
- ✅ Cenário desaparece da lista principal
- ✅ Cenário é marcado como `archived: true` (não deletado do banco)
- ✅ Lista é atualizada automaticamente

---

##### TC-022: Visualizar Cenários Arquivados
**Objetivo:** Validar que cenários arquivados podem ser visualizados

**Passos:**
1. Arquive um cenário (TC-021)
2. Procure por filtro ou toggle "Mostrar arquivados"
3. Ative o filtro

**Resultado Esperado:**
- ✅ Cenários arquivados aparecem (marcados visualmente)
- ✅ É possível restaurar cenário arquivado
- ⚠️ Verificar se essa funcionalidade existe

---

##### TC-023: Validação de Campos ao Arquivar
**Objetivo:** Garantir que apenas campos corretos são enviados

**Passos:**
1. Abra DevTools > Network
2. Arquive um cenário
3. Observe payload da requisição de atualização

**Resultado Esperado:**
- ✅ Somente estes campos são enviados: `type`, `role`, `title`, `description`, `industry`, `goals`, `owner`, `instructions`, `archived`
- ✅ Campo `archived` está `true`
- ✅ Não há campos extras ou sensíveis no payload

---

##### TC-024: Estilo do Botão Criar Cenário
**Objetivo:** Validar correção de layout do botão

**Passos:**
1. Acesse lista de cenários
2. Observe posicionamento do botão "Criar Cenário"
3. Redimensione a janela

**Resultado Esperado:**
- ✅ Botão está posicionado naturalmente (não em `position: absolute`)
- ✅ Layout é responsivo
- ✅ Não há sobreposição com outros elementos

---

##### TC-025: Campo Target em User
**Objetivo:** Validar adição de campo `target` no schema de usuário

**Passos:**
1. Acesse área de edição de usuário/perfil
2. Procure por campo de "Meta" ou "Target"

**Resultado Esperado:**
- ✅ Campo está disponível no formulário
- ✅ É possível salvar metas para o usuário
- ⚠️ Verificar se UI já foi implementada

---

##### TC-026: Hook useArchiveScenario
**Objetivo:** Validar que hook de arquivar funciona corretamente

**Passos:**
1. Arquive 3 cenários diferentes rapidamente
2. Observe comportamento

**Resultado Esperado:**
- ✅ Todos os 3 são arquivados sem erro
- ✅ Toast aparece para cada um
- ✅ Lista é invalidada e recarregada
- ✅ Não há duplicatas ou inconsistências

---

##### TC-027: Mensagem de Sucesso Diferenciada
**Objetivo:** Validar mensagens diferentes para arquivar vs atualizar

**Passos:**
1. Arquive um cenário → Observe toast
2. Edite um cenário (atualização normal) → Observe toast

**Resultado Esperado:**
- ✅ Arquivar: "Cenário excluído com sucesso!"
- ✅ Atualizar: "Cenário atualizado com sucesso!"
- ✅ Mensagens são distintas e claras

---

##### TC-028: Filtro de Cenários com Arquivados
**Objetivo:** Validar que filtro não quebra com cenários arquivados

**Passos:**
1. Arquive alguns cenários
2. Use filtros (busca, tipo, indústria, etc.)

**Resultado Esperado:**
- ✅ Cenários arquivados NÃO aparecem nos resultados filtrados
- ✅ Filtro funciona normalmente nos cenários ativos
- ✅ Contador de resultados está correto

---

## 🟡 PRIORIDADE MÉDIA

### 3. Melhorias no Chat/Maia

**Branch:** `feat/maia`
**Módulo:** Chat > Maia (AI Assistant)
**Impacto:** Médio - Melhorias de UX
**Commits:** 3 commits

#### 📍 Onde Testar
- Navegue para: **Chat > Maia** ou módulo de chat com AI
- URL esperada: `/chat`, `/maia`, ou similar
- Permissões necessárias: Acesso ao chat

#### ✅ Casos de Teste

##### TC-029: Upload de Arquivo até 1MB
**Objetivo:** Validar aumento de limite de upload

**Passos:**
1. Acesse o chat
2. Clique no botão de anexar arquivo
3. Selecione um arquivo de **900KB** (abaixo do limite)
4. Aguarde upload

**Resultado Esperado:**
- ✅ Arquivo é enviado com sucesso
- ✅ Progress bar funciona corretamente
- ✅ Arquivo aparece na conversa

**Dados de Teste:**
- Arquivo: Imagem ou PDF de ~900KB

---

##### TC-030: Validação de Limite Máximo 1MB
**Objetivo:** Validar que limite de 1MB é respeitado

**Passos:**
1. Tente fazer upload de arquivo de **1.5MB** (acima do limite)

**Resultado Esperado:**
- ✅ Upload é bloqueado
- ✅ Mensagem de erro: "Arquivo muito grande. Limite: 1MB"
- ✅ Não há tentativa de envio ao servidor

---

##### TC-031: Upload Exatamente no Limite
**Objetivo:** Validar arquivo exatamente de 1MB

**Passos:**
1. Crie/obtenha arquivo de exatamente **1024KB (1MB)**
2. Faça upload

**Resultado Esperado:**
- ✅ Arquivo é aceito e enviado com sucesso
- ✅ Sem erro de limite excedido

---

##### TC-032: Botão de Deletar Anexo - Visibilidade
**Objetivo:** Validar comportamento hover do botão de deletar

**Passos:**
1. Anexe um arquivo ao chat (antes de enviar)
2. Observe o botão de deletar
3. Passe o mouse sobre o anexo

**Resultado Esperado:**
- ✅ Botão de deletar está **oculto** por padrão
- ✅ Botão aparece ao passar mouse sobre o anexo
- ✅ Botão tem tamanho pequeno (4x4 px)
- ✅ Botão está posicionado no canto superior direito

---

##### TC-033: Deletar Anexo Antes de Enviar
**Objetivo:** Validar remoção de anexo

**Passos:**
1. Anexe um arquivo
2. Passe o mouse e clique no botão de deletar
3. Observe o estado

**Resultado Esperado:**
- ✅ Anexo é removido da lista
- ✅ Não há erro de console
- ✅ É possível anexar outro arquivo

---

##### TC-034: Largura Customizada do Dialog de Histórico
**Objetivo:** Validar dialog de histórico com largura de 50vw

**Passos:**
1. Abra o histórico do chat (atalho ou botão)
2. Observe a largura do dialog

**Resultado Esperado:**
- ✅ Dialog ocupa **50% da largura da viewport** (50vw)
- ✅ Dialog é centralizado
- ✅ Conteúdo é visível e legível
- ✅ Responsivo em telas menores

---

## 🟢 PRIORIDADE BAIXA

### 4. Navegação de Cursos

**Branch:** `feat/redirect-back-create-course`
**Módulo:** Learning > Cursos
**Impacto:** Baixo - Correção de fluxo
**Commits:** 3 commits

#### 📍 Onde Testar
- Navegue para: **Learning > Cursos > Adicionar Curso**
- URL esperada: `/learning/courses/add` ou similar
- Permissões necessárias: Criar cursos

#### ✅ Casos de Teste

##### TC-035: Botão Voltar na Página de Adicionar Curso
**Objetivo:** Validar navegação ao clicar em "Voltar"

**Passos:**
1. Navegue para adicionar curso
2. Clique no botão "Voltar" (sem preencher formulário)

**Resultado Esperado:**
- ✅ Navega para lista de cursos
- ✅ NÃO usa `history.back()` do navegador
- ✅ URL é `/learning/courses` ou equivalente
- ✅ Navegação é instantânea

---

##### TC-036: Navegação Após Criar Curso com Sucesso
**Objetivo:** Validar redirecionamento após criar curso

**Passos:**
1. Preencha formulário de criar curso
2. Clique em "Salvar" ou "Criar"
3. Aguarde confirmação

**Resultado Esperado:**
- ✅ Toast de sucesso: "Curso criado com sucesso!"
- ✅ Redireciona automaticamente para lista de cursos
- ✅ Curso recém-criado aparece na lista
- ✅ Navegação é programática (não `history.back()`)

---

##### TC-037: Navegação com Histórico Complexo
**Objetivo:** Validar que navegação não depende do histórico do navegador

**Passos:**
1. Navegue: Home → Cursos → Usuários → Cursos → Adicionar Curso
2. Clique em "Voltar"

**Resultado Esperado:**
- ✅ Vai para `/learning/courses` (lista de cursos)
- ✅ NÃO vai para "Usuários" (comportamento de `history.back()`)
- ✅ Navegação previsível independente do histórico

---

##### TC-038: Botão Voltar do Navegador
**Objetivo:** Validar comportamento do botão nativo do navegador

**Passos:**
1. Navegue para adicionar curso
2. Use botão "Voltar" do navegador

**Resultado Esperado:**
- ✅ Funciona normalmente (usa histórico do navegador)
- ✅ Não há conflito com navegação programática
- ⚠️ Comportamento pode ser diferente do botão da aplicação

---

## 📊 Checklist Geral de Testes

### Antes de Começar
- [ ] Ambiente de testes está atualizado com as últimas mudanças
- [ ] Dados de teste estão disponíveis
- [ ] Credenciais de acesso estão funcionando
- [ ] DevTools do navegador estão abertos para monitorar erros

### Durante os Testes
- [ ] Documentar bugs encontrados com print screens
- [ ] Anotar erros de console (se houver)
- [ ] Testar em diferentes navegadores (Chrome, Firefox, Safari)
- [ ] Testar em mobile/responsivo quando aplicável
- [ ] Verificar performance (tempos de resposta)

### Após os Testes
- [ ] Relatório de bugs criado com prioridades
- [ ] Casos de sucesso documentados
- [ ] Sugestões de melhorias anotadas
- [ ] Comunicação com desenvolvedor sobre bloqueios

---

## 🐛 Relatório de Bugs (Template)

Use este template para reportar bugs encontrados:

```markdown
**ID:** BUG-XXX
**Título:** [Título descritivo do bug]
**Módulo:** [Ex: CRM > Inbound > Reuniões]
**Prioridade:** 🔴 Alta | 🟡 Média | 🟢 Baixa
**Caso de Teste:** TC-XXX

**Descrição:**
[Descreva o bug em detalhes]

**Passos para Reproduzir:**
1. [Passo 1]
2. [Passo 2]
3. [Passo 3]

**Resultado Esperado:**
[O que deveria acontecer]

**Resultado Obtido:**
[O que realmente aconteceu]

**Screenshots/Logs:**
[Anexar prints ou logs]

**Ambiente:**
- Browser: [Chrome 118, Firefox 119, etc.]
- OS: [macOS, Windows, Linux]
- Ambiente: [Dev, Staging, Production]

**Observações:**
[Qualquer informação adicional relevante]
```

---

## 📈 Critérios de Aceitação

### Para Aprovar Feature
Uma feature pode ser aprovada se:

- ✅ **100% dos casos de teste CRÍTICOS** passam
- ✅ **90%+ dos casos de teste de ALTA prioridade** passam
- ✅ **80%+ dos casos de teste de MÉDIA prioridade** passam
- ✅ Não há bugs bloqueadores (🔴 Severity 1)
- ✅ Performance está dentro do aceitável
- ✅ Não há erros de console críticos

### Para Bloquear Feature
Uma feature deve ser bloqueada se:

- ❌ Qualquer caso de teste CRÍTICO falha
- ❌ Bugs de Severity 1 (bloqueadores) encontrados
- ❌ Perda de dados ou corrupção de estado
- ❌ Erros de segurança identificados
- ❌ Performance inaceitável (> 5s para ações simples)

---

## 🔍 Ferramentas Úteis

### DevTools - Console
- Monitore erros JavaScript
- Observe warnings relacionados a tipos (`null`, `undefined`)

### DevTools - Network
- Valide payloads GraphQL
- Verifique formato de datas enviadas
- Monitore tempo de resposta

### DevTools - Application
- Verifique localStorage/sessionStorage
- Valide persistência de filtros

### Backend Logs
```bash
# Monitorar logs de retry do banco
tail -f logs/app.log | grep -i "retry\|socket\|lock"

# Monitorar erros gerais
tail -f logs/app.log | grep -i "error"
```

---

## 📝 Notas Importantes

### Timezone
- Sistema usa **UTC-3** (Horário de Brasília)
- Atenção especial aos testes de filtro de data
- Reuniões devem aparecer no dia correto considerando timezone

### Tipos de Dados
- Sistema usa **`undefined`** por padrão, não `null`
- Alguns casos de `null` podem ter sido introduzidos (verificar)

### GraphQL
- Maioria das operações usa GraphQL
- Validar queries no Network tab do DevTools

### Resiliência
- Sistema agora retenta operações automaticamente
- Alguns erros podem ser "auto-resolvidos" pelo retry
- Observar logs para confirmar retries

---

## ✅ Aprovação de QA

**Testador:** ________________
**Data:** ____/____/____
**Resultado:** ⬜ Aprovado | ⬜ Reprovado | ⬜ Aprovado com ressalvas

**Casos de Teste Executados:** ____/38
**Taxa de Sucesso:** ____%

**Bugs Encontrados:**
- Severity 1 (Bloqueador): ____
- Severity 2 (Alta): ____
- Severity 3 (Média): ____
- Severity 4 (Baixa): ____

**Observações:**
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________

---

**Documento gerado em:** 09/10/2025
**Baseado em:** Relatório de Commits de João Pacheco
**Ferramenta:** Claude Code - QA Test Plan Generator
