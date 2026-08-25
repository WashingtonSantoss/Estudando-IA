# Inteligência Artificial Aplicada: Modelos, Agentes, Engenharia e Governança

## Material de estudo baseado no Workshop de Inteligência Artificial

**Data do workshop:** 03/08/2026
**Palestrante:** Dr. Marcelo Nogueira
**Instituição:** Universidade Paulista — UNIP

> Este material foi elaborado a partir dos conhecimentos apresentados durante o Workshop de Inteligência Artificial ministrado pelo Dr. Marcelo Nogueira, complementados posteriormente com pesquisa e aprofundamento técnico. O objetivo é transformar os principais conceitos discutidos no encontro em um conteúdo didático que possa ser compartilhado com estudantes e profissionais da área de tecnologia.

---

# 1. Da Inteligência Artificial aos Agentes

A Inteligência Artificial não surgiu com os atuais modelos generativos. Suas bases remontam às primeiras discussões sobre máquinas capazes de reproduzir comportamentos considerados inteligentes, especialmente a partir da década de 1950.

Com a evolução da capacidade computacional, dos algoritmos e da quantidade de dados disponível, a IA passou por diferentes fases até chegar aos atuais modelos generativos e sistemas baseados em agentes.

Essa evolução é importante porque ajuda a compreender que tecnologias atuais não representam uma ruptura completa com o passado. Muitos dos fundamentos utilizados hoje são evoluções de conceitos estudados durante décadas.

Uma das principais mudanças recentes está na passagem de sistemas que simplesmente **respondem a solicitações** para sistemas capazes de **planejar, utilizar ferramentas, consultar informações, executar ações e avaliar resultados**.

É nesse cenário que os agentes de IA ganham importância.

---

# 2. LLM, SLM e VLM: motores diferentes para necessidades diferentes

Nem todo sistema de Inteligência Artificial utiliza o mesmo tipo de modelo.

Uma analogia útil é pensar nos modelos como **motores especializados**. Dependendo do problema, podemos escolher motores diferentes.

## LLM — Large Language Model

Um LLM é um modelo de linguagem de grande escala.

É desenvolvido para compreender e gerar linguagem natural e pode realizar tarefas como:

* responder perguntas;
* produzir e revisar textos;
* resumir documentos;
* auxiliar na programação;
* interpretar instruções;
* extrair informações;
* classificar conteúdos;
* participar de sistemas baseados em agentes.

Um ponto importante é que o LLM não deve ser confundido com o sistema completo.

Em uma aplicação de IA, o modelo pode ser apenas **um dos componentes da arquitetura**.

---

## SLM — Small Language Model

SLMs são modelos de linguagem menores.

Embora normalmente possuam menor capacidade geral quando comparados aos grandes modelos, podem apresentar vantagens importantes:

* menor consumo computacional;
* menor latência;
* possibilidade de execução local;
* menor custo;
* maior controle sobre determinados ambientes;
* utilização em dispositivos com recursos limitados.

Portanto, escolher simplesmente o maior modelo disponível nem sempre é a melhor decisão.

A escolha depende do problema.

---

## VLM — Vision-Language Model

Um VLM combina capacidades relacionadas à linguagem e à visão.

Isso permite trabalhar não apenas com texto, mas também interpretar elementos visuais.

Entre suas aplicações estão:

* interpretação de imagens;
* análise de documentos;
* compreensão de gráficos;
* análise de interfaces;
* reconhecimento contextual de elementos visuais.

Essa característica aproxima os sistemas de IA de aplicações multimodais, nas quais diferentes tipos de informação podem ser processados conjuntamente.

---

# 3. RAG e GraphRAG

Um problema comum dos modelos de linguagem é que o conhecimento necessário para responder determinada pergunta pode não estar adequadamente presente no modelo.

Uma estratégia para resolver isso é o **RAG — Retrieval-Augmented Generation**.

A ideia básica pode ser resumida como:

**Pergunta → Busca de informações relevantes → Contexto → Modelo → Resposta**

Em vez de depender exclusivamente do conhecimento previamente incorporado ao modelo, o sistema procura informações em uma fonte externa e fornece os conteúdos relevantes como contexto.

Imagine uma empresa com milhares de documentos internos.

Quando alguém pergunta:

> “Qual é o procedimento utilizado pela empresa para determinado atendimento?”

o sistema pode localizar os trechos mais relacionados à pergunta e entregá-los ao modelo antes da geração da resposta.

---

# 4. GraphRAG

O GraphRAG amplia essa ideia ao utilizar também relações estruturadas entre informações.

Enquanto uma estratégia tradicional de RAG normalmente procura conteúdos semanticamente semelhantes, uma abordagem baseada em grafos pode representar:

**entidades + relacionamentos + contexto**

Por exemplo:

**Cliente → possui → Contrato**

**Contrato → pertence → Serviço**

**Serviço → possui → Equipamento**

**Equipamento → apresentou → Falha**

Agora não estamos trabalhando apenas com textos parecidos.

Estamos representando **como as informações estão conectadas**.

Essa topologia pode ser extremamente útil quando compreender os relacionamentos é tão importante quanto localizar documentos.

---

# 5. Workflow x Agente

Uma distinção importante apresentada no workshop foi entre **workflow** e **agente**.

Um workflow possui um caminho previamente determinado.

Por exemplo:

**Receber solicitação → Validar dados → Consultar banco → Gerar documento → Enviar resposta**

Existe uma sequência conhecida.

O sistema executa aquilo que foi programado.

Um agente possui maior capacidade de decidir **como atingir determinado objetivo**.

Ele pode receber uma tarefa, analisar o contexto disponível, selecionar ferramentas, consultar dados, executar uma ação, observar o resultado e decidir qual será o próximo passo.

De maneira simplificada:

**Workflow**

> “Execute estes passos.”

**Agente**

> “Este é o objetivo. Analise o contexto e determine os próximos passos dentro dos limites permitidos.”

Isso não significa que agentes eliminem workflows.

Na prática, arquiteturas podem combinar os dois.

---

# 6. Loop Engineering — colocando o agente em movimento

Um agente normalmente não realiza apenas uma ação.

Ele pode trabalhar através de ciclos.

Uma representação simplificada seria:

**Objetivo → Planejamento → Ação → Observação → Avaliação → Nova decisão**

O agente recebe um objetivo.

Analisa o problema.

Seleciona uma ação.

Executa uma ferramenta.

Observa o resultado.

Verifica se o objetivo foi alcançado.

Caso ainda não tenha sido, realiza outra ação.

Esse comportamento forma um **loop**.

Entretanto, permitir que um agente execute ciclos indefinidamente seria perigoso e pouco eficiente.

Por isso, uma arquitetura adequada precisa estabelecer critérios claros de controle.

---

# 7. Condições de parada e limites

Todo ciclo precisa saber quando terminar.

Uma **condição de parada** determina quando o objetivo esperado foi atingido.

Exemplo:

Um agente recebeu a tarefa de localizar determinado documento.

Quando encontra o documento correto e valida o resultado, sua tarefa está concluída.

Mas também precisamos definir **limites**.

Entre eles podem existir:

* quantidade máxima de tentativas;
* tempo máximo de execução;
* orçamento máximo;
* ferramentas autorizadas;
* operações proibidas;
* nível de confiança mínimo;
* necessidade de aprovação humana.

Um agente que não consegue solucionar determinado problema depois de várias tentativas não deveria necessariamente continuar tentando indefinidamente.

Ele pode interromper o processo e solicitar intervenção humana.

Portanto:

**automação sem limites pode escalar produtividade, mas também pode escalar erros.**

---

# 8. Engenharia antes da ferramenta

Uma das ideias centrais discutidas no workshop pode ser representada pela analogia:

> Um engenheiro civil não começa uma construção sem projeto. Em software, a lógica deveria ser semelhante.

Ferramentas de Inteligência Artificial conseguem produzir código rapidamente.

Entretanto, produzir código rapidamente não significa necessariamente produzir um bom sistema.

Antes da implementação, ainda precisamos compreender:

* o problema;
* os requisitos;
* as regras de negócio;
* a arquitetura;
* as restrições;
* os riscos;
* os critérios de sucesso.

A IA aumenta a velocidade de execução.

Por isso, uma especificação incorreta também pode ser executada em alta velocidade.

---

# 9. SDD — Spec-Driven Development

O **Spec-Driven Development (SDD)** coloca a especificação em uma posição central no desenvolvimento.

Em vez de começar diretamente solicitando código para uma IA, procura-se primeiro construir uma descrição clara do que deve existir.

A especificação pode estabelecer:

* requisitos;
* comportamentos esperados;
* regras;
* arquitetura;
* restrições;
* interfaces;
* critérios de aceitação;
* casos extremos.

A ideia é reduzir a distância entre:

**o que queremos construir**

e

**o que a IA ou o desenvolvedor efetivamente implementa.**

A especificação passa a funcionar como uma fonte compartilhada de contexto entre pessoas e agentes de desenvolvimento.

---

# 10. Requirements-first e Design-first

Projetos diferentes podem exigir pontos de partida diferentes.

## Requirements-first

Primeiro buscamos entender **o que o sistema precisa fazer**.

Depois avançamos para decisões arquiteturais e de implementação.

Pode ser representado como:

**Problema → Requisitos → Arquitetura → Implementação**

É especialmente útil quando o domínio, as necessidades dos usuários ou as regras de negócio precisam ser descobertos e documentados.

## Design-first

Em outros casos, parte da arquitetura ou das restrições técnicas já está definida.

O desenvolvimento precisa se adaptar a esse contexto.

Podemos pensar em:

**Arquitetura/Design existente → Restrições → Especificação → Implementação**

Isso aparece frequentemente em sistemas legados e projetos que precisam integrar uma infraestrutura existente.

O ponto central é compreender o **ponto de partida arquitetural do projeto** antes de pedir que um agente simplesmente gere código.

---

# 11. EDD — Eval-Driven Development

Sistemas tradicionais são frequentemente avaliados por testes determinísticos.

Exemplo:

**2 + 2 deve retornar 4.**

Uma aplicação baseada em modelos generativos apresenta outro problema.

Podemos fazer exatamente a mesma pergunta diversas vezes e receber respostas diferentes, embora várias delas possam estar corretas.

Isso torna a avaliação mais complexa.

O **Eval-Driven Development (EDD)** utiliza avaliações sistemáticas para determinar se o comportamento do sistema de IA está dentro dos critérios esperados.

Em vez de perguntar apenas:

> “Funcionou?”

precisamos perguntar:

> “Com que frequência funciona corretamente, em quais cenários, com quais tipos de entrada e segundo quais critérios?”

---

# 12. O que podemos avaliar?

Uma aplicação de IA pode ser avaliada considerando diferentes dimensões:

* precisão;
* relevância;
* fidelidade às fontes;
* segurança;
* cumprimento de instruções;
* consistência;
* latência;
* custo;
* utilização correta de ferramentas;
* comportamento diante de situações inesperadas.

Uma avaliação pode utilizar:

**Dataset + Critério de sucesso + Avaliador**

O avaliador pode ser código tradicional quando existe uma resposta objetiva, outro modelo quando é necessário avaliar aspectos subjetivos ou uma pessoa quando julgamento humano especializado é necessário.

Portanto, avaliar IA generativa exige mais do que simplesmente aplicar os mesmos testes utilizados em software determinístico.

---

# 13. MCP — Model Context Protocol

À medida que agentes passam a utilizar sistemas externos, surge um problema:

**Como conectar modelos e agentes a ferramentas e fontes de contexto de maneira padronizada?**

É nesse cenário que protocolos como o MCP ganham importância.

De maneira conceitual, podemos pensar:

**Agente ↔ MCP ↔ Ferramentas/Dados**

Essas ferramentas podem representar diferentes capacidades disponibilizadas ao agente, dependendo da implementação e das permissões existentes.

Uma maneira simples de memorizar o conceito discutido no workshop é:

**MCP → agentes utilizando ferramentas.**

---

# 14. A2A — Agent-to-Agent

Quando vários agentes especializados participam de um sistema, surge outro problema:

**Como agentes diferentes podem colaborar?**

O conceito de comunicação Agent-to-Agent está relacionado justamente a essa interação.

Uma simplificação útil é:

**MCP → agente ↔ ferramentas**

**A2A → agente ↔ agente**

Imagine uma aplicação contendo:

**Agente de atendimento**

↓

**Agente financeiro**

↓

**Agente de análise**

↓

**Agente responsável pela execução**

Cada agente pode possuir responsabilidades e capacidades diferentes.

Uma arquitetura multiagente precisa definir como esses participantes descobrem capacidades, trocam contexto, delegam tarefas e retornam resultados.

---

# 15. Ferramentas mudam; fundamentos permanecem

Um dos aprendizados importantes do workshop foi não limitar o conhecimento a uma ferramenta específica.

Frameworks surgem e desaparecem.

Modelos evoluem.

Protocolos podem mudar.

Interfaces são substituídas.

Entretanto, conceitos como:

* arquitetura;
* algoritmos;
* estruturas de dados;
* redes;
* segurança;
* requisitos;
* testes;
* protocolos;
* observabilidade;
* engenharia de software;

continuam fundamentais.

Aprender somente uma ferramenta ensina **como utilizá-la**.

Compreender os fundamentos ajuda a entender **por que ela funciona e quando deve ser utilizada**.

---

# 16. Governança da Inteligência Artificial

Quanto maior a autonomia concedida a um sistema, maior precisa ser nossa preocupação com governança.

Governança envolve definir claramente questões como:

* Quem é responsável pelo sistema?
* Quais dados ele pode acessar?
* Quais ações ele pode executar?
* Quais decisões precisam de aprovação?
* Como suas ações são registradas?
* Como erros são identificados?
* Como interromper uma operação?
* Como auditar uma decisão posteriormente?

Uma arquitetura tecnicamente funcional não é automaticamente uma arquitetura segura.

---

# 17. A dívida de compreensão

O uso intenso de IA pode criar um novo problema: sistemas que funcionam, mas que as próprias equipes deixam de compreender profundamente.

Podemos chamar esse fenômeno de **dívida de compreensão**.

Imagine que uma equipe utilize agentes para gerar rapidamente:

* código;
* testes;
* infraestrutura;
* documentação;
* integrações.

A produtividade aumenta.

Entretanto, se ninguém compreender adequadamente aquilo que está sendo produzido, a organização começa a acumular conhecimento que existe no sistema, mas não necessariamente nas pessoas.

Quando surge uma falha crítica, aparece a pergunta:

> “Quem realmente entende por que isso foi construído dessa maneira?”

A velocidade da IA não elimina a necessidade de compreensão humana.

---

# 18. HITL, HOTL e HOOTL

Existem diferentes níveis de participação humana em sistemas automatizados.

## HITL — Human-in-the-Loop

O humano participa diretamente de determinados pontos da decisão.

Exemplo:

**IA analisa → IA recomenda → Humano aprova → Sistema executa**

É apropriado quando decisões possuem maior impacto ou quando julgamento humano é necessário.

## HOTL — Human-on-the-Loop

O sistema possui maior autonomia.

O humano acompanha o processo e pode intervir quando necessário.

**IA analisa → decide → executa**

**Humano supervisiona ↑**

É semelhante a um supervisor acompanhando uma operação automatizada.

## HOOTL — Human-out-of-the-Loop

O sistema opera sem participação humana durante aquele processo.

**IA → decisão → execução**

Isso representa um nível elevado de autonomia e exige controles adequados ao risco da aplicação.

Quanto maior o impacto potencial de uma decisão, maior deve ser a atenção dedicada à supervisão, segurança e responsabilização.

---

# 19. Guardrails

Guardrails podem ser entendidos como **barreiras de segurança e controle** estabelecidas ao redor do sistema.

Um agente não deveria receber acesso irrestrito simplesmente porque tecnicamente consegue utilizar determinada ferramenta.

Podem existir controles relacionados a:

* ferramentas permitidas;
* dados acessíveis;
* tipos de ações autorizadas;
* limites financeiros;
* validação de entradas;
* validação de saídas;
* autenticação;
* autorização;
* auditoria;
* número máximo de operações;
* intervenção humana.

Um bom sistema não depende apenas da expectativa de que o modelo “se comporte corretamente”.

Ele deve possuir controles externos capazes de limitar aquilo que pode acontecer.

---

# 20. Unindo os conceitos

Os conceitos apresentados podem ser conectados em uma arquitetura mental:

**MODELO**

LLM / SLM / VLM

↓

**CONHECIMENTO**

RAG / GraphRAG

↓

**ORQUESTRAÇÃO**

Workflow / Agentes / Loops

↓

**ESPECIFICAÇÃO**

SDD

↓

**AVALIAÇÃO**

EDD

↓

**INTEGRAÇÃO**

MCP / A2A

↓

**SUPERVISÃO**

HITL / HOTL / HOOTL

↓

**SEGURANÇA E GOVERNANÇA**

Guardrails + limites + auditoria + observabilidade

Essa visão demonstra que construir aplicações modernas de Inteligência Artificial não significa apenas selecionar um modelo.

O verdadeiro trabalho de engenharia está em construir **todo o sistema ao redor do modelo**.

---

# 21. Conclusão

O principal aprendizado obtido a partir do workshop é que a evolução da Inteligência Artificial está deslocando parte do desafio de simplesmente produzir código para **projetar, especificar, avaliar e controlar sistemas inteligentes**.

Agentes podem executar tarefas, utilizar ferramentas e interagir com outros agentes. Porém, autonomia sem arquitetura, avaliação e governança pode ampliar erros na mesma velocidade em que amplia produtividade.

Para profissionais e estudantes de tecnologia, isso reforça a importância de continuar estudando fundamentos de Engenharia de Software ao mesmo tempo em que novas práticas relacionadas à IA são incorporadas.

A pergunta deixa de ser apenas:

**“O que a IA consegue fazer?”**

e passa também a ser:

**“Como podemos provar que ela está fazendo aquilo que deveria, dentro dos limites que definimos?”**

---

# Créditos e reconhecimento

Este material de estudo foi desenvolvido a partir dos conteúdos, conceitos e reflexões apresentados no **Workshop de Inteligência Artificial**, realizado em **03 de agosto de 2026**, na **Universidade Paulista — UNIP**, e ministrado pelo **Dr. Marcelo Nogueira**.

Os tópicos apresentados durante o workshop serviram como ponto de partida para pesquisa, organização e aprofundamento deste documento.

O material complementar e as explicações adicionadas posteriormente possuem finalidade educacional e de compartilhamento de conhecimento com estudantes, desenvolvedores e demais profissionais da comunidade de tecnologia.

**Palestrante:** Dr. Marcelo Nogueira
**Workshop:** Inteligência Artificial
**Instituição:** Universidade Paulista — UNIP
**Data:** 03/08/2026

---

## Referências complementares para estudo

Para aprofundamento, recomenda-se consultar documentação técnica e literatura atualizada sobre:

* Large Language Models e modelos multimodais;
* Retrieval-Augmented Generation;
* Knowledge Graphs e GraphRAG;
* sistemas de agentes;
* Spec-Driven Development;
* Eval-Driven Development;
* Model Context Protocol;
* comunicação Agent-to-Agent;
* Human-in-the-Loop;
* governança, observabilidade e guardrails em sistemas de IA.

**Material organizado para fins educacionais e de disseminação de conhecimento na comunidade de tecnologia.**
