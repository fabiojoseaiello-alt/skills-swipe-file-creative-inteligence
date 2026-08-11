# Creative Intelligence Workflow

Workflow modular de skills para transformar evidências competitivas públicas em benchmark criativo, diagnóstico estratégico, plano de testes e uma experiência navegável.

Este repositório não entrega apenas um relatório ou um site. Ele padroniza a esteira completa: define o problema, delimita concorrentes, coleta e preserva evidências, processa imagens e vídeos, produz uma leitura estratégica, constrói o swipe file interativo e audita a entrega final.

Se esta é a sua primeira execução, comece pela skill [`geral-creative-intelligence-maestro`](./geral-creative-intelligence-maestro/SKILL.md). Ela coordena todas as demais.

## O que você consegue produzir

Ao concluir o workflow, você terá:

- briefing e escopo auditáveis;
- registro de concorrentes com origem e papel competitivo;
- inventário rastreável de anúncios e assets;
- payloads brutos, logs, parâmetros e exclusões documentadas;
- imagens e vídeos deduplicados por conteúdo;
- transcrições, hooks iniciais, frames e folhas de contato;
- benchmark quantitativo e leitura dos códigos visuais;
- dossiês por player e comparação cliente versus mercado;
- plano de ação criativo e arquitetura de testes;
- Creative Intelligence Room ou swipe file navegável;
- build, pacote offline, auditoria, capturas e manifesto de entrega.

## Visão geral do workflow

```mermaid
flowchart TD
    A[0. Maestro: auditar o projeto] --> B[1. Descoberta e escopo]
    B --> C[2. Coleta rastreável]
    C --> D[3. Processamento audiovisual]
    D --> E[4. Diagnóstico e direção criativa]
    E --> F{Experiência navegável é necessária?}
    F -- Sim --> G[5. Experiência]
    F -- Não --> H[6. QA e entrega]
    G --> H
    H --> I{Deploy autorizado?}
    I -- Sim --> J[Publicar e executar smoke test]
    I -- Não --> K[Entregar build e pacote offline]
    J --> L[Encerramento e próxima atualização]
    K --> L
    D -- Asset ausente ou corrompido --> C
    E -- Evidência insuficiente --> C
    H -- Falha de dados --> C
    H -- Falha metodológica --> E
    H -- Falha de interface --> G
```

O fluxo é modular. Um projeto novo percorre todas as etapas. Uma atualização pode retomar da coleta; uma nova leitura dos mesmos dados pode retomar do diagnóstico; uma correção visual pode ir diretamente para experiência e QA.

## As sete skills

| Ordem | Skill | Responsabilidade principal | Saída decisiva |
|---|---|---|---|
| 0 | [`maestro`](./geral-creative-intelligence-maestro/SKILL.md) | Auditar o estado, orquestrar gates e controlar retomadas | `project.json` e `status.md` atualizados |
| 1 | [`descoberta`](./geral-creative-intelligence-descoberta/SKILL.md) | Converter uma intenção em escopo pesquisável | Briefing, escopo e registro competitivo |
| 2 | [`coleta`](./geral-creative-intelligence-coleta/SKILL.md) | Buscar e preservar evidências rastreáveis | Inventários, assets, payloads e logs |
| 3 | [`processamento`](./geral-creative-intelligence-processamento/SKILL.md) | Transformar mídia bruta em evidência comparável | Índice criativo, transcrições e frames |
| 4 | [`diagnóstico`](./geral-creative-intelligence-diagnostico/SKILL.md) | Converter a base em decisões e testes | Benchmark, dossiês e plano criativo |
| 5 | [`experiência`](./geral-creative-intelligence-experiencia/SKILL.md) | Construir o swipe file ou data room navegável | App, dataset gerado e build local |
| 6 | [`QA e entrega`](./geral-creative-intelligence-qa-entrega/SKILL.md) | Auditar dados, narrativa, interface e pacote | Auditoria, build aprovado e manifesto |

## Instalação

Cada diretório `geral-creative-intelligence-*` é uma skill autocontida. Copie os sete diretórios para a pasta de skills do agente utilizado.

### Codex e agentes compatíveis

Copie para:

```text
<projeto>/.agents/skills/
```

### Claude Code

Copie para:

```text
<projeto>/.claude/skills/
```

### Instalação manual

1. Clone ou baixe este repositório.
2. Localize os sete diretórios que começam com `geral-creative-intelligence-`.
3. Copie todos para o diretório de skills do seu agente.
4. Reinicie a sessão do agente se ele não recarregar skills automaticamente.
5. Confirme que `geral-creative-intelligence-maestro` aparece no catálogo.

Instale o conjunto completo. O maestro referencia os outros seis módulos e depende de seus contratos de saída.

## Pré-requisitos por etapa

Nem toda ferramenta é obrigatória em todos os projetos.

| Recurso | Quando é necessário |
|---|---|
| Acesso às fontes públicas | Sempre |
| Apify | Quando a coleta usar um Actor autorizado |
| Firecrawl | Quando sites precisarem de leitura estruturada |
| FFmpeg | Metadados, frames, pôsteres e otimização de vídeo |
| Transcritor, como `faster-whisper` | Quando houver fala nos criativos |
| Node.js e gerenciador de pacotes | Quando houver Creative Intelligence Room |
| Vite e TypeScript | Stack padrão sugerida para a experiência |
| Identidade visual oficial | Quando a interface precisar refletir a marca |

Credenciais e operações pagas só devem ser usadas com autorização. O workflow nunca exige que uma chave seja colada na conversa.

## Início rápido

### 1. Crie ou escolha a pasta do projeto

O workflow gerará uma pasta `creative-intelligence/` dentro do projeto. Não execute a coleta em uma pasta de outro cliente nem reutilize credenciais de um contexto legado.

### 2. Inicie pelo maestro

Use um pedido como:

```text
Use geral-creative-intelligence-maestro.

Quero analisar os criativos dos concorrentes de [categoria], no mercado [região],
para decidir [decisão]. A entrega deve incluir [relatório / swipe file / sala interativa].
Antes de qualquer API paga, informe o escopo e o possível custo.
```

Se já houver trabalho anterior, acrescente:

```text
Audite primeiro o estado atual e retome do último gate válido.
Não repita downloads ou processamento que possam ser reutilizados.
```

### 3. Responda somente ao que for bloqueante

O agente deve procurar informações no contexto disponível antes de perguntar. Lacunas que não alterem a decisão podem ser registradas como premissas. Lacunas que invalidem o objetivo devem bloquear o avanço.

### 4. Aprove os pontos que alteram escopo ou custo

Os principais pontos de decisão são:

- quais concorrentes entram no núcleo prioritário;
- quais fontes e canais serão usados;
- se referências descobertas durante a pesquisa ampliarão o escopo;
- se uma API paga pode ser executada;
- se a experiência web é necessária;
- se o deploy está autorizado.

## Execução guiada, skill por skill

### Etapa 0 — Maestro

Arquivo: [`geral-creative-intelligence-maestro/SKILL.md`](./geral-creative-intelligence-maestro/SKILL.md)

#### O que faz

O maestro não substitui os outros módulos. Ele audita o projeto, escolhe o ponto de entrada, chama cada skill na ordem correta, valida os gates e mantém o estado da execução.

#### Passo a passo

1. Localize o projeto e leia suas instruções locais.
2. Verifique se já existe `creative-intelligence/`.
3. Leia o [contrato do workflow](./geral-creative-intelligence-maestro/references/contrato-do-workflow.md).
4. Consulte o [fluxograma operacional](./geral-creative-intelligence-maestro/references/fluxograma.md).
5. Classifique a situação como projeto novo, atualização, novo diagnóstico ou correção de experiência/QA.
6. Crie ou atualize `project.json` e `status.md`.
7. Execute somente os gates necessários.
8. Atualize o estado após cada handoff.

#### Saída esperada

- ponto de entrada definido;
- gates necessários identificados;
- premissas, bloqueios e caminhos registrados;
- próxima ação inequívoca.

#### Gate

O maestro pode seguir quando outra pessoa consegue entender o estado do projeto lendo `project.json`, `status.md` e os handoffs, sem depender da memória de quem executou.

---

### Etapa 1 — Descoberta e escopo

Arquivo: [`geral-creative-intelligence-descoberta/SKILL.md`](./geral-creative-intelligence-descoberta/SKILL.md)

#### O que faz

Transforma um pedido amplo em uma pergunta estratégica pesquisável. Evita comparar marcas erradas, misturar regiões ou coletar dados que não apoiam nenhuma decisão.

#### Entradas

- objetivo comercial;
- marca e oferta analisadas;
- categoria, público, região e canais;
- concorrentes inicialmente citados;
- documentos e pesquisas anteriores;
- prazo, audiência e formato da entrega;
- fontes e acessos autorizados.

#### Passo a passo

1. Complete a frase: **"Ao final, esta entrega permitirá decidir..."**
2. Defina mercado, região, categoria, janela do snapshot e canais.
3. Registre o cliente em foco como `baseline`.
4. Separe concorrentes confirmados como `priority`.
5. Adicione referências analíticas como `expanded`, sempre com origem e justificativa.
6. Coloque players ainda não comprovados em `watchlist`.
7. Registre homônimos, fornecedores e mercados incompatíveis como `excluded`; não os apague da trilha de auditoria.
8. Valide URLs oficiais, aliases e páginas sociais.
9. Defina o que conta como anúncio válido, como ocorrerá a deduplicação e quais métricas não estarão disponíveis.
10. Planeje fonte principal, fallback, credencial, risco, limite e saída esperada.

#### Onde encontrar concorrentes e referências ampliadas

Comece pelas fontes entregues pelo cliente: briefing, onboarding, documentos comerciais, pesquisas anteriores e concorrentes citados em reuniões. Depois valide cada nome por site oficial, presença regional, categoria, oferta e páginas de anúncio.

Referências ampliadas podem surgir de:

- players recorrentes nas bibliotecas de anúncios da categoria;
- marcas que disputam o mesmo público, promessa ou ocasião de compra;
- referências aspiracionais com códigos criativos relevantes;
- buscas por categoria, problema, solução e região;
- links e perfis relacionados encontrados nos sites oficiais.

Descobrir um player não autoriza ampliar automaticamente a coleta. Registre-o como `expanded` ou `watchlist` e explique por que ele é relevante.

#### Arquivos gerados

Em `01-descoberta/`:

- `briefing.md`;
- `scope.json`;
- `concorrentes.csv`;
- `source-plan.md`;
- `handoff.json`.

#### Gate

Avance somente quando objetivo, papéis competitivos, recorte, critérios, fontes e limitações estiverem explícitos. Se uma informação ausente mudar materialmente a pesquisa, pare e solicite a decisão.

---

### Etapa 2 — Coleta rastreável

Arquivo: [`geral-creative-intelligence-coleta/SKILL.md`](./geral-creative-intelligence-coleta/SKILL.md)

#### O que faz

Busca sites, páginas oficiais, anúncios e mídias, preservando origem, parâmetros, payload bruto, logs, erros e decisões de inclusão. O objetivo é tornar a base reproduzível, não apenas baixar arquivos.

#### Entradas

- `scope.json`;
- `concorrentes.csv`;
- `source-plan.md`;
- autorizações e credenciais necessárias;
- snapshot e limites definidos na descoberta.

#### Passo a passo

1. Confirme domínio, página oficial e aliases de cada player.
2. Classifique a correspondência como `official`, `probable`, `ambiguous` ou `excluded`.
3. Escolha a fonte mais direta e o menor escopo capaz de responder à pergunta.
4. Confirme credencial, limite e potencial de custo antes de executar.
5. Salve input, parâmetros, timestamp, versão do coletor, run ID e dataset ID.
6. Preserve o payload bruto antes de normalizar.
7. Normalize ID, página, copy, headline, descrição, CTA, datas, status, país, plataforma, formato e URLs.
8. Baixe as mídias enquanto as URLs estiverem válidas.
9. Registre caminho local, bytes, MIME type, hash e erros.
10. Exclua falsos positivos das métricas sem apagá-los da base bruta.
11. Consolide contagens brutas, incluídas e excluídas.

#### Configuração segura das APIs

Use somente estas variáveis:

```text
APIFY_API_TOKEN
FIRECRAWL_API_KEY
```

Nunca grave valores em skills, scripts, JSONs, logs, screenshots ou commits. Consulte:

- [Configuração segura](./geral-creative-intelligence-coleta/references/configuracao-segura.md)
- [Setup da Apify](./geral-creative-intelligence-coleta/references/setup-apify.md)
- [Setup do Firecrawl](./geral-creative-intelligence-coleta/references/setup-firecrawl.md)
- [Troubleshooting](./geral-creative-intelligence-coleta/references/troubleshooting.md)

Para Apify, valide a conta antes de executar um Actor, revise schema e preço, faça um teste com um player e preserve `runId` e `defaultDatasetId`. Para Firecrawl, escolha entre `scrape`, `map`, `crawl`, `search` ou `extract` pelo menor escopo necessário; um teste real pode consumir crédito.

Não contorne login, CAPTCHA, paywall, bloqueio técnico ou restrição de acesso.

#### Arquivos gerados

Em `02-coleta/`:

- `source-index.json`;
- `collection-log.json`;
- `raw/<fonte>/<run-id>/`;
- `concorrentes/<slug>/inventario-ads.json`;
- `concorrentes/<slug>/inventario-ads.csv`;
- `concorrentes/<slug>/assets/`;
- `concorrentes/<slug>/coleta-resumo.json`;
- `handoff.json`.

#### Gate

Avance quando bruto e normalizado estiverem ligados, snapshot e parâmetros estiverem registrados, falsos positivos estiverem justificados, erros estiverem visíveis e a coleta puder ser retomada sem duplicar tudo.

---

### Etapa 3 — Processamento audiovisual

Arquivo: [`geral-creative-intelligence-processamento/SKILL.md`](./geral-creative-intelligence-processamento/SKILL.md)

#### O que faz

Converte imagens e vídeos brutos em uma base analisável. Separa anúncio, arquivo e conteúdo único; extrai metadados, transcrições, hooks, frames e classificações.

#### Entradas

- inventários de anúncios;
- assets locais e URLs originais;
- taxonomia e limiares do escopo;
- data do snapshot.

#### Passo a passo

1. Calcule SHA-256 de cada arquivo.
2. Agrupe conteúdos idênticos sem perder os IDs de anúncio associados.
3. Separe `raw_ads`, `unique_assets`, `unique_content_assets`, `unique_videos` e `unique_content_videos`.
4. Registre tipo, bytes, duração, dimensões, orientação, codec e presença de áudio.
5. Transcreva a fala com segmentos temporais e capture os primeiros cinco segundos.
6. Diferencie `sem faixa de áudio`, `sem fala detectável` e `erro de transcrição`.
7. Extraia frames em 0, 1 e 3 segundos, ajustando vídeos curtos.
8. Gere pôsteres e folhas de contato por player.
9. Classifique frente, formato, perfil de áudio, hook, mensagem e ciclo por regras versionadas.
10. Preserve progresso por asset e reprocesse somente arquivos novos ou inválidos.

Se o escopo não definir outro limiar, o ciclo observado pode ser classificado assim:

- até 14 dias: `teste`;
- 15 a 29 dias: `maturacao`;
- 30 a 89 dias: `longevo`;
- 90 dias ou mais: `veterano`.

Esses rótulos descrevem idade observada. Não comprovam performance.

#### Arquivos gerados

Em `03-processamento/`:

- `creative-index.json`;
- `processing-summary.json`;
- `concorrentes/<slug>/asset-deduplicacao.json`;
- `concorrentes/<slug>/transcricoes/transcricoes-analiticas.json`;
- `concorrentes/<slug>/frames/`;
- `concorrentes/<slug>/folhas-de-contato/`;
- `handoff.json`.

#### Gate

Avance quando cada análise puder voltar ao anúncio e ao arquivo de origem, as diferentes contagens estiverem separadas, cobertura e erros estiverem quantificados e uma reexecução não duplicar resultados.

---

### Etapa 4 — Diagnóstico e direção criativa

Arquivo: [`geral-creative-intelligence-diagnostico/SKILL.md`](./geral-creative-intelligence-diagnostico/SKILL.md)

#### O que faz

Transforma inventários e mídias processadas em uma leitura executiva. Conecta padrões quantitativos, códigos visuais e hooks a oportunidades e testes executáveis.

#### Entradas

- escopo e registro competitivo;
- inventários incluídos e excluídos;
- `creative-index.json`;
- cobertura, erros e taxonomia;
- dados internos, somente quando autorizados e mantidos em camada separada.

#### Passo a passo

1. Calcule anúncios brutos, incluídos e excluídos por player.
2. Calcule assets, conteúdos únicos, vídeos, cobertura de transcrição e distribuições.
3. Analise sujeito, cenário, abertura visual, presença humana, prova, transformação, texto, ritmo, montagem e coerência com o CTA.
4. Produza um dossiê por player com tamanho da amostra, padrões, evidências e ressalvas.
5. Compare o cliente com o mercado usando os mesmos critérios públicos.
6. Separe forças, lacunas, territórios saturados, oportunidades e ativos proprietários.
7. Defina territórios, públicos, hooks, estruturas, provas, variações e sprint de produção.
8. Construa uma arquitetura de testes compatível com orçamento e capacidade.
9. Selecione evidências para a experiência e registre `selection_reason`.

#### Linguagem obrigatória de evidência

- **Observado:** aparece diretamente na fonte.
- **Calculado:** deriva de uma regra explícita aplicada aos dados.
- **Inferido:** interpretação plausível que continua sendo hipótese.
- **Recomendado:** decisão proposta.
- **Não disponível:** a fonte não fornece o dado.

Permanência, repetição e volume público não comprovam ROAS, vendas, qualidade de lead ou aprovação do mercado.

#### Arquivos gerados

Em `04-diagnostico/`:

- `benchmark-metricas.json`;
- `benchmark-inventario.csv`;
- `diagnostico.md`;
- `dossies/<slug>.md`;
- `plano-de-acao-criativo.md`;
- `curadoria.json`;
- `metodologia-e-limitacoes.md`;
- `handoff.json`.

#### Gate

Avance quando as contagens puderem ser recalculadas, os códigos visuais tiverem evidências concretas, dados internos e públicos estiverem separados e o plano contiver execução, não apenas inspiração.

---

### Etapa 5 — Experiência navegável

Arquivo: [`geral-creative-intelligence-experiencia/SKILL.md`](./geral-creative-intelligence-experiencia/SKILL.md)

#### O que faz

Transforma o diagnóstico em uma Creative Intelligence Room, data room ou swipe file interativo. A interface conduz do panorama até a evidência e da evidência até a ação.

Esta etapa pode ser pulada quando um relatório e um dataset forem suficientes.

#### Entradas

- identidade e materiais oficiais;
- benchmark, curadoria, dossiês e plano de ação;
- metodologia e limitações;
- vídeos, pôsteres e transcrições;
- audiência e contexto de apresentação.

#### Passo a passo

1. Gere `generated-data.json` a partir da base analítica.
2. Nunca duplique contagens manualmente no HTML ou TypeScript.
3. Estruture hero, radar, biblioteca, dossiês, player, laboratório de hooks, diagnóstico, direção, plano e metodologia.
4. Garanta que toda conclusão relevante abra a evidência correspondente.
5. Extraia paleta, tipografia, logo, contraste e tom de materiais oficiais.
6. Converta decisões visuais em tokens e componentes documentados.
7. Otimize vídeos, gere pôsteres e carregue mídia sob demanda.
8. Implemente filtros reversíveis, modais acessíveis, teclado, foco, contraste e `prefers-reduced-motion`.
9. Teste a partir de 320 px e em ambiente de apresentação.
10. Gere build estático e pacote offline com caminhos relativos.

A stack padrão sugerida é Vite, TypeScript, CSS customizado, JSON gerado e assets locais otimizados. Frameworks adicionais devem existir por necessidade real, não por padrão.

#### Arquivos gerados

Em `05-experiencia/`:

- `app/`;
- script de geração de dados;
- `generated-data.json`;
- documentação do sistema visual;
- build local reproduzível;
- pacote offline preliminar;
- `handoff.json`.

#### Gate

Avance quando relatório e interface usarem o mesmo dataset, evidências forem navegáveis, identidade e responsividade estiverem implementadas, a metodologia estiver acessível e um comando reproduzir o build.

---

### Etapa 6 — QA, empacotamento e entrega

Arquivo: [`geral-creative-intelligence-qa-entrega/SKILL.md`](./geral-creative-intelligence-qa-entrega/SKILL.md)

#### O que faz

Fecha a cadeia entre dado, narrativa e interface. Audita contagens, rastreabilidade, metodologia, comportamento, apresentação visual, pacote offline e publicação.

#### Entradas

- handoffs anteriores;
- base analítica e dataset gerado;
- aplicação, build e assets;
- critérios de sucesso da descoberta.

#### Passo a passo

1. Compare as contagens da interface com os artefatos analíticos.
2. Valide IDs, relações anúncio–asset, schemas, caminhos, datas e razões de curadoria.
3. Procure segredos, caminhos privados e arquivos temporários.
4. Execute checagem de tipos, testes e build reproduzível.
5. Sirva o build final e capture erros de console, rede e arquivos ausentes.
6. Teste busca, filtros, ordenação, dossiês, mídia, links, estados vazios, teclado, foco e scroll.
7. Capture e inspecione desktop e mobile; gerar screenshots sem revisão não é QA.
8. Confirme snapshot, fontes, filtros, limitações, curadoria e separação entre dados públicos e internos.
9. Gere build, ZIP, pacote offline, README da entrega e manifesto.
10. Faça deploy somente com autorização explícita.
11. Depois do deploy, execute smoke test na URL final e registre timestamp, commit e status.

#### Critérios mínimos

- build sem erro;
- nenhuma imagem quebrada;
- nenhum caminho de mídia ausente entre itens curados;
- nenhum overflow horizontal nas larguras testadas;
- contagens coerentes com o dataset;
- dossiês e players funcionais;
- desktop e mobile inspecionados;
- ressalvas metodológicas visíveis;
- pacote offline executável;
- URL final validada, quando houver publicação.

#### Arquivos gerados

Em `06-entrega/`:

- `audit.json`;
- `capturas/`;
- `build/`;
- `pacote-offline/`;
- arquivos ZIP;
- `README.md` da entrega;
- `delivery-manifest.json`;
- `handoff.json` final.

#### Gate

A entrega termina quando o QA estiver aprovado e a forma de entrega estiver definida. Sem autorização de deploy, entregue build e pacote offline; isso não bloqueia o encerramento.

## Estrutura gerada no projeto

```text
creative-intelligence/
├── project.json
├── status.md
├── 01-descoberta/
│   ├── briefing.md
│   ├── scope.json
│   ├── concorrentes.csv
│   ├── source-plan.md
│   └── handoff.json
├── 02-coleta/
│   ├── source-index.json
│   ├── collection-log.json
│   ├── raw/<fonte>/<run-id>/
│   ├── concorrentes/<slug>/
│   │   ├── inventario-ads.json
│   │   ├── inventario-ads.csv
│   │   ├── assets/
│   │   └── coleta-resumo.json
│   └── handoff.json
├── 03-processamento/
│   ├── creative-index.json
│   ├── processing-summary.json
│   ├── concorrentes/<slug>/
│   │   ├── asset-deduplicacao.json
│   │   ├── transcricoes/
│   │   ├── frames/
│   │   └── folhas-de-contato/
│   └── handoff.json
├── 04-diagnostico/
│   ├── benchmark-metricas.json
│   ├── benchmark-inventario.csv
│   ├── diagnostico.md
│   ├── dossies/<slug>.md
│   ├── plano-de-acao-criativo.md
│   ├── curadoria.json
│   ├── metodologia-e-limitacoes.md
│   └── handoff.json
├── 05-experiencia/
│   ├── app/
│   ├── generated-data.json
│   ├── build/
│   └── handoff.json
└── 06-entrega/
    ├── audit.json
    ├── capturas/
    ├── build/
    ├── pacote-offline/
    ├── delivery-manifest.json
    ├── README.md
    └── handoff.json
```

Se o projeto já usa outra convenção, preserve-a e registre o mapeamento em `project.json`. Não mova arquivos apenas para forçar esta árvore.

## Contrato de handoff

Cada etapa termina com um `handoff.json` no formato:

```json
{
  "module": "nome-do-modulo",
  "status": "complete|partial|blocked",
  "started_at": "ISO-8601",
  "finished_at": "ISO-8601",
  "inputs": [],
  "outputs": [],
  "counts": {},
  "decisions": [],
  "assumptions": [],
  "warnings": [],
  "next_gate": "nome-do-proximo-gate"
}
```

- `complete`: o gate foi cumprido.
- `partial`: existe uma lacuna documentada, mas ela não invalida a decisão.
- `blocked`: uma condição concreta impede o avanço.

O `status.md` deve registrar o que foi concluído, caminhos das evidências, falhas, tentativas, decisões, premissas, próximo gate e bloqueios.

## Matriz de decisão e retornos

| Situação | Ação |
|---|---|
| Lacuna que não muda a decisão | Registre a premissa e siga como `partial` |
| Lacuna que invalida o objetivo | Registre `blocked` e solicite uma decisão |
| API falhou e existe fonte pública equivalente | Preserve o erro e use o fallback identificado |
| API falhou sem alternativa equivalente | Registre a cobertura incompleta e reavalie o objetivo |
| Novo concorrente apareceu | Coloque em `watchlist`; não amplie o escopo automaticamente |
| Asset está ausente ou corrompido | Retorne somente o item à coleta |
| Transcrição ou frame está inválido | Reprocesse somente o derivado afetado |
| Conclusão não tem evidência | Retorne ao inventário ou processamento |
| Interface diverge do dataset | Corrija o pipeline ou dado gerado |
| Deploy não foi autorizado | Entregue build e pacote offline |

Regra principal: retorne ao menor ponto capaz de corrigir a falha. Não reinicie toda a esteira por causa de um item isolado.

## Atualização incremental

Para atualizar um projeto existente:

1. Preserve o snapshot anterior.
2. Registre a nova data de coleta.
3. Reutilize runs quando parâmetros e snapshot forem compatíveis.
4. Baixe apenas assets novos ou ausentes.
5. Reutilize conteúdo por hash.
6. Reprocesse somente arquivos novos, corrompidos ou afetados por mudança de modelo/taxonomia.
7. Calcule o novo diagnóstico em camada separada.
8. Regenere `generated-data.json`.
9. Execute novamente o QA afetado.
10. Não sobrescreva a leitura histórica.

Prompt sugerido:

```text
Use geral-creative-intelligence-maestro para atualizar este projeto.
Audite o snapshot anterior, preserve o histórico e execute apenas coleta e processamento incrementais.
Mostre o que mudou antes de regenerar diagnóstico e experiência.
```

## Exemplo completo de execução

### Pedido

```text
Quero entender como redes de clínicas estão estruturando seus criativos de aquisição
e transformar o benchmark em um swipe file interativo para orientar o próximo sprint.
```

### Como o workflow deve responder

1. **Maestro:** cria o estado do projeto e identifica que a entrega precisa dos seis gates.
2. **Descoberta:** define região, especialidades, janela, canais, baseline, concorrentes prioritários, referências ampliadas e critérios.
3. **Coleta:** valida páginas, executa as fontes autorizadas, preserva payloads, normaliza anúncios, baixa mídias e documenta exclusões.
4. **Processamento:** deduplica assets, transcreve vídeos, extrai hooks e frames, classifica formatos e ciclos.
5. **Diagnóstico:** calcula o benchmark, descreve códigos visuais, cria dossiês, identifica lacunas e propõe testes.
6. **Experiência:** gera o dataset e constrói radar, biblioteca, dossiês, player, hooks, diagnóstico e plano.
7. **QA:** compara dados e interface, testa desktop/mobile, gera pacote offline e publica somente se houver autorização.

### O que não deve acontecer

- escolher concorrentes sem registrar a origem;
- tratar toda marca encontrada como concorrente prioritária;
- colar tokens na conversa ou no repositório;
- apagar falsos positivos em vez de documentá-los;
- contar nomes de arquivo como conteúdo único;
- afirmar performance com base apenas em permanência;
- digitar números manualmente na interface;
- publicar sem autorização;
- refazer todo o projeto quando um item puder ser corrigido isoladamente.

## Checklist de encerramento

Antes de considerar a entrega concluída, confirme:

- [ ] A decisão apoiada está clara.
- [ ] O snapshot, mercado, região e canais estão visíveis.
- [ ] Todo concorrente tem papel, origem e justificativa.
- [ ] Payloads brutos, logs e parâmetros foram preservados.
- [ ] Anúncios, assets e conteúdos únicos possuem contagens separadas.
- [ ] Toda conclusão relevante aponta para evidência.
- [ ] Observações, cálculos, inferências e recomendações estão diferenciados.
- [ ] O plano criativo contém testes executáveis.
- [ ] Relatório e interface usam a mesma base.
- [ ] Build, mídias, filtros, modais, teclado e responsividade foram testados.
- [ ] Limitações metodológicas aparecem na entrega.
- [ ] Nenhum segredo, caminho privado ou arquivo temporário entrou no pacote.
- [ ] O pacote offline funciona fora do ambiente de desenvolvimento.
- [ ] O deploy, quando existente, foi autorizado e validado.
- [ ] `status.md` e `delivery-manifest.json` informam como atualizar o projeto.

## Troubleshooting resumido

### A credencial não existe

Pare a fonte dependente, informe apenas o nome da variável ausente e siga o guia correspondente. Nunca solicite o valor na conversa.

### A API retornou erro

Registre endpoint, timestamp, status, request/run ID e mensagem sanitizada. Reduza o teste para um item. Repita somente falhas transitórias e consulte o [guia de troubleshooting](./geral-creative-intelligence-coleta/references/troubleshooting.md).

### O dataset veio vazio

Revise página, aliases, país, status, datas e schema. Registre `zero observado no snapshot`; não conclua ausência definitiva.

### Um vídeo não processou

Preserve o erro no asset, recupere novamente somente quando necessário e reprocesse o item. O lote válido não deve ser descartado.

### A interface mostra outra contagem

Interrompa o QA e corrija o pipeline que gera `generated-data.json`. Não ajuste o número manualmente na tela.

### O deploy não foi autorizado

Conclua a entrega com build estático, ZIP e pacote offline. Publicação é uma decisão separada.

## Referências do repositório

- [Maestro](./geral-creative-intelligence-maestro/SKILL.md)
- [Contrato do workflow](./geral-creative-intelligence-maestro/references/contrato-do-workflow.md)
- [Fluxograma operacional](./geral-creative-intelligence-maestro/references/fluxograma.md)
- [Descoberta](./geral-creative-intelligence-descoberta/SKILL.md)
- [Coleta](./geral-creative-intelligence-coleta/SKILL.md)
- [Configuração segura](./geral-creative-intelligence-coleta/references/configuracao-segura.md)
- [Setup da Apify](./geral-creative-intelligence-coleta/references/setup-apify.md)
- [Setup do Firecrawl](./geral-creative-intelligence-coleta/references/setup-firecrawl.md)
- [Troubleshooting da coleta](./geral-creative-intelligence-coleta/references/troubleshooting.md)
- [Processamento](./geral-creative-intelligence-processamento/SKILL.md)
- [Diagnóstico](./geral-creative-intelligence-diagnostico/SKILL.md)
- [Experiência](./geral-creative-intelligence-experiencia/SKILL.md)
- [QA e entrega](./geral-creative-intelligence-qa-entrega/SKILL.md)

## Princípios que não podem ser quebrados

- Use apenas fontes públicas, materiais fornecidos ou integrações autorizadas.
- Preserve o bruto e mantenha rastreabilidade até a fonte.
- Não invente dados para preencher lacunas.
- Não confunda sinais públicos com performance comercial.
- Não amplie escopo ou custo silenciosamente.
- Não exponha credenciais ou dados pessoais.
- Não publique sem autorização explícita.
- Mantenha o workflow incremental e reproduzível.
