# Etapa 1 — Angular 22, Node 24 e correções de dependências

Estratégia: ⬆️ Replatform · Branch `modernization/angular-22` · Início 2026-12-23T12:08:49-05:00 · Fim 2026-12-23T15:12:00-05:00 (tempo de relógio, inclui esperas de e2e de ~7 min por execução).

## O que mudou

| Item                                                         | Antes          | Depois                                            |
| ------------------------------------------------------------ | -------------- | ------------------------------------------------- |
| Node (`engines`, CI `lint.yml` e `playwright.yml`, `.nvmrc`) | ≥ 20.11.1 / 20 | ^24.15.0 / 24                                     |
| Angular (`@angular/*`, CLI, build)                           | 20.3.9         | 22.3.4 (CLI/build 22.3.2)                         |
| `@rx-angular/cdk` / `template`                               | 20.0.0         | 22.1.0 / 22.0.1                                   |
| `@analogjs/vite-plugin-angular`                              | ^1.22.4        | ^3.2.1 (exigido pelo `ng update`)                 |
| TypeScript                                                   | ~5.9.3         | ~6.0.3 (puxado pelo Angular 22)                   |
| Lockfile                                                     | —              | `npm audit fix` (minimatch, picomatch, ws, yaml…) |

Ajustes de código (todos neutros em comportamento):

- `ng update` 21: `provideZoneChangeDetection()` em `src/main.ts` (mantém zone.js, pois o 21 vira zoneless por padrão); `lib` removido de `tsconfig.json`.
- `ng update` 22: `ChangeDetectionStrategy.Eager` em 16 componentes (preserva o comportamento pré-22); `withXhr()` em `app.config.ts` (mantém o backend XHR); `$safeNavigationMigration()` em `article.component.html`; diagnósticos estendidos suprimidos em `tsconfig.app.json`.
- `tsconfig.json`: `baseUrl` removido (obsoleto no TS 6; nenhum import dependia dele).
- `src/test-setup.ts`: removida a chamada `initTestEnvironment` duplicada (os specs já a fazem em `beforeAll`; com o plugin Analog 3 os módulos são compartilhados e a segunda chamada falhava).
- Docs: `docs/architecture/overview.md` e `.github/agentic/project.md` (versões).

## Verificações

| Verificação             | Antes (Node 24, Angular 20)                                                               | Depois                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `npm ci`                | ✅                                                                                        | ✅                                                                     |
| `npm test` (Vitest)     | ✅ 180/180                                                                                | ✅ 180/180                                                             |
| `npm run build`         | ✅                                                                                        | ✅                                                                     |
| `npm run test:e2e`      | ❌ 22 falhas, 20 ok, 1 ignorado                                                           | ❌ 21 falhas, 21 ok, 1 ignorado (execução 1)                           |
| `npm run test:e2e` (2ª) | —                                                                                         | ❌ mesmas 21 falhas (execução 2)                                       |
| `npm run format:check`  | ⚠️ falha em 70 arquivos (inclui arquivos não tocados: `src/index.html`, `src/styles.css`) | ⚠️ idem, 70 arquivos; não verificado no commit-base com checkout limpo |
| `npm audit`             | 8 críticos / 97 altos / 58 médios / 6 baixos (brief, OSV)                                 | 7 médios, 0 altos, 0 críticos                                          |

**Decisões do usuário (2026-12-23, pós-etapa):**

1. **e2e: baseline conhecido aceito**, investigar depois. As 21 falhas conhecidas: `articles.spec.ts` (31, 49, 70, 143, 168, 190), `comments.spec.ts` (30, 37, 48, 64, 78, 101, 108, 117), `navigation.spec.ts` (60, 106, 134, 155, 192, 209), `social.spec.ts` (109). Não bloqueia o `done`.
2. **Formatação:** commit separado `style: apply prettier`; depois dele `format:check` ✅, `npm test` ✅ 180/180, `npm run build` ✅ (11 arquivos com mudança real; o restante era só fim de linha CRLF do Windows).
3. **Navegadores:** sem requisito; `.browserslistrc` alinhado ao suporte do Angular 22 (últimas 2 Chrome, 1 Firefox, 2 Edge, 2 Safari, 2 iOS, Firefox ESR). Build sem o aviso de navegadores e `npm test` ✅ 180/180. Efeito: o CSS/JS gerado deixa de mirar navegadores antigos.

> [!WARNING]
> O e2e **não está verde**, nem antes nem depois. As falhas são as mesmas (conjunto idêntico nas duas execuções após a migração; o baseline tinha 1 a mais, `social.spec.ts:129`, que passou depois). São testes que criam artigos/comentários na API pública `api.realworld.show` (`articles`, `comments`, `navigation`, `social`); a API respondia 200 em leitura. A causa não foi investigada: não há evidência de regressão da migração, mas a prova de paridade e2e fica **parcial** (21 testes ok nos dois estados).

## Vulnerabilidades restantes

7 moderadas, todas na cadeia `@rx-angular/cdk` → `ng-morph` → `ts-morph`/`@ts-morph/common`/`multimatch` → `minimatch` (ReDoS). Sem correção sem `--force` (que seria um downgrade/quebra). É código de schematics, fora do bundle do navegador (não verificado no bundle gerado).

## Fora do previsto e diferenças com o brief

- O brief não previu: troca do plugin Analog 1 → 3, TypeScript 6 (`baseUrl`), migrações `Eager`/`withXhr`, e o ajuste do `test-setup`.
- Escopo: 28 arquivos previstos; real: ~27 arquivos alterados desde o commit do brief (`git diff --shortstat`: 27 arquivos; lockfile dominante).
- `ng update` do schematic `@rx-angular` falhou ("exports is not defined in ES module scope") depois das migrações do Angular; versões ficaram corretas, nenhuma migração rx-angular aplicada (não verificado se existia alguma).
- Aviso de build: o `browserslist` do projeto inclui navegadores fora do suporte do Angular 22 (chrome 109/112, samsung, etc.). Requisito de navegadores do brief: não declarado; decisão da equipe.
- Node 24.24.0 instalado manualmente na pasta do nvm (o `nvm install` não produziu saída nem instalou); usado via PATH.
- O `playwright.config.ts` usa reporter `html`, que abre servidor e trava a execução local; usei `--reporter=list` e `PLAYWRIGHT_HTML_OPEN=never` (config não alterada).

## Sem IA (estimado) / Avec IA (mesuré)

Sem IA (estimado): 2 pessoas-dia (1–4). Com IA (medido): ~3 h de relógio (12:08 → 15:12), das quais ~30 min foram esperas de e2e. Créditos: gravados no próximo `record-usage.mjs`, depois do fim da sessão.

## As-built

Atualizados: `docs/architecture/overview.md` (versões Angular e Node). Módulos com mudanças só de metadados de componente não tiveram overview refeita.

## Nota de melhoria

1. Verificar `engines` do CLI-alvo e a compatibilidade do plugin de teste (Analog) já na avaliação evitaria duas paradas e o ajuste do `test-setup`.
2. O guia Replatform deveria pedir um baseline do e2e **duas vezes** antes da migração e registrar o conjunto de falhas, para provar paridade quando o oráculo já está vermelho.
3. A ficha TypeScript deveria citar `nvm` do Windows (instalação silenciosa/sem elevação) e o reporter html do Playwright que trava execuções não interativas.
