# Modernização — Conduit (angular-realworld-example-app)

> Brief redigido em 2026-12-23 com gologic-modernization-intake, commit `8e67bef`. Descreve a decisão, não o plano detalhado: cada etapa do roteiro tem seu próprio plano.

## Portrait atual

| Aspecto                | Constatação                                                                      | Prova                                          |
| ---------------------- | -------------------------------------------------------------------------------- | ---------------------------------------------- |
| Linguagem e runtime    | TypeScript 5.9, Node ≥ 20.11 (CI em Node 20)                                     | `package.json`, `.github/workflows/lint.yml`   |
| Frameworks             | Angular 20.3.9 (standalone, rotas lazy), RxJS 7, `@rx-angular/*` 20, zone.js     | `package.json`, `src/app/app.routes.ts`        |
| Front-end              | SPA única, 13 rotas, 18 telas/componentes                                        | `src/app/`                                     |
| Dados                  | Nenhum back-end próprio; API externa `api.realworld.show`, JWT em localStorage   | `src/app/core/interceptors/api.interceptor.ts` |
| Build, CI, implantação | 2 workflows (Prettier, Playwright); nenhum Dockerfile/IaC/pipeline de deploy     | `.github/workflows/`                           |
| Testes e contratos     | 6 specs Vitest (serviços) + 6 specs e2e Playwright                               | `src/**/*.spec.ts`, `e2e/`                     |
| Tamanho                | 54 arquivos, 1 774 linhas (ts 1 331, html 443); testes 16 arquivos, 2 542 linhas | `measure.mjs`                                  |

Sinais de obsolescência: Angular 20 e Node 20 fora de suporte (ver Infraestrutura); nenhuma API legada detectada.
Repositórios da aplicação: apenas este (`8e67bef`, medido). A API é externa e fora de escopo.
Inventário: nenhum. Plataforma alvo: não informada (servidor/contêiner próprio, "docker básico", segundo a equipe).

## Arquitetura atual e escopo

```mermaid
flowchart LR
  users([Usuários]) --> spa["Angular 20.3.9<br/>1 774 linhas · 13 rotas"]:::upgrade
  spa -.->|implantado em| host["Servidor/contêiner próprio<br/>não descrito no repo (UNVERIFIED)"]:::new
  spa -.-> api["API externa<br/>api.realworld.show"]
  classDef upgrade fill:#fff8e1,stroke:#b7950b,stroke-dasharray:2 2
  classDef new fill:#e3f2fd,stroke:#1565c0,stroke-dasharray:4 3
```

Amarelo pontilhado: atualizado; azul pontilhado: novo (Docker). A hospedagem foi acrescentada à mão a partir da resposta da equipe e não é verificável no código.

| Módulo                         | Arquivos | Linhas | Impacto     | Complexidade | Pontos | Etapa |
| ------------------------------ | -------- | ------ | ----------- | ------------ | ------ | ----- |
| features                       | 18 de 27 | 877    | atualização | 0,76         | 2      | 1     |
| core                           | 9 de 15  | 223    | atualização | 1            | 0,8    | 1     |
| (build e configuração)         | 1        | 61     | atualização | 1            | 0,2    | 1     |
| shared, (raiz), (fora da raiz) | 12       | 209    | inalterado  | —            | 0      | —     |
| Docker (novo)                  | —        | ~60    | novo        | —            | 1      | 2     |

## Escopo

- **Tamanho: S** — 3 pontos (2–6) para o Replatform, 1 ponto (1–2) para o Rehost; confiança baixa (não calibrada). A borda superior foi ampliada em 15 % por 1 incógnita alta aberta.
- Tocado: 28 arquivos, 1 161 linhas; novo: cerca de 60 linhas (Docker).
- Unidades de trabalho: 18 telas/componentes, 13 rotas front-end.
- Cálculo e medidas: `docs/modernization/metrics.json` (commit `8e67bef`). Pacotes da atualização (`--upgrade-api`): `@angular/common`, `core`, `forms`, `platform-browser`, `platform-browser-dynamic`, `router`, `@rx-angular/template`. Não contado: ajustes de CI, README.

## Infraestrutura

| Componente | Versão | Fim de suporte                      | Onde                         |
| ---------- | ------ | ----------------------------------- | ---------------------------- |
| Node.js    | 20     | ❌ passado (2026-04-30); última: 26 | `.github/workflows/lint.yml` |
| Angular    | 20.3.9 | ❌ passado (2026-11-28); última: 22 | `package.json`               |

Descrito no repositório: 2 pipelines GitHub Actions. Ausente: qualquer descrição de implantação (conteneur, IaC, manifestos, scripts); a equipe diz que roda em servidor/contêiner próprio, o que não está no repo (UNVERIFIED).

## Segurança

Avisos conhecidos (OSV.dev; Dependabot desativado no repositório) em `8e67bef`: **8 críticos, 97 altos, 58 médios, 6 baixos**, dos quais 34 altos, 15 médios e 2 baixos em dependências de runtime. Principais:

| Sev. máx. | Pacote                                                  | Versão | Corrige tudo | Avisos    | Escopo  |
| --------- | ------------------------------------------------------- | ------ | ------------ | --------- | ------- |
| HIGH      | `@angular/common`                                       | 20.3.9 | 20.3.34      | 8         | runtime |
| HIGH      | `@angular/core`                                         | 20.3.9 | 20.3.28      | 8         | runtime |
| HIGH      | `@angular/compiler`                                     | 20.3.9 | 20.3.28      | 7         | runtime |
| HIGH      | `@angular/router`                                       | 20.3.9 | 20.3.33      | 2         | runtime |
| HIGH      | `fast-uri`, `brace-expansion`, `minimatch`, `picomatch` | vários | vários       | 26        | runtime |
| CRITICAL  | `vite`, `vitest`, `tar`, `cross-spawn`…                 | vários | vários       | 7 pacotes | dev     |

Não coberto: dependências transitivas sem lockfile, código, segredos, imagens. Detalhe: `docs/modernization/vulnerabilities.json`.

## Cenário escolhido

**Roteiro Replatform → Rehost.** Replatform ⬆️ (Angular 20 → 22, Node 20 → 24) porque o framework e o runtime estão fora de suporte, com avisos altos em pacotes de runtime e um caminho de atualização oficial (`ng update`); Rehost 📦 (contêiner Docker) porque a hospedagem é em contêiner e o repositório não tem Dockerfile. Reescrever não se justifica: o código já usa standalone, rotas lazy e controle de fluxo moderno.
Cenários descartados: Refactor (signals/zoneless/`inject()`) — benefício de manutenção, sem urgência; Rebuild — sem sinal que o justifique.

## Alvo

Angular 22, Node 24 LTS, dependências corrigidas; depois imagem Docker multi-stage (build Node, servir estáticos com nginx e fallback SPA como `src/_redirects`). Não muda: API externa, rotas, UI, comportamento.

Não há quebra catalogada: `breaking-changes.json` não cobre Angular. A lista de APIs a migrar vem de `compat.mjs` e do guia de migração (`ng update`), **a confirmar**.

| Dependência                                          | Atual  | Com o alvo | Versão | Arquivos |
| ---------------------------------------------------- | ------ | ---------- | ------ | -------- |
| `@angular/core`                                      | 20.3.9 | nova major | 22.x   | 36       |
| `@angular/common`                                    | 20.3.9 | nova major | 22.x   | 23       |
| `@angular/router`                                    | 20.3.9 | nova major | 22.x   | 21       |
| `@angular/forms`                                     | 20.3.9 | nova major | 22.x   | 4        |
| `@angular/platform-browser` (+ `-dynamic`)           | 20.3.9 | nova major | 22.x   | 2 (+7)   |
| `@angular/animations`, `compiler`, `@rx-angular/cdk` | 20.x   | nova major | 22.x   | 0        |
| `@rx-angular/template`                               | 20.0.0 | nova major | 22.0.0 | 1        |

Compatíveis: `marked`, `rxjs`, `tslib`, `zone.js`. Fonte: `docs/modernization/compatibility.json`. Uma nova major tem suas próprias quebras.

## Prova de paridade

Oráculo: specs Vitest dos serviços e e2e Playwright (`npm test`, `npm run test:e2e`; o e2e depende da API pública). Estado: existe; sem testes de componentes. Desvios permitidos: nenhum.

## Divisão e virada

Virada: de uma vez (SPA única, sem back-end próprio).

1. Atualização Angular 22 + Node 24 + correções de dependências.
2. Contêiner Docker.

## Roteiro

| #   | Etapa                                           | Cenário       | Escopo      | Sem IA (estimado) | Depende de | Execução                  |
| --- | ----------------------------------------------- | ------------- | ----------- | ----------------- | ---------- | ------------------------- |
| 1   | Angular 22, Node 24 e correções de dependências | ⬆️ Replatform | S, 3 pontos | 2 d-p (1–4)       | —          | posto (agentes da sessão) |
| 2   | Conteneurizar (em obras)                        | 📦 Rehost     | S, 1 ponto  | 1 d-p (0,5–2)     | 1          | posto (agentes da sessão) |

A etapa 2 está em obras (Rehost é trabalho em andamento na Gologic) e bloqueada pela plataforma alvo. Estimativas sem IA são minhas (medida + experiência), não da equipe.

## Riscos

- Angular 20 e Node 20 fora de suporte; os avisos altos em `@angular/core/common/router` só se corrigem subindo de versão — mitigação: etapa 1.
- Nova major Angular 22 com quebras próprias não catalogadas — mitigação: `ng update`, Vitest e e2e a cada passo.
- Testes e2e dependem da API pública (instabilidade externa) — mitigação: rodar duas vezes antes de concluir.
- Sem testes de componentes (só serviços) — mitigação: e2e como rede de segurança.
- Implantação não descrita; ambiente construído à mão — mitigação: etapa 2 descreve em código.

## Registro das incógnitas

| Incógnita                                                    | Peso  | Fonte                       | Estado | Quem responde            |
| ------------------------------------------------------------ | ----- | --------------------------- | ------ | ------------------------ |
| Plataforma alvo do Docker (registry, ambientes)              | alto  | equipe (resposta em branco) | aberto | equipe de infraestrutura |
| Versão de Node usada em produção e como o SPA é servido hoje | médio | repositório não mostra      | aberto | equipe                   |
| Quebras do Angular 22 sobre este código                      | médio | catálogo não cobre          | aberto | resolvido na etapa 1     |

## Perguntas abertas

- **Bloqueante para a etapa 2**: plataforma alvo do Docker (registry de imagens, ambientes, nginx ou outro servidor) — equipe de infraestrutura.
- Versão de Node em produção — equipe.

## Próxima etapa

Etapa 1 (Replatform), executada pelo agente `gologic-modernization` em modo de execução, a partir de `roadmap.json`.
