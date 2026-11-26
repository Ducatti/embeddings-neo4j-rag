# embeddings-neo4j-rag

Exemplo de **RAG (Retrieval-Augmented Generation)** em Node.js + TypeScript. Ele usa embeddings gerados localmente e o **Neo4j** como banco vetorial para responder perguntas sobre um PDF, neste caso um material sobre tensores e TensorFlow.js.

## O que o projeto faz

1. **Carrega e divide o PDF**: lê o `tensores.pdf` com o `PDFLoader` do LangChain e quebra o texto em trechos de 1000 caracteres, com 200 de sobreposição.
2. **Gera embeddings localmente**: transforma cada trecho em um vetor com o modelo `Xenova/all-MiniLM-L6-v2`, rodando via `@huggingface/transformers`, sem chamar nenhuma API externa.
3. **Armazena no Neo4j**: apaga os nós `Chunk` antigos e grava cada trecho com seu vetor no índice `tensors_index`.
4. **Busca por similaridade**: para cada pergunta, recupera os 3 trechos mais parecidos e descarta os que têm score até 0.5.
5. **Gera a resposta com um LLM**: monta o prompt a partir de [prompts/template.txt](prompts/template.txt) e [prompts/answerPrompt.json](prompts/answerPrompt.json), com o contexto recuperado, e envia para um modelo via **OpenRouter** (padrão: `google/gemma-3-27b-it`). O modelo é instruído a responder só com base no contexto.
6. **Salva as respostas**: grava cada resposta em Markdown na pasta [respostas/](respostas/).

```
PDF → chunks → embeddings (local) → Neo4j (vetores)
                                         ↑
                    pergunta → embedding → busca top-K → contexto + prompt → LLM (OpenRouter) → resposta.md
```

## Tecnologias

- Node.js 22, rodando TypeScript direto com `--experimental-strip-types`
- [LangChain.js](https://js.langchain.com/): PDF loader, text splitter, `Neo4jVectorStore` e chains
- [Transformers.js](https://huggingface.co/docs/transformers.js) para embeddings locais
- [Neo4j 5](https://neo4j.com/) com APOC, via Docker
- [OpenRouter](https://openrouter.ai/) como gateway para o LLM, usando a API compatível com a OpenAI

## Estrutura

```
src/
  index.ts              # fluxo principal: ingestão do PDF + perguntas
  ai.ts                 # chain de RAG (busca vetorial + geração da resposta)
  documentProcessor.ts  # carregamento e divisão do PDF
  config.ts             # configurações (Neo4j, OpenRouter, embeddings, splitter)
  util.ts               # helpers de exibição
prompts/                # template e configuração do prompt
respostas/              # respostas geradas
tensores.pdf            # documento de base de conhecimento
docker-compose.yml      # Neo4j local
```

## Como rodar

Pré-requisitos: Node.js 22+, Docker e uma chave do [OpenRouter](https://openrouter.ai/keys).

```bash
# 1. Instalar dependências
npm ci

# 2. Configurar variáveis de ambiente
cp .env.example .env
# edite o .env e preencha OPENROUTER_API_KEY

# 3. Subir o Neo4j (Browser em http://localhost:7474, usuário neo4j / senha password)
npm run infra:up

# 4. Rodar a ingestão e as perguntas
npm start

# 5. Derrubar o Neo4j e apagar os volumes
npm run infra:down
```

Na primeira execução, o modelo de embeddings é baixado do Hugging Face.

## Variáveis de ambiente

| Variável | Descrição |
| --- | --- |
| `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD` | Conexão com o Neo4j (padrão do docker-compose: `bolt://localhost:7687`, `neo4j`, `password`) |
| `EMBEDDING_MODEL` | Modelo de embeddings do Hugging Face (ex.: `Xenova/all-MiniLM-L6-v2`) |
| `OPENROUTER_API_KEY` | Chave da API do OpenRouter |
| `NLP_MODEL` | Modelo usado para gerar as respostas (ex.: `google/gemma-3-27b-it`) |
| `OPENROUTER_SITE_URL`, `OPENROUTER_SITE_NAME` | Enviados como `HTTP-Referer` e `X-Title` ao OpenRouter |

Para trocar as perguntas, edite o array `questions` em [src/index.ts](src/index.ts). Para usar outro documento, altere `pdf.path` em [src/config.ts](src/config.ts).
