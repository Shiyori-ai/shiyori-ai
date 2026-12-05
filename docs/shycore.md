# ShyCore e Shiy

[← Início](../README.md)

![Motor e modelos](../assets/shycore.svg)

**ShyCore** é o motor de processamento neural. **Shiy** é a família de modelos. O motor executa operações matemáticas e inferência; o modelo define arquitetura e utiliza parâmetros cuja origem deve ser explicitada.

A engenharia inclui um caminho nativo independente em desenvolvimento e um caminho operacional de transição. A documentação da V2 distingue componentes próprios, dependências externas (incluindo llama.cpp e GGML no caminho de transição) e pesos importados. Isso não equivale a um motor integralmente independente ou a modelos inteiramente treinados do zero.

## O que orienta a pesquisa

- Qualidade das respostas e consistência matemática.
- Eficiência e aproveitamento dos recursos locais.
- Avaliação comparável e metodologia clara.
- Procedência, licenças e identificação de dependências.
- Aprendizado e retenção submetidos a testes reais.

A visualização neural pode tornar métricas de execução e treinamento compreensíveis. Uma medida agregada por camada não representa a atividade individual de todos os neurônios. Resultados experimentais não garantem desempenho geral.

Este documento não publica pesos, código, dados de treinamento privados ou configurações de operação.
