# Laboratório neural — pesquisa, evidências e evolução

[← Início](../README.md) · [Arquitetura ShyCore](shycore.md)

A engenharia do ShyCore adota ciclos de hipótese, referência matemática, implementação experimental, teste, comparação e decisão. Um candidato não se torna padrão apenas por compilar ou reduzir um contador.

## Marcos registrados até 04/12/2026

| Área | Evidência documentada | Limite |
|---|---|---|
| CPU independente | Três passos reais em 40 camadas; variantes portátil e AVX2 preservaram rotas e máximo dos logits no ensaio. | Não é equivalência universal com o motor de transição. |
| ABI C / C++ / Rust | Buffers CPU persistentes e consumidores C/Rust testados em Windows e WSL. | Protótipo isolado. |
| ABI CUDA | Consumidores C/Rust executados em RTX 3050; reutilização e encadeamento de buffers. | Não é a integração completa ao produto. |
| Carregamento GGUF | 733 descritores e 54 metadados coincidentes; amostras de pesos preservadas no staging. | Amostragem de bytes, não validação de todos os cálculos. |
| Tokenização | Oito entradas comparadas com igualdade de IDs e texto. | Escopo limitado aos casos registrados. |
| Sampler independente | Seis passos com logits reais; greedy conferido e amostragem reproduzível com a mesma seed. | Integração operacional pendente. |
| Prefill em blocos | Ensaios em GPU real com igualdade interna dos logits e redução de tráfego. | Não implica paridade com o backend operacional nem aceleração de decode. |

## Um exemplo de otimização real

![Prefill comparativo](../assets/pesquisa.svg)

Em um ensaio de 128 tokens, três repetições por variante, o processamento escalar apresentou mediana de 44,55 s e o candidato agrupado com staging persistente apresentou 29,50 s. Isso equivale a cerca de 34% menos tempo e 51% mais vazão naquele ensaio, mantendo os logits comparados idênticos entre as variantes independentes. A variante agendada em blocos de 64 teve 33,77 s; o agrupamento sem staging persistente teve 43,79 s.

Em outro ensaio, com 322 tokens, as medianas foram 87,66 s no escalar, 68,06 s no agendado e 67,46 s no streamed. O ganho sobre o agendado foi pequeno, de aproximadamente 0,9% em vazão. O número de chamadas lógicas de projeção MoE caiu de 38.640 para 7.266, preservando as rotas lógicas e a paridade interna registrada. Reduzir chamadas não se traduziu em ganho proporcional de tempo.

São amostras experimentais do prefill em um ambiente de pesquisa, não números de velocidade geral da Shiyori. O candidato permanece opcional. O motor independente ainda apresenta diferenças numéricas frente ao backend de transição.

## Como medimos

- **Prefill:** velocidade de processamento do contexto antes da geração.
- **Decode:** velocidade de geração de novos tokens, medida separadamente.
- **TTFT:** latência até o primeiro token.
- **Paridade:** comparação de logits, estados, rotas, IDs e diferenças numéricas.
- **Recursos:** RAM, VRAM, tráfego host/dispositivo, cache e atividade de kernels.
- **Qualidade:** avaliações de resposta, estabilidade, retenção e regressões.

As comparações precisam controlar o modelo, os IDs de entrada, a configuração, o hardware, os estados iniciais de cache e as repetições. Profilers como Nsight ajudam a localizar gargalos, mas seus tempos instrumentados não são benchmarks de velocidade sem instrumentação.

A investigação mais recente identificou o peso das projeções quantizadas e dos pequenos despachos auxiliares. Um candidato de fusão do epílogo RMS foi preparado; sua validação CUDA real permanece pendente conforme o registro consultado. Não há alegação de aceleração comprovada para esse candidato.

## Aprendizado e visualização

O laboratório acompanha perda de treinamento, validação, gradientes, alvos e uso de memória. Histórico, checkpoints e avaliações de retenção devem separar melhoria real de memorização ou sobreajuste. A visualização de atividade por camada representa medidas agregadas, não a inspeção de cada neurônio.

A família Shiy pode reunir experimentos de treinamento próprio e perfis de pesos importados. A procedência de cada modelo é independente do motor que o executa.

*Os números acima foram sintetizados dos registros de engenharia do projeto; não são resultados de uma nova execução realizada para esta publicação.*
