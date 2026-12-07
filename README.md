# Rebeca R. R.

Construo sistemas de IA do dado à interface e **meço se funcionam**: avaliação com gabarito,
custo por transação, vazamento de dados, viés. Python, SQL e JavaScript (Next.js).

## Projetos

**[mini-lcm](https://github.com/rebecaruivo/mini-lcm)** · busca e recomendação personalizada 
(inspirada no modelo LCM da Prosus) sobre ~14 mil produtos reais (Amazon Reviews 2023). Embeddings de texto e imagem
(EmbeddingGemma 2), pgvector com HNSW, oito métodos de recomendação comparados por avaliação
temporal e um juiz de IA calibrado contra rótulos humanos. Achado principal: a avaliação padrão
dava 0,267 por vazamento de dados; corrigida, 0,063.
`Python` `pgvector` `Embeddings` `LLM-as-judge`

**[Oráculo do CAEX](https://github.com/rebecaruivo/caex-llm-wiki)** · [chat no ar](https://caex-llm-wiki.vercel.app/)
· RAG sobre a wiki de um centro acadêmico (versão fictícia da Wiki que construi para o CA do meu curso), 
com citação de fonte em cada resposta. Busca híbrida
(BM25 + vetores, RRF) que cortou o contexto em ~78%. Um "zelador" com coordenador e cinco
agentes vigia a wiki sozinho (cron + eventos do banco), com orçamento por ciclo e limites
impostos no código, e só propõe tarefas para uma pessoa aprovar. Inclui defesa contra injeção
de prompt, servidor MCP, e o diário com os erros que cometi.
`Python` `FastAPI` `RAG` `Agentes` `MCP`

**[Karta](https://github.com/rebecaruivo/karta)** · [app no ar](https://karta-nine-beta.vercel.app/)
· flashcards de idiomas gerados por IA. Saída estruturada com validação por fonte externa,
modelos reserva, banco compartilhado que evita chamadas repetidas e **custo medido por
transação** (baralho completo ≈ R$ 0,07). Faceta de imagem validada em avaliação às cegas
(70% → 95%).
`Next.js` `Gemini` `Postgres`

**[Semáforos (RT-DETR + LISA)](https://github.com/rebecaruivo/semaforo-paeg)** · Projeto de extensão acadêmico. Fine-tuning do RT-DETR-L em semáforos, com
avaliação em sequências de teste separadas e correção do dataset (vazamento entre
treino e validação). Ponta a ponta 41% → 69% de dia e 26% → 68% à noite; recortes
ampliados melhoraram os semáforos pequenos à noite (32% → 47%).
`Python` `Fine-tuning` `Visão computacional` `OpenVINO`

**[SmartReview](https://github.com/rebecaruivo/smart-review-cx-automation)**: automação que classifica avaliações de restaurantes e redige rascunhos de resposta. O prompt é avaliado contra um gabarito manual e casos de regressão.  
`Make` `Gemini` `Looker Studio`

**[Sem Surpresa](https://github.com/rebecaruivo/sem-surpresa)**: case de negócio feito em 6 dias com IA: 12 entrevistas, 107 relatos do Reclame Aqui classificados e um protótipo navegável.
`Claude`

## Agora
Fine-tuning do EmbeddingGemma 2 do mini-lcm com buscas sintéticas, medido nas mesmas
consultas do gabarito. Depois: usuários simulados com preferências ocultas.

#### Contato

[LinkedIn](https://www.linkedin.com/in/rebeca-ruivo)
