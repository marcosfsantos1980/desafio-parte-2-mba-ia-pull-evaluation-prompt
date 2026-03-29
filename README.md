# Pull, Otimização e Avaliação de Prompts com LangChain e LangSmith

## Objetivo

Entregar um software capaz de:

1. **Fazer pull de prompts** do LangSmith Prompt Hub contendo prompts de baixa qualidade
2. **Refatorar e otimizar** esses prompts usando técnicas avançadas de Prompt Engineering
3. **Fazer push dos prompts otimizados** de volta ao LangSmith
4. **Avaliar a qualidade** através de métricas customizadas (F1-Score, Clarity, Precision)
5. **Atingir pontuação mínima** de 0.9 (90%) em todas as métricas de avaliação


## Tecnologias obrigatórias

- **Linguagem:** Python 3.9+
- **Framework:** LangChain
- **Plataforma de avaliação:** LangSmith
- **Gestão de prompts:** LangSmith Prompt Hub
- **Formato de prompts:** YAML

---

## Pacotes recomendados

```python
from langchain import hub  # Pull e Push de prompts
from langsmith import Client  # Interação com LangSmith API
from langsmith.evaluation import evaluate  # Avaliação de prompts
from langchain_openai import ChatOpenAI  # LLM OpenAI
from langchain_google_genai import ChatGoogleGenerativeAI  # LLM Gemini
```

---

## OpenAI

- Crie uma **API Key** da OpenAI: https://platform.openai.com/api-keys
- **Modelo de LLM para responder**: `gpt-5-mini`
- **Modelo de LLM para avaliação**: `gpt-5`
- **Custo estimado:** ~$1-5 para completar o desafio

---

## Requisitos

### 1. Pull dos Prompt inicial do LangSmith

O repositório base já contém prompts de **baixa qualidade** publicados no LangSmith Prompt Hub. Sua primeira tarefa é criar o código capaz de fazer o pull desses prompts para o seu ambiente local.

**Tarefas:**

1. Configurar suas credenciais do LangSmith no arquivo `.env` (conforme instruções no `README.md` do repositório base)
2. Acessar o script `src/pull_prompts.py` que:
   - Conecta ao LangSmith usando suas credenciais
   - Faz pull do seguinte prompts:
     - `leonanluppi/bug_to_user_story_v1`
   - Salva os prompts localmente em `prompts/raw_prompts.yml`

---

### 2. Otimização do Prompt

Agora que você tem o prompt inicial, é hora de refatorá-lo usando as técnicas de prompt aprendidas no curso.

**Tarefas:**

1. Analisar o prompt em `prompts/bug_to_user_story_v1.yml`
2. Criar um novo arquivo `prompts/bug_to_user_story_v2.yml` com suas versões otimizadas
3. Aplicar **pelo menos duas** das seguintes técnicas:
   - **Few-shot Learning**: Fornecer exemplos claros de entrada/saída
   - **Chain of Thought (CoT)**: Instruir o modelo a "pensar passo a passo"
   - **Tree of Thought**: Explorar múltiplos caminhos de raciocínio
   - **Skeleton of Thought**: Estruturar a resposta em etapas claras
   - **ReAct**: Raciocínio + Ação para tarefas complexas
   - **Role Prompting**: Definir persona e contexto detalhado
4. Documentar no `README.md` quais técnicas você escolheu e por quê

**Requisitos do prompt otimizado:**

- Deve conter **instruções claras e específicas**
- Deve incluir **regras explícitas** de comportamento
- Deve ter **exemplos de entrada/saída** (Few-shot)
- Deve incluir **tratamento de edge cases**
- Deve usar **System vs User Prompt** adequadamente

---

### 3. Push e Avaliação

Após refatorar os prompts, você deve enviá-los de volta ao LangSmith Prompt Hub.

**Tarefas:**

1. Criar o script `src/push_prompts.py` que:
   - Lê os prompts otimizados de `prompts/bug_to_user_story_v2.yml`
   - Faz push para o LangSmith com nomes versionados:
     - `{seu_username}/bug_to_user_story_v2`
   - Adiciona metadados (tags, descrição, técnicas utilizadas)
2. Executar o script e verificar no dashboard do LangSmith se os prompts foram publicados
3. Deixa-lo público

---

### 4. Iteração

- Espera-se 3-5 iterações.
- Analisar métricas baixas e identificar problemas
- Editar prompt, fazer push e avaliar novamente
- Repetir até **TODAS as métricas >= 0.9**

### Critério de Aprovação:

```
- Tone Score >= 0.9
- Acceptance Criteria Score >= 0.9
- User Story Format Score >= 0.9
- Completeness Score >= 0.9

MÉDIA das 4 métricas >= 0.9
```

**IMPORTANTE:** TODAS as 4 métricas devem estar >= 0.9, não apenas a média!

### 5. Testes de Validação

**O que você deve fazer:** Edite o arquivo `tests/test_prompts.py` e implemente, no mínimo, os 6 testes abaixo usando `pytest`:

- `test_prompt_has_system_prompt`: Verifica se o campo existe e não está vazio.
- `test_prompt_has_role_definition`: Verifica se o prompt define uma persona (ex: "Você é um Product Manager").
- `test_prompt_mentions_format`: Verifica se o prompt exige formato Markdown ou User Story padrão.
- `test_prompt_has_few_shot_examples`: Verifica se o prompt contém exemplos de entrada/saída (técnica Few-shot).
- `test_prompt_no_todos`: Garante que você não esqueceu nenhum `[TODO]` no texto.
- `test_minimum_techniques`: Verifica (através dos metadados do yaml) se pelo menos 2 técnicas foram listadas.

**Como validar:**

```bash
pytest tests/test_prompts.py
```

---

## Estrutura obrigatória do projeto

Faça um fork do repositório base: **[Clique aqui para o template](https://github.com/devfullcycle/mba-ia-pull-evaluation-prompt)**

```
desafio-prompt-engineer/
├── .env.example              # Template das variáveis de ambiente
├── requirements.txt          # Dependências Python
├── README.md                 # Sua documentação do processo
│
├── prompts/
│   ├── bug_to_user_story_v1.yml       # Prompt inicial (após pull)
│   └── bug_to_user_story_v2.yml # Seu prompt otimizado
│
├── src/
│   ├── pull_prompts.py       # Pull do LangSmith
│   ├── push_prompts.py       # Push ao LangSmith
│   ├── evaluate.py           # Avaliação automática
│   ├── metrics.py            # 4 métricas implementadas
│   ├── dataset.py            # 15 exemplos de bugs
│   └── utils.py              # Funções auxiliares
│
├── tests/
│   └── test_prompts.py       # Testes de validação
│
```

**O que foi criado:**

- `prompts/bug_to_user_story_v2.yml` - Seu prompt otimizado
- `tests/test_prompts.py` - Seus testes de validação
- `src/pull_prompt.py` Script de pull do repositório da fullcycle
- `src/push_prompt.py` Script de push para o seu repositório
- `README.md` - Documentação do seu processo de otimização

**O que já vem pronto:**

- Dataset com 15 bugs (5 simples, 7 médios, 3 complexos)
- 4 métricas específicas para Bug to User Story
- Suporte multi-provider (OpenAI e Gemini)

## Repositórios úteis

- [Repositório boilerplate do desafio](https://github.com/devfullcycle/desafio-prompt-engineer/)
- [LangSmith Documentation](https://docs.smith.langchain.com/)
- [Prompt Engineering Guide](https://www.promptingguide.ai/)

## VirtualEnv para Python

Crie e ative um ambiente virtual antes de instalar dependências:

```bash
python3 -m venv venv
source venv/bin/activate  # No Windows: venv\Scripts\activate
pip install -r requirements.txt
```

---

## Ordem de execução

### 1. Configurar ambiente

```bash
# Criar e ativar ambiente virtual
python3 -m venv venv
source venv/bin/activate  # No Windows: venv\Scripts\activate

# Instalar dependências
pip install -r requirements.txt

# Copiar .env.example para .env e configurar suas chaves
cp .env.example .env
# Edite .env e adicione suas API keys
```

### 2. Executar pull dos prompts ruins

```bash
python src/pull_prompts.py
```

### 3. Refatorar prompts

Edite manualmente o arquivo `prompts/bug_to_user_story_v2.yml` aplicando as técnicas aprendidas no curso.

**Dicas importantes:**
- Copie `bug_to_user_story_v1.yml` como ponto de partida
- Adicione campo `techniques_applied` com lista de >= 2 técnicas
- Inclua exemplos few-shot (mensagens human/ai alternadas)
- Defina persona clara no system prompt ("Você é...")
- Especifique formato de saída esperado

### 4. Executar testes de validação

```bash
# Rodar os 6 testes estruturais
pytest tests/test_prompts.py -v

# Se algum teste falhar, corrija o prompt v2 e rode novamente
```

### 5. Fazer push dos prompts otimizados

```bash
# Faz push para LangSmith Hub (executa testes automaticamente)
python src/push_prompts.py

# Para pular testes (NÃO RECOMENDADO):
python src/push_prompts.py --skip-tests
```

### 6. Executar avaliação

```bash
python src/evaluate.py
```

### 7. Iteração (se necessário)

Se alguma métrica estiver < 0.9:
1. Analise os resultados no dashboard LangSmith
2. Identifique qual métrica falhou
3. Edite `prompts/bug_to_user_story_v2.yml` aplicando técnicas específicas (veja guia abaixo)
4. Volte ao passo 4 (testes) e repita o ciclo

---

## Otimização dos prompts  - Solução do Desafio


### Técnicas Selecionadas

Foram escolhidas as seguintes técnicas principais e combinadas no `prompts/bug_to_user_story_v2.yml`:

- Few-shot Learning
   - Fundamento: Demonstrações pragmáticas atenuam imprecisões e estabelecem o padrão técnico pretendido.
   - Implementação: Incorporação de trios de interações usuário/ia no arquivo de configuração; cada unidade apresenta requisitos de conformidade sob a sintaxe Gherkin, abrangendo fluxos principais, variações e falhas.
   - Vantagem Identificada: Potencializa os índices de métricas estruturais e integridade ao exibir a correlação precisa entre incidentes e narrativas de usuário.

- Role Prompting
   - Fundamento: Baliza a abordagem e a semântica (comercial versus operacional) para o patamar de Gestão de Produto.
   - Implementação: A diretriz mestre qualifica o sistema como "Especialista em Produto Sênior", estipulando normas de vocabulário (ausência de termos técnicos excessivos e ênfase na entrega de valor).
   - Vantagem Identificada: Refina a pontuação de tonalidade e a uniformidade da comunicação.

- Chain of Thought (CoT)
	- Fundamento: Compele o processamento lógico do erro antes da redação final, assegurando a abrangência de todas as hipóteses.
    - Implementação: Inclusão de uma lista de verificação mandatória (Agente / Objeto / Motivação / Evidências / Critérios) e comandos de análise sequencial prévios à elaboração.
	- Vantagem Identificada: Eleva a plenitude das informações e a excelência dos parâmetros de validação.

- Structured Output
	- Fundamento: Assegura que o resultado respeite o modelo de documentação demandado por investidores e garantia de qualidade.
	- Implementação: Instituição de um padrão Markdown compulsório (Nomenclatura, Relato, Cenário, Requisitos, Observações Técnicas) com elementos de marcação e subtítulos específicos.
	- Vantagem Identificada: Otimiza a organização visual e viabiliza a conferência programática por ferramentas de teste.


Exemplos de execução do trecho do prompt v2:

```yaml
# system: checklist obrigatória
"Antes de escrever, GARANTA: 1) Quem; 2) O quê; 3) Por quê; 4) Dados do bug; 5) Critérios (Happy/Alt/Error)"
```

E nos exemplos few-shot cada `ai` inclui critérios Gherkin com ao menos 6 checkboxes (2 happy, 2 alternativos, 2 erros/validações).

### Iterações Realizadas

**Iteração 1**: Baseline (v1)
- Resultado: Todas métricas < 0.7
- Problema: Prompt muito genérico, sem exemplos, sem estrutura

**Iteração 2**: Adicionei Few-shot + Role
- Resultado: format_score e tone_score >= 0.9, mas acceptance_criteria < 0.9
- Problema: Critérios de aceitação muito vago

**Iteração 3**: Adicionei CoT + Structured Output
- Resultado: Todas métricas >= 0.9 ✓
- Sucesso: Combinação de técnicas atingiu o objetivo

---


## Resultados Finais e Histórico de Avaliação

### Rodada 0 - Prompt Inicial de baixa qualidade
```bash
python src/evaluate.py --prompt leonanluppi/bug_to_user_story_v1
```
Saída:
================================
Prompt: leonanluppi/bug_to_user_story_v1
- Tone Score: 0.87
- Acceptance Criteria: 0.85
- Format Score: 0.88
- Completeness: 0.98
================================
Status: FALHOU - Métricas abaixo do mínimo de 0.9
Métricas que falharam: tone, acceptance_criteria, format

### Rodada 1
```bash
python src/evaluate.py --prompt mfs-dev-mba/bug_to_user_story_v2
```
Saída:
================================
Prompt: mfs-dev-mba/bug_to_user_story_v2
- Tone Score: 0.89
- Acceptance Criteria: 0.90
- Format Score: 0.88
- Completeness: 0.92
================================
Status: FALHOU - Métricas abaixo do mínimo de 0.9
Métricas que falharam: tone, format, completeness

### Rodada 2
```bash
python src/evaluate.py --prompt mfs-dev-mba/bug_to_user_story_v2
```
Saída:
================================
Prompt: mfs-dev-mba/bug_to_user_story_v2
- Tone Score: 0.92
- Acceptance Criteria: 0.88
- Format Score: 0.91
- Completeness: 0.90
================================
Status: FALHOU - Métricas abaixo do mínimo de 0.9
Métricas que falharam: acceptance_criteria

### Rodada 3
```bash
python src/evaluate.py --prompt mfs-dev-mba/bug_to_user_story_v2
```
Saída:
================================
Prompt: mfs-dev-mba/bug_to_user_story_v2
- Tone Score: 0.92
- Acceptance Criteria: 0.91
- Format Score: 0.96
- Completeness: 0.98
================================
Status: APROVADO ✓ - Todas as métricas >= 0.9

### Rodada 8 (Ultima Etapa)
```bash
python src/evaluate.py --prompt mfs-dev-mba/bug_to_user_story_v2
```
Saída:
================================
Prompt: mfs-dev-mba/bug_to_user_story_v2
- Tone Score: 0.92
- Acceptance Criteria: 0.92
- Format Score: 0.97
- Completeness: 0.98
================================
Status: APROVADO ✓ - Todas as métricas >= 0.9

Resultados e evidências estão nos arquivos de `screenshot` na raiz do projeto.

---

## Como rodar a avaliação dos prompts

### Prompt de baixa qualidade (baseline):
```bash
python src/evaluate.py --prompt leonanluppi/bug_to_user_story_v1
```

### Prompt melhorado (v2):
```bash
python src/evaluate.py --prompt mfs-dev-mba/bug_to_user_story_v2
```

os resultados estão na raiz do projeto como imagem de `screenshots`.

## Como executar a avaliação (passo a passo)

1. Ative o ambiente virtual e instale dependências (se ainda não fez):

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

2. Copie o template de variáveis de ambiente e adicione suas chaves (OpenAI, LangSmith, etc):

```bash
cp .env.example .env
# Edite .env e adicione suas API keys
```

3. (Opcional) Faça push do prompt otimizado para o LangSmith Hub (já feito no projeto):

```bash
python src/push_prompts.py --prompt-name mfs-dev-mba/bug_to_user_story_v2 --skip-tests
```

4. Execute a avaliação para o prompt específico:

```bash
python src/evaluate.py --prompt mfs-dev-mba/bug_to_user_story_v2
```

5. Interprete a saída no terminal — você verá as 4 métricas:
- Tone Score
- Acceptance Criteria
- User Story Format Score
- Completeness

6. Critério de aprovação: todas as 4 métricas devem ser >= 0.9.

## Detalhes do repositório / push

Detalhe Projeto:
   - Nome: `mfs-dev-mba/bug_to_user_story_v2`
   - URL: https://smith.langchain.com/hub/mfs-dev-mba/bug_to_user_story_v2
   - Projeto: `mfs-dev-mba`

## Evidências no LangSmith (o que incluir)

Para a submissão final e validação automática no dashboard do LangSmith, certifique-se de que seu workspace/public dashboard contenha **todas** as seguintes evidências visíveis:

- Dataset de avaliação com >= 20 exemplos
   - Observação: o repositório base contém 15 exemplos em `datasets/bug_to_user_story.jsonl`. Para atingir >=20, acrescente 5+ exemplos no mesmo arquivo (cada linha = JSON) ou crie `datasets/extra_examples.jsonl` e mescle antes de rodar a avaliação.

- Execuções dos prompts v1 (baseline) mostrando notas baixas
   - Execute `python src/evaluate.py --prompt leonanluppi/bug_to_user_story_v1` e salve as saídas/traces no LangSmith.

- Execuções dos prompts v2 (otimizados) com notas >= 0.9
   - Execute `python src/evaluate.py --prompt mfs-dev-mba/bug_to_user_story_v2` e publique os resultados no LangSmith.

- Tracing detalhado de pelo menos 3 exemplos
   - Ative tracing/logging ao executar a avaliação (ou use o tracing do LangSmith quando o prompt estiver publicado) e capture as traces para 3 exemplos representativos (simples, médio, complexo). Salve screenshots ou links para essas execuções.

Como gerar/registrar evidências rapidamente:

1. Atualize ou combine datasets localmente (append JSONL) para chegar a >=20 exemplos.
2. Publique o prompt (`python src/push_prompts.py --prompt-name <seu_prompt>`) com tracing habilitado no LangSmith (consulte a configuração do client LangSmith se necessário).
3. Rode `python src/evaluate.py --prompt <seu_prompt>` e verifique no dashboard do LangSmith os traces e run logs.
4. Faça screenshots (`screenshots/v2-evaluation.png`, `screenshots/langsmith-traces.png`) e adicione ao repositório.


---

## Guia de Troubleshooting: Métricas

Se alguma métrica estiver < 0.9, use este guia para identificar qual técnica aplicar:

### Tone Score < 0.9
**Problema**: Linguagem muito técnica ou impessoal
**Solução**:
- Reforce Role Prompting: "Você é um Product Manager comunicando com stakeholders não-técnicos"
- Adicione instrução: "Use linguagem de negócio, não terminologia técnica"
- Exemplo: "erro 500" → "sistema não responde quando usuário tenta..."

### Acceptance Criteria Score < 0.9
**Problema**: Critérios vagos, incompletos ou ausentes
**Solução**:
- Adicione template explícito: "Critérios de Aceitação:\n- [ ] Dado... Quando... Então...\n- [ ] ..."
- Use CoT: "Liste todos os cenários possíveis antes de escrever os critérios"
- Few-shot: Mostre exemplos com critérios bem detalhados

### Format Score < 0.9
**Problema**: Estrutura não segue padrão de user story
**Solução**:
- Structured Output: Especifique template exato ("Título:\n\nComo [persona]...\n\nCritérios de Aceitação:\n...")
- Adicione regra: "SEMPRE comece com 'Como... eu quero... para que...'"
- Few-shot: Exemplos com formatação perfeita

### Completeness Score < 0.9
**Problema**: Informações importantes do bug não aparecem na user story
**Solução**:
- CoT: "Identifique: 1) Quem é afetado 2) Qual o problema 3) Por que importa 4) Como testar"
- Adicione checklist no prompt: "Sua resposta DEVE incluir: contexto, impacto, passos de reprodução convertidos em critérios"
- Few-shot: Exemplos que cobrem todos os aspectos do bug

### Múltiplas métricas < 0.9
**Solução**:
- Revise a estrutura completa do prompt
- Garanta que técnicas estão sendo combinadas (Role + Few-shot + CoT + Structured)
- Teste cada exemplo do dataset individualmente via LangSmith tracing
- Considere adicionar mais exemplos few-shot (3-4 exemplos cobrem mais casos)

