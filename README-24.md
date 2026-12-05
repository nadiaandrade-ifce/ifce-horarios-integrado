# Sistema de Horários — IFCE Campus Canindé

Ferramenta de montagem, publicação e exportação de horários docentes. Integra-se ao sistema PIT/RIT existente via exportação de CSV e JSON.

---

## Arquivos

| Arquivo | Acesso | Descrição |
|---|---|---|
| `painel-horarios.html` | Restrito — coordenação e comissão | Montagem de grade, mapa de salas, importação de lotação e exportações |
| `Resolucao_039_2016_RAD_IFCE.pdf` | Mesma pasta do painel | Resolução nº 39/2016 (RAD), aberta pelos links das regras ⚖️ |

---

## Perfis de acesso

| Perfil | Emails | O que pode fazer |
|---|---|---|
| **Admin** | `nadia.andrade@ifce.edu.br` · `dg.caninde@ifce.edu.br` · `diren.caninde@ifce.edu.br` | Todas as abas, incluindo **Importar lotação** |
| **Comissão** | `cdh@caninde.ifce.edu.br` | Por turma · Por professor · Mapa de salas |

O login é feito por **magic link** — o usuário digita o email e recebe um link de acesso na caixa de entrada. Não há senha.

---

## Abas do painel

### 📋 Por turma
Montagem visual da grade de horários. Selecione o curso e a turma, clique nos slots `+` para alocar disciplinas. O sistema detecta conflitos de professor automaticamente. É possível editar código, nome e professor de cada aula diretamente no modal.

**🚫 Bloquear horário** — reserva um horário em várias turmas de uma vez, sem disciplina (ex.: atividades extracurriculares da quarta, A e B Tarde, nas turmas do Ensino Médio). Nenhuma disciplina pode ser colocada ali. O bloqueio aparece na grade, no quadro geral e no PDF por turma; **não** entra no CSV do PIT/RIT, no PDF de professores nem no mapa de salas. Para desfazer, use "Remover de todas" na mesma janela, ou clique no horário bloqueado e em Remover.

**👥 Turma conjunta** — ao alocar uma disciplina, marque as outras turmas que assistem à mesma aula, com o mesmo professor, no mesmo horário (ex.: optativa de História do Ceará para turmas de Eletrônica e Eventos). Não conta como conflito de professor; no CSV sai numa célula só (`Disciplina - CÓDIGO ELE A2 / EVT A2`). Se o outro curso tiver a mesma disciplina na planilha, o painel usa o card dele, baixando a carga dos dois. A caixa "🔎 Mostrar também disciplinas de outras turmas e cursos" permite escolher uma disciplina que está em outra turma (ex.: turma EXTRA).

**➕ Incluir disciplina** — para disciplina que não entrou na planilha de lotação (ex.: Programação Orientada a Objetos, 10.302.19, Prof. Lucas Oliveira). Escolha curso, turma (ou "Outra turma / semestre…"), código, nome, professor e CH semanal. A disciplina passa a aparecer na lista da turma como qualquer outra (com o selo "➕ incluída no painel"), entra nos PDFs e no CSV do PIT/RIT e viaja no JSON. Também dá para abrir pelo link "A disciplina não está na lista?" dentro da janela de alocação. Na mesma janela é possível editar ou remover as disciplinas incluídas. Se uma planilha reimportada depois trouxer a mesma disciplina (mesmo curso, semestre e código), as aulas passam sozinhas para o card da planilha.

**✂️ Disciplina dividida entre professores** — quando o professor da disciplina tem mais de um nome (ex.: `George/Ronaldo`, `Fulano e Beltrano`), o painel entende que são professores **já cadastrados** que dividem a disciplina, não um professor novo. Ao alocar, aparece a caixa "quem dá cada horário?", já sugerindo a divisão da carga (2h → 1h para cada; 4h em dois dias → um dia para cada). Cada horário entra no horário do professor escolhido. "Todos juntos no mesmo horário" é para quando os dois estão na sala ao mesmo tempo. Se um nome curto for ambíguo (ex.: dois professores George), o painel sugere o que leciona no curso e deixa trocar. Para escrever uma disciplina dividida à mão, separe os nomes por `/`.

Na carga horária (aba Por professor e PDF de professores), cada aula de disciplina dividida que ainda aparece para os dois conta **pela metade** para cada um (Projeto Integrador I, 4h → 2h para George e 2h para Ronaldo). No CSV do PIT/RIT, porém, cada horário vale 1h para quem estiver na linha — por isso, ao exportar o CSV com divisões pendentes, o painel avisa e oferece definir antes quem dá cada horário.

O botão **✂️ Disciplinas divididas** lista as aulas já gravadas com mais de um professor no mesmo nome (como o `George/Ronaldo` de Projeto Integrador I, RED S4) e distribui de uma vez.

**🖱️ Arrastar e soltar** (versão de 27/10/2026, só com mouse — no celular/tablet continua o clique):
- **Mover:** arraste uma aula para um horário vazio da mesma turma. Professor, código e nome editados vão junto; a sala vai junto se estiver livre no novo horário (se não, a aula fica sem sala e aparece um aviso).
- **Alocar pendente:** arraste um cartão da lista "📌 Pendentes" para um horário livre. Se cabem mais horários seguidos (mesmo dia e turno, até a carga que falta), o painel pergunta (versão de 29/10/2026): **só este horário** ou **N horários seguidos** (ex.: as 4 aulas de uma vez). O preenchimento para no primeiro horário ocupado ou em que o professor já esteja em outra turma; o que não couber continua em Pendentes. Um Ctrl+Z desfaz o bloco inteiro. Funciona nas abas Por turma e Por professor (nesta, também para disciplina dividida: a hora vai para o professor selecionado, até a parte dele).
- **Soltar em cima de outra aula** (versão de 28/10/2026): abre uma janela com duas opções — **🔁 Trocar de lugar** (as duas trocam de horário) ou **⬇️ Substituir** (a sua aula fica no horário e a que estava ali sai e volta para "📌 Pendentes", esperando ser realocada). Se a troca não for possível por conflito, o botão Trocar aparece desativado com o motivo, e Substituir continua disponível. Também vale para um cartão pendente solto num horário ocupado (aba Por turma). Se a aula que sai tinha professor alterado, a janela avisa: ao voltar para Pendentes, ela volta a ser do professor da planilha. A sala da aula que sai fica guardada: quando ela for realocada na mesma turma, a sala volta junto (se estiver livre). Não é possível deixar duas disciplinas no mesmo horário da mesma turma — para isso existem Turma conjunta e Disciplina dividida.
- **Tirar da grade arrastando** (versão de 29/10/2026): solte uma aula na área "📌 Pendentes" (ela fica destacada em vermelho durante o arraste). Se a disciplina tem mais de uma aula na turma, o painel pergunta: **só este horário** ou **todas as aulas** dela na turma. A sala fica guardada e volta quando a disciplina for realocada.
- **Remover pela janela** (31/10/2026): o botão Remover da janela de alocação faz a mesma pergunta — **só este horário** ou **todas as aulas** da disciplina na turma — quando a disciplina tem mais de uma aula. Com uma aula só, remove direto como antes; turma conjunta e bloqueio continuam com a pergunta própria deles.
- **Aba Por professor** (29/10/2026): as aulas também podem ser arrastadas aqui — para outro horário (a aula continua na mesma turma; se a turma já tiver aula ali, aparece Trocar/Substituir) ou para a área Pendentes.
- **Rolagem durante o arraste** (29/10/2026): segurando o card, encoste o mouse perto da borda de cima ou de baixo da janela e a página rola sozinha.
- Ao começar a arrastar, os horários ficam **verdes** (pode soltar), **amarelos** (já têm aula — trocar ou substituir) ou **vermelhos** (conflito — ao soltar, a mensagem diz onde está o choque). As verificações são as mesmas do clique.
- **↶ Desfazer / ↷ Refazer** (29/10/2026): botões no canto inferior esquerdo e atalhos **Ctrl+Z** / **Ctrl+Y** (ou Ctrl+Shift+Z). Desfazem em sequência as últimas ações (até 80) — arrastar, alocar ou remover pela janela, bloquear, limpar grade, salas. O histórico vale só enquanto a página está aberta e recomeça ao importar JSON, ao carregar a planilha e ao incluir/editar/remover uma disciplina no painel. Dentro de um campo de texto, o Ctrl+Z continua sendo o do texto.
- Continuam só pelo clique: horário bloqueado, turma conjunta (precisa mudar em todas as turmas juntas) e disciplina dividida ainda sem professor por horário. Não há arrastar no quadro geral nem entre turmas diferentes.

**📌 Pendentes da turma** (versão de 27/10/2026) — abaixo da grade de cada turma aparece a lista das disciplinas da turma que ainda têm carga horária a alocar ("faltam 2h de 4h"). Os cartões podem ser arrastados para a grade (ver acima); conforme as aulas são alocadas, a disciplina sai da lista. Disciplina de outro turno do mesmo semestre mostra o turno no cartão.

**📊 Quadro geral → ⇔ Horizontal** (versão de 17/11/2026) — terceiro formato do quadro geral (marque "Ver tudo" e "Quadro geral"), ao lado de ▤ Compacto e ▦ Detalhado, que continuam iguais. Turmas nas **linhas**, dias × horários nas **colunas**, e dá para **organizar a grade direto nesta tela**.
- **═ Linha única** (padrão, como no sistema antigo): uma linha por turma com a semana inteira, com Manhã, Tarde e Noite lado a lado em cada dia (60 colunas). Os horários fora do turno da turma aparecem hachurados, mas continuam aceitando aula. Os botões ☀️ Manhã / 🌤 Tarde / 🌙 Noite escondem ou mostram turnos, para ganhar espaço (ex.: só Manhã e Tarde → 40 colunas, letra maior).
- **☰ Faixas por turno:** uma faixa por turno (20 colunas, letra maior). A turma aparece na faixa do seu turno (integral em Manhã e Tarde) e, em outra faixa, só se tiver aula lá.
- **Mostrar:** Disciplina (sigla: Programação Orientada a Objetos → POO; nas colunas estreitas, no máximo 4 letras, ex.: Biologia I → Bio1), Professor ou Sala. **Cor:** por curso ou por disciplina (cada disciplina com uma cor, para ver os blocos de aulas seguidas). Passando o mouse aparece o detalhe completo.
- **Arrastar** (com mouse): mova uma aula para outro horário da **mesma linha (turma)**, solte em cima de outra aula para **🔁 Trocar** ou **⬇️ Substituir**, ou solte na área de Pendentes, embaixo, para **tirar da grade**. As regras, as cores verde/amarelo/vermelho, a sala que acompanha a aula e o Ctrl+Z são os mesmos da aba Por turma. Arrastar entre turmas diferentes não é possível, como no resto do painel.
- **📌 Pendentes:** clique no nome da turma (1ª coluna) e as disciplinas que faltam aparecem embaixo, prontas para arrastar para a linha dela (com a opção "N horários seguidos"). O número laranja ao lado do nome da turma é o total de horas que faltam.
- O clique numa célula abre a janela de alocação de sempre. Conflito de professor em vermelho, horário bloqueado em cinza. Com ⛶ Tela cheia, a altura das linhas se ajusta para caber todas as turmas numa tela.
- Continuam só pelo clique: horário bloqueado, turma conjunta e disciplina dividida sem professor por horário. As escolhas (arranjo, turnos, mostrar, cor, turma selecionada) ficam lembradas neste navegador.

> ⚠️ Bloqueios e turmas conjuntas viajam no JSON a partir da versão de 16/10/2026. Disciplinas incluídas no painel viajam a partir da versão de 20/10/2026 (campo `disciplinasExtras`) — um painel mais antigo mostra as aulas delas como "aulas órfãs". Um painel mais antigo mostra os bloqueios como "aulas órfãs" — toda a comissão deve usar o HTML novo.

### 👤 Por professor
Visão consolidada automática — gerada a partir da grade montada em "Por turma". Não requer preenchimento manual. Grafias diferentes da mesma pessoa (ex.: Elizangela/Elizângela) aparecem como um professor só, e as aulas de disciplina dividida aparecem no horário de cada professor (não numa entrada à parte). A CH prevista conta a parte de cada um. Ao alocar uma disciplina dividida por esta aba, o painel preenche só a parte do professor selecionado.

**📌 Disciplinas pendentes do professor** (versão de 27/10/2026) — abaixo da grade do professor aparece a lista das disciplinas dele na planilha de lotação que ainda têm carga a alocar, com curso, turma e horas que faltam. Ajuda a ver o que falta em trocas entre professores, e os cartões podem ser arrastados para a grade do professor. Disciplina dividida mostra só a parte dele. Quando parte dos horários de uma disciplina foi alocada com outro professor (troca feita editando o nome na aula), o cartão avisa "↔️ 1h já alocada com Fulano". A lista segue a planilha: uma disciplina que o professor assumiu por troca não aparece na lista dele, e sim na do professor original.

**👥 Comparar professores** (versão de 30/10/2026) — marque a caixa "Comparar professores" ao lado da lista de professores. Aparece uma lista com caixas de seleção (com busca): as grades dos professores marcados ficam uma abaixo da outra, na ordem em que foram marcados, cada uma com CH, pendentes, clique no "+" / na aula e arrastar — igual à visão de um professor. Uma aula só pode ser arrastada dentro da grade do próprio professor; para passá-la a outro, clique nela e edite o professor. O botão **📄 PDF da seleção** gera o PDF de professores só com os selecionados (o botão "PDF professor" continua gerando todos). Desmarcando "Comparar professores", a aba volta à visão de um professor por vez. A seleção fica lembrada neste navegador.

**🌙 Recolher turnos sem uso** (versão de 01/11/2026) — caixa na barra da aba, igual à da aba Por turma. Recolhe o turno em que o professor **não tem aula alocada nem disciplina pendente** que possa cair nele (pelo turno da turma). Ex.: professor só do ensino médio integral → Noite recolhida; professor só da Pedagogia noturna → Manhã e Tarde recolhidas. Um turno com aula nunca é recolhido sozinho. Clique na faixa do turno para abrir ou fechar; a escolha fica lembrada neste navegador, por professor. Vale também em "Comparar professores". A caixa desta aba é independente: marcar ou desmarcar aqui não mexe nas escolhas da aba Por turma.

**🚫 Bloquear horário de professor** (versão de 03/11/2026) — botão na barra da aba Por professor. Deixa o professor indisponível nos horários escolhidos, **em todas as turmas**. Na janela: um ou mais dias, os horários e um ou mais professores (com busca; o professor que está na tela já vem marcado, e em "Comparar professores" vêm os selecionados).
- O horário bloqueado conta como **conflito** para aquele professor em todo o painel: na janela de alocação (aba Por turma ou Por professor) o botão de confirmar fica desativado com o aviso "🚫 horário bloqueado", e ao arrastar o horário fica vermelho e não aceita a aula. Outros professores continuam livres naquele horário.
- Vale também para disciplina dividida: se George está bloqueado, "George/Ronaldo" todos juntos não pode ir para aquele horário.
- Não dá para bloquear um horário em que o professor já tem aula: o painel avisa quais ficaram de fora (mova ou remova a aula antes).
- Aparece na grade do professor como cartão cinza "🚫 BLOQUEADO — Horário bloqueado" e no **PDF de professores** como "🚫 Horário bloqueado" (nos dois formatos). **Não** entra no CSV do PIT/RIT, no PDF por turma, no mapa de salas nem na CH do professor.
- Para desfazer: clique no cartão bloqueado (desbloqueia aquele horário), ou use "🗑 Remover" na lista "Bloqueios de professor já criados" da mesma janela (remove todos os horários bloqueados daquele professor). Ctrl+Z também desfaz.
- O turno que tem bloqueio não é recolhido automaticamente.

**🔁 Substituir professor** (versão de 17/11/2026) — botão na barra da aba Por professor. Troca o nome do professor em **todas as aulas dele já alocadas**, em todos os cursos e turmas, de uma vez (ex.: professora substituta cujo contrato terminou → "PSS Laídia" até a contratação; depois, "PSS Laídia" → nome do novo professor).
- A janela mostra as aulas que vão mudar, agrupadas por turma e disciplina. Disciplina dividida ("George/Laídia") troca só a parte do professor substituído.
- Aula em que o novo nome já tem outra aula ou bloqueio no mesmo horário **fica de fora** (continua com o professor atual) e é listada.
- Opção de passar também os **bloqueios de horário** do professor para o novo nome (desmarcada por padrão).
- **A planilha de lotação não muda:** as disciplinas ainda pendentes continuam no nome antigo (e na lista de pendentes dele). Ao alocá-las, troque o professor na janela da aula, ou aloque normalmente e rode a substituição de novo.
- Nomes que o painel confundiria com o atual (ex.: "Laídia" para "Laídia Evangelista") são recusados. Se houver mais de uma vaga de substituto, use nomes diferentes ("PSS Laídia", "PSS Física"): nomes iguais contam como a mesma pessoa na checagem de conflitos.
- Usa o mesmo campo das trocas feitas aula por aula (`profOverride`): viaja no JSON, aparece nos PDFs e no CSV do PIT/RIT, e um painel mais antigo abre normalmente. Ctrl+Z desfaz a substituição inteira.

> ⚠️ Bloqueios de professor viajam no JSON a partir da versão de 03/11/2026 (campo `profBloqueios`). Um painel mais antigo abre o JSON normalmente, mas **perde** os bloqueios de professor ao exportar de novo — toda a comissão deve usar o HTML novo.

### ⚖️ Regras da RAD — Resolução IFCE nº 39/2016 (versão de 02/12/2026)
O painel verifica, a cada alteração, as regras da Regulamentação das Atividades Docentes que dependem só do horário. Como a regra geral do campus é **40h DE**, a verificação usa os limites de 40h, e a janela mostra também a regra de 20h para as exceções:

| Aviso | Artigo | Página |
|---|---|---|
| Máximo de 20 horas-aula por semana (40h e 40h DE) · Máximo de 12 horas-aula por semana (20h) — o painel avisa acima de **20h** | Art. 8º · Art. 11 | 6 · 8 |
| Até 2 turnos de trabalho por dia (40h e 40h DE) e 1 turno (20h) — o painel avisa com aula em **3 turnos no mesmo dia** (manhã, tarde e noite) | Art. 24 (com o Art. 4º §1º, "turnos diários") | 19 (e 4) |

- Quando uma alteração passa de um desses limites — pela janela da aula, arrastando (inclusive na visão Horizontal), "N horários seguidos", trocar/substituir, editar o professor ou Substituir professor em lote —, abre uma janela com a regra, o texto do artigo e o link que abre a resolução na página: **↶ Desfazer a alteração** ou **Seguir mesmo assim**, com **justificativa obrigatória** (fica registrada com o email de quem justificou e a data). Uma operação em lote abre uma janela só, e o Desfazer reverte a operação inteira.
- As justificativas aparecem **embaixo da grade** da turma (aba Por turma) e do professor (aba Por professor). Situação sem justificativa aparece em laranja com o botão "justificar". Se a situação deixar de existir (a aula foi movida ou removida), o quadro some. Se piorar depois de justificada (ex.: de 21h para 22h), o painel pergunta de novo.
- **⚖️ RAD** (botão na aba Por professor; no Quadro geral aparece na barra quando há situações): lista todas as situações fora da regra e as justificativas.
- Ao **importar um JSON**, situações que já estavam no arquivo **não** abrem janela: aparecem nos quadros e na lista para justificar.
- **Docentes 20h (exceções):** o painel não guarda o regime de cada professor; para eles, a comissão confere os limites de 20h (12 horas, 1 turno) pelo texto da janela.
- **Não são verificados no painel:** os mínimos de carga horária (10h/8h — Arts. 8º e 11) e as 6h em cursos técnicos/licenciaturas (Art. 9º §1º). Esses pontos ficam para a análise da Diretoria de Ensino com os docentes, depois de receber os horários prontos.
- A resolução abre pelo arquivo `Resolucao_039_2016_RAD_IFCE.pdf`, **publicado na mesma pasta do painel** (os links abrem direto na página do artigo). Há também link para a versão atualizada no site do IFCE (nela as páginas podem ser diferentes).
- Grade, CSV do PIT/RIT e PDFs **não mudam**. As justificativas viajam no JSON a partir desta versão (campo `radJustificativas`).

> ⚠️ Um painel mais antigo abre o JSON normalmente, mas **perde** as justificativas ao exportar de novo — toda a comissão deve usar o HTML novo.

### 🚪 Mapa de salas
Vinculação de aulas às salas. Selecione a sala à esquerda, depois escolha o curso e turma nos seletores. Os slots daquela turma sem sala aparecem como botões — clique para alocar. Conforme aloca, a lista diminui. Cada slot pode estar em uma sala diferente (flexibilidade total por aula).

**A sala acompanha a aula (versão de 22/10/2026).** Remover uma aula libera a sala daquele horário. Se a mesma disciplina for recolocada na mesma turma (mudança de horário), a sala vai junto, desde que esteja livre no horário novo; se estiver ocupada, o painel avisa. Uma disciplina diferente colocada no horário nunca herda a sala de quem estava ali. "Limpar grade" limpa também as salas da turma. Ao importar um JSON, salas presas em horário vazio são liberadas automaticamente.

**🔎 Conferir salas** — lista (1) disciplinas da mesma turma com salas diferentes, ou parte com sala e parte sem, e (2) tudo o que está em cada laboratório, com ⚠️ quando a aula é de outro curso num laboratório de uso habitual de um curso. Cada linha tem "Tirar da sala".

### 📊 Importar lotação *(somente Admin)*
Importação da planilha Excel de oferta e lotação (`.xlsx`). O sistema lê todas as abas por curso, detecta semestres e turnos automaticamente e salva o catálogo no Firestore. Na próxima vez que qualquer membro fizer login, o catálogo atualizado é carregado automaticamente — sem necessidade de reimportar.

---

## 📅 Semestre em montagem (versão de 02/12/2026)

O painel monta sempre o semestre da **planilha de lotação carregada** (o catálogo mais recente no Firestore, ex.: `2027.1`). Esse semestre aparece no selo do cabeçalho, ao lado de "Painel de Horários" (antes o selo ficava "—"), e é o que vai em todas as saídas:

| Onde | Antes | Agora |
|---|---|---|
| Selo do cabeçalho | `—` | `📅 2027.1` (passando o mouse: o semestre vigente do sistema, se for outro) |
| JSON exportado | `"semestre": "2026.2"` fixo, nome `grade_IFCE_2026_2_…json` | `"semestre": "2027.1"`, campo novo `semestreCatalogo`, nome `grade_IFCE_2027_1_…json` |
| CSV do PIT/RIT | `Horarios_2026_2.csv` | `Horarios_2027_1.csv` |
| Incluir disciplina | "semestre vigente", `semestreLetivo` vazio | `2027.1` |
| PDFs | 2027.1 | 2027.1 (sem mudança) |

- O semestre vigente do sistema (`configuracoes/status`, ex.: `2026.2`, lido pelo PIT/RIT) **não muda** e não é usado nas saídas; aparece só na dica do selo.
- **Importar JSON de outro semestre:** se o JSON trouxer `semestreCatalogo` diferente do semestre em montagem, o painel pergunta antes de importar (as disciplinas do outro semestre podem virar aulas órfãs).
- JSON exportados antes desta versão não têm `semestreCatalogo` (o `semestre` deles sempre dizia `2026.2`, mesmo sendo trabalho de 2027.1) e importam normalmente, sem aviso.
- Se a planilha de lotação não carregar, o selo mostra o semestre vigente do sistema, como aviso.

> ⚠️ Um painel mais antigo abre os JSON novos normalmente (ignora `semestreCatalogo`), mas volta a gravar `2026.2` — toda a comissão deve usar o HTML novo.

---

## Fluxo de trabalho semestral

### 1. Diren importa a lotação
Abre o painel → aba **Importar lotação** → digita o semestre (ex: `2026.2`) → seleciona a planilha `.xlsx`. O catálogo é salvo no Firestore e fica disponível para toda a comissão.

### 2. Comissão monta os horários (trabalho sequencial)

```
Membro A monta seus cursos → Exportar JSON → envia para Membro B
        ↓
Membro B importa o JSON do A → monta seus cursos → Exportar JSON → envia para Membro C
        ↓
... repete para cada membro ...
        ↓
Diren recebe o JSON final → Importar JSON → confere a grade completa
```

> ⚠️ **Regra importante:** nunca dois membros trabalham ao mesmo tempo no mesmo arquivo. O fluxo é sequencial — cada membro importa o JSON mais recente antes de começar.

O JSON acumula o trabalho de todos **porque cada membro importa o JSON anterior antes de começar**.

> ⚠️ **Importar um JSON substitui tudo o que está na tela** (não mescla). Antes de substituir, o painel baixa automaticamente um backup do estado atual. Por isso, sempre importe o JSON mais recente *antes* de começar a alocar.

### 3. Mapa de salas
Após a grade de turmas estar completa, cada membro vincula suas turmas às salas antes de exportar o JSON.

### 4. Diren gera as versões finais

| Exportação | Botão | Destino |
|---|---|---|
| Grade por turma | `PDF turma` | Afixar / distribuir |
| Grade por professor | `PDF professor` | Arquivo único com índice alfabético (versão de 05/12/2026: a ordem segue na vertical — desce a 1ª coluna, depois a 2ª e a 3ª) |
| Horários para PIT/RIT | `Exportar → PIT/RIT (CSV)` | Importar no `admin-teste.html` do sistema PIT/RIT |
| Backup da grade | `Exportar JSON` | Guardar como histórico |

---

### Formato do PDF (versão de 01/11/2026)

Os botões `PDF turma`, `PDF professor`, `PDF salas` e `📄 PDF da seleção` agora perguntam o formato:

| Formato | O que sai |
|---|---|
| **📐 Ajustada na folha** | Exatamente o PDF de antes: só os turnos com aula, 1 folha por turma/professor/sala, letra reduzida se precisar caber. |
| **🔍 Completa, letra grande** | Todos os horários de Manhã, Tarde e Noite, inclusive os vazios. Até duas folhas por turma/professor/sala: Manhã + Tarde numa, Noite na outra. A folha que não tem nenhuma aula é pulada (ex.: a Noite no ensino médio integral; Manhã e Tarde em Pedagogia noturna) — dentro de cada folha, os horários vazios aparecem. Letra cerca de 40% maior; código e professor na mesma linha; dias por extenso; sem o quadro "Disciplinas" no PDF por turma (o código já aparece em cada aula). |

A escolha só muda o desenho do PDF — grade, JSON, CSV do PIT/RIT e telas do painel não mudam. Em folhas muito cheias o formato completo ainda reduz um pouco a letra, mas nunca abaixo de 70% (no ajustado o limite é 50%).

> Crédito (versão de 22/11/2026): o rodapé de todos os PDFs traz, ao centro, "Sugestões e informações sobre o sistema: nadia.andrade@ifce.edu.br", e o cabeçalho do painel mostra "Sistema desenvolvido por Nadia Ferreira · Sugestões e informações: nadia.andrade@ifce.edu.br" (ao lado do email de quem está logado; em telas estreitas ela é ocultada para não quebrar o cabeçalho). Nada mais no PDF muda: continua 1 folha por turma/professor/sala.
>
> Os PDFs, o JSON e o CSV saem com o semestre do catálogo de lotação carregado (ex.: 2027.1), mesmo que o semestre vigente do sistema ainda seja outro (ex.: 2026.2) — ver "📅 Semestre em montagem".

## Formato do CSV exportado

O arquivo `Horarios_2027_1.csv` (nome com o semestre em montagem) gerado pelo botão **Exportar → PIT/RIT (CSV)** segue o mesmo padrão histórico dos semestres anteriores:

```
Professor;;Seg;Ter;Qua;Qui;Sex
Professor;A Manha 7:45 - 8:45;;;;;
Professor;C Manhã 10:00 - 11:00;;;Disciplina - 10.301.38 Redes S2;;
```

É lido diretamente pelo `admin-teste.html` do sistema PIT/RIT sem nenhuma modificação.

---

## Firebase

| Projeto | Uso |
|---|---|
| `sistema-integrado-2bf85` | **Este sistema** (desenvolvimento/testes) |
| `proposta-completa-dev` | Sistema PIT/RIT em produção — **não mexer** |

### Coleções usadas no Firestore

| Coleção | Conteúdo |
|---|---|
| `catalogo_disciplinas/{semestre}` | Catálogo importado da planilha de lotação |
| `configuracoes/status` | Semestre vigente (lido pelo PIT/RIT) |

---

## Formatos de semestre reconhecidos na planilha

O importador detecta automaticamente qualquer um destes formatos:

| Na planilha | No sistema |
|---|---|
| PRIMEIRO ANO — TURNO INTEGRAL | A1 — Integral |
| SEGUNDO ANO — TURNO INTEGRAL | A2 — Integral |
| ANO I — TURNO INTEGRAL | A1 — Integral |
| SEMESTRE IV — TURNO INTEGRAL | S4 — Integral |
| SEMESTRE 6 — TURNO INTEGRAL | S6 — Integral |
| SEMESTRE 2 | S2 |
| S4 — Tarde | S4 — Tarde |
| ANO 1 — TURNO: INTEGRAL · 1° ano - Turno Integral | A1 — Integral |
| SEMESTRE 6 — TURNO VARIADO | S6 — Integral |
| SEMESTRE EXTRA · EXTRA · Disciplinas Extra Curriculares · Disciplinas extras ou de outro currículo | EXTRA (turma própria) |
| DEMANDAS DE OUTROS CURSOS | ignorado (informativo — as disciplinas já estão nas abas dos cursos) |

> Um cabeçalho de bloco precisa ocupar **uma única célula** na linha. Textos na coluna "Proposições" (ex.: "5° semestre de Eventos") não são lidos como cabeçalho.
>
> Disciplinas **sem código** são identificadas pelo nome completo. Se o nome mudar na planilha, a aula já alocada fica órfã.

---

## Cursos reconhecidos na planilha

Cada aba da planilha vira um curso separado. O nome da aba é comparado sem acentos:

| Aba contém | Curso |
|---|---|
| ED. FÍSICA / EDUCAÇÃO FÍSICA / CLEF | CLEF — Licenciatura em Educação Física |
| CEVEN / EVENTOS | EVT — Eventos (Integrado ao Ensino Médio) |
| CELETRO / ELETRÔNICA | ELE — Eletrônica (Integrado ao Ensino Médio) |
| PEDAGOGIA · MATEMÁTICA · MÚSICA · REDES · TURISMO · INFORMÁTICA · ADS | PED · MAT · MUS · RED · TUR · INF · ADS |
| CENTRO DE IDIOMAS | EXT |

Uma aba que não esteja nesta lista **não é mais agrupada em "GEN"**: vira um curso próprio, com sigla gerada a partir do nome da aba, e o log da importação mostra um aviso ⚠️.

---

## Salas cadastradas

29 espaços do campus Canindé: blocos 1, 2 e 3, laboratórios de desenvolvimento, turismo, matemática, brinquedoteca, redes, música, eletrônica, informática I (bloco 1 — coord. Danilo Avilar, 17 PCs) e informática II (bloco 3), sala de videoconferência e sala extra do bloco administrativo. Dados conforme o "Estudo e Mapeamento de Espaços Físicos – 2026.1".

---

## Histórico de semestres

Cada semestre importado fica guardado separadamente no Firestore (`catalogo_disciplinas/2026.2`, `catalogo_disciplinas/2027.1`, etc.). O sistema carrega sempre o mais recente. O histórico nunca é apagado automaticamente.

---

## Tecnologias

- HTML + CSS + JavaScript puro (sem framework, funciona offline após carregado)
- Firebase Authentication (magic link por email)
- Firebase Firestore (catálogo de disciplinas)
- SheetJS (leitura de Excel, carregado sob demanda)
- Impressão via `window.print()` com CSS `@media print`

---

## Relação com o sistema PIT/RIT

Este sistema **alimenta** o PIT/RIT. O fluxo completo do semestre:

```
1. Diren importa planilha de lotação aqui
2. Comissão monta a grade e mapa de salas
3. Diren exporta o CSV → importa no admin-teste.html do PIT/RIT
4. Professores abrem o PIT/RIT → horário pré-preenchido → complementam o plano
```

Os dois sistemas são completamente independentes e usam projetos Firebase diferentes — nenhuma alteração aqui afeta o PIT/RIT em produção.

---

*IFCE Campus Canindé · Sistema de Horários · 2026*  
*Sistema desenvolvido por Nadia Ferreira · Sugestões e informações: nadia.andrade@ifce.edu.br*
