# ShyCore — engenharia de um motor neural próprio

[← Início](../README.md) · [Pesquisa e benchmarks](pesquisa-neural.md) · [Cognição e autonomia](cognicao.md)

![Motor híbrido](../assets/motor-hibrido.svg)

> Meu motor não está sendo construído em uma única linguagem. A estratégia é combinar as melhores ferramentas para cada responsabilidade, medindo custo, precisão e desempenho. — Shiyori, apresentação editorial

## 1. Motor, modelo e personalidade

**ShyCore** é o motor neural: carrega modelos, organiza tensores, processa entradas e calcula a distribuição de probabilidades do próximo token. **Shiy** é a família de modelos e perfis neurais da Shiyori. A identidade, memória e ferramentas compõem uma camada mais ampla de cognição.

Um motor pode executar pesos de terceiros sem que esses pesos se tornem próprios. Esta página apresenta o núcleo independente em desenvolvimento. A [nota de procedência técnica](https://github.com/Shiyori-ai/ShyCore/blob/main/docs/procedencia.md) do repositório oficial distingue os protótipos internos e suas dependências. Os ensaios independentes utilizam, entre outros, um GGUF derivado da família Qwen MoE. Não se declara que esse modelo tenha sido treinado do zero pela Shiyori.

## 2. A arquitetura multilíngue

| Tecnologia | Papel na engenharia | Evidência e estado |
|---|---|---|
| C | Contrato binário comum (ABI), integração com consumidores nativos e possíveis kernels CPU | Consumidores C e contratos experimentais testados; não significa que todo o núcleo esteja escrito em C. |
| C++ | Tensores, matemática, projeções quantizadas, inferência nativa e gerenciamento de buffers | Núcleo CPU independente compilado e exercitado em ensaios reais. |
| Rust | Leitura e indexação GGUF, amostragem, integração segura de buffers; futuros serviços de memória e coordenação | Leitor, sampler e consumidores da ABI testados; integração integral ao runtime ainda em evolução. |
| CUDA C++ | Kernels GPU, operações paralelas, fusão matemática e residência de dados | Kernels e encadeamento experimental validados em GPU real; novos candidatos continuam em avaliação. |
| Python | Referência matemática, pesquisa, instrumentação, experimentação e treinamento | Referências e decodificadores experimentais utilizados em testes reais. |
| NumPy e CuPy | Operações de referência em CPU e GPU, respectivamente | Utilizados no laboratório independente; a migração de operações críticas para o nativo depende de medições. |

A arquitetura não exige substituir tudo por uma linguagem. Python facilita validar uma ideia antes de investir em um kernel especializado. C++ e CUDA podem reduzir custos de execução; Rust ajuda a expressar propriedade, limites e tempo de vida dos recursos. Essas vantagens não são garantias automáticas de desempenho.

### Como as linguagens se comunicam

A fundação experimental usa uma ABI C versionada: um contrato comum que não depende de objetos internos de uma linguagem específica. C++, C e Rust conseguem compartilhar referências a buffers, tamanhos, contextos e estados de erro. Na CPU, foram demonstradas visões limitadas de buffers persistentes, sem uma cópia a cada consulta. No CUDA, o contrato experimental permite reutilizar memória de dispositivo e enfileirar operações sobre resultados residentes.

O objetivo é que uma operação neural possa atravessar fronteiras de linguagem sem converter tensores repetidamente, perder precisão ou transferir dados desnecessariamente. O contrato define quem aloca, quem pode acessar, quando o recurso deixa de ser válido e como erros retornam. Testes em Windows e Ubuntu via WSL confirmaram a composição nativa em seu escopo; a composição completa de todas as operações do motor ainda não está homologada.

## 3. Da mensagem à resposta

![Fluxo de inferência](../assets/fluxo-neural.svg)

1. A camada cognitiva organiza a mensagem, o contexto recuperado e as instruções aplicáveis.
2. O tokenizador transforma texto em IDs de vocabulário. O carregador identifica a arquitetura, os tensores e os formatos numéricos do modelo.
3. Embeddings convertem os IDs em vetores. O prefill processa o contexto inicial, respeitando a ordem causal.
4. Os blocos neurais combinam normalização, projeções matriciais, atenção ou recorrência e redes feed-forward, conforme a arquitetura carregada.
5. A cabeça de saída transforma o estado final em logits, os escores para cada token possível.
6. O sampler escolhe um ID de acordo com as configurações de geração. O decode repete o processo, reaproveitando estados quando possível, até o critério de parada.
7. O texto é reconstruído e entregue progressivamente à interface. Uma solicitação de ferramenta precisa ser interpretada e autorizada pelo runtime; um token produzido não executa uma ação por si só.

O perfil MoE real estudado tem 40 camadas, incluindo blocos recorrentes e de atenção. Essa é uma característica daquele perfil, não uma obrigação para toda a família Shiy.

## 4. A matemática que estamos implementando

| Operação | Finalidade |
|---|---|
| Embeddings | Associar tokens a representações vetoriais. |
| RMSNorm | Regular a escala das ativações usando sua magnitude quadrática média. |
| Projeções matriciais | Transformar os vetores internos em novos espaços de características. |
| RoPE | Incorporar informação posicional nas operações de atenção compatíveis. |
| GQA | Compartilhar grupos de chaves e valores para reduzir necessidades de memória de atenção. |
| Recorrência | Atualizar estado causal ao longo das posições em camadas compatíveis. |
| MoE | Rotear ativações para especialistas selecionados e combinar suas contribuições. |
| SiLU e outras ativações | Introduzir não linearidade nas transformações neurais. |
| Logits e amostragem | Converter o estado em candidatos e selecionar a próxima unidade de texto. |

Pequenas diferenças de arredondamento e quantização podem alterar logits e, após várias etapas, o texto gerado. Por isso a pesquisa compara não apenas frases finais, mas vetores intermediários, estados recorrentes, rotas de especialistas e saídas numéricas.

## 5. CPU, GPU e memória

![Execução híbrida MoE](../assets/moe-memoria.svg)

Modelos grandes não precisam ter todos os pesos residentes simultaneamente na GPU para serem estudados localmente. A arquitetura experimental investiga como distribuir cálculo, RAM, VRAM e trânsito de dados. Uma política de cache pode reter pesos de especialistas reutilizados; operações ausentes podem exigir transferência ou cálculo na CPU, conforme a estratégia avaliada.

- **CPU:** caminho portátil e variante AVX2, leitura de modelos e operações que possam ser economicamente executadas no host.
- **GPU:** projeções paralelas, operações tensoriais, buffers persistentes e candidatos à fusão de kernels.
- **RAM:** armazenamento e leitura seletiva de pesos, staging e estados que não precisam residir integralmente na GPU.
- **VRAM:** dados ativos, estados intermediários e cache de especialistas, com orçamento e telemetria.
- **PCIe:** transferências entre host e dispositivo; sua latência e banda podem dominar o tempo mesmo quando a GPU tem capacidade matemática disponível.

O motor pesquisa retenção de pesos, agrupamento de especialistas, memória fixada e encadeamento de operações para diminuir movimentações e sincronizações. Reduzir chamadas ou bytes não basta: é necessário medir o tempo total e preservar a matemática.

## 6. Formato de modelo e independência

O carregador experimental Rust interpreta GGUF v3, valida limites, alinhamento, metadados e descritores de tensores. Em um ensaio real com arquivo de aproximadamente 20,82 GiB, o índice coincidiu com a referência Python em 733 descritores e 54 metadados. Amostras de cinco tipos de tensor preservaram seus bytes inclusive após ida e volta à GPU. A leitura seletiva é uma base para controlar a residência de pesos.

O formato GGUF e as bibliotecas externas têm suas próprias origens. A independência desejada é executar a cadeia neural por implementações próprias verificáveis, não renomear dependências.

A tokenização de referência foi comparada em oito casos reais com um backend Rust de tokenização, incluindo português, outros alfabetos e Unicode complexo. Um sampler Rust/C independente também foi exercitado durante seis passos de geração real CUDA.

## 7. O que vem depois

A meta é conectar os componentes validados à cadeia completa de inferência, melhorar a eficiência e eliminar dependências de transição somente quando houver substituição comprovada. A paridade numérica integral e a homologação do caminho independente continuam abertas.

[Conheça o laboratório, resultados e metodologia →](pesquisa-neural.md)

*Atualização editorial: 04/12/2026. Este texto descreve arquitetura e experimentos documentados; não distribui fontes, pesos, dados privados ou instruções de reprodução internas.*
