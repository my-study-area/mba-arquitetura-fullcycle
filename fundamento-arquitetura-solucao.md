# Fundamentos de Arquitetura de solução

- Suporte administrativo: contato@fullcycle.com.br


## Materiais

## Software enterprise
### Alinhando as expectativas
- focado em fundamentos de arquitetura de software e solução
- irá ter código
- primeiros módulos são mais teóricos
- um módulo por mês
- teremos uma agenda de calendários


### Introdução


### Softwares enterprise
- grandes sistemas de grandes corporações
- grande empresa ou uma unidade de negócio de uma grande empresa
- agência de governo ou uma agência governamental
- multinacional

### Ecossistema enterprise
- governança
  - pessoas
  - processos
  - tecnologia

```text
              Pessoas
                /\
               /  \
              /    \
             /      \
            /        \
           /Governança\
          /____________\
Processos                Tecnologia
```


### Escalabilidade
- primeira característica não funcional
- mantem a mesma capacidade para uma carga baixa ou alta de acessos
- permite adicionar ou remover instâncias

### Disponibilidade
- deixar o sisema disponível para uso, em momento de baixo uso e em momento de stress
- não é somente o sistema estar disponível para utilizar, mas também ter uma funcionalidade disponível num determinado momento. Ex: ao solicitar o extrato de uma período de 12 meses o sistema somente gera o relatório via email num momento no futuro.

### Segurança
- o que você sabe? R: uma senha
- o que você tem? R: pendrive
- o que você é? R: digital para confirmar


### Customização e modularização
- uma empresa compra um sistem ERP e sua empresa deve adaptar a sua empresa para poder utilizar o sistema


### Integração
Integração é a capacidade de sistemas diferentes trocarem dados, comandos ou eventos de forma útil para o negócio. Em ambientes enterprise, ela deixa de ser exceção porque a solução quase nunca é um sistema isolado: há módulos internos, produtos comprados, serviços de terceiros e legados que precisam operar em conjunto. Por isso, projetar software enterprise exige avaliar desde o início se os componentes conseguem se comunicar sem criar atrito operacional excessivo.



### Observabilidade
Observabilidade é a capacidade de inferir o comportamento interno de um sistema a partir dos seus sinais externos, especialmente quando parte do ecossistema funciona como black box. Em ambientes enterprise, isso importa porque o sistema quase nunca opera isolado: ele depende de integrações internas e de terceiros, e nem sempre existe acesso direto ao que acontece dentro de cada componente. O dado de entrada e o dado de saída se tornam evidências operacionais para validar se o comportamento esperado realmente ocorreu. Sem essa capacidade, a integração existe, mas a confiança operacional não.



### Slides - Material Didático



## Solution Architecture
### O que é arquitetura de solução
Arquitetura de solução é o processo de definir a estrutura, os componentes, os módulos, as interfaces e o comportamento de uma solução de software para atender requisitos funcionais e não funcionais. Ela existe porque implementar um sistema sem um desenho prévio costuma resolver apenas partes isoladas do problema, sem garantir coerência técnica e operacional. O foco está em decidir como a solução será organizada antes da implementação detalhada, especialmente quando há múltiplos elementos, integrações e restrições relevantes.


### Perfil da pessoa arquiteta de solução
- tem domínio em diversos domínios (negócio), por exemplo, sistema contábil
- conhecimento em diversas tecnologias com base em experiências anteriores
- leva em consideração o contexto, restrições de negócios, custos
- preparada para entregar soluções empresariais


### Soft skills
- habilidades comportamentais
- saber se adaptar em diversos tipos de projetos e contextos
- se comunicar com pessoas que conhecem o domínio, departamentos técnicos, parceiros externos, área jurídica
- saber liderar
- inteligencia emocional para saber lidar com as pressões do dia a dia
- trabalho em equipe


### Princípios para arquitetar uma solução
- alinhamento com objetivos de negócio
- flexibilade
- reusbildaade: identificar o que existe, reutilizar 
- Interoperabilidade é a capacidade de uma solução trocar informação e operar em conjunto com outros sistemas de forma previsível. Mesmo quando um sistema nasce aparentemente isolado, ele tende a entrar no ecossistema organizacional e depender de integrações futuras, o que torna esse princípio estrutural desde o início. Retomando o cenário enterprise já conhecido, a decisão arquitetural precisa considerar como a solução expõe e consome pontos de integração sem acoplamento excessivo. Abordagens como arquitetura hexagonal e ports and adapters ajudam justamente a criar fronteiras claras para que a aplicação se conecte ao exterior sem contaminar o núcleo da solução.
- manutenabilidade: manutenção do sistema de forma fácil
- compliance com normal regulatórias: um sistema tem que saber com lidar de acordo com a legislação de uma região
- 

### Iniciando com TCO
> "Uma boa arquitetura de solução abrange os casos de uso de negócios, a solução técnica e os serviços de infraestrutura subjacentes como componentes separados. Ele também pode ser usado para calcular o custo total de propriedade (TCO) do sistema, para que os gestores da empresa possam entender o impacto financeiro da solução."

Fernando, Chanaka. Solution Architecture Patterns for Enterprise (p. 54). Apress. Kindle Edition.


### Aprofundando no TCO
- métrica financeira que representa o custo total de comprar, desenvolver e operar uma solução ao longo do tempo

A decisão entre comprar uma solução pronta e construir internamente depende do custo total ao longo do ciclo de vida, não apenas do esforço inicial. Se a capacidade já existe no mercado e não compromete o diferencial competitivo da empresa, comprar pode ser economicamente superior porque reduz custo de desenvolvimento e acelera adoção. Retomando o TCO já estabelecido, a análise correta pergunta quanto custa possuir a solução inteira, e não apenas quanto custa começar. O ponto central é verificar se aquilo pertence ao core business ou apenas apoia o negócio principal.

- formato de custos:
  - aquisição
  - implementação
  - manutenção
  - operação
  - inativação


### Enterprise architecture vs solution architecture 
**Enterprise Architecture**    
Enterprise Architecture é a arquitetura com visão corporativa. Ela organiza a estrutura da corporação como um todo e estabelece diretrizes que valem para toda a organização, não para um sistema isolado. Seu escopo inclui pessoas, processos e tecnologia, porque decisões corporativas precisam alinhar operação, forma de trabalho e base tecnológica. Por isso, ela funciona como referência superior para qualquer solução que venha a ser criada.


**Solution Architecture**    
Solution Architecture atua no nível de uma solução específica. Seu papel é definir a estrutura, as características, os comportamentos e as relações de um sistema determinado, incluindo com quem ele se comunica e como se integra ao restante do ambiente. Retomando a definição de arquitetura de solução já estabelecida, o ponto novo aqui é seu posicionamento: ela não nasce autônoma, mas dentro de limites organizacionais maiores. Isso significa que a solução é desenhada para resolver um problema concreto sem ignorar o enquadramento corporativo.

- uma solução de arquitetura está dentro de uma arquitetura enterprise


### 3 Camadas da arquitetura de solução 
- arquitetura focada no negócio (nível 0)
- arquitetura focada na área técnica (nível 1)
- arquitetura focada no deployment (nível 2)


### Nível 0 Negócio 

- visão deixa claro os objetivos da solução de uma forma mais empírica, lógica e que deixe claro sua razão de existir
- define os principais objetivos que vão guiar a solução 


#### Camada de negócio e prioridade da visão
A camada de negócio, no nível 0, começa antes de qualquer decisão técnica: ela procura entender por que a solução deve existir. Retomando a separação em três camadas, aqui o foco não é stack, integração ou deployment, mas a intenção do projeto. Nesse ponto, duas perguntas aparecem primeiro: qual é a visão da solução e qual é seu escopo. A visão vem antes do detalhamento porque ela orienta o que faz sentido construir.

#### Visão como formulação empírica dos objetivos
Visão é a formulação empírica dos objetivos da solução. Ela não descreve tudo com precisão analítica desde o início; ela captura a intenção central do projeto de um jeito suficientemente claro para orientar decisões. Seu papel é explicitar a razão de existir da solução no nível de negócio. Sem isso, a implementação pode até funcionar tecnicamente e ainda assim resolver o problema errado.

#### Razão de existir da solução
A razão de existir responde à pergunta que um time técnico frequentemente deixa implícita: por que isso está sendo construído e que transformação se espera causar. Essa resposta conecta a solução ao impacto de negócio, e não apenas à execução de tarefas. Quando a pessoa arquiteta entende essa razão, ela deixa de operar como alguém que apenas recebe demandas e passa a interpretar intenção. Isso evita decisões cegas, feitas sem compreender consequência, valor ou direção.

#### Visão nem sempre está escrita
Em muitos contextos enterprise, a visão chega incompleta, informal ou até confusa. Quem pede a solução costuma saber o que deseja mudar, para quem aquilo deve gerar benefício e qual percepção de valor espera criar, mas não domina os detalhes estruturais da solução. Por isso a visão precisa ser captada, não apenas lida em um documento. Esse caráter empírico exige escuta, repertório e capacidade de interpretar objetivos ainda pouco explícitos.

#### Como captar objetivos pouco explícitos
Captar a visão significa transformar uma ideia geral em direcionadores utilizáveis pela arquitetura. A pessoa arquiteta ouve sinais dispersos — problema percebido, público beneficiado, diferencial esperado, resultado desejado — e organiza isso como objetivos que passam a guiar a solução. Não se trata de adivinhar, mas de reconhecer padrões e refinar intenção com base na experiência. Esse processo é especialmente importante quando a demanda chega como “eu queria algo assim”, sem definição operacional suficiente.

#### Visão como guia das decisões da solução
A visão define os principais objetivos que vão orientar o restante da solução. Se a intenção é tornar uma compra mais simples, mais rápida e mais barata, então as decisões posteriores precisam preservar exatamente esses atributos. Retomando o princípio já estabelecido de alinhamento aos objetivos de negócio, a visão funciona como a forma inicial e concreta desse alinhamento. Ela cria um critério para avaliar se a solução está reforçando ou desviando da intenção original.

#### Exemplo: startup de venda de ingressos
No cenário da venda de ingressos, a camada nova não é a tecnologia usada para vender, mas a transformação pretendida: permitir uma compra extremamente simples, rápida e acessível em dispositivos como celular e tablet. A visão também inclui um efeito desejado no comportamento do usuário, como incentivar recorrência e fazer a pessoa voltar a comprar. Isso muda a leitura da solução: o sistema não existe apenas para processar ingressos, mas para reduzir atrito e aumentar conveniência percebida. Essa intenção é o que deve moldar o restante da arquitetura.

#### Stakeholders na leitura da visão
A visão não é construída olhando apenas para quem pediu a solução. Ela precisa considerar stakeholders que participam, sofrem impacto ou dependem do resultado, como funcionários, clientes, parceiros e outros envolvidos na interação com a solução. Esses atores ajudam a revelar necessidades, restrições e expectativas que a ideia inicial ainda não explicitou. Ler a visão corretamente inclui identificar quem precisa ser considerado para que a solução faça sentido no contexto real do negócio.

#### Visão de alto nível no nível 0
A visão de alto nível sintetiza o que a solução vai realizar, quais necessidades ela pretende atender e quem está envolvido nessa realização. Ela ainda não é escopo detalhado, nem decomposição funcional, nem desenho técnico. Seu valor está em fornecer uma leitura geral coerente do projeto antes que o detalhamento comece. No nível 0, entender essa visão é a base para que o escopo seguinte seja definido com direção correta.


### Nível 0 Escopo
- define os limtes da solução 
- problema que será resolvido, requisitos funcionais e não funcionais


### Domínio e contextos 
- entendimento aprofundado do negócio 
- ver o negócio do ponto de vista de seus participantes (vendedor, parceiro, diferentes departamentos)
- como esses contextos se comunicam e por qual linguagem


### Domínio, contextos e linguagem 
### Conflito semântico entre áreas
Retomando o cenário de venda de ingressos, o mesmo elemento do negócio recebe nomes diferentes conforme a área. Vendas chama de ingresso, enquanto suporte e parceiros podem chamar de ticket, mas nem sempre com o mesmo significado. Esse conflito semântico não é detalhe de vocabulário: ele altera entendimento operacional, requisitos e até o que cada time acredita que o sistema deve fazer. Quando a solução usa um termo sem respeitar o contexto, a comunicação falha antes mesmo de surgir qualquer problema técnico.

### Linguagem dependente de contexto
Contextos diferentes produzem linguagens diferentes porque cada área enxerga o negócio a partir da própria responsabilidade. Um termo válido em um contexto pode ser ambíguo ou enganoso em outro, mesmo dentro da mesma empresa. Por isso, a linguagem não pode ser tratada como algo neutro ou universal por padrão. Modelar o negócio exige descobrir como cada grupo nomeia entidades, ações e eventos no seu trabalho real.

### Ubiquitous Language
Ubiquitous Language é a prática de construir uma linguagem compartilhada e explícita entre pessoas de negócio e times de solução dentro de um contexto específico. Ela não elimina todas as diferenças entre áreas; ela organiza essas diferenças para que cada contexto use termos consistentes e compreensíveis para quem atua nele. Em vez de impor o vocabulário da pessoa arquiteta ou do time técnico, a solução passa a refletir a linguagem real do domínio. Isso reduz ambiguidades na análise, melhora a modelagem e evita decisões baseadas em interpretações implícitas.

### Impacto na modelagem do negócio
A modelagem do negócio depende da linguagem porque nomes carregam significado operacional. Se o sistema modela `ticket` como uma única coisa, mas a organização usa esse termo para ingresso e para chamado de suporte, o modelo nasce contaminado por ambiguidade. O resultado costuma ser requisito mal entendido, interface confusa e integração com semântica inconsistente. Um bom modelo começa pelo problema a resolver e pela forma como esse problema é descrito por quem vive o domínio.

### Glossário por área
Criar um glossário por área é uma prática simples para registrar como cada grupo se comunica e quais significados cada termo assume. Esse glossário funciona como um dicionário operacional: ele não serve para padronizar tudo à força, mas para tornar explícitas as diferenças relevantes. Em ambiente enterprise, isso ajuda a alinhar stakeholders, evitar ruído em workshops e documentar decisões semânticas que depois afetam APIs, telas e integrações. O valor está em transformar linguagem implícita em artefato consultável.

### Integração entre áreas e sistemas
Integração não falha apenas por protocolo, formato ou tecnologia; ela também falha por semântica. Se um sistema envia `ticket` e o sistema receptor interpreta esse campo em outro sentido, a integração pode funcionar tecnicamente e ainda assim produzir erro de negócio. O glossário e a linguagem ubíqua ajudam a definir contratos com significado claro, especialmente quando áreas diferentes participam do mesmo fluxo. Isso é decisivo para evitar que a solução conecte sistemas corretos sobre conceitos errados.

### Decisão arquitetural orientada pela linguagem
Ignorar a linguagem das áreas faz a solução nascer com a visão de quem projeta, e não com a visão de quem opera o negócio. Esse desvio compromete nomenclatura, modelagem, comunicação e adoção da solução. A camada de negócio já mostrou a importância de domínio e contextos; aqui o avanço é reconhecer que a linguagem é parte estrutural desse entendimento. Antes de escolher tecnologia, é preciso saber como o negócio nomeia aquilo que existe, o que acontece e o que precisa ser integrado.


### Lei de Conway 
A Lei de Conway afirma que sistemas tendem a reproduzir a estrutura de comunicação das organizações que os constroem. Isso acontece porque arquitetura não nasce apenas de requisitos e tecnologia: ela também é moldada por quem conversa com quem, com que frequência e com quais fronteiras institucionais. Quando áreas, times e papéis estão separados, o software costuma materializar essas separações em módulos, integrações e dependências.


### View viewpoints 
**View**    
View é a representação da arquitetura sob uma perspectiva específica. Ela mostra um ou mais aspectos estruturais da solução e evidencia como a arquitetura responde às preocupações de determinados stakeholders. Em outras palavras, a view é o artefato visível: o desenho, diagrama ou descrição que alguém consulta para entender a solução sob certo recorte. Seu valor está em tornar a arquitetura comunicável sem tentar mostrar tudo ao mesmo tempo.

**Viewpoint**    
Viewpoint é a regra de construção de uma view. Ele define quais preocupações devem ser consideradas, quais stakeholders motivam aquela perspectiva e quais padrões, modelos, convenções e templates devem ser usados para montar a representação. A distinção formal é esta: viewpoint é a lente; view é o resultado produzido por essa lente. Sem viewpoint, a documentação vira uma coleção arbitrária de diagramas sem critério claro de utilidade.

<details>
  <summary>Gerado por IA</summary>

  Sem problema! Vamos simplificar ao máximo com uma comparação do dia a dia: **a planta de uma casa**.

  Imagine que você vai construir uma casa. Você não entrega o mesmo desenho para todo mundo, certo?

  * O **eletricista** só quer saber onde passam os fios e ficam as tomadas.
  * O **encanador** só quer ver os canos de água e esgoto.
  * O **cliente (dono da casa)** quer ver onde fica a sala, o tamanho dos quartos e onde bate sol.

  Agora aplique isso aos dois conceitos:

  ---

  ### 1. Viewpoint = A "regra" de cada desenho

  Antes de desenhar, você precisa decidir **para quem** vai desenhar e **o que** precisa aparecer ali.

  * **Exemplo:** *"Vou fazer um desenho focado no eletricista, usando símbolos padrão de engenharia elétrica para mostrar apenas fios e disjuntores."*
  * Isso é o **Viewpoint**. É o ponto de vista escolhido e as regras de como montar o desenho.

  ### 2. View = O desenho pronto na mão da pessoa

  É o papel ou a tela que você realmente entrega depois de seguir aquelas regras.

  * **Exemplo:** A **planta elétrica** pronta que o eletricista segura na obra.
  * Isso é a **View**. É o diagrama final que mostra só um pedaço específico da solução, sem poluir com informações que aquela pessoa não precisa (como os canos do encanador).

  ---

  ### Resumindo em uma frase

  * **Viewpoint** é **como e por que** você decide olhar para o sistema (a lente).
  * **View** é **o diagrama pronto** que sai desse olhar (a foto).

  Na arquitetura de software, em vez de eletricista e encanador, você tem **programadores, equipe de infraestrutura, gerentes e usuários**. Cada um precisa de uma *view* diferente do mesmo sistema para entender o que importa para o trabalho dele.

  Qual parte ainda ficou confusa — a diferença entre os dois termos ou como isso funciona na prática em projetos de software?
</details>


### 4+1 
#### Modelo 4+1
O modelo 4+1 organiza a descrição arquitetural em quatro visões principais amarradas por cenários. Ele surgiu como uma forma clássica de documentar software sem tentar explicar tudo em um único diagrama. A utilidade do modelo está em separar preocupações diferentes da mesma solução, o que torna a análise mais clara para cada grupo envolvido. Em vez de competir com a ideia de view e viewpoint já estabelecida, ele a concretiza em um conjunto conhecido de visões recorrentes.

#### Cenários como elemento integrador
O “+1” do modelo são os cenários da solução. Eles funcionam como fio condutor porque mostram um comportamento real do sistema atravessando as demais visões, validando se a arquitetura faz sentido quando algo importante acontece. Retomando o cenário de compra de ingresso, o valor não está em desenhar caixas isoladas, mas em observar como a compra percorre estrutura lógica, fluxo de processo, organização de código e infraestrutura. Sem cenário, as visões podem virar descrições estáticas que não demonstram se a solução realmente responde ao problema.

#### Visão lógica
A visão lógica descreve como a solução é estruturada em termos de responsabilidades e partes relevantes para o comportamento funcional. No cenário de compra de ingresso, ela ajuda a separar elementos como fluxo de compra, validação, pagamento e emissão, mostrando como esses pedaços se relacionam para atender ao caso de uso. Esse recorte é útil quando a preocupação principal é entender a decomposição da solução e suas interações conceituais. Ele não responde onde o sistema roda nem como o time organiza o repositório; responde como a solução se organiza para funcionar.

#### Visão de processo
A visão de processo mostra o comportamento dinâmico da solução, especialmente fluxos, concorrência, comunicação e tratamento de execução. No cenário retomado, ela evidencia passos como iniciar a compra, acionar o meio de pagamento, confirmar o resultado, reenviar em caso de falha ou seguir para emissão e notificação por e-mail. Essa visão existe porque muitos riscos arquiteturais aparecem no movimento, não na estrutura estática: timeout, retry, sincronização e dependências temporais são exemplos típicos. Quando o problema envolve sequência operacional e reação a sucesso ou erro, essa visão ganha prioridade.

#### Visão de desenvolvimento
A visão de desenvolvimento representa como a solução é organizada para ser construída e mantida pelos times. Ela costuma tratar de módulos, pacotes, componentes de código, repositórios e fronteiras de implementação, conectando arquitetura à realidade do trabalho de engenharia. No mesmo cenário, a pergunta deixa de ser “como a compra acontece?” e passa a ser “como o software será particionado para que essa compra seja implementada e evoluída?”. Essa visão conversa diretamente com maintainability e também pode refletir restrições organizacionais, inclusive aquelas já discutidas brevemente ao falar de Lei de Conway.

#### Visão física
A visão física descreve onde a solução executa e como seus elementos são distribuídos em infraestrutura. No caso da compra de ingresso, ela inclui decisões sobre armazenamento de dados, uso de servidores, capacidade de escala e distribuição dos componentes em ambiente operacional. Esse recorte importa porque requisitos de disponibilidade, volume e desempenho não aparecem com clareza apenas na estrutura lógica. Quando a preocupação é operação real da solução, a visão física deixa explícitas as consequências de infraestrutura do desenho arquitetural.

#### O modelo como ferramenta, não como obrigação rígida
As quatro visões clássicas são uma referência forte, mas não precisam ser tratadas como lista imutável. O critério correto continua sendo a preocupação dos stakeholders e o risco que precisa ser esclarecido, então outros viewpoints podem ser mais úteis em certos contextos. Isso evita transformar o 4+1 em burocracia documental produzida por hábito. A arquitetura melhora quando cada visão existe para responder uma pergunta concreta sobre a solução.




### The “4+1” View Model of Software Architecture 
<details>
  <summary>Gerado por IA</summary>

  O **modelo 4+1** (criado por Philippe Kruchten) é um jeito organizado de aplicar **viewpoints** e criar **views** na arquitetura de software. Em vez de tentar explicar um sistema inteiro em um único desenho, ele divide a arquitetura em **4 visões principais** (cada uma olhando para uma preocupação diferente) e **+1 visão extra** que conecta e valida as outras.

  Pense no modelo **4+1** como um catálogo pronto de *lentes* (*viewpoints*) que já sabemos que funcionam bem para diferentes públicos do projeto.

  ---

  ### As 4 visões principais (as "lentes" técnicas)

  1. **Visão Lógica (Lógica):** Mostra **o que o sistema faz** em termos de regras, entidades e funcionalidades. Foca na estrutura funcional (classes, modelos de dados, serviços) para atender aos requisitos funcionais.
  * *Quem olha:* Desenvolvedores, designers de software, analistas.


  2. **Visão de Processo:** Mostra **como o sistema funciona em execução** — processos, threads, comunicação, concorrência, performance e escalabilidade.
  * *Quem olha:* Engenheiros de sistemas, especialistas em performance, desenvolvedores backend.


  3. **Visão de Desenvolvimento (ou Implementação):** Mostra **como o código é organizado** para o time construir e manter (módulos, pacotes, camadas, build, gestão de código).
  * *Quem olha:* Desenvolvedores, gestores de projeto, engenheiros de build/integração.


  4. **Visão Física (ou Implantação):** Mostra **onde o sistema roda na infraestrutura** — servidores, máquinas, nuvem, redes e como os componentes se espalham por eles.
  * *Quem olha:* DevOps, administradores de sistemas, infraestrutura.



  ---

  ### O "+1": Visão de Cenários (ou Casos de Uso)

  O **"+1"** são **cenários reais de uso** (ou casos de uso). Eles não são uma camada isolada como as outras quatro: eles **amarram tudo junto** mostrando como várias partes do sistema cooperam em uma situação concreta (por exemplo: *"o cliente finaliza uma compra"*).

  * **Por que existe o "+1"?** Para provar que as 4 visões fazem sentido juntas na prática, ajudar a descobrir elementos arquiteturais e servir de base para testes.

  ---

  ### Como isso conecta com View e Viewpoint?

  * Cada item do 4+1 (Lógica, Processo, Desenvolvimento, Física, Cenários) atua como um **viewpoint**: define o foco, o público e o tipo de diagrama mais útil para aquele recorte.
  * Quando você desenha o diagrama do **seu sistema** seguindo essas regras (ex.: o diagrama de implantação da sua aplicação na nuvem), você gerou a **view** correspondente.
</details>


### Risco vs Documentação 
#### Princípio risco versus documentação
Documentação arquitetural não deve ser produzida por reflexo, e sim como resposta ao risco relevante da solução. O critério central não é “documentar tudo”, mas registrar o suficiente para reduzir incerteza, evitar erro caro e permitir análise compartilhada onde a falha teria impacto real. Quando o risco é baixo, excesso de formalização vira custo sem retorno; quando o risco é alto, ausência de documentação vira negligência arquitetural.

#### Proporcionalidade entre criticidade e formalização
A quantidade de documentação e o nível de detalhe precisam ser proporcionais à criticidade da solução. Isso inclui impacto operacional, dificuldade de manutenção, número de integrações, possibilidade de efeito colateral e gravidade de falha. Formalizar pouco uma solução crítica deixa decisões implícitas demais; formalizar demais uma solução simples consome tempo que deveria ser investido em entrega e evolução.

#### Solução simples de baixo risco
Um CRUD para uma padaria ilustra um caso em que o risco tende a ser baixo: o domínio é pequeno, a manutenção costuma ser direta e o efeito de uma falha normalmente é limitado. Nesse cenário, produzir documentação extensa para cada viewpoint raramente se justifica, porque o custo de formalização supera o benefício de redução de risco. Ainda pode existir algum registro mínimo, mas não há motivo para tratar a solução como se fosse um ambiente crítico enterprise.

#### Solução crítica de alto risco
Uma transferência bancária envolve integração com Banco Central, microservices internos, mainframe, mensageria como Kafka e múltiplas plataformas institucionais. Nesse tipo de solução, um erro não é apenas um bug local: ele pode gerar impacto financeiro, regulatório, operacional e reputacional. Por isso, soluções críticas exigem mais documentação, mais validação cruzada e mais clareza sobre fluxos, dependências, exceções e plano de ação diante de falhas.

#### Viewpoints como instrumento de redução de risco
Os viewpoints já vistos anteriormente deixam de ser apenas uma forma elegante de representar arquitetura e passam a funcionar como mecanismo de controle de risco. Quanto maior a criticidade, maior a necessidade de enxergar claramente a solução sob perspectivas diferentes para expor dependências, responsabilidades e pontos frágeis. O objetivo não é multiplicar diagramas, e sim selecionar as views que realmente ajudam stakeholders a inspecionar o que pode dar errado.

#### Double check e explicitação de decisões
Em soluções críticas, documentar também significa criar condições para double check das decisões arquiteturais. Quando fluxos, integrações e responsabilidades ficam explícitos, outras pessoas conseguem revisar premissas, identificar lacunas e validar se a solução está coerente com o risco assumido. Sem essa formalização, a arquitetura depende demais de memória, interpretação individual e conhecimento tácito.

#### Custo de documentação desnecessária
Documentação também tem custo de produção, leitura, revisão e manutenção. Criar artefatos detalhados para um CRUD simples, de baixo impacto organizacional, consome energia sem reduzir um risco proporcional. Esse desperdício é comum quando a pessoa arquiteta iniciante tenta documentar tudo, como se formalização fosse sinônimo automático de maturidade.

#### Bom senso arquitetural em contexto enterprise
Arquitetura enterprise aumenta a necessidade de formalização porque o ambiente costuma combinar múltiplos sistemas, áreas, restrições e consequências amplificadas de falha. Ainda assim, nem toda solução dentro de uma organização grande merece o mesmo peso documental. O bom senso arquitetural consiste em avaliar risco real, escolher o nível adequado de formalização e decidir até que ponto vale aprofundar detalhes, em vez de aplicar o mesmo ritual documental a qualquer demanda.


### Questionário 


## Design Patterns
### Design Patterns
Design patterns são soluções recorrentes e nomeadas para problemas que aparecem repetidamente no desenvolvimento de sistemas. Eles não surgem como teoria abstrata, mas como consolidação de práticas que muitas pessoas já aplicaram diante de dificuldades semelhantes. O valor do pattern está em evitar que cada equipe precise reinventar a solução do zero sempre que o mesmo tipo de problema reaparece. Nomear essa solução também permite discutir arquitetura com mais precisão e menos ambiguidade.

- solução comuns para diversos tipos de problemas


### N tier e N layered architecture
- Arquitetura baseada em camadas (presentation, application, Data)



### Multi tenant architecture
#### Multi-tenant como modelo de atendimento a múltiplas empresas
Arquitetura multi-tenant permite que um único sistema atenda várias organizações diferentes sem exigir um deployment separado para cada uma. Cada organização funciona como um tenant, isto é, um inquilino lógico dentro da mesma aplicação. Esse modelo é comum em SaaS porque reduz esforço de manutenção e centraliza evolução do produto. Ele pode coexistir com arquitetura em camadas, mas não depende dela para existir.

#### Tenant e tenant ID
Tenant é a organização cliente que usa o sistema compartilhado, como a empresa 1 e a empresa 2 no exemplo do sistema de gestão financeira. O tenant ID é o identificador que permite ao sistema saber qual empresa está executando uma operação, acessando dados ou gerando transações. Esse identificador precisa acompanhar o fluxo da requisição para que leitura e escrita sejam direcionadas ao espaço correto. Sem essa identificação, o sistema perde a capacidade de separar dados entre clientes.

#### Fluxo de identificação na aplicação
Retomando o cenário das empresas usando a mesma aplicação, ambas entram pela camada de Presentation já conhecida, mas agora cada requisição carrega o tenant ID correspondente. A aplicação usa esse valor para decidir onde persistir e de onde consultar os dados. O ponto central não é a interface em si, e sim o roteamento correto da operação com base no tenant. Multi-tenant, portanto, depende de identificação consistente antes da persistência.

#### Segregação por banco de dados
A separação por banco cria um banco distinto para cada tenant, mesmo que a aplicação continue sendo única. Quando o sistema recebe `tenant_id = 1`, grava e consulta no banco da empresa 1; com `tenant_id = 2`, usa o banco da empresa 2. Essa estratégia aumenta o isolamento e facilita atender exigências de governança ou clientes com perfil mais sensível. Em troca, tende a elevar custo operacional, provisionamento e administração de múltiplos bancos.

#### Segregação por tabelas
A separação por tabelas mantém a mesma aplicação e o mesmo ambiente de dados, mas cria estruturas distintas para cada tenant, como `produto_1` e `produto_2`. Cada tabela armazena apenas os registros de uma empresa específica, o que preserva a separação sem exigir um banco por cliente. Essa abordagem fica entre o isolamento forte do banco dedicado e o compartilhamento mais intenso da tabela única. O custo é o aumento de complexidade estrutural à medida que o número de tenants cresce.

#### Segregação por chave de tenant
A separação por chave usa uma tabela compartilhada, como `produtos`, contendo também o identificador do tenant em cada registro. Nesse modelo, a consulta precisa sempre filtrar pelo tenant correto, por exemplo `select * from produtos where tenant_id = 1`. Essa costuma ser uma estratégia eficiente quando há muitos clientes de porte parecido, porque simplifica a estrutura física e concentra os dados em menos objetos. O risco principal é depender fortemente da disciplina de filtragem e modelagem para impedir vazamento entre tenants.

#### Critérios de escolha
A melhor estratégia depende de volume de dados, perfil de acesso, tamanho dos clientes e exigências regulatórias. Se mil empresas têm comportamento semelhante, a segregação por chave pode funcionar muito bem porque permite escalar aplicação e banco de forma compartilhada. Quando um cliente tem tráfego desproporcional ou requisitos específicos, o custo de isolá-lo passa a ser justificável. A decisão continua sendo um trade-off contextual, como já estabelecido anteriormente.

#### Isolamento especial para clientes grandes ou regulados
Retomando o exemplo, se um cliente como a Coca-Cola entrar na plataforma, ele pode gerar tráfego suficiente para degradar a experiência dos demais tenants. Além disso, esse cliente pode exigir que seus dados não coexistam com dados de outras empresas por razões de governança ou regulamentação. Nesse caso, faz sentido desviar esse tenant para um banco dedicado ou até para um deployment totalmente isolado. O sistema deixa de aplicar uma regra única para todos e passa a combinar estratégias conforme o peso e a restrição de cada cliente.

#### Combinação de estratégias na prática
Multi-tenant não obriga uniformidade absoluta entre todos os clientes. É válido manter a maioria dos tenants em tabela compartilhada com `tenant_id` e, ao mesmo tempo, reservar banco ou ambiente isolado para casos excepcionais. Essa combinação preserva eficiência para a massa de clientes menores e isolamento reforçado para tenants críticos. O desenho correto nasce do contexto do negócio, não de uma regra fixa.



### Stateless vs Stateful
- stateless: sem armazenar estado
- stateful: armazena estado


### Serverless
Serverless leva ao extremo a ideia de pagar apenas pela demanda real. Em vez de manter uma máquina ligada continuamente para garantir disponibilidade, a cobrança acontece quando há tráfego, execução, leitura, gravação ou armazenamento efetivamente consumidos. Isso resolve o problema do servidor sempre ligado em períodos ociosos, como durante a madrugada, sem deixar a aplicação indisponível caso alguém acesse fora do horário esperado. O ganho principal não é “não ter servidor”, mas trocar custo fixo de capacidade provisionada por custo variável de uso.



### Microsservicos
Microserviços organizam o sistema como um conjunto de serviços com responsabilidades específicas, em vez de concentrar tudo em uma única aplicação. O ganho principal não está apenas na divisão técnica, mas na capacidade de separar domínios, projetos e ownership dentro da organização. Essa decomposição permite que diferentes partes do sistema evoluam com mais independência. Retomando a ideia de desacoplamento já vista antes, aqui ela deixa de ser apenas interna à aplicação e passa a existir entre serviços distribuídos.

- banco de dados por microsserviço
- uma alternativa ao acoplamento síncrono e chamar outro serviço diretamente, ele se comunica com outros serviços através de utilização de eventos


### CQRS
- Command Query Responsability Segregation
- CQRS, Command Query Responsibility Segregation, separa explicitamente o caminho de escrita do caminho de leitura. A parte de comando existe para causar mutação de estado; a parte de consulta existe para recuperar dados. Essa segregação melhora clareza de modelo e pode aumentar performance, porque cada lado passa a ser desenhado para um objetivo diferente, em vez de forçar um único fluxo a servir bem aos dois.
- Command Stack: local onde contém mudanças de estado
- Comandos não retornam dados
- Query stack: área voltada excluisivamente a leitura
- Banco de dados de escrita separado do banco de leitura
- CQS, Command Query Separation, é a ideia de que uma operação deve ou executar uma ação ou retornar dados, mas não os dois ao mesmo tempo. CQRS leva essa separação para um nível arquitetural mais alto, organizando a aplicação em fluxos distintos de comando e consulta. A diferença central está no escopo: CQS é um princípio mais localizado, enquanto CQRS estrutura partes inteiras do sistema em torno dessa divisão.
- O problema maior está na invalidação do cache

### Entendendo cache
- Uma aplicação com banco de dados demora 900ms para processar uma resposta. Se uma mesma operação é executada, é realizada mais uma chamada para a mesma resposta. 
#### Cache como reaproveitamento de resultado
Cache é uma camada que guarda o resultado de uma operação cara para reutilizá-lo em requisições futuras iguais. Ele existe para reduzir latência e evitar trabalho repetido, especialmente quando a aplicação faria nova consulta ao banco e novo processamento para produzir exatamente a mesma resposta. Em vez de recalcular tudo a cada acesso, o sistema tenta reaproveitar um valor já pronto. O ganho aparece quando a mesma leitura se repete com frequência.

#### Fluxo básico de consulta com cache
O fluxo começa pela requisição chegando à aplicação, que consulta o cache antes de consultar o banco. Se o valor já estiver lá, a resposta volta rapidamente sem executar novamente o processamento pesado nem acessar a persistência principal. Se o valor não estiver disponível, a aplicação segue o caminho normal, busca os dados, processa o resultado e responde ao usuário. Esse encadeamento transforma o cache em uma camada de atalho para leitura.

#### Cache miss
Cache miss acontece quando a aplicação procura um dado no cache e não o encontra. Nessa situação, o sistema ainda precisa executar o fluxo completo: consultar banco, processar a resposta e só então devolver o resultado. O miss não é erro; ele é o comportamento esperado na primeira execução ou depois que o valor deixou de ser válido. A consequência é maior tempo de resposta naquele acesso específico.

#### Gravação do resultado após o processamento
Depois de produzir a resposta no fluxo normal, a aplicação grava esse resultado no cache para reutilização posterior. Essa etapa é o que permite que a próxima requisição equivalente seja atendida com muito menos custo. Retomando o cenário da mesma consulta repetida logo em seguida, o primeiro acesso pode levar cerca de 900 ms, mas ele prepara o terreno para os acessos seguintes. Sem essa gravação, toda requisição continuaria pagando o custo completo.

#### Cache hit
Cache hit acontece quando o dado procurado já está armazenado no cache e pode ser retornado imediatamente. Nesse caso, a aplicação evita nova ida ao banco e evita repetir o processamento pesado que já foi feito antes. O efeito prático é redução de latência para o usuário e redução de carga nos componentes de backend. Quanto maior a repetição de leituras equivalentes, maior tende a ser o benefício.

#### Cache como componente externo de alta velocidade
Como já visto na externalização de estado, o cache costuma ficar em um componente externo especializado, e não preso à instância da aplicação. É comum usar soluções em memória, como Redis ou Memcached, porque o objetivo é acessar dados com latência muito menor do que a de um banco transacional. Embora seja possível guardar resultados em outras estruturas, o uso de memória é o que normalmente entrega o ganho esperado. A escolha da tecnologia depende do perfil de acesso e do custo operacional aceitável.

#### Redução de carga e relação com leitura
Lembra da otimização de leitura em CQRS: aqui a ideia é complementar esse caminho reduzindo ainda mais o custo das consultas repetidas. Quando uma resposta pronta é reaproveitada, o banco recebe menos leituras e a aplicação consome menos CPU com processamento redundante. Isso melhora a capacidade do sistema de atender mais requisições com a mesma infraestrutura. O cache, portanto, não acelera apenas uma chamada isolada; ele redistribui carga no sistema inteiro.

#### Consistência de dados e o problema da invalidação
O principal trade-off do cache aparece quando o dado original muda, mas a cópia armazenada continua antiga. Se o estoque em cache está em 10 e uma venda reduz o valor real para 9, manter o valor antigo significa responder com informação inconsistente. Por isso, usar cache não é apenas guardar respostas rápidas; é também decidir quando elas deixam de ser confiáveis. A invalidação existe para remover ou atualizar entradas que já não representam o estado correto, e esse é o ponto mais delicado do padrão.



### Estratégias de invalidação de cache
#### O problema central da invalidação
Retomando o uso de cache já estabelecido, o ganho de performance só se sustenta enquanto o dado armazenado continua confiável. O ponto crítico não é apenas guardar respostas rápidas, mas decidir quando uma entrada deve expirar, ser substituída ou ser sincronizada com a fonte original. Sempre que a aplicação altera o estado real, surge o risco de o cache continuar servindo uma versão antiga. Estratégias de invalidação existem para controlar esse trade-off entre frescor dos dados, custo operacional e eficiência de leitura.

#### Time-Based Invalidation
Time-Based Invalidation remove uma entrada após um intervalo previamente definido, como cinco ou dez horas. A lógica é simples: o sistema assume que, passado aquele tempo, o valor armazenado já não deve mais ser considerado confiável. Essa abordagem funciona bem quando existe previsibilidade de atualização, como relatórios regenerados em horários conhecidos ou conteúdo informativo que tolera algum atraso. O benefício é a simplicidade; a limitação é que o dado pode ficar velho antes do prazo ou ser removido cedo demais.

#### TTL
TTL, ou Time to Live, é o tempo de vida associado a uma entrada de cache. Ele materializa a invalidação baseada em tempo ao definir por quanto tempo aquele valor pode permanecer válido antes de expirar automaticamente. Embora a ideia seja próxima de Time-Based Invalidation, o foco aqui está no atributo configurado em cada item armazenado, e não apenas na regra conceitual de expiração. Escolher um TTL curto melhora frescor, mas reduz taxa de hit; um TTL longo aumenta reaproveitamento, mas amplia o risco de inconsistência.

#### LRU
LRU, Least Recently Used, remove do cache o item menos usado recentemente quando a memória atinge o limite. Essa estratégia não decide validade por idade absoluta do dado, mas por recência de acesso, assumindo que o que ficou muito tempo sem uso tem menor probabilidade de ser necessário logo em seguida. Em um cache com espaço para A, B e C, a chegada de D força a saída do item menos recentemente acessado. Isso é útil quando o padrão de acesso privilegia localidade temporal e o problema principal é falta de memória, não atualização de conteúdo.

#### MRU
MRU, Most Recently Used, faz o oposto: descarta o item acessado ou atualizado mais recentemente. Esse comportamento parece contraintuitivo, mas faz sentido quando a versão mais nova precisa ser substituída imediatamente por outra ainda mais atual. Retomando o cenário da CDN, um vídeo já cacheado pode precisar ser removido justamente por ser a versão corrente que acabou de ser substituída por uma nova publicação. MRU é menos comum como política geral de cache, mas é útil em cenários de substituição direta da versão ativa.

#### LFU
LFU, Least Frequently Used, remove a entrada com menor frequência de acesso quando o cache está cheio. O critério não é quando o item foi usado pela última vez, mas quantas vezes ele foi usado ao longo do tempo observado. Se A teve 7 acessos, B teve 6, C teve 5 e D teve 10, o item C é o candidato natural à remoção. Essa política favorece conteúdos com demanda recorrente e tende a preservar itens populares mesmo que não tenham sido acessados nos instantes mais recentes.

#### Write-Through Invalidation
Write-Through Invalidation atualiza o cache no mesmo momento em que a escrita é persistida na fonte principal, como o banco de dados. Retomando o exemplo da notícia, ao salvar a alteração do texto no banco, o sistema já grava a nova versão também no cache, deixando a próxima leitura pronta para ser atendida com o valor atualizado. Essa estratégia reduz a chance de servir dado antigo logo após uma escrita e favorece sistemas com muitas leituras e poucas gravações. O custo é aumentar o trabalho de escrita, porque cada alteração precisa ser persistida em dois lugares.

#### Write-Back Invalidation
Write-Back Invalidation prioriza a atualização do cache e posterga a persistência no armazenamento principal para depois. Em vez de gravar imediatamente no banco, o sistema registra primeiro no cache e só sincroniza com o disco em um momento posterior, como na expiração da entrada ou em uma rotina assíncrona. Isso reduz pressão imediata sobre a persistência e pode ajudar em cenários com alta taxa de escrita, mas introduz risco maior: durante o intervalo antes da sincronização, o cache contém o estado mais novo e o banco ainda está atrasado. A estratégia exige cuidado porque falhas antes do flush podem comprometer consistência e durabilidade.

#### Critério de escolha
A escolha da estratégia depende do motivo pelo qual a entrada precisa sair do cache. Se o problema é frescor previsível, TTL e invalidação por tempo resolvem com baixo custo cognitivo; se o problema é limite de memória, LRU, MRU e LFU definem quem deve ceder espaço; se o problema é sincronização entre leitura rápida e escrita, Write-Through e Write-Back tratam o momento da atualização. Em termos arquiteturais, não existe política universalmente melhor: cada opção troca simplicidade, custo de escrita, taxa de hit e consistência observável. O acerto está em alinhar a política ao padrão real de acesso e atualização do sistema.



### Distributed lock
- problema surge com race condition (problema de corrida), concorrência
- lock distribuído é a solução

```js
import * as zookeeper from 'node-zookeeper-client';

const zkClient = zookeeper.createClient('localhost:2181');
const lockPath = '/product-id';

// faz lock em um registro
function lock() {
  return new Promise<void>((resolve, reject) => {
    zkClient.create(lockPath, zookeeper.CreateMode.EPHEMERAL, (error, path) => {
      if (error) {
        reject(error);
      } else {
        resolve();
      }
    });
  });
}

// faz unlock em um registro
function unlock() {
  return new Promise<void>((resolve, reject) => {
    zkClient.remove(lockPath, -1, (error) => {
      if (error) {
        reject(error);
      } else {
        resolve();
      }
    });
  });
}
```

<details>
  <summary>Anotações</summary>

  #### Condição de corrida em estoque
  Condição de corrida acontece quando duas requisições concorrentes leem o mesmo estado antes que uma delas conclua a atualização. No cenário de estoque com uma única unidade, dois clientes podem consultar ao mesmo tempo e ambos enxergarem o produto como disponível. Se as duas operações prosseguirem sem coordenação, o sistema vende o mesmo item duas vezes. O problema não está na leitura isolada, mas na ausência de exclusão mútua durante a operação crítica.

  #### Por que lock local falha em ambiente distribuído
  Um lock local funciona apenas dentro do processo ou da máquina que o criou. Em uma aplicação com várias instâncias rodando em servidores diferentes, cada instância enxerga apenas o próprio lock e continua concorrendo com as demais. Isso torna o mecanismo insuficiente para proteger operações compartilhadas, como atualização de estoque, saldo ou reserva. Retomando o cenário do e-commerce, bloquear a compra em uma instância não impede que outra instância venda o mesmo produto.

  #### Lock distribuído
  Lock distribuído é um mecanismo externo que concede exclusão mútua entre múltiplas instâncias de um sistema. Em vez de cada aplicação decidir sozinha se pode executar uma operação, todas consultam um coordenador comum que registra quem adquiriu o lock primeiro. Quem obtém o lock executa a alteração crítica; as demais requisições precisam esperar, falhar ou tentar novamente depois. O valor do padrão está em preservar consistência mesmo com escala horizontal.

  #### Benefícios operacionais do lock distribuído
  O ganho mais direto é impedir que duas instâncias alterem o mesmo recurso ao mesmo tempo, preservando a consistência dos dados já discutida anteriormente. Há também redução de contenção desnecessária no banco, porque o conflito passa a ser resolvido antes de várias instâncias disputarem linhas e transações simultaneamente. Isso evita pressão excessiva sobre a persistência e reduz o risco de lentidão causada por concorrência mal coordenada. O lock externo centraliza a arbitragem de acesso ao recurso crítico.

  #### Deadlock
  Deadlock ocorre quando duas execuções ficam bloqueadas esperando recursos que a outra já possui. Se o sistema 1 trava o registro A e precisa do B, enquanto o sistema 2 trava o B e precisa do A, nenhum dos dois consegue avançar. O resultado é paralisação mútua até que haja timeout, cancelamento ou intervenção do mecanismo de coordenação. Em sistemas distribuídos, esse risco exige ordem consistente de aquisição de locks e políticas claras de expiração.

  #### Ferramentas de lock distribuído
  Zookeeper, ETCD, Redis e Consul são opções comuns para coordenar locks em sistemas distribuídos. Essas ferramentas mantêm estado compartilhado entre nodes e oferecem mecanismos de consenso, replicação ou liderança para que o lock continue válido mesmo com múltiplas máquinas. A escolha não é apenas tecnológica; ela define o equilíbrio entre consistência, latência, throughput e custo operacional. Também importa se a equipe vai operar cluster próprio ou consumir um serviço gerenciado.

  #### Trade-off entre consistência e throughput
  Ferramentas voltadas a consistência forte tendem a confirmar melhor a replicação do lock entre nodes antes de considerá-lo válido. Isso reduz o risco de duas instâncias acreditarem que possuem o mesmo lock, mas aumenta o custo de coordenação e limita throughput. O Zookeeper aparece nesse perfil: mais rigor na consistência, menor volume de requisições comparado a soluções mais leves. Já abordagens mais rápidas, como Redis em memória, podem exigir mais cuidado com replicação e failover para não sacrificar correctness.

  #### Zookeeper, ETCD, Redis e Consul
  O Zookeeper é forte em coordenação distribuída e consenso, por isso é usado em cenários que priorizam consistência, como gerenciamento de nodes. O ETCD ocupa papel semelhante em ecossistemas como Kubernetes, servindo como armazenamento confiável de estado distribuído. O Redis entrega alta velocidade por operar tipicamente em memória, mas a replicação entre nodes pode introduzir janelas de desatualização em caso de falha do master. O Consul também entra como alternativa de coordenação distribuída, especialmente quando a arquitetura já utiliza ferramentas da HashiCorp.

  #### Fluxo prático de lock e unlock
  O fluxo básico tem quatro passos: conectar ao coordenador, solicitar o lock de uma chave, executar a operação crítica e liberar o lock. Se a chave já estiver bloqueada, a tentativa seguinte recebe erro, exceção ou sinalização equivalente, em vez de prosseguir com a alteração concorrente. Retomando o exemplo do produto, a chave pode representar algo como `/product/id/1`, identificando exatamente o recurso protegido. O unlock é obrigatório ao final para permitir que a próxima requisição continue.

  #### Lock zone e namespaces no exemplo
  A lock zone é a área lógica associada à chave bloqueada no coordenador distribuído. Em ferramentas como Zookeeper, essa chave pode ser organizada em namespaces hierárquicos, como `/product/a/id/data/...`, o que ajuda a estruturar locks por domínio, entidade ou operação. Essa organização não muda o princípio do lock, mas melhora legibilidade e governança do espaço de chaves. No código, a implementação tende a ser simples: tenta bloquear, executa a atualização e libera ao concluir.
</details>



## Design Patterns - (parte2)

### Configuration
- ajuda a modificar em tempo de execução as configurações do software
<details>
  <summary>Anotações da aula</summary>

  #### Configuration em tempo de execução
  Configuration é o padrão de tratar parâmetros operacionais do sistema como dados mutáveis em runtime, sem exigir rebuild, redeploy ou reinicialização completa do processo. Isso inclui credenciais, URL de APIs externas e políticas como tempo e quantidade de retries. A motivação é operacional: esses valores mudam em produção com frequência maior do que o código de negócio. Quando a aplicação consegue absorver essas mudanças dinamicamente, o ciclo de vida da configuração deixa de depender do ciclo de vida do processo.

  #### O problema do modelo baseado em reboot
  No modelo mais comum, a configuração é lida no startup a partir de `.env`, arquivo de configuração ou variáveis de ambiente, e fica congelada até o próximo reboot. Esse modelo funciona enquanto os parâmetros permanecem estáveis, mas se torna custoso quando uma senha de banco muda ou uma API externa troca URL ou credencial em produção. Reiniciar a aplicação para aplicar uma alteração operacional pode causar indisponibilidade ou, no mínimo, consumir tempo desnecessário de operação. O problema não está em externalizar a configuração, e sim em depender de restart para recarregá-la.

  #### Dados operacionais que mudam em produção
  Credenciais de banco de dados, senha de integração de e-mail, URL de API externa e parâmetros de retry são exemplos de dados operacionais, não de regra de negócio. Eles existem para ajustar como o sistema se conecta, autentica e reage a falhas no ambiente real. Como esses valores variam por ambiente e podem mudar sem alteração funcional do software, faz sentido tratá-los como configuração recarregável. Essa separação reduz o acoplamento entre mudança operacional e entrega de código.

  #### Endpoint dedicado de recarga
  Uma forma direta de aplicar o padrão é expor um endpoint dedicado, como `/configuration`, para receber uma requisição de atualização. Esse endpoint não representa uma funcionalidade de negócio; ele existe para acionar a recarga das configurações em execução. Ao receber a requisição, a aplicação substitui os valores antigos pelos novos ou relê sua fonte de configuração. O ponto central é que a atualização acontece dentro do processo já em execução, sem reboot completo.

  #### Boot parcial de configuração
  Boot parcial significa reinicializar apenas a parte responsável por carregar e disponibilizar configurações, preservando o restante da aplicação em funcionamento. Em vez de derrubar o processo inteiro, o sistema recarrega somente os componentes afetados pelos parâmetros alterados. Isso é especialmente útil quando a mudança envolve conexão com banco, autenticação em serviço externo ou política de retry. O ganho operacional vem de aplicar a mudança com impacto muito menor do que um restart global.

  #### Mecanismo de atualização por diferentes protocolos
  A recarga não depende de HTTP. O mesmo gatilho pode vir de uma mensagem em fila, de um serviço externo de configuração ou de qualquer canal capaz de sinalizar que os parâmetros mudaram. Quando a aplicação consome esse evento de atualização, ela executa o mesmo processo de recarga das variáveis relevantes. O padrão, portanto, não é o endpoint em si, mas a capacidade de reagir a uma mudança de configuração em runtime.

  #### Exemplo operacional: senha, URL externa e retry
  Se a senha do banco de dados mudar em produção, reiniciar toda a aplicação apenas para atualizar esse valor mistura uma alteração operacional com o ciclo de deploy. O mesmo vale quando a API de e-mail troca credencial ou quando a URL de um serviço externo precisa ser ajustada rapidamente. Até parâmetros de retry entram nessa categoria: mudar tempo de espera ou número de tentativas pode ser uma resposta operacional a instabilidade momentânea. Com recarga dinâmica, o sistema absorve essas mudanças sem interromper toda a execução.

  #### Limite e consequência arquitetural
  O padrão não elimina a necessidade de externalizar a configuração; ele estende essa prática para permitir atualização em runtime. Isso exige que a aplicação tenha pontos claros onde a configuração é lida, armazenada e recarregada com segurança. A consequência arquitetural mais importante é separar o ciclo de vida da configuração do ciclo de vida do processo. Essa base será reutilizada quando credenciais e dados sensíveis exigirem mecanismos mais específicos de gestão.
</details>



### Secret Management
- problema: troca de senhas entre desenvolvedores para validar aplicação em ambiente de desenvolvimento. Rotação de senhas
- o secret management resolver esse problema
- Exemplos:
  - Hashcorp Vault
  - AWS Secret Manager
    - armazena segredos
    - rotacionamento automático
    - SDK para recuperar os valores em tempo de execução



### Circuit breaker
Circuit Breaker é um padrão de resiliência operacional que interrompe temporariamente a comunicação entre serviços quando uma dependência começa a falhar ou degradar. A analogia com o disjuntor elétrico é precisa: em vez de deixar a sobrecarga se propagar e causar dano maior, o circuito é aberto para bloquear novas chamadas. Em sistemas distribuídos, esse bloqueio evita que um serviço saudável continue insistindo em uma dependência já comprometida. O objetivo não é esconder a falha, mas transformá-la em uma falha rápida e controlada.

Na comunicação entre Microsservicos 

Tratamento de falhas pode ocorrer no microsserviço 1 ou 2.



### Sequencing
- Sequencing é um padrão usado para gerar identificadores de forma centralizada em ambientes com muitos microserviços e alta taxa de transações. O problema surge quando vários serviços precisam criar IDs ao mesmo tempo e a geração local deixa de ser confiável o suficiente para garantir unicidade operacional. Em sistemas muito distribuídos, uma colisão de identificadores pode comprometer transações, rastreamento e integridade de dados. O padrão existe para transformar a emissão de IDs em uma responsabilidade especializada e controlada.



### API Gateway
- Utilizado para centralizar as requisições
- autenticação centralizada

API Gateway é o ponto único de entrada para um conjunto de serviços internos. Em um sistema distribuído, expor cada microserviço com seu próprio IP, rota ou subdomínio aumenta a complexidade para o cliente e revela a topologia interna da solução. Quando carrinho, checkout, catálogo e busca aparecem como destinos separados, a borda do sistema fica fragmentada. O gateway organiza essa entrada e esconde essa divisão atrás de uma interface única.



### Arquitetura baseada em eventos
EAD: Event Driven Architecture (Arquitetura orientada a eventos)

- eventos ocorrem no passado. Ex: pedido recebido, pedido processado etc
- tipos de eventos:
  - event notification: notifica que alguma coisa aconteceu
  - event carried state transfer: traz os dados completos do evento. Ex: informação do cliente, produto, cartão de crédito, etc.
  - event sourcing: grava tudo que acontece. Todas as mudanças de estado armazenando todas as alterações de uma conta bancária, por exemplo. Com essa informação é possível reprocessar todo os eventos novamente
- um evento poder ser o gatilho de entrada para outro sistema
- coreografia vs orquestração

<details>
  <summary>Anotações aula</summary>

  #### Arquitetura baseada em eventos
  Arquitetura baseada em eventos é um estilo em que os serviços reagem a fatos já ocorridos, em vez de dependerem principalmente de chamadas síncronas diretas entre si. Esse modelo ganha valor em ambientes com microserviços e alto volume de processamento, porque reduz o acoplamento temporal entre produtor e consumidor. Em vez de o serviço A esperar a resposta do serviço B para continuar, ele publica um evento e outros serviços processam esse fato no seu próprio ritmo. O resultado é uma comunicação assíncrona mais adequada para fluxos distribuídos e escaláveis.

  #### Evento como fato no passado
  Um evento representa algo que já aconteceu no domínio ou no sistema: compra realizada, estoque baixado, nota fiscal gerada, entrega concluída. Essa característica é central porque o consumidor não está pedindo que algo aconteça; ele está reagindo a uma mudança de estado já consumada. Retomando o cenário de compra realizada, o fluxo encadeia efeitos como estoque, nota fiscal e entrega sem exigir chamadas síncronas diretas entre todos os serviços. Isso transforma o processamento distribuído em uma sequência de reações a fatos publicados.

  #### Message broker no fluxo assíncrono
  O message broker recebe os eventos publicados por um sistema e os disponibiliza para outros sistemas interessados. Ele funciona como intermediário da comunicação assíncrona, evitando que cada serviço precise conhecer diretamente todos os demais consumidores. No fluxo de compra, o serviço que detecta a compra publica o evento, e os demais serviços leem esse evento para executar suas responsabilidades. Essa mediação permite que novos consumidores sejam adicionados ao ecossistema com menos impacto sobre quem produz o evento.

  #### Event Notification
  Event Notification é o tipo de evento usado apenas para informar que alguma coisa aconteceu, normalmente com payload pequeno e focado em identificação e estado. Um exemplo é uma mensagem como `id = 1` e `status = aprovado`, suficiente para disparar uma ação no consumidor sem carregar o contexto completo. Esse formato é útil quando o evento serve como gatilho e perde valor depois do processamento imediato. Por isso, ele costuma representar mudança de estado e não necessariamente precisa ser preservado como registro rico de negócio.

  #### Event Carried State Transfer
  Event Carried State Transfer carrega os dados completos necessários para que outro sistema processe o fato sem depender de consultas adicionais imediatas. Em vez de apenas informar que a compra foi realizada, o evento pode trazer produto, condições de pagamento e parcelas. Esse formato é apropriado quando o conteúdo do evento precisa ser armazenado, reutilizado ou servir de base para decisões futuras. A diferença prática está em escolher entre notificar um fato mínimo ou transferir o estado relevante daquele fato.

  #### Event Sourcing
  Event Sourcing é a abordagem de persistir a sequência de mudanças de estado ocorridas no sistema, em vez de guardar apenas o estado final atual. Com esse histórico, torna-se possível reconstruir o estado presente reprocessando os eventos desde o início. O valor arquitetural está em preservar a trilha completa da evolução do sistema, o que viabiliza auditoria, recuperação e migração de modelagem. Em sistemas distribuídos, isso transforma o histórico de eventos em fonte primária de verdade sobre o que aconteceu.

  #### Reprocessamento e snapshots
  Quando o histórico completo existe, um sistema novo pode ser reconstruído a partir dos eventos antigos até alcançar o estado atual. Retomando a analogia bancária, o saldo pode ser recalculado somando créditos e subtraindo débitos desde a abertura da conta, embora o uso cotidiano prefira cache ou snapshot para não recomputar tudo sempre. Snapshot reduz custo operacional ao materializar um estado intermediário, enquanto o histórico continua permitindo reprocessamento integral quando necessário. Essa combinação equilibra desempenho no presente e capacidade de reconstrução no futuro.

  #### Delta de mudança de estado
  Em muitos cenários, o evento registra o delta entre um estado e outro, e não uma cópia completa de todos os dados da entidade. Isso reduz redundância e mantém o foco na transição que realmente ocorreu. No contexto de Event Sourcing, a sequência desses deltas permite recompor a trajetória completa do objeto ou processo. A utilidade desse modelo depende de conseguir interpretar corretamente cada alteração dentro da ordem em que aconteceu.

  #### Coreografia
  Coreografia é a coordenação distribuída em que cada serviço reage aos eventos recebidos e publica novos eventos, sem um controlador central decidindo cada próximo passo. No fluxo de compra, um evento leva ao processamento de estoque, que gera outro evento, que dispara nota fiscal, que por sua vez habilita entrega e atualização de status. Esse modelo favorece desacoplamento e autonomia dos serviços, mas também espalha a lógica do processo entre vários participantes. Como consequência, entender o fluxo completo exige observar a cadeia de eventos e não apenas um único serviço.

  #### Orquestração e compensação
  Orquestração concentra a coordenação do processo em um componente que decide a ordem das etapas e como reagir a falhas. Ela se torna importante quando certas operações precisam ocorrer em sequência controlada e, se algo falhar, devem ser desfeitas em ordem por meio de compensação. No cenário de compra, um erro na emissão da nota pode exigir desfazer efeitos anteriores ou acionar um plano alternativo para manter consistência do processo. Compensação não apaga o que aconteceu fisicamente; ela executa novas ações que neutralizam os efeitos de etapas anteriores em um fluxo distribuído.
</details>


### Pub Sub
- topico: publica e recebe eventos, ondeo sistema A envia um evento de compra aprovada e o sistema B gera a nota fiscal, o sistema C separa o produto no estoque e o sistema C envia um email.
- sistema A é chamado de produtor e os sistemas B e C são chamados de consumidores



### Backend for frontend
- Backend for frontend

Backend for Frontend é um padrão em que um backend é criado para atender um frontend específico, retornando apenas os dados que aquele cliente realmente usa. O objetivo não é expor uma resposta genérica para todos os canais, mas adaptar a saída conforme a necessidade de consumo. Isso reduz acoplamento entre interface e serviços internos, porque a composição da resposta passa a refletir o contexto do cliente. Em vez de obrigar todo frontend a filtrar excesso de dados, o backend já entrega um payload adequado.


### Sidecars
- Aplicação auxiliar que ajuda a aplicação princiap
- por exemplo, aplicação com responsabilidade de exportar os dados para um sistema de logs

Sidecar Application é uma aplicação auxiliar implantada ao lado da aplicação principal para executar responsabilidades operacionais sem colocar essa lógica dentro do código de negócio. O ponto central não é apenas existir um componente separado, mas ele ficar “colado” à aplicação, acompanhando seu ciclo de execução e atuando localmente sobre comunicação, observabilidade ou configuração. Esse arranjo reduz acoplamento entre a lógica funcional e capacidades transversais. A aplicação principal continua focada no domínio, enquanto o sidecar assume tarefas de infraestrutura próximas dela.



### Service Mesh
> "Uma malha de serviço é uma camada de infraestrutura dedicada que você pode adicionar as suas aplicações. Ele permite adicionar recursos de forma transparente, como observabilidade, gerenciamento de tráfego e segurança, sem adicioná-los ao seu próprio código"

[https://istio.io/latest/about/service-mesh/](https://istio.io/latest/about/service-mesh/)

<details>
  <summary>Anotaçẽos do resumo</summary>

  #### Service Mesh
  Service mesh é uma camada de infraestrutura dedicada adicionada ao ambiente dos serviços para aplicar capacidades transversais sem colocar essa lógica no código de negócio. Essa camada concentra recursos como observabilidade, segurança e gerenciamento de tráfego de forma transparente para a aplicação. O ganho arquitetural está em padronizar comportamentos operacionais entre microsserviços sem reimplementar as mesmas preocupações em cada serviço.

  #### Relação com sidecars
  Retomando o cenário de sidecars, a diferença agora é a coordenação global. O sidecar já separava responsabilidades transversais da aplicação principal; a mesh transforma vários proxies locais em uma malha gerenciada por políticas comuns. Isso permite que regras e comportamentos deixem de ser decisões isoladas por serviço e passem a ser administrados como infraestrutura distribuída.

  #### Camada de infraestrutura dedicada
  Uma camada de infraestrutura dedicada existe para retirar do serviço responsabilidades que não pertencem à lógica funcional, mas que precisam existir em runtime. Em vez de cada aplicação implementar autenticação, retentativas, coleta de métricas e regras de acesso, a malha injeta essas capacidades no caminho da comunicação. O efeito prático é reduzir acoplamento entre código de negócio e preocupações operacionais.

  #### Gerenciamento de tráfego
  Gerenciamento de tráfego na mesh significa controlar como um serviço pode se comunicar com outro e sob quais condições. Isso inclui permitir ou bloquear chamadas entre serviços, impedir acesso à internet por política de egresso e aplicar retries quando uma dependência falha. Retomando o cenário de sidecars, aquelas decisões locais de tráfego agora podem ser definidas e distribuídas de forma uniforme para toda a malha.

  #### Policy enforcement
  Policy enforcement é a aplicação efetiva de políticas de comunicação e acesso no caminho entre os serviços. A malha usa essa capacidade para definir quem pode acessar quem e quais regras devem ser obedecidas durante a troca de requisições. Isso desloca a imposição das regras para a infraestrutura, o que evita espalhar validações operacionais por vários códigos de aplicação.

  #### Segurança e observabilidade na malha
  A segurança já conhecida via sidecar passa a ser coordenada em escala pela mesh, que aplica mecanismos como mTLS de forma transparente entre serviços. Ao mesmo tempo, como todo o tráfego passa pelos proxies, a infraestrutura consegue observar a comunicação distribuída e identificar cadeias como A → B → C → D, além de localizar degradações em um ponto específico. Essa visibilidade é valiosa porque transforma a rede entre serviços em uma fonte padronizada de métricas e diagnóstico.

  #### Customização de load balancing
  A mesh também permite customizar a estratégia de load balancing além do comportamento padrão, como round robin. Se duas instâncias têm capacidades diferentes, a distribuição pode ser ajustada para favorecer uma delas, como em uma proporção 60-40. Isso torna o balanceamento sensível ao contexto operacional real, e não apenas a uma divisão uniforme de requisições.

  #### Envoy
  Envoy é o proxy usado junto aos serviços para interceptar e encaminhar a comunicação da malha. No arranjo descrito, cada serviço recebe um Envoy ao seu lado, e a chamada não vai diretamente de A para B: ela passa do serviço A para o Envoy local, depois para o Envoy do serviço B, e só então chega ao destino. Como o tráfego atravessa esses proxies, a infraestrutura consegue observar, controlar e modificar o comportamento da comunicação.

  #### Control Plane
  Control plane é o componente que centraliza a coordenação da malha. Ele recebe métricas e informações do tráfego capturado pelos proxies e também publica configurações que alteram o comportamento de todos os Envoys distribuídos nas aplicações. Essa separação entre proxies executando decisões localmente e um plano central distribuindo políticas permite governança consistente sem exigir mudanças manuais serviço por serviço.

  #### Fluxo prático de funcionamento
  No fluxo prático, o serviço A não chama o serviço B diretamente; ele entrega a requisição ao Envoy local, que a encaminha ao Envoy do destino. Como esse caminho é intermediado por proxies gerenciados, a malha pode aplicar retries, circuit breaker, regras de acesso, segurança e coleta de métricas sem alterar o código da aplicação. Quando uma nova política é definida no control plane, ela é propagada para os proxies e passa a valer em todos os pontos da comunicação onde aquela regra se aplica.
</details>


### Referências
- [Microservices](https://martinfowler.com/articles/microservices.html)
- [What do you mean by “Event-Driven”?](https://martinfowler.com/articles/201701-event-driven.html)
- [Solutions Architect's Handbook: Kick-start your solutions architect career by learning rchitecture design principles and strategies](https://www.amazon.com/Solutions-Architects-Handbook-Kick-start-architecture-ebook/dp/B0855XQZ44/ref=sr_1_1?crid=14KQT9QKZ13KN&keywords=solution+architect+handbook&qid=1676911165&s=books&sprefix=solution+architect+handbook%2Cstripbooks%2C105&sr=1-1)
- [Solution Architecture Patterns for Enterprise: A Guide to Building Enterprise Software Systems]https://www.amazon.com/Solution-Architecture-Patterns-Enterprise-Building-ebook/dp/B0BQ69KGLB/ref=sr_1_1?keywords=solution+architecture+patterns+for+enterprise&qid=1676911335&s=books&sprefix=solution+architecture+p%2Cstripbooks%2C82&sr=1-1)
- [CQRS by Greg Young](https://cqrs.files.wordpress.com/2010/11/cqrs_documents.pdf)
- [The BFF Pattern (Backend for Frontend): An Introduction](https://blog.bitsrc.io/ff-pattern-backend-for-frontend-an-introduction-e4fa965128bf)
- [Service Mesh - Istio](https://istio.io/)
- [Envoy Proxy](https://www.envoyproxy.io/)
- [Kong API Gateway](https://docs.konghq.com/)


### Questionário



### Slides - Material Didático
- [Slides](https://mbafullcycle.s3.us-east-1.amazonaws.com/fundamentos-arquitetura-de-solucao/DesingPatternsArquiteturaSolucao.pdf)



## AWS Well-Architected Framework
### Arquitetura de solução para cloud
<details>
  <summary>Anotações da aula</summary>

  ## Workloads e arquitetura de solução em cloud
  Workload é o conjunto da solução que precisa operar em produção: aplicação, dados, integrações, requisitos operacionais e restrições de negócio. Em cloud, ele deixa de ser apenas um desenho lógico e passa a exigir decisões concretas sobre onde cada parte vai executar e como será sustentada no dia a dia. Por isso, arquitetura de solução em cloud não se limita a descrever componentes; ela precisa transformar necessidades de negócio em uma composição real de serviços, com critérios claros de operação, segurança e qualidade.

  ## Especialização por provedor
  A especialização por provedor existe porque AWS, Azure e Google Cloud oferecem catálogos, modelos operacionais e serviços gerenciados diferentes para resolver problemas parecidos. Saber arquitetura de forma genérica continua importante, mas não é suficiente quando a solução precisa sair do papel e ser implementada. O arquiteto precisa reconhecer qual serviço de um cloud provider atende cada necessidade do workload, porque essa escolha afeta custo, operação, escalabilidade, segurança e manutenção.

  ## Mapeamento do workload para serviços de cloud
  Mapear um workload para serviços de cloud é a etapa em que capacidades abstratas da solução viram recursos concretos do provedor. Uma necessidade de processamento, armazenamento, mensageria ou exposição de APIs precisa ser associada a serviços específicos, e essa associação é uma decisão arquitetural, não apenas operacional. Quando esse mapeamento é mal feito, a solução até pode funcionar, mas tende a operar com mais risco, mais custo e menos previsibilidade.

  ## Boas práticas arquiteturais em cloud
  Boas práticas arquiteturais são critérios usados para evitar que a solução seja apenas funcional no papel e frágil em produção. Elas orientam decisões para que o workload rode de forma eficiente, segura e sustentável ao longo do tempo. Em cloud, isso inclui pensar desde o início em como a solução será implantada, monitorada, protegida e ajustada conforme a carga e as restrições do ambiente.

  ## Execução operacional, segurança e compliance
  Executar bem uma solução em cloud significa projetá-la para operar continuamente, e não apenas para ser entregue. Segurança e compliance entram como requisitos arquiteturais porque normas regulatórias, controles de acesso e proteção de dados influenciam diretamente a escolha e a configuração dos serviços. Uma arquitetura correta precisa nascer preparada para atender essas exigências, em vez de tentar adicioná-las depois como remendo.

  ## Papel do arquiteto e do desenvolvedor em cloud
  O arquiteto de solução precisa dominar ao menos uma cloud porque suas decisões dependem das capacidades reais do provedor escolhido. O desenvolvedor também precisa de noção prática de cloud, já que o código será executado dentro de uma infraestrutura com serviços, limites, integrações e mecanismos operacionais específicos. Em ambientes modernos, desenvolver e arquitetar deixaram de ser atividades isoladas do contexto de execução.

  ## AWS Well-Architected Framework
  O AWS Well-Architected Framework é uma referência de boas práticas criada pela AWS para avaliar e orientar workloads executados em sua plataforma. Ele funciona como um framework de análise arquitetural que ajuda a verificar se a solução está sendo desenhada e operada de forma consistente com critérios reconhecidos de qualidade. Seu valor está em transformar preocupações difusas, como segurança, eficiência e confiabilidade, em perguntas e pilares objetivos de avaliação.

  ## Pilares de avaliação
  Os pilares de avaliação organizam o framework em dimensões arquiteturais que permitem examinar a solução por múltiplos ângulos, e não apenas pelo fato de ela funcionar. Cada pilar representa um conjunto de preocupações que orienta decisões técnicas e operacionais ao longo do ciclo de vida do workload. Essa estrutura cria uma base sistemática para revisar a arquitetura e identificar melhorias antes que problemas apareçam em produção.

</details>



### AWS Well-Architected
- É um framework de como você vai trabalhar, podendo ser na AWS, GCP e outros provider
- Os 6 Pilares do AWS Well-Architected Framework
  -  Excelência Operacional
  -  Segurança
  -  Confiabilidade
  -  Eficiência e performance
  -  Otimização de custos
  -  Sustentabilidade



### Excelência operacional
Excelência operacional se manifesta no dia a dia do workload, não apenas no momento do deploy. Retomando o workload já estabelecido, o ponto central agora é mantê-lo funcionando com controle enquanto o time desenvolve, corrige, evolui e responde a mudanças. Operar bem significa sustentar a execução real da solução, com capacidade de perceber desvios e agir antes que eles virem impacto de negócio. Por isso, operação se parece mais com ajuste contínuo do que com uma configuração feita uma única vez.

- ajuste contínuo e melhoria contínua
- observabilidade
- métricas 
- logs
- rastreabilidade
- monitores de uptime



### Princípios da excelência operacional
- execute operações como código (IAC). Ex: terraform ou cloudformation
- faça mudança frequentes, pequenas e reversíveis
- refine os procedimentos de operações com frequências
- antecipe falhas
- aprenda com todas as falhas operacionais



### Segurança
- O pilar de segurança descreve como aproveitar as vantagens das tecnologias de nuvem para proteger dados, sistemas e ativos de uma forma que possa melhorar sua postura de segurança.
- segurança também é um procedimento para manter a segurança 
- implemente uma base de identity forte
- é preciso ter rastreabilidade para uma auditoria e com  logs suficientes para reconstruir o que aconteceu
- proteger dados em transito e reposuso
- dados de bancos de dados produtivos não devem ser acessíveis pelos desenvolvedores 


### Confiabilidade
O pilar de confiabilidade abrange a capacidade de uma carga de trabalho de executar sua função pretendida de forma correta e consistente quando é esperado. Isso inclui a capacidade de operar e testar a carga de trabalho durante todo o seu ciclo de vida.

- recupere-se automaticamente de falha (self-healing). Self-healing é a capacidade de o próprio sistema detectar uma falha e retornar a um estado operacional sem intervenção humana direta. Esse mecanismo existe porque depender de alguém para reiniciar serviço, remover pod ou reconstruir componente aumenta tempo de indisponibilidade e torna a operação frágil. No cenário em que a aplicação A sobrecarrega a aplicação B até ela travar, a arquitetura confiável prevê como B volta ao ar automaticamente. A autocura depende de condições previamente configuradas, não de improviso no momento da falha.
- teste procedimento de recuperação
- escale horizontalmente para aumentar a disponibilidade de carga de trabalho agregada 
- pare de adivinhar a capacidade. Se existe dados anteriores, basea-se nos dados históricos ou realize um teste de carga.




### Eficiência e Performance
A capacidade de usar recursos de computação com eficiência para atender aos requisitos do sistema e manter essa eficiência à medida que a demanda muda e as tecnologias evoluem.

- eficiente é o quão bem. Com menos fazendo mais, gastando menos e produzindo mais
- performance: 
- **Performance:** Mede a rapidez e a capacidade de resposta do sistema sob carga (como latência e *throughput*).
- **Eficiência:** Mede o quanto de recurso (CPU, memória, rede e custo) é gasto para produzir esse resultado.

Princípios:
- democratizar tecnologias avançadas
- torne-se global em minutos
- use arquitetura serverless (lambda, dynamodb, S3)
- experimente com mais frequência 
- "consider mechanical sympathy": usar a ferramenta certa para a situação mais adequada



### Eficiência e performance pt2
- "consider mechanical sympathy": usar a ferramenta certa para a situação mais adequada



### Otimização de custos
Capacidade de executar sistemas para forncer valor de negócios ao preço mais baixo

- fazer mais gastando menos
- implemente o cloud finance management
- adote um modelo de consumo
- meça a eficiencia geral
- para de gastar dinheiro em trabalhos que não geram diferenciais competitivo
- analise e atribua despesas



### Sustentabilidade
A capacidade de melhorar continuamente os impactos da sustentabilidade, reduzindo o consumo de energia e aumentando a eficiência em todos os componentes de uma carga de trabalho, maximizando os benefícios dos recursos provisionados e minimizando o total de recursos necessários.



### Princípios gerais
- pare de adivinhar suas necessidade de capacidade. Faça testes de carga para identificar a necessidade real
- sitemas de teste em escala de produção
- automatize a experiementação arquitetônica
- guie a sua arquitetura usando dados. Ex: logs e outras informações
- melhorar durante os dias de jogo, atualização contínua



### Navegando no AWS Well Architected



### 10 Principios design na Azure
- Design for self healing: desenhar aplicação para se auto curar
- Deixa as coisas redundantes: várias AZs
- Minimize a coordenação: quanto menos por a mão para operar 
- Desenhe para escalar: crie para conseguir escalar
- Particionamento: separe os centros de custo
- Design for operations: crie forma de operar no dia a dia baseado em operações
- Use serviços gerenciados
- Use a melhor data storage para o melhor trabalho: diversos banco de dados e armazenamentos de arquivos
- Design for evolution: desenhe para evoluir



### Fechando o ciclo dos 3 níveis
- Arquitetura focada no Negócio (Nível 0)
- Arquitetura focada na área técnica (Nível 1)
- Arquitetura focada no deployment (Nível 2)

<details>
  <summary>Anotações da aula</summary>

  #### Três níveis da arquitetura de solução
  Arquitetura de solução pode ser organizada em três níveis complementares: negócio, técnica e deployment. Essa divisão existe para evitar que a solução seja tratada como apenas escolha de tecnologia ou apenas entendimento de requisitos. Cada nível responde a uma pergunta diferente: o que o negócio precisa, como isso será resolvido tecnicamente e como essa solução será provisionada e operada. O valor dessa estrutura está em transformar arquitetura em um raciocínio navegável, com etapas e competências claramente separadas.

  #### Arquitetura focada no negócio
  A arquitetura focada no negócio parte do problema que precisa ser resolvido e do contexto organizacional em que a solução existe. É nesse nível que decisões arquiteturais ganham direção, porque a solução técnica só faz sentido quando responde a necessidades reais, restrições e objetivos do negócio. Referências como viewpoints e Lei de Conway ajudam a enxergar que estrutura organizacional, comunicação e perspectiva dos stakeholders influenciam diretamente a forma da solução. Sem esse nível, a arquitetura corre o risco de ser tecnicamente sofisticada, mas irrelevante para o resultado esperado.

  #### Arquitetura focada na área técnica
  A arquitetura focada na área técnica traduz a necessidade do negócio em soluções implementáveis. Aqui entram as escolhas de patterns, abordagens de design e combinações tecnológicas capazes de atender ao problema com qualidade estrutural. Esse nível existe porque entender o negócio não basta: é preciso converter intenção em uma solução técnica coerente, sustentável e compatível com as restrições do sistema. Em outras palavras, é a camada em que o problema deixa de ser apenas demanda organizacional e vira desenho de solução.

  #### Arquitetura focada no deployment
  A arquitetura focada no deployment trata da melhor forma de provisionar, disponibilizar e sustentar os recursos que materializam a solução técnica. Esse nível concentra a preocupação com como a solução vai existir de forma operável no ambiente real, e não apenas no diagrama ou no código. Retomando o AWS Well-Architected, os pilares e princípios gerais entram aqui como referência de boas práticas para revisar se o deployment e a operação do workload estão maduros. Isso posiciona o framework como parte do terceiro nível, e não como substituto das decisões de negócio ou das escolhas técnicas.

  #### Integração entre negócio, técnica e deployment
  Os três níveis formam um ciclo, não uma sequência isolada de decisões independentes. O negócio define o problema e os critérios de valor; a técnica escolhe como resolver; o deployment garante que a solução seja entregue e sustentada com boas práticas. Quando um desses níveis falta, a arquitetura fica incompleta: pode haver alinhamento com o negócio sem viabilidade técnica, solução técnica sem operação madura, ou excelente deployment para uma solução que não resolve o problema certo. A arquitetura de solução madura surge justamente da integração entre essas três perspectivas.

  #### Fechamento do ciclo arquitetural
  Enxergar arquitetura por níveis melhora a capacidade de decidir o próximo passo e de identificar quais habilidades precisam estar presentes na equipe. Retomando o cenário já construído ao longo do capítulo, o mesmo workload nasce de uma necessidade de negócio, é transformado em solução técnica e depois é sustentado por práticas de provisionamento e operação. Essa visão evita reduzir arquitetura a uma lista de serviços cloud e também evita tratá-la como abstração sem execução. O ciclo se fecha quando a solução conecta intenção de negócio, desenho técnico e deployment bem arquitetado.
</details>



### AWS Well-Architecture
- https://aws.amazon.com/pt/architecture/well-architected/


### Slides do capítulo
- https://mbafullcycle.s3.us-east-1.amazonaws.com/fundamentos-arquitetura-de-solucao/aws-well-architected.pdf


### Questionário



## Observabilidade
### Falando sobre Observabilidade
Introdução sobre o asunto


### Conceitos básicos
- a observabilidade será utilizada por pessoas que não participaram do projeto e tem uma visão de caixa preta de como o sistema funcionam. Analisando os dados de entrada e os dados de saída

> Na teoria de controle, a observabilidade é definida como uma medida de quão bem os estados internos de um sistema podem ser inferidos a partir do conhecimento das saídas externas desse sistema. Simplificando, observabilidade é quão bem você pode entender seu sistema complexo.

[https://newrelic.com/blog/best-practices/what-is-observability](https://newrelic.com/blog/best-practices/what-is-observability)

- verificando os dados de entrada e saída



### Observabilidade vs Monitoramento
- monitoramento nos mostra que algo está errado. Se baseia em saber com antecedência quais sinais você deseja monitorar. É ler essas informação e notificar que algo aconteceu como um monitoramento de memória RAM que chega a 80% e gera um alerta informando esse comportamento.
- observabiidade nos permite permite perguntar o porquê utilizando logs, traces e métricas
- monitoramento diz **o quê** e observabilidade diz **o porquê**
<details>
  <summary>Anotações gerada por IA</summary>

  Imagine um **e-commerce** em pleno dia de promoção. O serviço de *checkout* (finalização de compra) começa a falhar e gerar muitos erros.

  A fronteira entre **monitoramento** e **observabilidade** fica clara no ponto em que o sistema passa de **avisar que há um desvio** para **explicar por que ele ocorre**.

  ---

  ### A fronteira na prática do incidente

  1. **Dado bruto vs. regra de alerta (Monitoramento):**
  A taxa de erro do *checkout* sobe de 0,4% para 6,5% e o tempo de resposta ultrapassa o limite configurado. O dado isolado vira alerta porque viola uma condição definida previamente pela equipe (com base na hipótese de que taxa de erro alta ou lentidão no *checkout* indicam problema). Isso responde: **o que saiu do normal?**
  2. **O limite do monitoramento:**
  O alerta grita que o *checkout* está falhando, mas **não diz a causa raiz**. Poderia ser falta de memória, instabilidade no banco de dados, um parceiro de pagamento fora do ar ou um bug após um deploy recente. Se a equipe sair reiniciando instâncias ou mexendo em configurações sem entender o motivo, cai na **tentativa e erro**.
  3. **A entrada da observabilidade:**
  A equipe usa **métricas**, **logs** e **traces** em conjunto para reconstruir o contexto e responder: **por que isso está acontecendo?**
  * **Traces** mostram que as requisições de *checkout* estão travando especificamente na chamada ao gateway de pagamento externo.
  * **Métricas** indicam que o pool de conexões ou *threads* está saturado esperando essa resposta lenta.
  * **Logs** revelam *timeouts* concentrados em uma rota específica logo após a ativação de uma nova regra de parcelamento ou de um lote de pedidos maior.


  4. **Correção e verificação:**
  Com o diagnóstico claro (por exemplo, lentidão/falha no serviço de pagamento gerando acúmulo de requisições e *timeouts*), a equipe aplica a correção adequada e acompanha os indicadores voltarem ao patamar esperado.

  ---

  ### Onde fica a linha divisória?

  | Momento | O que acontece | Quem está atuando |
  | --- | --- | --- |
  | **Antes / no disparo** | Compara estado observado com regra pré-definida e avisa o desvio | **Monitoramento** |
  | **Durante a análise** | Cruza métricas, logs e traces para descobrir a causa raiz | **Observabilidade** |
  | **Depois do ajuste** | Verifica se os sinais voltaram ao intervalo esperado | **Monitoramento** (confirmando o estado) |

  Note a fronteira exata: **o monitoramento termina ao apontar o sintoma fora do esperado; a observabilidade começa quando você precisa explicar o comportamento que gerou aquele sintoma.**
</details>



### Pilares vs Pipes
**Pilares versus pipes**    
A metáfora de pilares organiza logs, métricas e traces como categorias distintas de telemetria. Ela é útil para classificar sinais, mas é limitada para investigação, porque incidentes reais não aparecem separados por tipo de dado. A metáfora de pipes é mais operacional: os sinais se conectam em pontos de interseção e fluem juntos ao redor da mesma execução. O ganho não está em ter três fontes de dados, mas em conseguir correlacioná-las no mesmo contexto.

Pilares da observabilidade:
- tracing: é uma forma de rastrear o que está acontecendo em um sistema. Com ele é possível identificar os recursos do sistema que estão se comunicando (aplicação, banco de dados, apis, brokers, filas, etc). 
- métricas: qualquer medidas, dados que você consegue agregar
- logging (eventos): algo que ocorreu no pasado com data, erros etc

**Contexto como resultado da correlação**    
Contexto surge quando log, métrica e trace são lidos sobre o mesmo instante ou a mesma request. O trace pode mostrar que a inserção no banco demorou; a métrica pode revelar CPU do banco em 100%; o log pode registrar erro de conexão ou falha na operação de escrita. Cada sinal responde uma parte da pergunta, e a combinação reduz ambiguidade no diagnóstico. Sem essa correlação, a equipe vê fragmentos; com ela, consegue reconstruir causa provável e impacto com mais segurança.



### Ferramentas populares
Principais ferramentas:
- Elastic Stack (open source). Coimposto por Elasticsearch (armazenamento, busca e análise), Kibana (visualização, exploração e investigação) e Logstash (coleta e processamento pesado)
- Datadog
- New Relic
- Splunk
- Dynatrace
- Prometheus / Grafana
- Jaeger (focado em trace distribuído)
- Zipkin
- Kiali

### OpenTelemetry
- OTEL (open telemetry)
- baseado no Open Tracing e Open Census
- baseado em:
  - especificação
  - protocolos
  - SDKs 
  - ferramentas de integração 

<details>
  <summary>Anotações da aula</summary>
  #### OpenTelemetry como camada de padronização
  OpenTelemetry consolida a proposta antes dividida entre OpenTracing e OpenCensus em um ecossistema único de especificações, protocolos e bibliotecas. Essa padronização existe para evitar que cada vendor imponha sua própria forma de instrumentar aplicações, o que criaria lock-in técnico e custo de migração. Quando a aplicação emite telemetria segundo uma especificação comum, o backend deixa de ditar o código de instrumentação. O efeito arquitetural é desacoplar a produção de sinais do destino onde eles serão armazenados e analisados.

  #### Especificações, protocolos e SDKs multi-linguagem
  A base do OpenTelemetry não é apenas uma biblioteca, mas um conjunto de regras sobre como representar e transportar telemetria. Protocolos comuns tornam previsível a integração entre aplicação, collector e backend, enquanto os SDKs evitam que cada equipe implemente a especificação manualmente. Em vez de escrever uma biblioteca própria em Go, Java ou Python para emitir traces, a aplicação importa o SDK já mantido pelo ecossistema. Isso reduz esforço, aumenta consistência e acelera a adoção em ambientes com múltiplas linguagens.

  #### Instrumentação e auto-instrumentação
  Retomando os sinais já estudados, a questão aqui não é redefini-los, mas produzir esses dados de forma sustentável. Instrumentação é o mecanismo que faz a aplicação emitir telemetria; em alguns casos, isso pode ocorrer automaticamente com apoio do runtime e de agentes, sem alterar o código de negócio. No exemplo citado para Java, a aplicação sobe com um parâmetro como `-javaagent`, e o sistema de instrumentação passa a observar a execução em tempo real para capturar dados relevantes. Esse modelo reduz customização manual e facilita padronizar a coleta entre serviços.

  #### Envio direto ao backend versus uso de collector
  Uma aplicação instrumentada pode enviar telemetria diretamente para um backend como Elastic Stack, New Relic ou Datadog, mas essa não é a única topologia possível. O collector atua como intermediário entre a aplicação e os destinos finais, recebendo os dados, tratando-os e encaminhando-os adiante. Essa camada intermediária melhora a flexibilidade operacional porque a aplicação deixa de conhecer detalhes de cada plataforma de observabilidade. O resultado é uma arquitetura mais estável diante de mudanças de fornecedor ou de estratégia de armazenamento.

  #### Collector agent e collector service
  O collector pode aparecer em dois papéis distintos. Como agent, ele fica próximo da aplicação e recebe a telemetria localmente; como service, ele roda como um serviço separado, possivelmente em outra instância ou em outro pod do Kubernetes, centralizando dados vindos de vários agents ou aplicações. Essa separação permite distribuir responsabilidades: coleta próxima da origem e processamento ou roteamento em um ponto mais central. Também é possível enviar dados diretamente da aplicação para um collector service, sem passar por um agent local.

  #### Sidecar aplicado ao collector
  Quando o collector roda no mesmo host da aplicação e se comunica diretamente com ela, a topologia corresponde ao padrão Sidecar. Nesse arranjo, o collector fica ao lado do serviço principal e assume responsabilidades auxiliares, como receber e encaminhar telemetria, sem misturar essa lógica ao código da aplicação. Retomando o cenário arquitetural já conhecido, o Sidecar aqui não é um conceito abstrato: ele se materializa como o collector local do OpenTelemetry. Isso simplifica a comunicação e reduz o acoplamento entre a aplicação e múltiplos backends externos.

  #### Collector como ponto de transformação
  O collector não serve apenas para repassar dados. Ele também funciona como ponto de tratamento e transformação da telemetria antes do envio ao destino final, permitindo adequar formato, fluxo ou roteamento sem alterar a aplicação instrumentada. Essa capacidade é importante porque desloca decisões operacionais para a infraestrutura de observabilidade, onde elas podem ser ajustadas por configuração. A aplicação continua emitindo dados padronizados, enquanto o collector adapta a entrega conforme a necessidade do ambiente.

  #### Troca de backend sem alterar código
  Se dois backends implementam o padrão do OpenTelemetry, a aplicação não precisa ser reescrita para trocar de destino. No exemplo apresentado, um fluxo que antes enviava dados para Elastic Stack pode passar a enviar para AWS CloudWatch apenas com mudança de endpoint e configuração no collector. A principal consequência é eliminar a necessidade de uma implementação específica para cada vendor. Essa portabilidade fortalece a autonomia da equipe e reduz o custo técnico de renegociar ferramentas.

  #### Envio para múltiplos backends
  O collector também permite encaminhar diferentes tipos de telemetria para destinos distintos ao mesmo tempo. Uma configuração pode enviar métricas para um backend, traces para outro e até duplicar parte dos dados para mais de uma plataforma, conforme a estratégia operacional da organização. Retomando o cenário de ferramentas já comparadas, isso viabiliza composições híbridas sem obrigar a aplicação a conversar com cada destino individualmente. A centralização do roteamento no collector preserva simplicidade no código e flexibilidade na operação.

  #### Por que o collector costuma ser a opção mais recomendável
  Enviar diretamente do código para cada backend é possível, mas tende a aumentar acoplamento e custo operacional. Com o collector, o trabalho de encaminhar dados fica concentrado em um componente especializado, em vez de espalhado por chamadas sincronizadas da própria aplicação. Isso protege o serviço principal de detalhes de integração e torna a arquitetura mais preparada para evolução. A recomendação prática é usar o collector como camada padrão e reservar o envio direto para casos específicos.

  #### Maturidade por linguagem e por tipo de sinal
  A adoção do OpenTelemetry exige verificar o estado de maturidade por linguagem e por sinal, porque nem tudo evolui no mesmo ritmo. Em algumas linguagens, traces e métricas já estão prontos para produção; em outras, métricas ou logs ainda podem estar em alpha ou nem implementados. Essa diferença afeta decisões de arquitetura, principalmente em ambientes poliglotas. Antes de padronizar a instrumentação, é necessário consultar o status oficial do ecossistema para saber o que está estável em cada stack.
</details>


## On-premise vs Cloud
### Contexto
- On-premise: a empresa tem a sua própria infraestrutura
- Cloud
- Modelo híbrido



### On-premise
- softwares são instalados localmente na empresa ou em um datacenter 
- custo inicial é alto 
- algo que deve ser lembrado: hardware possui depreciação
- Hardware exige manutenção
- Precisa de profissionais qualificados com conhecimento em hardaware, rede, software e virtualização, etc 
- escalabilidade é complexa devida a limitação de comprar de novos recursos 
- alta disponibilidade complexa (rodar em mais datacenters, fisicamente distante, ao mesmo tempo)




### On-premise Pt2
Vantagens:    
- alto controle sobre o software, hardaware, protocolos de segurança, etc 
- altamente customizável 
- acesso físico por profissionais da empresa 
- hardware normalmente é mais barato e poderoso do que máquinas padrão que rodam na cloud
- controle de dados 
- integração com sistemas legados 
- compliance e regulação (armazenamento, PCI, DSS, HIPPA (Health Care))
- custos previsíveis 
- sem lock-in 
- se bem dimensionadom o custo inicial se paga ao longo dos anos 
- ao longo prazo. se bem dimensionado, o custo pode ser menor do que soluções em cloud 



### Cloud computing
- custo alto ao longo do tempo para determinados serviços 
- alto custo para transferência de dados 
- previsibilidade de custos mais complexa
- vendor lock-in (serviços como dynamodb que não existe em outros lugares)
- riscos adicionais de segurança 
- controle limitado para fazer upgrades 
- compliance 
- integração pode ser mais complexa com sistemas legados 



### Cloud computing Pt2
- baixo custo inicial 
- escalabilidade de gforma simplificada 
- acessibilidade 
- alta disponibilidade (Regions e AZs) 
- custo com profissionais especializados em datacentem rede, hardware, etc 
- pay-as-you-go: pague conforme o uso 
- hardware exige manutenção 
- backups automzatizados
- serviços gerenciados 
- recuperação rápida em cados de desastres 
- amplitude de serviços 
- responsabilidade compartilhada 


<details>
  <summary>Anotações da aula</summary>

  ## Baixo custo inicial e democratização de entrada
  Baixo custo inicial significa que uma solução pode nascer sem o investimento upfront típico do on-premise. Free tiers e consumo sob demanda reduzem a barreira para validar uma ideia, lançar uma startup ou construir uma prova de conceito com gasto muito pequeno. Isso democratiza a entrada em mercados antes restritos a empresas que já possuíam infraestrutura tecnológica própria. O efeito arquitetural é direto: a decisão de experimentar deixa de depender de capital alto e passa a depender mais da capacidade de construir e iterar.

  ## Escalabilidade simplificada
  Retomando a escalabilidade já conhecida, o ponto novo aqui é a simplicidade operacional para expandir capacidade. Em cloud, milhares de máquinas podem ser provisionadas ou descartadas em minutos, sem compra, entrega e instalação física. Isso acelera resposta a picos de demanda e reduz o tempo entre perceber a necessidade e efetivamente atender a carga. O ganho não é apenas técnico; ele muda a velocidade com que o negócio consegue crescer.

  ## Amplitude de serviços e serviços gerenciados
  Cloud deixou de ser apenas infraestrutura virtualizada e passou a oferecer capacidades prontas de software, como banco de dados, cache, streaming, conversão de vídeo e machine learning. Serviços gerenciados existem para transferir ao provedor parte relevante da operação desses componentes, reduzindo o esforço de administrar tecnologias complexas como RDS, Redis, Elasticsearch ou Kafka. Isso não elimina decisões arquiteturais, mas diminui a necessidade de montar internamente toda a especialização operacional. Em vez de operar cada peça desde a base, a equipe consome uma capacidade já empacotada e automatizada.

  ## Operação mais simples e menor dependência de gestão física
  Uma vantagem prática da cloud é evitar a gestão direta de profissionais focados em data center, hardware e parte da operação física da infraestrutura. Mesmo quando a comparação financeira com equipes próprias não é trivial, continua existindo o custo organizacional de contratar, coordenar e manter essas competências. A cloud reduz esse peso porque abstrai grande parte da camada física. O resultado é uma operação mais concentrada na solução e menos na sustentação do ambiente.

  ## Regiões e zonas de disponibilidade
  Regiões são agrupamentos geográficos de infraestrutura do provedor, enquanto zonas de disponibilidade são data centers ou conjuntos isolados dentro de uma mesma região, conectados com baixa latência. Essa organização permite distribuir a solução entre ambientes fisicamente separados sem perder comunicação eficiente entre eles. Se uma zona falha por enchente, energia ou conectividade, outra pode continuar atendendo. A alta disponibilidade, já discutida antes como requisito, torna-se mais acessível porque a separação física vem pronta como capacidade do provedor.

  ## Distribuição geográfica e aderência regulatória
  A presença de múltiplas regiões em continentes diferentes permite aproximar dados e serviços do contexto jurídico e operacional necessário. Um sistema pode manter dados na Europa para atender exigências regulatórias locais, ao mesmo tempo em que opera outras partes em São Paulo ou nos Estados Unidos. Isso não elimina a necessidade de validar compliance, já tratada anteriormente, mas amplia as opções concretas de desenho. A localização da infraestrutura passa a ser uma configuração arquitetural, não uma obra física.

  ## Pay as you go
  Pay as you go é o modelo em que o custo acompanha o uso efetivo do recurso, em vez de exigir compra antecipada de capacidade. Em máquinas virtuais, esse princípio já existe, mas ainda há cobrança enquanto a instância permanece ligada, mesmo sem uso real naquele momento. Em modelos mais granulares, como funções como serviço, o pagamento pode ocorrer por requisição executada. Quanto mais o serviço abstrai a infraestrutura contínua, mais literal tende a ser o pagamento por consumo.

  ## Backups automatizados
  Backups automatizados são rotinas de proteção de dados incorporadas a serviços da cloud, principalmente aos gerenciados. Eles existem para reduzir o trabalho manual de agendar, executar, armazenar e validar cópias de segurança. Isso acelera a adoção de práticas mínimas de proteção operacional e reduz falhas causadas por processos artesanais. O benefício principal não é apenas conveniência, mas consistência operacional em tarefas que costumam ser negligenciadas.

  ## Recuperação rápida de desastres
  Recuperação rápida de desastres depende da capacidade de restaurar serviço e dados após falhas graves, e a cloud favorece isso ao combinar automação com múltiplas regiões e zonas. Em vez de reconstruir infraestrutura física ou depender de um segundo data center próprio, a solução pode ser redistribuída em ambientes já disponíveis no provedor. Isso encurta o tempo de resposta e reduz o esforço estrutural para implementar continuidade. Retomando o mesmo sistema do capítulo, ele pode nascer pequeno e depois ganhar redundância geográfica sem exigir duplicação física comprada pela empresa.

  ## Responsabilidade compartilhada
  Responsabilidade compartilhada é o modelo em que provedor e cliente respondem por partes diferentes da segurança e da operação. O provedor garante a base do serviço contratado, como disponibilidade da infraestrutura e funcionamento da plataforma sob seu domínio; o cliente continua responsável por configuração, acessos, uso correto e proteção daquilo que administra. Esse ponto corrige a ideia de que cloud elimina responsabilidade técnica. Cloud abstrai camadas, mas não substitui governança, arquitetura nem disciplina operacional.
</details>


### Modelo Hibrido e Multicloud
- pode ser considerado um modelo de transição 
- modelo alternativo para rer mais controle de adados e serviços específicos, porém, com as vantagens da nuvem 
- redução de custos para grande utilização sazonal
- integraçao de serviços pode ser complexa
- latência pode ser um grande problema 
- multicloud: uma empresa que utiliza serviços em clouds diferentes 



## Cloud Native
### Introdução
Resumo sobre o assunto de cloud native 


### Entendendo soluções Cloud Native
- Soluções desenhadas para rodar em ambientes de Cloud Computing
- São desenhados para tirar vantagens desses ambientes
- Modulares 
- Prontas para rodar de forma distribuída
- Ex:
  - Docker
  - Kubernetes, Helm, Istio, Linkerd, Envoy
  - Apache Kafka
  - Prometheus
  - OpenTelemetry
  - AWS Lambda
  - ArgoCD (deployment)
  - Produtos HashiCorp (Vault, Consul, Terraform)



### CNCF
- Cloud Native Computing Foundation. Faz parte da Linux Foundation
- organização sem fins lucrativos
- 153 projetos e contando
- Responsável por famosos projetos:
  - Kubernetes
  - Prometheus
  - OTEL
  - Envoy
  - Jaeger 
- Programas de certificação
  - CKAD (Certified Kubernetes Application Developer)
  - CKD (Certified Kubernetes Administration)
  - CKS (Certified Kubernetes Security Specialist)
  - KCNA (Kubernetes an Cloud Native Associate)
  - PCA (Prometheus Certified Associate)



### Tipos de projetos
- Graduated: projetos maduros
- Incubating
- Sandbox

<details>
  <summary>Anotações da aula</summary>

  #### Leitura de maturidade no ecossistema da CNCF
  As categorias de projeto da CNCF funcionam como um sinal de maturidade, risco e perfil de adoção. Elas não dizem apenas se uma ferramenta existe, mas em que estágio de confiança ela se encontra dentro do ecossistema cloud native. Para arquitetura de solução, isso importa porque escolher tecnologia não é só comparar funcionalidades: também é decidir quanto risco operacional e evolutivo o contexto suporta.

  #### Graduated
  Graduated é a categoria de projetos mais maduros dentro da CNCF. São iniciativas que já passaram por uso amplo, estabilidade técnica e validação mais extensa no mercado, o que reduz incerteza para adoção em ambientes críticos. Kubernetes é o exemplo mais evidente: a leitura arquitetural aqui é de menor risco relativo, maior previsibilidade e melhor encaixe para organizações com postura mais conservadora.

  #### Incubating
  Incubating ocupa o meio do caminho entre experimentação e maturidade consolidada. Esses projetos já demonstram valor real e, em muitos casos, podem ser usados em produção, mas ainda não têm o mesmo nível de validação ampla dos Graduated. A adoção costuma fazer mais sentido para equipes pragmáticas, que aceitam algum risco adicional em troca de acessar capacidades promissoras antes da maturidade máxima.

  #### Sandbox
  Sandbox reúne projetos novos que a CNCF considera promissores e dignos de acompanhamento. Nessa categoria, a expectativa é de mudança frequente, possível quebra de compatibilidade e evolução ainda instável, o que exige tolerância alta a risco técnico e operacional. Por isso, o perfil típico de adoção é o de early adopters: equipes dispostas a experimentar cedo, inclusive com versões muito iniciais.

  #### Adoção orientada por apetite a risco
  A categoria do projeto deve ser lida em conjunto com o risco aceitável do cenário. Se o sistema exige previsibilidade, estabilidade operacional e baixa margem para ruptura, a tendência é preferir opções mais maduras; se o objetivo é explorar inovação com maior tolerância a mudança, categorias menos maduras podem ser aceitáveis. Retomando o cenário das tecnologias cloud native já conhecidas, a decisão do arquiteto deixa de ser apenas “qual ferramenta resolve” e passa a ser também “qual estágio de maturidade o contexto suporta”.

  #### Processo de entrada de projetos na CNCF
  Para um projeto entrar na CNCF, ele precisa ser submetido para avaliação. A fundação, por meio de sua comissão, analisa se faz sentido adotar aquele projeto dentro do ecossistema sob sua curadoria. Quando a entrada é aprovada, o projeto passa a receber um tipo de sustentação que pode incluir mentoria, direcionamento, visibilidade e aproximação com uma comunidade maior de contribuidores.

  #### Suporte institucional e crescimento do projeto
  Esse suporte muda a trajetória de evolução de um projeto open source. Em vez de depender apenas do esforço isolado de quem criou uma library ou serviço, o projeto passa a ganhar exposição, contribuições e coordenação comunitária em escala maior. A consequência prática é que a CNCF não apenas classifica projetos: ela também ajuda a criar condições para que eles amadureçam.

  #### Evolução entre categorias
  As categorias não são estáticas. Um projeto pode nascer em Sandbox, evoluir para Incubating e, se ganhar robustez suficiente, chegar a Graduated. Essa progressão representa aumento de confiança, adoção e estabilidade percebida, e serve como trilha de leitura para acompanhar a maturidade de uma tecnologia ao longo do tempo.

  #### Arquivamento de projetos
  Nem todo projeto evolui continuamente dentro do ecossistema. Alguns acabam sendo arquivados, o que sinaliza que a iniciativa deixou de avançar como esperado e não permanece em andamento ativo. Para tomada de decisão arquitetural, esse ponto é importante porque mostra que a curadoria da CNCF também inclui reconhecer quando uma aposta não se sustentou.

  #### Leitura histórica do ecossistema
  A evolução do portfólio da CNCF ao longo dos anos mostra um ecossistema em expansão e renovação constante. Houve momentos com maior concentração de projetos em Incubating e, mais adiante, crescimento forte de Sandbox, o que indica investimento contínuo em iniciativas promissoras enquanto parte dos projetos amadurece para categorias superiores. Ler esse movimento ajuda a entender que cloud native não é um catálogo fixo de ferramentas, mas um ecossistema com ciclos de entrada, evolução, consolidação e encerramento.
</details>




### Questionário
<details>
<summary>Anotações da aula</summary>

  #### Qual dos seguintes é um exemplo de dados de log?*

  * [ ] A quantidade de memória livre disponível no sistema
  * [x] Um registro de erros do sistema
  * [ ] O número de solicitações recebidas pelo servidor
  * [ ] O uso atual de CPU do sistema
  * [ ] O tempo médio de resposta do servidor

  #### Qual é o objetivo do rastreamento distribuído (tracing) na observabilidade?*

  * [x] Rastrear a interação de componentes do sistema em um ambiente distribuído
  * [ ] Medir a disponibilidade do sistema
  * [ ] Coletar dados de log em tempo real
  * [ ] Documentar problemas no sistema para futuras referências
  * [ ] Detectar problemas de desempenho no sistema

  #### Qual é o benefício da observabilidade em relação à resolução de problemas?*

  * [ ] A observabilidade fornece informações sobre o desempenho do sistema em tempo real
  * [ ] A observabilidade ajuda a prevenir problemas antes que eles aconteçam.
  * [x] A observabilidade ajuda a identificar a causa raiz de problemas no sistema.
  * [ ] A observabilidade pode resolver problemas automaticamente sem intervenção humana.
  * [ ] A observabilidade permite que os usuários finais do sistema acessem diretamente os dados de log.

  #### Qual é a diferença entre métricas e logs na observabilidade?*

  * [ ] Métricas são dados coletados de interações entre componentes em um ambiente distribuído, enquanto logs são dados sobre a interação de componentes em um ambiente distribuído.
  * [ ] Métricas são dados estruturados coletados de sistemas e aplicativos, enquanto logs são registros de erros gerados por sistemas e aplicativos.
  * [x] Métricas são informações sobre o desempenho do sistema, enquanto logs são informações sobre a atividade e eventos relevantes em um sistema ou aplicativo.
  * [ ] Métricas são informações sobre a disponibilidade do sistema, enquanto logs são informações sobre o comportamento do sistema.
  * [ ] Métricas são eventos de log em tempo real, enquanto logs são dados estruturados coletados de sistemas e aplicativos.

  #### O que é o Prometheus?*

  * [ ] Uma ferramenta de análise de dados em tempo real.
  * [ ] Uma ferramenta de rastreamento de chamadas distribuídas.
  * [ ] Um sistema de gerenciamento de logs em tempo real.
  * [x] Um sistema de monitoramento e alerta de métricas.
  * [ ] Um sistema de coleta e armazenamento de logs em tempo real.

  #### Qual é a principal diferença entre o mecanismo de push e pull para coletar métricas no contexto da observabilidade?

  * [ ] O mecanismo de pull é mais escalável que o mecanismo de push, pois permite que o servidor de coleta colete métricas de vários sistemas simultaneamente.
  * [ ] O mecanismo de push é mais seguro que o mecanismo de pull, pois não expõe o sistema alvo a riscos de segurança.
  * [ ] O mecanismo de push coleta métricas em tempo real, enquanto o mecanismo de pull coleta métricas em lotes.
  * [x] No mecanismo de push, o sistema alvo é responsável por enviar as métricas para o servidor de coleta, enquanto no mecanismo de pull, o servidor de coleta é responsável por solicitar as métricas do sistema alvo.
  * [ ] O mecanismo de push coleta métricas de sistemas remotos, enquanto o mecanismo de pull coleta métricas de sistemas locais.

  #### Qual é o objetivo do OpenTelemetry?*

  * [ ] Melhorar a segurança e privacidade dos dados coletados pelos aplicativos.
  * [ ] Simplificar o processo de análise de logs em tempo real.
  * [x] Padronizar a coleta de dados de telemetria em ambientes distribuídos.
  * [ ] Facilitar a coleta de métricas de sistemas legados.
  * [ ] Fornecer uma plataforma de análise de dados para aplicativos em nuvem.

  #### O que é um ambiente on-premise?*

  * [ ] Um ambiente de computação que utiliza recursos exclusivamente de um provedor de serviços em nuvem.
  * [ ] Um ambiente de computação distribuído que utiliza recursos de hardware em uma variedade de locais geográficos.
  * [x] Um ambiente de computação local onde os recursos são gerenciados internamente pela organização.
  * [ ] Um ambiente de computação em nuvem onde os recursos são gerenciados por um provedor de serviços.
  * [ ] Um ambiente de computação que utiliza recursos tanto de um provedor de serviços em nuvem quanto recursos locais.

  #### O que é um ambiente de computação em nuvem pública?*

  * [ ] Um ambiente de computação distribuído que utiliza recursos de hardware em uma variedade de locais geográficos.
  * [x] Um ambiente de computação em nuvem que utiliza recursos exclusivamente de um provedor de serviços em nuvem.
  * [ ] Um ambiente de computação local onde os recursos são gerenciados internamente pela organização.
  * [ ] Um ambiente de computação em nuvem que é compartilhado entre várias organizações.
  * [ ] Um ambiente de computação que utiliza recursos tanto de um provedor de serviços em nuvem quanto recursos locais.

  #### Qual é uma das principais "desvantagens" do modelo on-premise em relação ao modelo de computação em nuvem?

  * [ ] Menor controle sobre os recursos de hardware.
  * [x] Maior custo inicial para adquirir e implantar os recursos de infraestrutura.
  * [ ] Maior dependência de terceiros para a manutenção e atualização dos sistemas.
  * [ ] Maior risco de perda de dados devido a problemas de segurança.

  #### O que é a CNCF?*

  * [ ] Um grupo de pesquisa acadêmica que estuda os desafios de escalar aplicativos em ambientes distribuídos.
  * [ ] Uma empresa que fornece serviços de computação em nuvem para empresas de médio e grande porte.
  * [x] Uma organização sem fins lucrativos que promove a adoção de tecnologias de código aberto para aplicativos nativos da nuvem.
  * [ ] Um consórcio de empresas que desenvolve e mantém software proprietário para aplicativos nativos da nuvem.
  * [ ] Uma rede de empresas que fornecem serviços de infraestrutura para aplicativos de computação em nuvem.

  #### Qual é a importância da CNCF para a adoção de tecnologias de nuvem?*

  * [ ] A CNCF fornece uma plataforma de nuvem proprietária que é mais segura e escalável do que outras plataformas de nuvem.
  * [ ] A CNCF fornece suporte para empresas que desejam migrar seus aplicativos para a nuvem.
  * [ ] A CNCF desenvolve e mantém software proprietário que é essencial para aplicativos de nuvem.
  * [ ] A CNCF fornece serviços de nuvem que são mais baratos do que outras plataformas de nuvem no mercado.
  * [x] A CNCF promove a padronização de tecnologias de nuvem, o que aumenta a interoperabilidade entre as plataformas de nuvem.

  #### Quais são os quatro estágios de projetos da CNCF?*

  * [ ] Experimental, Development and Production.
  * [ ] Concept, Pilot Project and Implementation.
  * [x] Graduated, Incubating, Sandbox, and Archived.
  * [ ] Prototyping, Testing and Implementation.
  * [ ] Pre-Alpha, Alpha and Beta.

  #### Qual é a principal diferença entre os estágios de Graduated e Incubating da CNCF?

  * [ ] Os projetos no estágio de Incubating têm mais recursos financeiros e técnicos do que os projetos no estágio de Graduated.
  * [ ] Os projetos no estágio de Incubating são exclusivamente focados em tecnologias de infraestrutura de nuvem, enquanto os projetos no estágio de Graduated podem abranger uma ampla variedade de tecnologias de código aberto.
  * [ ] Os projetos no estágio de Graduated são mais inovadores e experimentais do que os projetos no estágio de Incubating.
  * [x] Os projetos no estágio de Graduated são considerados mais maduros e têm uma base de usuários maior do que os projetos no estágio de Incubating.
  * [ ] Os projetos no estágio de Graduated são desenvolvidos e mantidos exclusivamente pela CNCF, enquanto os projetos no estágio de Incubating são desenvolvidos e mantidos por uma comunidade mais ampla de desenvolvedores.

  #### Qual é o processo para iniciar um novo projeto junto à CNCF?*

  * [ ] Os projetos são iniciados através de uma votação dos membros atuais da CNCF.
  * [ ] Os projetos só podem ser iniciados por membros atuais da CNCF ou empresas patrocinadoras.
  * [ ] Qualquer pessoa pode iniciar um projeto junto à CNCF, basta enviar um e-mail para a equipe de suporte técnico.
  * [x] Qualquer pessoa pode submeter uma proposta de projeto para a CNCF, que será avaliada por um comitê técnico antes de ser aprovada ou rejeitada.
  * [ ] É necessário ser uma empresa parceira da CNCF para iniciar um novo projeto.

</details>



### Slides
https://mbafullcycle.s3.amazonaws.com/fundamentos-arquitetura-de-solucao/cloud_native.pdf



## Solution Architecture Document
### Introdução ao SAD



### Visão geral sobre o SAD
- documento que descreve a arquitetura de uma solução 
- Trata-se normalmente de:
  - componentes 
  - módulos 
  - interfaces 
  - fluxo de dados
- leva em consideração o contexto do projeto 
- é gerado na fase de planejamento do projeto 

<details>
  <summary>Anotações da aula</summary>

  #### Definição prática do documento
  O Solution Architecture Document descreve a arquitetura da solução em um formato que orienta entendimento, decisão e execução. Retomando o SAD já definido anteriormente, o avanço aqui é enxergá-lo como um artefato que nasce cedo e pode começar a ser construído antes mesmo da contratação final. Isso acontece porque parte da arquitetura precisa ser explicitada para sustentar negociação, reduzir ambiguidade e permitir avaliação de viabilidade. O documento deixa de ser apenas técnico quando passa a apoiar orçamento, aprovação e governança.

  #### Componentes e módulos
  Componentes são os blocos tecnológicos que compõem a solução, como RabbitMQ, Apache Kafka, SQL Server ou PostgreSQL. Módulos são recortes funcionais da própria solução, como checkout, API gateway ou área administrativa. A distinção importa porque um componente responde à pergunta “com o que a solução é construída”, enquanto um módulo responde “como a solução é organizada do ponto de vista funcional”. Misturar os dois níveis gera documentação confusa e dificulta tanto a implementação quanto a comunicação com stakeholders.

  #### Interfaces entre sistemas
  Interfaces, no contexto do SAD, são os pontos de comunicação entre sistemas ou partes da solução. Elas descrevem como uma integração acontece, quais sistemas trocam informação e por onde essa troca ocorre, sem se limitar à interface gráfica do usuário. Mockups podem existir depois, quando a implementação exigir detalhamento visual, mas isso é outro tipo de artefato. No SAD, a interface interessa principalmente como contrato de interação entre partes da solução.

  #### Fluxos de dados em áreas críticas
  Fluxo de dados é a sequência pela qual uma informação percorre a solução entre módulos, serviços e integrações. Retomando o cenário de checkout, o registro pode sair do carrinho, passar pela API gateway, seguir para serviços de confirmação e atualizar estoque; esse encadeamento revela dependências, pontos de falha e impacto operacional. Não é necessário mapear 100% dos fluxos com o mesmo nível de detalhe. O foco deve ficar nos trechos críticos, onde erro, custo ou ambiguidade têm maior impacto.

  #### Diagramas como instrumento de clareza
  Diagramas, já referenciados anteriormente como parte do que importa documentar, ganham aqui uma função operacional: tornar visíveis componentes, módulos, interfaces e fluxos. Eles reduzem esforço de interpretação porque mostram relações que seriam mais difíceis de entender apenas em texto corrido. Em especial nos fluxos críticos, um diagrama ajuda a localizar gargalos, dependências externas e responsabilidades entre partes da solução. O valor não está no desenho em si, mas na clareza que ele produz.

  #### Adaptação ao contexto
  Dois projetos com objetivo semelhante podem exigir SADs diferentes porque organização, cultura, restrições e limitações mudam de um contexto para outro. Clareza do documento não significa padronização cega; significa registrar o que aquela empresa precisa entender para decidir e executar com segurança. Essa adaptação é parte do trabalho arquitetural, porque a solução precisa caber na estrutura real da organização, e não em um modelo idealizado. Um bom documento é sensível ao contexto sem perder precisão.

  #### Quando o documento nasce no ciclo do projeto
  O SAD costuma ser consolidado na fase de planejamento, quando a execução já está para começar. Mesmo assim, partes dele frequentemente surgem antes, durante a negociação, porque o cliente precisa de base técnica para aprovar investimento, comparar alternativas ou validar escopo. Isso altera a função do documento: ele não apenas orienta a entrega futura, mas também viabiliza a decisão de contratar. Em consultoria, essa antecipação é especialmente comum.

  #### Prova de conceito para viabilizar orçamento
  Quando a solução depende de tecnologia experimental, alto grau de incerteza ou algo ainda não comprovado, o orçamento não pode ser tratado como simples estimativa comercial. Nesses casos, a prova de conceito funciona como um pré-projeto pago: a equipe investiga tecnologias, avalia fornecedores, testa hipóteses e produz evidência suficiente para estimar custo e viabilidade. O SAD participa desse processo ao registrar a arquitetura proposta e os limites do que foi validado. Sem essa etapa, o orçamento vira aposta em vez de decisão informada.

  #### Negociação comercial e cláusula go/no-go
  Em negociações desse tipo, é comum cobrar uma fee para executar a prova de conceito e só depois apresentar o orçamento final do projeto. A cláusula go/no-go define o que acontece após essa etapa: se o cliente seguir adiante, o valor pago pode ser abatido do contrato final; se não seguir, ele recebe a documentação produzida e pode usar esse insumo em novas cotações. Esse mecanismo distribui risco de forma mais explícita entre fornecedor e cliente. O SAD, nesse contexto, funciona como evidência do trabalho realizado e como ativo transferível.

  #### Clareza, governança e múltiplos envolvidos
  O documento precisa dar clareza para quem gerencia, desenvolve, aprova orçamento e controla operação ou governança. Retomando a ideia de múltiplos stakeholders já estabelecida, o ponto novo aqui é que a complexidade do SAD cresce junto com a complexidade organizacional. Em empresas maiores, mais regras e mais áreas exigem documentação mais disciplinada para evitar caos decisório. Documentação, nesse cenário, não é burocracia gratuita; é mecanismo de coordenação e controle.
</details>


### Introdução
- nem todo SAD possui a mesma estrutura 
- documentamos o que realmente importa 
- quanto maior o risco do projeto, maior a documentação 

Quais tópicos normalmente são tratados:
- introdução 
  - proposito do documento 
  - escopo da solução 
  - restrições 



### Visão geral da arquitetura
Quais tópicos normalmente são tratados:
- visão geral da arquitetura
  - descritivo com principais pontos
  - diagrama de alto nível 
  - principais componentes 
  - diagrama de fluxo 



### Requisitos funcionais e não funcionais
Quais tópicos normalmente são tratados:
- requisitos 
  - funcionais 
    - recursos, funcionalidades, features que agregam valor ao negócio
  - não funcionais 
    - Ex: performance, escalabilidade, segurança, disponibilidade + cross-cutting 



### Detalhamento da arquitetura
Quais tópicos normalmente são tratados:
- design da arquitetura 
  - diagramas detalhados bem como sua descrição 
  - tecnologia a serem utilizadas 
  - integração entre sistemas 



### Implementação
Quais tópicos normalmente são tratados:
- implementação
  - metodologia de desenvolvimento e ferramentas 
  - processos de deployment e infraestrutura 
  - processos de teste e qualidade 



### Operação e gestão de mudanças
Quais tópicos normalmente são tratados:
- operação e manutenção 
  - monitoramento 
  - processos de manutenção 
  - disaster recovery
  - processo de gerenciamento de mudançãs 



### Recuperação de desastres
Quais tópicos normalmente são tratados:
- Riscos e estratégias de mitigação 
  - riscos potenciais 
  - riscos de grande impacto 
  - planos de contigência 



### Tecnologias, custos e pessoal
Quais tópicos normalmente são tratados:
- custos, tecnologia e pessoal 
  - estimativa de custos para implementação 
  - recomendação de equipes e pessoal 
- próximos passos 
  - sugestão de ordem de execução 
  - observações gerais 



### Slides
https://mbafullcycle.s3.amazonaws.com/fundamentos-arquitetura-de-solucao/SAD.pdf


### Template SAD
[Template](./anexos/Templates-SystemDesignDocument.zip)


### Questionário

