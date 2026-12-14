# Assistente Inteligente de Procedimentos Corporativos

> **Autor:** Gideão Victor Bitencourt Silva

>**Professor:** Bruno da Silva Macêdo

> **Instituição:** SENAI CIMATEC – Ford Enter Inteligência Artificial (Salvador, 2026)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GideaoBitencourt/Solucoes-S.A/blob/main/Assistente_Inteligente_Solucoes_SA.ipynb)

Protótipo de assistente para atendimento de dúvidas internas sobre procedimentos corporativos, desenvolvido no **Google Colab** com a **API do Gemini**. O sistema recebe perguntas, consulta uma base de conhecimento, gera respostas fundamentadas com IA, registra todos os atendimentos e aciona a equipe humana quando não há informação confiável.

>A base de conhecimento usa dados **fictícios** da "Empresa Soluções S.A.".

---

## 1. Contexto e objetivo

**Problema:** as solicitações internas sobre procedimentos (férias, reembolso, TI, etc.) são respondidas manualmente, o que causa atrasos e retrabalho.

**Objetivo:** construir um protótipo capaz de:

- receber perguntas dos usuários e validá-las;
- consultar uma base de conhecimento organizacional;
- gerar respostas com um modelo de IA integrado por API;
- registrar as interações e automatizar o fluxo de atendimento (registro, tickets e notificações);
- ser validado com testes e uma avaliação de qualidade.

---

## 2. Arquitetura

```
Pergunta
   │
   ▼
Validação de entrada ──(inválida)──► Rejeitado (registrado)
   │
   ▼
Busca na base (TF-IDF + similaridade de cosseno)
   │
   ├─ score < limiar ──────────────┐
   ▼                               │
Gemini gera resposta               │
fundamentada nos trechos           │
   │                               │
   ├─ [SEM_INFORMACAO] ────────────┤
   ▼                               ▼
Respondido                  Escalado: ticket + notificação
   │                               │
   └──────────► Registro no SQLite ◄┘
```

| Componente | Tecnologia |
|---|---|
| Modelo de IA | Gemini (`gemini-3.5-flash-lite`) via biblioteca `google-genai` |
| Recuperação de informação | TF-IDF (unigramas + bigramas) e similaridade de cosseno, com `scikit-learn` |
| Armazenamento de logs | SQLite (`atendimentos.db`) e exportação em CSV |
| Notificações | Arquivo `notificacoes.log` (JSON Lines), e-mail simulado e webhook opcional |
| Ambiente | Google Colab, Python 3 |

---

## 3. Como executar

1. Gere uma chave de API em <https://aistudio.google.com/apikey>.
2. No Colab, abra **🔑 Secrets**, crie o segredo `GEMINI_API_KEY` com a chave e ative **"Acesso ao notebook"**.
3. Abra o arquivo `Assistente_Inteligente_Solucoes_SA.ipynb` no Colab.
4. Execute **Ambiente de execução → Executar tudo**.

**Observações**

- Se o modelo retornar erro 404, execute `listar_modelos()` em uma célula nova e troque o valor de `MODELO`. Modelos antigos podem deixar de estar disponíveis para contas novas.
- Se ocorrer erro 429 (limite de requisições da camada gratuita), aumente o valor de `PAUSA` na Ação 4.
- Para adaptar o protótipo a outra empresa, edite a lista `BASE` (Passo 4).

---

## 4. Estrutura da atividade

### Ação 1: Integração com serviço de IA

| Passo | O que foi feito |
|---|---|
| 1 | Seleção do **Gemini Flash-Lite**: camada gratuita, baixa latência e bom desempenho em português. |
| 2 | Função `chamar_gemini`, que envia o prompt ao modelo e devolve o texto da resposta. |
| 3 | `validar_entrada` (tipo, vazio, tamanho mínimo/máximo, caracteres de controle e *prompt injection*) e tratamento de erros: *retry* com espera crescente para erros temporários (429, 500, 503, 504) e falha imediata para erros de credencial/requisição (400, 401, 403, 404). |

### Ação 2: Pipeline de dados

| Passo | O que foi feito |
|---|---|
| 4 | Base com **10 documentos** (RH, TI, Financeiro e Compliance) gravada em `base_conhecimento_bruta.csv`, simulando uma fonte externa. |
| 5 | Pipeline de ingestão: **extração** (CSV) → **limpeza** → **segmentação** em trechos → **indexação** TF-IDF. Resultado salvo em `base_conhecimento_processada.csv`. |
| 6 | Função `buscar(pergunta, k)`, que devolve os trechos mais relevantes com a pontuação de similaridade. |

### Ação 3: Automação do fluxo de trabalho

| Passo | O que foi feito |
|---|---|
| 7 | Registro automático de cada atendimento no SQLite: data/hora, usuário, pergunta, resposta, fontes, score, status, latência e ticket. |
| 8 | Para perguntas sem resposta confiável: geração de ticket (`TCK-AAAAMMDD-NNNN`), notificação em `notificacoes.log`, e-mail simulado para a equipe e webhook opcional (Slack/Teams/Discord). |
| 9 | Documentação do fluxo automatizado (tabela de etapas, componentes e comportamento em caso de falha). |

A função `atender()` executa todo o fluxo automaticamente a cada pergunta e devolve um dos status:

| Status | Significado |
|---|---|
| `respondido` | Resposta gerada pelo Gemini com base nos trechos da base. |
| `escalado` | Base sem informação suficiente: ticket aberto e equipe notificada. |
| `rejeitado` | Entrada inválida ou suspeita. |
| `erro` | Falha do serviço de IA após as tentativas. |

**Como o sistema evita respostas inventadas:** o prompt de sistema obriga o modelo a responder somente com os trechos fornecidos e a devolver `[SEM_INFORMACAO]` quando eles não bastarem. A pergunta do usuário é tratada como dado, e instruções dentro dela são ignoradas.

### Ação 4: Validação da solução

| Passo | O que foi feito |
|---|---|
| 10 | **12 casos de teste**: 7 dentro do escopo, 3 fora do escopo, 1 entrada vazia e 1 tentativa de *prompt injection*. |
| 11 | Avaliação por três métricas: acurácia de roteamento, cobertura de palavras-chave e notas de 1 a 5 de fidelidade, completude e clareza (LLM-as-judge). |
| 12 | Levantamento de limitações e propostas de melhoria (seção 6 deste documento). |

---

## 5. Resultados obtidos

| Métrica | Resultado |
|---|---|
| Acurácia de roteamento | **100%** (12/12) |
| Cobertura de palavras-chave (respondidos) | **100%** |
| Fidelidade / completude / clareza (média) | **5,00 / 5** |
| Latência média | ~**2,0 s** |

Composição do log de atendimentos: 8 respondidos, 4 escalados e 2 rejeitados.

Pontos observados:

- A pergunta sem relação com a base ("receita de bolo", score 0,00) foi barrada pela busca, sem chamar a API.
- Perguntas com score intermediário fora do escopo ("plano odontológico" e "Copa de 2002") passaram pela busca, mas o Gemini respondeu `[SEM_INFORMACAO]` e elas foram escaladas. As duas camadas de proteção funcionaram.

**Cuidado ao interpretar:** o conjunto de teste é pequeno e escolhido pelo próprio autor, e o juiz é um LLM da mesma família do modelo avaliado. Os resultados são indicativos, não estatisticamente robustos.

---

## 6. Limitações e melhorias

### Limitações

1. **Busca lexical (TF-IDF):** não entende sinônimos nem paráfrases, o que pode escalar perguntas válidas por engano.
2. **Limiar fixo (`0.10`):** calibrado com poucos exemplos e com margem pequena (a pergunta de denúncia anônima teve score 0,13).
3. **Base pequena e estática,** sem versionamento nem data de validade.
4. **Sem memória de conversa:** perguntas de seguimento ("e para dependentes?") falham.
5. **Sem autenticação nem controle de acesso** por perfil de usuário.
6. **Defesa contra *prompt injection* baseada em regex,** que não cobre ataques sofisticados.
7. **Avaliação com poucos casos** e juiz baseado em LLM.
8. **Notificações simuladas** e registro em SQLite local, sem integração com ferramentas reais de chamados.
9. **Roteamento do ticket** definido pelo trecho mais parecido, mesmo com score zero (ex.: a pergunta sobre bolo foi encaminhada ao RH).
10. **Dependência de serviço externo** e dos limites da camada gratuita.

### Melhorias propostas

1. **Recuperação semântica** com *embeddings* e banco vetorial (FAISS/Chroma), ou busca híbrida (BM25 + vetores) com *reranking*.
2. **Calibração do limiar** com um conjunto maior e rotulado de perguntas.
3. **Histórico de conversa** enviado ao modelo para perguntas de seguimento.
4. **Feedback do usuário** (Positivo/Negativo) gravado no log para medir satisfação e revisar a base.
5. **Integrações reais:** Slack/Teams para o atendimento, Jira/ServiceNow para tickets e SSO para identificar usuários e filtrar documentos por perfil.
6. **Governança da base:** versionamento, responsável e validade por documento, com ingestão agendada.
7. **Segurança e privacidade:** mascarar dados pessoais antes de enviar ao modelo e definir política de retenção dos logs.
8. **Observabilidade:** painel com volume, taxa de escalonamento, latência, custo e perguntas sem resposta mais frequentes.
9. **Testes de regressão automatizados** a cada mudança na base ou no prompt, incluindo perguntas reescritas com outras palavras.
10. **Encaminhamento de tickets:** enviar à fila geral quando o score for muito baixo, em vez de usar a categoria do trecho mais parecido.

---

## 7. Arquivos

| Arquivo | Descrição |
|---|---|
| `Assistente_Inteligente_Gemini.ipynb` | Notebook completo da atividade |
| `base_conhecimento_bruta.csv` | Base de conhecimento de origem (gerado no notebook) |
| `base_conhecimento_processada.csv` | Trechos segmentados e prontos para indexação (gerado) |
| `atendimentos.db` | Banco SQLite com o log de atendimentos (gerado) |
| `atendimentos_export.csv` | Exportação do log em CSV (gerado) |
| `notificacoes.log` | Registro das notificações de tickets em JSON Lines (gerado) |

> Os arquivos marcados como "gerado" são criados durante a execução do notebook no Colab.
