# ShyCore Studio

[← Início](../README.md) · [Engenharia do ShyCore](shycore.md)

![ShyCore Studio — mockup conceitual](../assets/studio.svg)

**Uma interface independente para executar modelos neurais localmente, utilizando o ShyCore.**

O Studio é uma nova frente do projeto criado por [Elias (Myster)](https://github.com/Im-Myster). Sua proposta é disponibilizar o motor de inferência a outros usuários sem distribuir a personalidade, as ferramentas, as integrações sociais ou as memórias da Shiyori.

## Estado de desenvolvimento — 05/12/2026

Uma primeira implementação privada foi iniciada, com interface web local, adaptador isolado da ABI de transição, chat, histórico temporário, cancelamento cooperativo e métricas. A versão inicial é limitada ao perfil Qwen MoE qwen35moe; ainda exige testes reais de inferência, interface e distribuição.

**Não há instalador ou binário público disponível nesta etapa.** O mockup é conceitual, não uma captura de uma execução validada.

## Visão do produto

| Frente | Objetivo |
|---|---|
| Studio | Interface gráfica de gerenciamento e conversa com modelos locais. |
| Runtime | Motor compilado de inferência, CPU/GPU e compatibilidade validada por arquitetura. |
| CLI | Operação por terminal. |
| Server | API local de inferência para aplicações externas. |
| SDK | Contratos e bibliotecas compiladas para integração por desenvolvedores. |

CLI, Server compatível com OpenAI, SDK, catálogo de modelos, telemetria avançada e aplicação desktop empacotada são metas, não produtos já disponibilizados.

## Distribuição

Este perfil GitHub será o canal de apresentação e distribuição de versões públicas validadas. A intenção é disponibilizar somente os binários necessários, documentação e avisos de licença aplicáveis. O código-fonte do projeto permanece privado. O usuário deverá fornecer modelos compatíveis e observar suas licenças; pesos privados e credenciais não serão distribuídos.

O suporte a cada arquitetura deve ser comprovado. GGUF é um formato de armazenamento e não garante compatibilidade universal. O caminho independente do ShyCore permanece em desenvolvimento; componentes de transição mantêm suas atribuições e dependências declaradas.

## Próximos passos

Validação real do protótipo, isolamento das dependências, integração progressiva ao motor independente, empacotamento desktop e testes em instalação limpa. A liberação pública depende desses critérios, sem data prometida.
