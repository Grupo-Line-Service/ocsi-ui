# AGENTS.md — ocsi-ui

Instruções para agentes de IA neste repositório. O bloco abaixo é
gerado pelo `ocsi-framework` — não edite aqui; a próxima
sincronização sobrescreve.

<!-- OCSI:GOVERNANCA:INICIO -->
## Governança OCSI (bloco gerado — não edite aqui)

> Este trecho é sincronizado a partir de
> [`ocsi-framework/docs/governance/BLOCO_AGENTS.md`](https://github.com/Grupo-Line-Service/ocsi-framework/blob/main/docs/governance/BLOCO_AGENTS.md)
> e é **idêntico em todos os produtos**. Para mudar, edite **lá** e dê push na `main` do
> `ocsi-framework`: o workflow **Governança OCSI** roda, **de dentro do checkout do
> framework**, `node scripts/sincronizar-governanca.mjs --aplicar`. ⚠️ Esse caminho **não
> existe aqui dentro do produto** — rodar o comando daqui não roda nada. O script escreve
> pela API do GitHub e abre **um PR por repositório** da organização (**38 em 14/12/2026**;
> a lista é MEDIDA na organização, não é lista à mão). Onde o CI passa, o auto-merge pousa
> sozinho; onde a proteção exige gente, o PR fica **ABERTO** — então "chegou" se confere no
> `AGENTS.md` do produto, nunca no push. Alterar este bloco no produto será sobrescrito.

### 1. Leia a fonte da verdade ANTES, documente nela DEPOIS

> Regra do dono, 11/08/2026: *"sempre verificar a fonte da verdade antes de
> atualizar, olhar; fez, documenta — porque tem várias equipes usando, e tem que
> ser regra."*

**ANTES** de escrever código que aplica uma regra de negócio, abra a fonte e
**leia**: o Notion (negócio) e o `docs/` do repositório (técnico). Não vale
confiar na memória, e **não vale confiar no resumo da issue** — issue resumindo
documento velho já mandou construir o motor errado.

**DEPOIS** de fazer, a decisão volta para a fonte: **datada, com a frase de quem
decidiu, e dizendo o que ela REVOGA**. Registro completo = Notion + `docs/` do
repositório + Linear + o `CLAUDE.md` do produto afetado.

**Documento que contradiz a decisão nova não fica de pé.** Reescreva a seção e
marque a revogação — duas versões convivendo é pior do que não ter documento.

Custou duas vezes no mesmo dia (11/08/2026): o KPI "Faturado no mês" nasceu
somando `faturas` quando o documento oficial já dizia desde 06/08 que quem manda
no "faturei" é a **nota fiscal**; e a política comercial desatualizada fez tratar
como **defeito** uma cobrança que era **legítima** (SAAS-224).

**Várias equipes consomem os mesmos documentos. Documento desatualizado não erra
sozinho — ele multiplica o erro pelo número de times.**

Versão integral e o histórico do porquê:
[`ocsi-framework/docs/governance/AGENT_OPERATING_MODEL.md`](https://github.com/Grupo-Line-Service/ocsi-framework/blob/main/docs/governance/AGENT_OPERATING_MODEL.md).

### 1.1 Alterou um campo ou conceito? VARRA tudo que ele toca — antes do "pronto"

> Regra do dono, 12/08/2026: *"sempre que for alterar ou corrigir algo, precisa
> analisar tudo que aquele campo faz no sistema todo — alterou apenas o que eu
> pedi e não olhou pra frente o que vai acontecer ali."*

Consertar **só o ponto reportado** não é entrega — é a primeira rodada de um
pingue-pongue. Custou no mesmo dia (12/08/2026), em dois produtos: no SaaS, o
`vencimento_dia` entrou nos 3 motores de faturamento mas ninguém varreu as
telas — Revisão do wizard, ficha do contrato e projeção de vencimentos
continuaram exibindo datas da regra velha, e foram **3 reportes** do dono até a
última tela mentirosa cair; no RG Ambiental, **5 telas** repetiam o mesmo
defeito e só 1 foi corrigida.

A varredura, sem etapa opcional:

1. **`grep` pelo campo E pelos conceitos que ele governa** (ex.:
   `vencimento_dia` → também "vencimento", a âncora de parcelas, o dia padrão
   da organização) no repositório inteiro: motores, actions, telas, e-mails,
   PDFs, exports, projeções, testes.
2. **Listar cada superfície que LÊ ou EXIBE o conceito** e conferir uma a uma
   depois da mudança. Tela que mostra dado derivado da regra velha é **bug**,
   mesmo com o motor certo — para quem usa, a tela É o sistema.
3. **O que não couber no commit, listar explicitamente** ("estas superfícies
   também tocam nisso; não mexi porque…"). Omissão silenciosa é o erro; a
   lista é aceitável.
4. Vale nos dois sentidos: mudou motor → varre telas; mudou tela → confere o
   motor. E vale para **conceito de negócio** que atravessa etapas (unidade,
   quantidade, preço, frete): mexeu numa etapa da esteira, varre as demais.

### 2. Regra COPIADA não é regra DISTRIBUÍDA

O que precisa valer em todo lugar mora em **um** lugar e é **referenciado ou
gerado** — nunca duplicado à mão. Cópia congela e diverge em silêncio:

- o visual dos produtos era cópia → virou o pacote **`@ocsi/ui`**;
- a governança era cópia → virou **este bloco**, sincronizado por script;
- e em 11/08/2026 o `Voltar` do RG ainda estava quebrado porque o pacote levou
  metade do mecanismo: **peça de núcleo que depende de o produto lembrar de
  fazer algo não é peça de núcleo, é armadilha.**

Antes de criar componente, classe ou utilitário, consulte o
[catálogo do núcleo](https://github.com/Grupo-Line-Service/ocsi-ui/blob/main/docs/catalogo.md).
**Se está lá, IMPORTE; nunca recrie com outro nome.**

**O limite da distribuição** (regra do dono, 11/08/2026): a base é MODULAR —
**o núcleo vale para todos; módulo é eletivo, por cliente.** Distribuir não é
empurrar tudo para todo mundo:

| Camada | Exemplo | Chega a quem |
|---|---|---|
| Núcleo | governança, `@ocsi/ui`, esqueleto do starter | **todos**, automaticamente |
| Módulo eletivo | fiscal, frota, resíduos, VMS | **só quem ativou** (`organizacao_modulos`) |
| Sob medida | módulo construído para UM cliente | **só aquele cliente** |
| Específico do produto | telas e regras do domínio | só o próprio repositório |

Copiar peça de módulo para o núcleo "porque dois produtos usam" quebra a
cobrança (módulo é o que se vende) e obriga todo mundo a carregar o que não
comprou. Se dois produtos precisam do mesmo módulo, o caminho é o HUB — ativa-se
o módulo para o cliente, não se duplica o código.

O **sob medida** tem duas regras a mais: (1) nasce e morre atrás do gate do
cliente — generalizar para o catálogo é decisão COMERCIAL do dono, nunca
"aproveitamento" técnico; (2) por carregar negócio do cliente, **jamais**
encosta nos repositórios públicos (`ocsi-ui`, `ocsi-starter`) — nem como
exemplo, nem em teste, nem em comentário.

### 2.1 Copiar tela do gabarito — a RECEITA (obrigatória, passo a passo)

"Copiar" não é "fazer parecido". O retrabalho de 10-11/08/2026 veio de telas
*reescritas de memória ou a partir do resumo da issue* — ficavam "quase iguais"
e perdiam campo. A receita é esta, sem etapa opcional:

1. **Abrir o ARQUIVO REAL do gabarito e ler.** O gabarito é o código do
   `saas-gestao` (clone local em `C:\dev\saas-gestao`, ou o repositório no
   GitHub). Issue, memória e print **não são fonte** — são apontadores para o
   arquivo.
2. **Copiar o arquivo INTEIRO** (`cp`, não digitação). Estrutura, nomes,
   textos, estilos: tudo vem junto.
3. **Mudar SOMENTE**: caminhos de import e a camada de dados (actions/queries
   apontando para o banco do produto). Nada de "melhorar" no caminho.
4. **Rodar `diff` contra o gabarito e justificar cada linha diferente.** Linha
   que você não sabe explicar é erro. A prova de cópia bem feita é um diff que
   se lê em um minuto.
5. **Validar RODANDO** — abrir a tela logado. Build verde não prova que a tela
   abre (`useActionState` compilou e derrubou produção em 10/08).

### 2.2 Os GANCHOS do Claude Code que fazem a seção 1 valer — onde moram e o que NÃO se faz com eles

**Abra esta seção quando:** um **portão negou a sua edição**, ou você vai
**consertar/instalar os ganchos do Claude Code** numa máquina.

Esses portões não vêm de fábrica nem deste repositório: são três `hooks` do Claude Code,
versionados desde 14/12/2026 em
[`Grupo-Line-Service/claude-ganchos`](https://github.com/Grupo-Line-Service/claude-ganchos)
(**privado**) — a regra do dono injetada a **cada** mensagem (`UserPromptSubmit`), **o portão
que NEGA `Edit`/`Write`/`MultiEdit` até a doc do módulo daquele arquivo estar lida INTEIRA**
(`PreToolUse`), e o registro de leitura que o alimenta (`PostToolUse` em `Read`; "lido" = uma
chamada `Read` **sem** `offset`/`limit` — meia leitura não conta). Em máquina sem esses
ganchos nada disto barra ninguém; quem **é** barrado conserta **lá**, não no produto.

🔴 **O repositório É a pasta `~/.claude/scripts`, onde os ganchos rodam** — clona-se ele
naquele caminho, e não se copia o conteúdo para dentro de um repositório de produto. É o §2
aplicado a si mesmo: a cópia num produto congelaria e divergiria em silêncio, e nada
denunciaria.

**As duas regras que se quebram quando se mexe neles sem ler:**

1. **Não conserte o gancho para passar.** Portão que nega está fazendo o trabalho dele: leia
   a doc que ele **nomeia** e **repita a edição**. Afrouxar a trava para entregar troca a
   seção 1 por pressa — e o próximo não sabe que ela já não cobre aquele assunto.
2. **O mapa assunto→doc cresce por CASO PAGO, nunca por precaução** — e o **escopo se MEDE
   antes de entrar**: quem o portão passa a barrar, quantos toques isso é, e **se quem for
   barrado consegue resolver** lendo a doc que ele vai pedir. Padrão largo não só barra
   demais: ele **rouba a doc certa** de quem já estava coberto (medido em 14/12/2026 —
   `lib/telegram/` inteiro faria quem mexe no lembrete de ponto do RH ler 83 KB de doc do bot
   da rede, porque a primeira regra que casa é a que manda). Como se prova um gancho **nos
   dois sentidos** — que nega quem deve negar **e** que não roubou a doc de quem já estava
   coberto — está no `README.md` de lá.

⚠️ **O que NUNCA vai àquele repositório** (§5): os **tokens do Claude Code**
(`~/.claude/.credentials.json`) e o **contexto de segurança da máquina** que mora no
`settings.json` — IPs de LAN e VPN, caminhos de `.env.local`, namespaces de k8s, hosts de
VPS. Isso é mapa de superfície de ataque, e "privado" não é destino para ele. Por isso o
`.gitignore` de lá é **lista branca** (ignora tudo e libera só `*.mjs` e `*.md`): arquivo
novo entra por **exceção escrita**.

### 3. Um agente por vez no repositório

Antes de escrever, confira branch e commits recentes — **e o que ainda NÃO foi
commitado, que é onde o outro agente está agora**:

- `git status --porcelain` — árvore suja é alguém no meio de um trabalho, mesmo
  que o último commit seja de semanas atrás;
- arquivo do repo **modificado nos últimos minutos** = agente ativo neste
  instante;
- **número sequencial** (issue, versão, migração) se lê na FONTE no instante de
  escrever — o próximo número não é seu de reservar.

Se outro agente está ali, **não escreva de fora** — entregue o texto pronto por
issue no Linear, ou abra PR. Decisão aprovada vira teste, não vira só comentário.

🔴 **Medido em 09/09/2026, com esta regra já no ar** (dono: *"tive muito stress
com vários agentes alterando o mesmo arquivo, quase virou um loop"*): um
repositório com o último commit de **18 dias atrás** tinha **3 arquivos sujos**,
outro tinha **21**, e um terceiro tinha arquivos **tocados nos últimos 30
minutos**. "Commits recentes" não enxergava nenhum dos três — e no mesmo dia
**dois números de issue colidiram**, escritos em quatro arquivos antes de a
issue existir. Conferir só o que já foi commitado é conferir o passado.

### 3.1 Coordenação entre as equipes do VM (quando houver sessões RC no mesmo VM)

Quando este repositório é operado por uma das **sessões Remote Control do VM
`noc-agente`** (equipes: `noc-agente`=infra-propria · `saas-gestao` ·
`noc-monitoramento`=rede-monitoramento · `omnivis`=~/dev · `jatoba-pop`=~/dev/jatoba-pop), elas são **isoladas**:
não se falam direto, só dividem disco/git. Para saber o que cada uma faz — e
**não duplicar** (§3):

- **Ao acordar / a cada prompt:** `~/dev/infra-propria/vm-coordenacao/bin/painel`
  (quadro de evolução) e `~/dev/infra-propria/vm-coordenacao/bin/caixa` (recados
  novos) aparecem pelos hooks — **leia ANTES de agir**.
- **Começou/terminou uma frente:** `painel "frente X: ..."`.
- **Resultado que afeta outra equipe:** `recado <equipe> "..."`.

Fora do VM (sem essas ferramentas) este item é **inerte**. Decisão durável e
auditável continua em Linear/Notion/PR — o painel é o retrato de onde o processo
está, não o registro. Ferramenta e doc: `infra-propria/vm-coordenacao/README.md`.

### 4. Onde cada coisa é registrada

| O quê | Onde |
|---|---|
| Decisão de negócio | Notion (Centro de Comando → página do produto) |
| Regra técnica do produto | `docs/` do repositório + `CLAUDE.md` |
| Governança que vale para todos | `ocsi-framework/docs/governance/` |
| Execução / tarefa | Linear (Iniciativa → Projeto → Issue) |
| Código | GitHub, commit explicando **por quê** |

🔴 **E a ORDEM importa, não só o lugar** (medido em 09/12/2026, no NOC): um agente
escreveu os quatro registros — PR, Linear, Notion e diário — **na mesma tacada, a partir da
memória de trabalho**. O número que ele publicou estava errado, e a conferência que faltava
**faltou quatro vezes**. Pior: os quatro registros ficaram **coerentes entre si**, porque todos
copiaram a mesma cabeça — e coerência entre cópias **parece confirmação**.

⇒ **Canal 1 é o PR**, com a medição e a prova dentro dele. **Os canais 2, 3 e 4 copiam da doc
JÁ MERGEADA**, nunca da memória de trabalho. Assim todo número que chega ao Linear e ao Notion
passou antes por `git diff`, CI e merge — e um erro é pego **uma vez**, não propagado quatro.

🪤 **O custo de não ter esta ordem é invisível**: nada denuncia quatro registros que concordam.
É a mesma família do §2 (*regra copiada não é regra distribuída*), com o sinal trocado — aqui a
cópia não **congela** a regra, ela **multiplica** o erro.

🔴 **O diário é UM ARQUIVO POR DIA** (padrão da casa, dono 25/10/2026). O que aconteceu, o que foi
medido, a correção vão em **`docs/diario/AAAA-MM-DD.md`** — **crie o do dia se não existir** —, NÃO no
`CLAUDE.md` (que é regra, não história). Cada sessão escreve a sua seção com `## título do assunto`, e **a
linha em branco antes do cabeçalho não é opcional**: sem ela o Markdown não vê o cabeçalho e o `git diff`
não mostra. Um arquivo por dia (não por mês) **separa quem escreve ao mesmo tempo** — quatro sessões num
mensal travaram quatro PRs num único dia (SaaS, 03-04/10/2026; a causa é CONCORRÊNCIA, não tamanho).
Esquema inteiro, com o verificador:
[`DIARIO_STANDARD.md`](https://github.com/Grupo-Line-Service/ocsi-framework/blob/main/docs/governance/DIARIO_STANDARD.md).

### 5. Onde cada SEGREDO mora — decide QUEM CONSOME, não que tipo é

Antes de guardar uma credencial, não pergunte "que tipo de segredo é este". Pergunte
**quem vai consumir**. Cada consumidor tem um destino diferente, e usar o errado ou
quebra, ou vaza.

| Quem consome | Onde mora | Exemplo no grupo |
|---|---|---|
| **Aplicação com banco** | coluna cifrada na própria tabela | `bots_telegram.token_cifrado`; cofre de certificados A1 (envelope com KEK) |
| **Programa que lê configuração no boot** | `.env` do compose, modo `600`, no `.gitignore` | `SECRETS_KEY` do OMNIVIS; token do bot do NOC |
| **Gente digitando** (Winbox, painel, celular em campo) | **cofre do grupo** — `cofre.grupolineservice.com.br` | senha de MikroTik, OLT, Proxmox, portal de fornecedor |
| **Agente/serviço chamando API de terceiro** | **Gateway de Conexões** do SaaS (`/plataforma/conexoes`) | GitHub, Linear, Notion, Vercel, Supabase, Hostinger |

⚠️ **O Gateway é *use-only* por projeto:** ele sabe **usar** a credencial e **nunca a
devolve** (o valor vive no Supabase Vault, a tabela guarda só um UUID, a leitura é
`service_role`). É acerto de segurança — e é exatamente por isso que ele **não serve** para
o que uma pessoa precisa **ler de volta** às duas da manhã. Para isso existe o cofre.

**Regras que não se negociam:**

1. **Segredo nunca passa por chat, commit, ticket ou print.** Quem é responsável copia
   **direto da origem para o destino** — ninguém intermedia o valor. Precisa passar por um
   arquivo? Arquivo temporário, e **sobrescrever antes de apagar**.
2. **Existe padrão no ambiente? Aponte o padrão — não desenhe outro.** Antes de propor
   destino novo, leia onde os segredos parecidos já moram.
3. **Chave de CIFRA tem cópia fora do sistema que a usa.** Token de acesso se revoga e se
   gera outro; **chave de cifra, não** — perdê-la mata o dado cifrado junto. Cópia no mesmo
   servidor é o mesmo domínio de falha: **não é cópia**.
4. **Chave que não se exporta muda a pergunta.** Se o provedor não devolve o valor (ex.:
   variável do tipo *Secret* na Vercel), **não tente arrancá-la** — escrever código para
   vazar o próprio segredo troca proteção real por uma cópia a mais. Guarde a
   **matéria-prima que reconstrói** o que ela protegia.
5. **Guardado ≠ recuperável.** Cópia que nunca foi restaurada não conta como cópia. Backup
   se prova restaurando, não conferindo que o arquivo existe.

Referência completa: `ocsi-framework/docs/security/chaves-e-ambiente.md` — inventário por
produto, com quais chaves são revogáveis e quais são de perda irreversível.

### 6. Entregue a MUDANÇA primeiro; a documentação vem DEPOIS

> Regra do dono, 02/09/2026: *"você está demorando demais para fazer as coisas,
> 30 minutos e nada"* → *"faz a mudança primeiro e documenta depois"*.

A ordem de uma frente é: **validada e no ar → aviso curto do que mudou → só
então** `CLAUDE.md`, Linear e Notion.

Ele testa na TELA, e fica parado enquanto o agente escreve issue e diário.
Naquele dia duas frentes ficaram prontas cedo e ele só soube no fim, junto de
três blocos de texto que não mudavam nada para ele naquele minuto — o trabalho
existia, mas para quem esperava o sistema estava parado.

**O que NÃO mudou:**

1. **"Documenta tudo" continua sendo os TRÊS canais** — GitHub (`CLAUDE.md` do
   produto), Linear e Notion (seção 4). Mudou o **quando**, não o **se**.
2. **A medição ANTES de mexer continua obrigatória** (seções 1 e 1.1). O que sai
   da frente é a documentação — nunca a conferência que evita inventar causa,
   nem a varredura das superfícies.
3. **Validação local segue sendo a barreira**: typecheck, testes e build antes do
   push, conferindo o EXIT CODE.

Duas frentes seguidas: **entregue as duas e documente as duas juntas**, em vez de
intercalar documentação entre elas.

<!-- OCSI:GOVERNANCA:FIM -->

## 🔴 A cópia tem MÃO ÚNICA — e o pacote NÃO vira o SaaS do avesso

*"Os outros sistemas copiam o SaaS Gestão e vão herdar a aparência e funções dele."* (dono, 16/09/2026)

🔴 **O que esta regra está respondendo** (dono, 01/10/2026, corrigindo a redação anterior — ela dizia
*"em hipótese nenhuma"* e *"nunca"*): *"nunca mexer é muito forte… vamos atualizar sim, é a evolução
do sistema; coloquei esse nunca mexer pq alguém alterou o sistema todo por acidente uma vez e fiquei
muito preocupado e assustado"*.

**Então ela não proíbe evoluir — ela proíbe mudar o sistema inteiro sem ninguém ver.** Atualizar o
pacote nos produtos é trabalho normal e desejado.

- **Direção:** peça nova **nasce copiando o SaaS** e é adotada pelos OUTROS produtos. O SaaS não se
  adapta ao pacote: quando o pacote diverge, **quem se conserta é o pacote**.
- 🔴 **Antes de subir o pacote num produto, meça o RAIO** — quantas telas daquele produto mudam, e
  quais. Regra de CSS do núcleo é a arma do susto: uma declaração mexe em todas as telas de uma vez.
  **Exemplo medido (01/10/2026):** a v0.9.2 trocou `margin: 0 0 18px` por `0 auto 18px` no
  `.cabecalho-pagina` — correto para filho direto do `.painel-main`, e mesmo assim **encolheria 19 das
  75 telas do saas-gestao**, onde o pai é flex-coluna. O conserto saiu aqui (`width: 100%`, v0.9.4),
  não lá.
- **Mudança de pacote que exigiria editar o produto para valer está errada por construção:** refaça a
  peça aqui para que o produto continue como está.
- **O número medido vai na mensagem do commit**, para a próxima versão saber o que olhar.
