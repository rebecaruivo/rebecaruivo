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
· RAG sobre a wiki de um centro acadêmico (versão fictícia da wiki que construí para o CA do meu curso),
com citação de fonte em cada resposta. A busca híbrida (BM25 + vetores, RRF) cortou o contexto em ~78%
na wiki real. Atas novas entram por um fluxo em que a IA propõe, o código confere e uma pessoa aprova
num Pull Request, com defesa contra injeção de prompt. Inclui a prévia de um "zelador", que aponta
prazos vencidos e lacunas da wiki sem nunca alterá-la.
`Python` `FastAPI` `RAG` `Avaliação de LLMs`

**[Karta](https://github.com/rebecaruivo/karta)** · [app no ar](https://karta-nine-beta.vercel.app/)
· flashcards de idiomas gerados por IA. Saída estruturada com validação por fonte externa,
modelos reserva, banco compartilhado que evita chamadas repetidas e **custo medido por
transação** (baralho completo ≈ R$ 0,07). Faceta de imagem validada em avaliação às cegas
(70% → 95%).
`Next.js` `Gemini` `Postgres`

**[Semáforos (RT-DETR + LISA)](https://github.com/rebecaruivo/deteccao-semaforos-rtdetr)** · projeto de extensão
acadêmico, em equipe. Fine-tuning do RT-DETR-L em semáforos, com avaliação nas sequências oficiais de teste e
correção do dataset (vazamento entre treino e validação). Semáforos encontrados e com a cor certa: 41% → 76% de
dia e 26% → 73% à noite, com recortes ampliados, que também melhoraram os semáforos pequenos à noite (32% → 47%).
`Python` `Fine-tuning` `Visão computacional` `OpenVINO`

**[SmartReview](https://github.com/rebecaruivo/smart-review-cx-automation)**: automação que classifica avaliações de restaurantes e redige rascunhos de resposta. A v1 foi testada em 50 avaliações reais, e os erros encontrados viraram 7 casos de regressão para a v2, em teste.  
`Make` `Gemini` `Looker Studio`

**[Sem Surpresa](https://github.com/rebecaruivo/sem-surpresa)**: case de negócio feito em 6 dias com IA: 12 entrevistas, 107 relatos do Reclame Aqui classificados e um protótipo navegável.
`Claude`

## Agora
Conferência final do EmbeddingGemma 2 ajustado no mini-lcm: o fine-tuning com buscas sintéticas já subiu
o NDCG@10 nas consultas de escolha (0,721 → 0,921 nas bonecas), e falta medir nas consultas reservadas.
Depois: usuários simulados com preferências ocultas.

#### Contato

[LinkedIn](https://www.linkedin.com/in/rebeca-ruivo)
