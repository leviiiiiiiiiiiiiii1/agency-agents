# Handoff — Trading Control Center

Documento de contexto completo para levar este projeto para outra conversa, outro agente de código ou outro repositório.
Versão do código: commit `962ffe5` (branch `arena/575a501a-agency-agents` do repositório `leviiiiiiiiiiiiiii1/agency-agents`).

---

## 1. O que é o produto

**Trading Control Center** é uma plataforma web (SPA, pt-BR) para quem opera **opções binárias / trading curto** e quer controlar banca, risco e resultados com precisão.

- 100% **front-end**, sem backend, sem login, sem servidor: os dados vivem no `localStorage` do navegador.
- Começa **vazia** — nunca apresenta dado fictício como se fosse real.
- Navegação em **11 módulos** com sidebar + topbar.
- Totalmente configurável: o usuário define nome da plataforma, tema, cores, moeda, formato de data, metas, limites, colunas, campos do formulário, cards do dashboard e quais gráficos aparecem.

**Problema central que resolve:** o operador registra cada entrada, o sistema calcula lucro/prejuízo automaticamente (a partir de entrada × payout × resultado), valida se a próxima entrada respeita os limites de risco e mostra se o dia/mês está dentro da meta ou do stop.

---

## 2. Stack

| Camada | Escolha | Versão declarada |
|---|---|---|
| UI | React | `^19.0.0` (instalou 19.3.1) |
| Build | Vite + @vitejs/plugin-react | `^6.0.5` (6.4.x) / `^4.3.4` |
| Linguagem | TypeScript estrito (ES2022, `noEmit`) | `^5.7.2` |
| Gráficos | Recharts | `^3.1.0` (3.11.x) |
| Ícones | lucide-react | `^0.468.0` |
| Planilhas | xlsx (SheetJS), importado dinamicamente | `^0.18.5` |
| Estado | Context API + `useState`, sem Redux/Zustand | — |
| Persistência | `localStorage` (`tcc:data:v1`) | — |
| Estilo | CSS puro, um arquivo (`src/styles.css`, ~467 linhas), variáveis CSS | — |

Sem roteador: a navegação é um `useState<PageId>` no store global. Sem dependência de runtime de servidor.

---

## 3. Como rodar

```bash
cd trading-platform
npm install
npm run dev        # http://localhost:5173  (host 0.0.0.0)
npm run build      # tsc --noEmit && vite build  → dist/
npm run preview    # http://localhost:4173
npm run typecheck  # tsc --noEmit
```

Requisitos: Node 18+ (validado em Node 22). `node_modules` e `dist` não são versionados.

---

## 4. Estrutura de arquivos

```
trading-platform/
├── index.html                 # shell pt-BR, Google Fonts com fallback local
├── package.json               # scripts dev/build/preview/typecheck
├── tsconfig.json              # strict, ES2022, JSX react-jsx, noEmit
├── vite.config.ts             # dev 0.0.0.0:5173 allowedHosts:true, preview 4173,
│                              # manualChunks.charts=['recharts'], chunkSizeWarningLimit 600
├── README.md                  # documentação do usuário final
└── src/
    ├── main.tsx               # createRoot + StrictMode
    ├── App.tsx                # shell: sidebar, topbar, roteamento por page, modais globais
    ├── styles.css             # design system (dark/light, cards, tabelas, calendário, modal)
    ├── types.ts               # todos os tipos serializáveis (AppData, Operation, Settings...)
    ├── state/
    │   └── store.tsx          # StoreProvider/useStore: persistência, CRUD, toasts, undo
    ├── lib/
    │   ├── defaults.ts        # DATA_VERSION, STORAGE_KEY, catálogo de cards/colunas,
    │   │                      # presets de gerenciamento, defaultData, hydrate, calcProfit
    │   ├── storage.ts         # load/save/wipe localStorage, download, compressImage
    │   ├── format.ts          # money/number/pct/formatDate/downloadCsv/addDays...
    │   ├── calc.ts            # motor de métricas, risco, metas, séries, cenários
    │   ├── exporters.ts       # CSV, Excel multi-abas, backup JSON
    │   ├── importers.ts       # leitura XLSX/CSV/TSV, mapeamento, normalização, conversão
    │   ├── dayTools.ts        # excluir/mover/copiar um dia inteiro
    │   └── sample.ts          # exemplo demonstrativo (só registros demo:true)
    ├── components/
    │   ├── ui.tsx             # Card, CardHead, Field, NumberField, Toggle, Segmented,
    │   │                      # Modal, ConfirmDialog, Notice, Toasts, StatCard, PageHeader...
    │   ├── OperationForm.tsx  # editor de operação (cálculo automático + checagem de risco)
    │   ├── OperationTable.tsx # tabela configurável, editar/duplicar/excluir, selo IMPORTADO
    │   ├── ImportExcelModal.tsx # importação com mapeamento, prévia e confirmação
    │   ├── DayToolsModal.tsx  # gerenciador de histórico por dia
    │   └── charts.tsx         # wrappers Recharts que respeitam Settings.charts
    └── pages/                 # 11 módulos
        ├── Dashboard.tsx      Banca.tsx       Gerenciamento.tsx
        ├── Operacoes.tsx      Diario.tsx      Relatorios.tsx
        ├── Estrategias.tsx    Metas.tsx       Historico.tsx
        └── Series.tsx         Configuracoes.tsx
```

**~5.500 linhas** de TS/TSX + ~470 linhas de CSS.

---

## 5. Modelo de dados (`src/types.ts`)

Tudo é **JSON-serializável** — é isso que permite backup/restauração trivial.

```ts
type TradeResult = 'WIN' | 'LOSS' | 'DRAW';
type MarketType  = 'Normal' | 'OTC';
type Direction   = 'CALL' | 'PUT';

interface Operation {
  id: string;
  date: string;        // YYYY-MM-DD
  time: string;        // HH:mm
  asset: string;
  market: MarketType;
  direction: Direction;
  strategyId: string;  // '' = sem estratégia
  timeframe: string;   // M1, M5...
  expiry: string;      // 1m, 5m...
  entry: number;       // valor investido
  payout: number;      // % de lucro sobre a entrada (85)
  result: TradeResult;
  profit: number;      // calculado; pode ser corrigido manualmente
  profitEdited?: boolean;   // trava o recálculo automático
  notes: string;
  screenshot?: string; // data URL comprimida
  seriesId?: string;   // agrupamento em micro séries
  demo?: boolean;      // SIMULAÇÃO — nunca mistura com dados reais
  source?: 'manual' | 'import';
  createdAt: number;
  updatedAt?: number;
}

interface AppData {
  version: number;                   // DATA_VERSION = 1
  settings: Settings;
  operations: Operation[];
  strategies: Strategy[];
  ledger: LedgerEntry[];             // depósitos, saques, ajustes
  goals: GoalSettings;
  plans: GrowthPlan[];
  dayNotes: Record<string, string>;  // anotação por dia (YYYY-MM-DD)
}
```

### Settings — o coração da personalização

```ts
interface Settings {
  // identidade e aparência
  platformName: string; platformSubtitle: string;
  theme: 'dark' | 'light';
  accent: string; positive: string; negative: string;   // cores aplicadas via CSS vars
  currency: string; currencySymbol: string; locale: string; dateFormat: string;
  compactNumbers: boolean;

  // banca e risco
  initialBalance: number; baseEntry: number; minEntry: number; maxEntry: number;
  riskPercent: number;
  dailyGoal: ModeValue;  stopLoss: ModeValue;  stopGain: ModeValue;   // ModeValue = { mode:'currency'|'percent', value:number }
  maxOpsPerDay: number; maxConsecutiveLoss: number; maxConsecutiveWin: number;
  maxExposurePercent: number; profitReservePercent: number;
  requireLimitConfirmation: boolean;

  // gerenciamento — configuração INDEPENDENTE por modalidade
  activeManagement: ManagementMode;
  management: Record<ManagementMode, ManagementConfig>;

  // interface
  dashboardCards: { id: string; visible: boolean; span: 1|2|3|4 }[];
  showDemoBanner: boolean;
  visibleColumns: string[];
  opFields: Record<string, boolean>;   // quais campos opcionais aparecem no formulário
  charts: { grid: boolean; animations: boolean; defaultRangeDays: number };
}
```

`ManagementMode = 'fixed' | 'percent' | 'sorosN1' | 'sorosN2' | 'sorosCustom' | 'martingale' | 'custom'`

---

## 6. Regras de negócio (não quebrar ao portar)

### Cálculo financeiro
```
WIN   → profit =  entry * payout / 100
LOSS  → profit = -entry
DRAW  → profit =  0
```
Se `profitEdited === true`, o valor digitado pelo usuário prevalece e não é recalculado.

### Sequências e limites
- Streaks de WIN/LOSS/DRAW calculados em ordem cronológica (`sortOps`).
- `maxConsecutiveLoss` / `maxConsecutiveWin` são **limites de parada**, não bloqueios silenciosos.
- `validateEntry()` devolve o que está estourado: entrada mín/máx, risco %, ops do dia, exposição, sequência, stop loss/gain.
- Se `requireLimitConfirmation`, o formulário exige **confirmação explícita** antes de salvar uma operação fora dos limites. Nunca bloqueia em silêncio.

### Gerenciamento de entradas (`suggestEntry`)
Cada modalidade calcula a próxima entrada de forma independente, a partir do **histórico real**:
- `fixed` — valor base;
- `percent` — % da banca atual;
- `sorosN1` / `sorosN2` — reinvestimento por níveis;
- `sorosCustom` — níveis e % configuráveis;
- `martingale` — multiplicador × nível, com teto de níveis e reset no WIN;
- `custom` — sequência livre (`"1,2,4,8"` multiplicadores ou `"10|20|30"` valores), reseta no LOSS.

O resultado é sempre **sugestão**: passa por `validateEntry` e é exibido com o motivo de cada limite.

### Separação real × demo × simulação
- `demo: true` marca registros de demonstração; o filtro `includeDemo` controla se entram nos cálculos.
- Projeções (`projectPlan`, `historicScenarios`) não gravam nada.
- Toda projeção é rotulada como **estimativa matemática, não garantia de resultado**.

### Importação de planilhas
- Formatos: `.xlsx`, `.xls`, `.xlsm`, `.csv` (`;` ou `,`), `.tsv`.
- CSV/TSV são lidos como **texto** (nunca via SheetJS), para preservar `dd/MM/yyyy`.
- Detecção automática de aba e da linha de cabeçalho (`guessHeaderRow`).
- Mapeamento por sinônimos com **tokenização** (`guessMapping`) — evita confundir `% Micro Série` com série e `Investimento` com tempo.
- Normalizadores: `parseNumber` (`R$ 1.234,56`, `1,234.56`, `85%`, `0,85`), `parseDate` (ISO, dmy/mdy/ymd, serial Excel), `parseResult` (W/WIN/GANHOU, L/LOSS/PERDEU, D/DRAW/EMPATE).
- Sem coluna de resultado → inferência pelo lucro.
- Prévia obrigatória + confirmação; duplicatas ignoráveis; estratégias podem ser criadas no ato; tudo pode ser marcado como SIMULAÇÃO.
- Registros importados recebem `source: 'import'` e selo **IMPORTADO** na UI e nas exportações.

### Correção de um dia (problema real do usuário)
`src/lib/dayTools.ts` oferece `deleteDay`, `moveDay`, `copyDayTo` com escopo `{ onlyImported, includeDemo }`, além de `importBatches` (agrupa por data e detecta lotes por proximidade de `createdAt`).
Toda ação em lote passa por `mutateWithUndo`, que guarda um snapshot em memória → botão **Desfazer** no topo, no modal do dia e no Histórico.

### Persistência
- Chave `tcc:data:v1`, versão `1`.
- `hydrate()` faz merge defensivo: preenche Settings/cards/colunas novas sem quebrar dados antigos; `restore()` valida antes de substituir.
- Erro de gravação (quota cheia) aparece como aviso na UI com orientação para exportar backup.

---

## 7. Mapa dos 11 módulos

| Módulo | Rota (`PageId`) | Conteúdo |
|---|---|---|
| Dashboard | `dashboard` | Cards reordenáveis/ocultáveis: saldo, banca inicial, resultado do dia/acumulado, rentabilidade, total de ops, WIN/LOSS/DRAW, assertividade, payout médio, entrada média, maiores sequências, melhor/pior dia, meta diária, stop loss, próxima entrada sugerida, curva de banca, barras por dia, pizza de distribuição, últimas operações |
| Gerenciamento de banca | `banca` | Banca inicial/atual, entrada base, mín/máx, risco %, depósitos, saques, reserva de lucros, histórico de movimentações |
| Gerenciamento de entradas | `gerenciamento` | 7 modalidades com configs independentes, simulador de ciclo, cálculo da próxima entrada com os limites aplicados |
| Registro de operações | `operacoes` | Tabela configurável, criar/editar/duplicar/excluir, print opcional comprimido, importar Excel |
| Resultados diários | `diario` | Calendário mensal com estados (positivo/negativo/sem ops/meta/stop), modal do dia com detalhes, horas mais rentáveis, gerenciador do dia |
| Relatórios & estatísticas | `relatorios` | Abas com filtro de período: curva de capital, P&L diário, semanal/mensal, assertividade no tempo, distribuição, performance por ativo/estratégia/hora/timeframe/payout, comparação de estratégias |
| Estratégias | `estrategias` | CRUD completo + ranking por desempenho real (ops, W/L/D, assertividade, lucro acumulado, melhor hora, payout médio) |
| Metas & planejamento | `metas` | Metas diária/semanal/mensal, crescimento de banca, objetivo financeiro, limite de perda, ops desejadas, planos de crescimento com projeção (juros simples/compostos) e cenários históricos |
| Histórico & dados | `historico` | Filtros avançados, pesquisa, edição/exclusão, importação, gerenciador por dia, desfazer, CSV/Excel/backup JSON, restauração, remoção de simulações, reset |
| Planilha / Micro séries | `series` | Visão estilo planilha (inspirada na imagem de referência): linhas W/L verdes/vermelhas, capital corrente, % da micro série, "Repor Aqui", totais e assertividade por bloco |
| Personalização | `configuracoes` | Identidade, tema/cores, moeda/locale/data, ordem/visibilidade/span dos cards, colunas da tabela, campos opcionais do formulário, preferências de gráficos e filtros |

---

## 8. Padrões de código que devem ser mantidos

1. **Store único** (`useStore`) — nenhum componente lê `localStorage` diretamente; tudo passa por `data`/`setData`.
2. **Mutações em lote** usam `mutateWithUndo(label, fn)` para permitir desfazer.
3. **Formatação** sempre pelos helpers (`money`, `pct`, `formatDate`), nunca `toLocaleString` solto — respeita moeda/locale do usuário.
4. **Componentes de UI compartilhados** (`Card`, `Field`, `Modal`, `Notice`...) em vez de HTML repetido.
5. **Cálculos puros** em `src/lib` — funções recebem `data`/`ops` e devolvem valores; sem efeitos colaterais, o que torna tudo testável em Node.
6. **Nunca inventar dados**: qualquer conteúdo fictício precisa de `demo: true`.
7. **Nada de número mágico** de risco: tudo vem de `Settings`.

---

## 9. Design system resumido

- Tema escuro padrão (fundo `#0a0f1c`), variantes claras via `data-theme="light"`.
- Variáveis CSS: `--accent` (padrão `#21d4a8`), `--pos` (`#22c55e`), `--neg` (`#f43f5e`), superfícies `--surface-1..3`.
- Classes reutilizáveis: `.card`, `.card-head`, `.btn` (`.primary`, `.danger`, `.sm`, `.xs`, `.icon-btn`), `.badge` (`.badge-win`, `.badge-loss`, `.badge-draw`, `.badge-demo`, `.badge-accent`), `.table`/`.table-wrap`/`table.sheet`, `.field`/`.field-label`/`.input`/`.select`/`.textarea`, `.filter-bar`, `.modal`/`.modal-backdrop`, `.notice` (`.info`, `.warn`, `.danger`), `.calendar-grid`/`.cal-cell`, `.demo-banner`, `.toast`.
- Layout: `grid grid-2/3/4` com `span-N`; sidebar fixa + `main.content`; responsivo com breakpoints para tablet/celular.
- Fontes com fallback local (Google Fonts pode falhar offline).
- Micro-animações sutis, respeitando `Settings.charts.animations`.

---

## 10. Estado de verificação

- `tsc --noEmit` e `npm run build`: **passando** (build final: `index 466 kB`, `charts 524 kB` isolado, `xlsx 429 kB` lazy, CSS 23 kB).
- Smoke tests em **jsdom** (sem navegador real disponível no sandbox): os 11 módulos montam com base vazia e com base semeada; modais de importação, operação, dia e estratégia abrem; mover dia, excluir importadas e desfazer foram exercitados — **0 erros de runtime**.
- Exportações CSV/Excel/JSON acionadas com sucesso.
- **Não feito:** verificação visual em navegador real (Playwright/Chromium indisponível), teste em dispositivo físico, acessibilidade auditada.

---

## 11. Roadmap sugerido (o que falta, em ordem de valor)

1. **Sincronizar entre dispositivos** — hoje o dado mora em um único navegador. Opções: Supabase/Firebase (auth + tabela `operations`) ou exportação/importação assistida por JSON.
2. **Testes automatizados** — Vitest para `calc.ts`, `importers.ts`, `dayTools.ts` (as funções já são puras, é o caminho mais barato) e Playwright para os fluxos críticos.
3. **PWA / offline** — manifest + service worker; o app já é 100% local.
4. **Metas por período configuráveis** (semana começando no domingo, mês fiscal).
5. **Multi-conta / multi-banca** (hoje há uma banca; `AppData` permitiria um array de contas com migração de versão).
6. **Anexos além de screenshot** (PDF de extrato) e uma galeria por operação.
7. **i18n** — o texto está todo em pt-BR inline; extrair para dicionário se houver demanda por espanhol/inglês.
8. **Evolução do schema** — `DATA_VERSION` + migrações incrementais em `hydrate()`.

---

## 12. Cuidados ao portar para outro projeto

- **Não reintroduza parsing de CSV via SheetJS**: datas `dd/MM/yyyy` viram serial errado.
- **Não recalcule `profit`** quando `profitEdited` for `true`.
- **Não quebre a chave `tcc:data:v1`** sem escrever migração — usuários já têm dados.
- **Não misture demo com real** em nenhum indicador.
- **Não remova o `mutateWithUndo`** de operações em lote: é a rede de segurança do usuário.
- Ao adicionar campos em `Settings`, atualize `defaultSettings()` **e** `hydrate()`.
- Ao adicionar card no dashboard, inclua em `DASHBOARD_CARDS` — `hydrate()` completa o que faltar.
- Ao adicionar coluna na tabela, inclua em `OP_COLUMNS`.
- Se trocar o gerenciador de estado (Zustand, Redux), preserve a forma de `AppData` para não invalidar backups.

---

## 13. Prompt pronto para outro agente

> Você vai continuar o desenvolvimento da **Trading Control Center**, uma SPA em React 19 + TypeScript + Vite para gestão de banca, operações e resultados de opções binárias/trading. O código está em `trading-platform/`. Leia `README.md` e este `HANDOFF.md` antes de alterar qualquer coisa.
>
> Regras invioláveis: (1) nada de backend — persistência em `localStorage` na chave `tcc:data:v1` com `hydrate()` defensivo; (2) dados fictícios só com `demo: true`; (3) lucro calculado por `entry × payout × resultado`, respeitando `profitEdited`; (4) limites de risco nunca bloqueiam em silêncio, pedem confirmação explícita; (5) toda ação em lote usa `mutateWithUndo` para permitir desfazer; (6) formatação sempre pelos helpers de `lib/format.ts`; (7) pt-BR em toda a interface; (8) `npm run build` (`tsc --noEmit && vite build`) precisa passar antes de concluir qualquer tarefa.
>
> Estrutura: `src/types.ts` (modelo), `src/lib/*` (cálculo puro, importação, exportação, ferramentas de dia), `src/state/store.tsx` (estado global), `src/components/*` (UI), `src/pages/*` (11 módulos), `src/styles.css` (design system com variáveis CSS).

---

## 14. Onde está a cópia atual

- Repositório local: `/home/user/agency-agents/trading-platform`
- Branch: `arena/575a501a-agency-agents` @ `962ffe5`
- Pacote autossuficiente para levar embora: `trading-platform-handoff.zip` (código-fonte + este documento + README, sem `node_modules`/`dist`)
