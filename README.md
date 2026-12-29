# Modelo OSI Explicado com Circuitos de Redstone do Minecraft

> Projeto desenvolvido para o desafio **Acelere sua aprendizagem com IA: Explore o poder do NotebookLM** (DIO — Trilha *DXC: IA do Zero ao Primeiro Agente*).

---

## 🎯 Tema e Objetivo

**Objetivo:** Dominar as 7 camadas do Modelo OSI com base em documentação oficial e confiável de redes, traduzindo cada camada em analogias práticas com circuitos de Redstone do Minecraft — utilizando o **NotebookLM (Gemini Notebook)** como segundo cérebro fundamentado exclusivamente em fontes verificadas.

🔗 **Acesse o Notebook Compartilhado:**
- **Link direto:** [Abrir no Gemini Notebook (NotebookLM)](https://notebook.google.com/notebook/93fb9f9f-68ae-4f21-be9e-0a6df9b3b9d2)
- **Mapa Mental:** https://notebooklm.link.google/aEnXxGf0Dztb

---

## 📚 Fontes Utilizadas

As fontes foram selecionadas em **múltiplos formatos** (norma internacional em PDF, artigos técnicos oficiais, documentação técnica em wiki e vídeos educacionais em português e inglês) para garantir rigor técnico tanto no Modelo OSI quanto nas mecânicas de Redstone:

| # | Fonte | Formato | Por que é confiável |
| :-: | :--- | :--- | :--- |
| 1 | **[ITU-T Rec. X.200 / ISO/IEC 7498-1 (`T-REC-X.200-199407-I!!PDF-E.pdf`)](https://www.itu.int/rec/dologin_pub.asp?id=T-REC-X.200-199407-I!!PDF-E&lang=e&type=items)** | PDF (Norma Oficial) | Especificação internacional original que define o Modelo de Referência OSI. |
| 2 | **[What Is The OSI Model? — Cloudflare Learning Center](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)** | Artigo Técnico (EN) | Documentação educacional mantida por uma das maiores empresas de infraestrutura de redes e internet do mundo. |
| 3 | **[What Is the OSI Model? — IBM Think](https://www.ibm.com/think/topics/osi-model)** | Artigo Técnico (EN) | Referência consolidada de engenharia de redes e arquitetura de sistemas corporativos. |
| 4 | **[OSI Model Explained \| Real World Example — PowerCert Animated Videos](https://www.youtube.com/watch?v=LANW3m7UgWs)** | Vídeo YouTube (EN) | Material didático amplamente utilizado na preparação para certificações de redes (CompTIA Network+ / CCNA). |
| 5 | **Curso de Redes — Introdução ao Modelo OSI (Bóson Treinamentos)** | Vídeo YouTube (PT-BR) | Canal brasileiro de referência em redes de computadores, fundamentado em bibliografia acadêmica clássica. |
| 6 | **[Redstone circuits — Minecraft Wiki](https://minecraft.fandom.com/wiki/Redstone_circuits)** | Documentação Técnica (EN) | Referência comunitária mais completa sobre classificação de circuitos, portas lógicas, memória e mecanismos de Redstone. |
| 7 | **[Redstone circuits/Transmission — Minecraft Wiki](https://minecraft.fandom.com/wiki/Redstone_circuits/Transmission)** | Documentação Técnica (EN) | Documentação específica sobre atenuação de sinal, repetidores, comparadores, codificação de transmissão e isolamento de sinais. |

---

## 🧭 Diretriz de Comportamento do Notebook

Para garantir rigor técnico e evitar alucinações, o notebook foi instruído com a seguinte diretriz:

> *"Comporte-se como um engenheiro de redes sênior e construtor avançado de circuitos de Redstone no Minecraft. Responda exclusivamente com base nas fontes carregadas neste notebook, sempre citando de qual fonte veio cada conceito do Modelo OSI e cada mecânica de Redstone. Se alguma mecânica solicitada não estiver documentada nas fontes, avise explicitamente em vez de inventar."*

> [!NOTE]
> **Evidência de fidelidade às fontes:** Nas respostas abaixo (especialmente nas Camadas 2, 3, 4, 5, 6 e 7), o próprio NotebookLM **recusou incluir mecânicas que não constavam nas fontes carregadas** (como *trilhos detectores*, *Shulker Boxes*, *fechadura de senha* e *botões*) e substituiu a analogia apenas por circuitos efetivamente documentados na *Minecraft Wiki* (como *transmissão por Scoreboard*, *codificação analógica* e *circuitos de memória RS Latch*). O registro completo das respostas geradas também está disponível em [`docs/respostas-notebooklm.pdf`](docs/respostas-notebooklm.pdf).

---

## 🧱 As 7 Camadas do Modelo OSI na Analogia com Redstone

Todas as explicações abaixo foram geradas no **Chat do NotebookLM** com base exclusiva nas fontes acima, e todos os 7 infográficos foram gerados no **Estúdio do NotebookLM (ferramenta Infográfico)** e exportados em PNG.

---

### Camada 1 — Física (*Physical Layer*)

![Infográfico Camada 1 — Física e Pó de Redstone](assets/01-camada-fisica.png)

<details>
<summary><strong>Ver prompt utilizado no NotebookLM</strong></summary>

- **Chat:** *"Com base exclusivamente nas fontes deste notebook, escreva um texto curto em Markdown para o meu README do GitHub explicando a Camada 1 (Física) do Modelo OSI (transmissão de bits, cabos e sinais) e fazendo a analogia com o pó de Redstone, tocha de Redstone e repetidores no Minecraft. Use no máximo 2 parágrafos curtos e mostre as citações das fontes utilizadas."*
- **Estúdio (Infográfico):** *"Crie um infográfico focado APENAS na Camada 1 (Física) do Modelo OSI e sua analogia com Redstone no Minecraft, baseado nas fontes. Mostre lado a lado: a transmissão de bits/sinais em cabos e o pó de Redstone com tocha e repetidores reforçando o sinal a cada 15 blocos. Estilo visual de blocos inspirado em Minecraft, fundo escuro e destaques em vermelho Redstone."*

</details>

Na base do Modelo OSI, a **Camada Física** reúne os equipamentos e meios materiais — como cabos, conectores, fibra óptica, repetidores e switches — responsáveis por converter os dados em um fluxo bruto de **bits** (`1`s e `0`s) e transmiti-los através de um meio físico. Para que a comunicação funcione, os dispositivos precisam concordar com uma convenção de sinal para distinguir `1`s de `0`s, além de definir o controle da taxa de bits, a sincronização por *clock*, o modo de transmissão (*simplex*, *half-duplex* ou *full-duplex*) e a topologia física.

No Minecraft, essa camada equivale à fiação de **pó de Redstone** (*redstone dust*), cuja intensidade decai ao longo do trajeto e alcança no máximo **15 blocos**, exigindo **repetidores** (*redstone repeaters*) para restaurar o sinal à força total — atuando também como **diodos** (fluxo unidirecional, análogo ao modo *simplex*) ao custo de 1 a 4 *ticks* de atraso. Já a **tocha de Redstone** funciona como elemento físico de inversão (porta `NOT`) e retransmissão em torres verticais ou repetidores de tocha, exigindo um número par de inversões para preservar o estado original do sinal e adicionando um pequeno atraso a cada etapa.

> **Fontes citadas pelo NotebookLM:** *ITU-T Rec. X.200 (ISO/IEC 7498-1)*; *What Is The OSI Model? (Cloudflare)*; *What Is the OSI Model? (IBM)*; *Redstone circuits/Transmission (Minecraft Wiki)*.

---

### Camada 2 — Enlace de Dados (*Data Link Layer*)

![Infográfico Camada 2 — Enlace de Dados e Funis/Comparadores](assets/02-camada-enlace.png)

<details>
<summary><strong>Ver prompt utilizado no NotebookLM</strong></summary>

- **Chat:** *"Com base exclusivamente nas fontes deste notebook, escreva um texto curto em Markdown para o meu README do GitHub explicando a Camada 2 (Enlace de Dados) do Modelo OSI (quadros/frames, endereço MAC e entrega entre pontos vizinhos) e fazendo a analogia com funis (hoppers), trilhos detectores e comparadores de Redstone no Minecraft. Use no máximo 2 parágrafos curtos e mostre as citações das fontes utilizadas."*
- **Estúdio (Infográfico):** *"Crie um infográfico focado APENAS na Camada 2 (Enlace de Dados) do Modelo OSI e sua analogia com Redstone no Minecraft, baseado nas fontes. Mostre lado a lado: quadros (frames) e entrega nó a nó na rede local versus funis, trilhos detectores e comparadores passando itens entre blocos vizinhos sem colisões. Estilo visual de blocos inspirado em Minecraft, fundo escuro e destaques em vermelho Redstone."*

</details>

A **Camada de Enlace de Dados** gerencia a transferência de dados livre de erros entre dispositivos conectados na **mesma rede**, operando em conjunto com *switches*. Para isso, ela divide os pacotes recebidos da camada superior em **quadros (*frames*)**, adicionando sequências específicas de bits no início (cabeçalho) e no fim (*trailer*) para sinalizar onde cada quadro começa e termina (*framing*), além de inserir os **endereços físicos (MAC)** de origem e destino e executar controle de fluxo, controle de acesso ao meio e detecção de erros.

Na engenharia de Redstone, essa entrega controlada e leitura de unidades discretas equivale à combinação de **funis (*hoppers*)** com **comparadores**: os funis atuam no transporte e na passagem controlada de itens — seja recolhendo itens lançados ou alternando-os entre dois funis em um *hopper clock* — enquanto os **comparadores** detectam o estado do funil, encaminham o sinal em uma única direção (como diodos) e controlam o acesso ao canal compartilhado em repetidores bidirecionais por comparação, bloqueando a entrada oposta para evitar colisões. *(Observação do NotebookLM: as fontes carregadas no notebook não trazem detalhes sobre trilhos detectores, mencionando apenas carrinhos de mina em clocks e trilhos energizados em circuitos BUD; por isso, essa mecânica não foi incluída na analogia.)*

> **Fontes citadas pelo NotebookLM:** *ITU-T Rec. X.200 (ISO/IEC 7498-1)*; *What Is The OSI Model? (Cloudflare)*; *What Is the OSI Model? (IBM)*; *Redstone circuits (Minecraft Wiki)*; *Redstone circuits/Transmission (Minecraft Wiki)*.

---

### Camada 3 — Rede (*Network Layer*)

![Infográfico Camada 3 — Rede e Roteamento com Redstone](assets/03-camada-rede.png)

<details>
<summary><strong>Ver prompt utilizado no NotebookLM</strong></summary>

- **Chat:** *"Com base exclusivamente nas fontes deste notebook, escreva um texto curto em Markdown para o meu README do GitHub explicando a Camada 3 (Rede) do Modelo OSI (pacotes, endereço IP e roteamento entre redes) e fazendo a analogia com cruzamentos de trilhos e desvios de Redstone direcionando carrinhos (minecarts) para diferentes bases no Minecraft. Use no máximo 2 parágrafos curtos e mostre as citações das fontes utilizadas."*
- **Estúdio (Infográfico):** *"Crie um infográfico focado APENAS na Camada 3 (Rede) do Modelo OSI e sua analogia com Redstone no Minecraft, baseado nas fontes. Mostre lado a lado: endereçamento IP e roteamento de pacotes entre redes versus um cruzamento de trilhos com desvios de Redstone guiando minecarts até diferentes bases. Estilo visual de blocos inspirado em Minecraft, fundo escuro e destaques em vermelho Redstone."*

</details>

A **Camada de Rede** é responsável por viabilizar a transferência de dados entre **redes diferentes**, operando com **roteadores** e **endereçamento lógico (IP)** — como IPv4 e IPv6 — para identificar dispositivos de origem e destino além da rede local. Nessa etapa, os segmentos recebidos da camada de transporte são divididos em unidades menores chamadas **pacotes** (incluindo fragmentação quando excedem o limite da camada de enlace e posterior remontagem no destino), enquanto a função de **roteamento** determina o melhor caminho para encaminhá-los através de redes intermediárias.

Sobre a analogia solicitada, as fontes carregadas no notebook não trazem mecânicas de cruzamentos de trilhos, desvios de Redstone ou direcionamento de carrinhos (*minecarts*) para bases distintas — citando trilhos energizados apenas como mecanismo de detecção (BUD) em repetidores bidirecionais instantâneos. Para representar **roteamento seletivo e cruzamento de caminhos**, o que as fontes documentam são a **transmissão por Scoreboard** (na qual transmissores definem valores numéricos que ativam conjuntos específicos de receptores e desativam todos os demais), a codificação **One-hot** e as **pontes de Redstone** (*redstone/repeater bridges*), que isolam sinais que se cruzam sem interferência.

> **Fontes citadas pelo NotebookLM:** *ITU-T Rec. X.200 (ISO/IEC 7498-1)*; *What Is The OSI Model? (Cloudflare)*; *What Is the OSI Model? (IBM)*; *Redstone circuits/Transmission (Minecraft Wiki)*.

---

### Camada 4 — Transporte (*Transport Layer*)

![Infográfico Camada 4 — Transporte TCP vs UDP e Redstone](assets/04-camada-transporte.png)

<details>
<summary><strong>Ver prompt utilizado no NotebookLM</strong></summary>

- **Chat:** *"Com base exclusivamente nas fontes deste notebook, escreva um texto curto em Markdown para o meu README do GitHub explicando a Camada 4 (Transporte) do Modelo OSI (segmentação, entrega confiável com TCP vs. entrega rápida com UDP e controle de fluxo) e fazendo a analogia com funis/droppers com circuito de confirmação versus um ejetor disparando itens sem checagem no Minecraft. Use no máximo 2 parágrafos curtos e mostre as citações das fontes utilizadas."*
- **Estúdio (Infográfico):** *"Crie um infográfico focado APENAS na Camada 4 (Transporte) do Modelo OSI e sua analogia com Redstone no Minecraft, baseado nas fontes. Mostre lado a lado: entrega confiável (TCP) vs. rápida (UDP) comparadas a uma fila de funis/droppers com sinal de retorno confirmando a entrega versus um ejetor disparando itens sem confirmação. Estilo visual de blocos inspirado em Minecraft, fundo escuro e destaques em vermelho Redstone."*

</details>

A **Camada de Transporte** gerencia a entrega fim-a-fim de mensagens completas entre dois dispositivos, recebendo dados da camada de sessão, dividindo-os em unidades menores chamadas **segmentos** (com cabeçalhos contendo portas de origem e destino) e remontando-os na ordem correta no receptor. Ela também realiza o **controle de fluxo**, regulando a taxa de transmissão para evitar sobrecarga e impedir que um remetente rápido sature um receptor lento. Nessa camada operam protocolos como **TCP** (usado para tratamento de erros e sequenciamento, garantindo que nenhum dado se perca) e **UDP**: no serviço orientado à conexão, o receptor envia uma confirmação de recebimento (*acknowledgment*), enquanto no serviço sem conexão há apenas a transferência dos dados sem confirmação, acelerando a comunicação com menor confiabilidade.

Na analogia com Redstone, as fontes carregadas no notebook não documentam circuitos de confirmação de entrega com funis (*hoppers*) e *droppers*, nem o uso de ejetores (*dispensers*) disparando itens sem checagem. O que as fontes registram é que um **dropper** pode lançar itens em um duto ou corrente de água para serem recolhidos por um **funil** e detectados por um **comparador** (ou caírem sobre uma placa de pressão de madeira), destacando que lançar itens para cima é geralmente menos confiável por dificultar o controle exato do trajeto; já o **ejetor** é citado apenas colocando e recolhendo blocos de água ou lava para gerar sinais detectados por um observador.

> **Fontes citadas pelo NotebookLM:** *ITU-T Rec. X.200 (ISO/IEC 7498-1)*; *What Is The OSI Model? (Cloudflare)*; *What Is the OSI Model? (IBM)*; *OSI Model Explained | Real World Example (PowerCert)*; *Redstone circuits/Transmission (Minecraft Wiki)*.

---

### Camada 5 — Sessão (*Session Layer*)

![Infográfico Camada 5 — Sessão e Circuitos de Memória RS Latch](assets/05-camada-sessao.png)

<details>
<summary><strong>Ver prompt utilizado no NotebookLM</strong></summary>

- **Chat:** *"Com base exclusivamente nas fontes deste notebook, escreva um texto curto em Markdown para o meu README do GitHub explicando a Camada 5 (Sessão) do Modelo OSI (abrir, manter, sincronizar e encerrar uma sessão de comunicação) e fazendo a analogia com um circuito de trava (latch) e alavanca mestra que mantém uma ponte de pistões aberta durante o uso e um botão de reset que encerra o circuito no Minecraft. Use no máximo 2 parágrafos curtos e mostre as citações das fontes utilizadas."*
- **Estúdio (Infográfico):** *"Crie um infográfico focado APENAS na Camada 5 (Sessão) do Modelo OSI e sua analogia com Redstone no Minecraft, baseado nas fontes. Mostre lado a lado: abertura, manutenção e encerramento de sessão versus uma alavanca mestra com trava de Redstone mantendo uma ponte de pistões aberta e um botão de reset para fechar. Estilo visual de blocos inspirado em Minecraft, fundo escuro e destaques em vermelho Redstone."*

</details>

A **Camada de Sessão** é responsável por abrir, gerenciar, sincronizar e encerrar de forma ordenada as sessões de comunicação (diálogos) entre dispositivos ou aplicações. Ela garante que a conexão permaneça ativa apenas pelo tempo necessário para a troca de dados e a encerra logo em seguida para preservar recursos da rede, além de utilizar pontos de sincronização (*checkpoints*) que permitem recuperar ou redefinir a sessão a um estado pré-definido caso ocorra alguma interrupção.

Na engenharia de Redstone, essa persistência de estado equivale aos **circuitos de memória** (*memory circuits*), cuja saída depende do histórico das entradas para "lembrar" o estado ativo até receber uma nova instrução. Um **RS latch** (como o clássico *RS NOR latch*) possui duas entradas — uma para ativar e manter o circuito ligado (*set*) e outra para desligá-lo (*reset*) — podendo acionar pistões que formam **pontes comutáveis** (*switchable bridges*), enquanto um **Gated D latch** sincroniza a saída com os dados apenas quando o *clock* é ativado. *(Observação do NotebookLM: as fontes carregadas no notebook não documentam a mecânica específica de uma alavanca mestra ou de um botão de reset acoplados a essa ponte, mencionando a alavanca apenas como referência de alternância em um T flip-flop.)*

> **Fontes citadas pelo NotebookLM:** *ITU-T Rec. X.200 (ISO/IEC 7498-1)*; *What Is The OSI Model? (Cloudflare)*; *What Is the OSI Model? (IBM)*; *Redstone circuits (Minecraft Wiki)*; *Redstone circuits/Transmission (Minecraft Wiki)*.

---

### Camada 6 — Apresentação (*Presentation Layer*)

![Infográfico Camada 6 — Apresentação e Portas Lógicas / Codificação Redstone](assets/06-camada-apresentacao.png)

<details>
<summary><strong>Ver prompt utilizado no NotebookLM</strong></summary>

- **Chat:** *"Com base exclusivamente nas fontes deste notebook, escreva um texto curto em Markdown para o meu README do GitHub explicando a Camada 6 (Apresentação) do Modelo OSI (formatação, tradução de dados, compressão e criptografia) e fazendo a analogia com portas lógicas de Redstone, compactação de itens em Shulker Boxes e uma porta de ferro com tranca de senha no Minecraft. Use no máximo 2 parágrafos curtos e mostre as citações das fontes utilizadas."*
- **Estúdio (Infográfico):** *"Crie um infográfico focado APENAS na Camada 6 (Apresentação) do Modelo OSI e sua analogia com Redstone no Minecraft, baseado nas fontes. Mostre lado a lado: tradução, compressão e criptografia de dados versus portas lógicas de Redstone, itens compactados em Shulker Boxes e uma porta de ferro com senha. Estilo visual de blocos inspirado em Minecraft, fundo escuro e destaques em vermelho Redstone."*

</details>

A **Camada de Apresentação** (também chamada de *syntax layer*) prepara e formata os dados para que a aplicação receptora consiga interpretá-los — definindo formatos como texto (ASCII ou EBCDIC), imagem e vídeo. Ela executa a **tradução de dados** (selecionando e convertendo sintaxes de transferência entre dispositivos com codificações diferentes), a **compressão** (como JPEG e MPEG, reduzindo o volume transmitido para ganhar velocidade e eficiência) e a **criptografia/descriptografia** (como SSL/TLS, protegendo os dados no envio e restaurando sua leitura no destino).

Na engenharia de Redstone, a lógica de tradução e formatação de dados equivale às **portas lógicas** (`NOT`, `OR`, `NOR`, `AND`, `NAND`, `XOR`, `XNOR` e `IMPLY`) — que verificam combinações de sinais e só liberam saída quando os critérios definidos são atendidos — combinadas à **codificação de transmissão** (*transmission encoding*), que traduz valores entre linhas **binárias** (manipuladas por circuitos lógicos), **one-hot / one-cold**, **unárias** e **analógicas** (capazes de compactar 16 estados, de `0` a `15`, em um único fio, além de permitir transformações como o inversor analógico). *(Observação do NotebookLM: as fontes carregadas no notebook não documentam a compactação de itens em Shulker Boxes nem uma porta de ferro com tranca de senha, mencionando portas apenas de forma genérica em circuitos de Redstone; por isso, essas mecânicas não foram incluídas na analogia.)*

> **Fontes citadas pelo NotebookLM:** *Curso de Redes - Introdução ao Modelo OSI*; *What Is The OSI Model? (Cloudflare)*; *What Is the OSI Model? (IBM)*; *T-REC-X.200-199407-I!!PDF-E.pdf*; *Redstone circuits (Minecraft Wiki)*; *Redstone circuits/Transmission (Minecraft Wiki)*.

---

### Camada 7 — Aplicação (*Application Layer*)

![Infográfico Camada 7 — Aplicação e Mecanismos de Superfície Redstone](assets/07-camada-aplicacao.png)

<details>
<summary><strong>Ver prompt utilizado no NotebookLM</strong></summary>

- **Chat:** *"Com base exclusivamente nas fontes deste notebook, escreva um texto curto em Markdown para o meu README do GitHub explicando a Camada 7 (Aplicação) do Modelo OSI (interface direta com o usuário e protocolos como HTTP, DNS e SMTP) e fazendo a analogia com o painel do jogador no Minecraft (botões, placas de pressão, lâmpadas de Redstone e portas) funcionando na superfície enquanto toda a fiação fica escondida embaixo. Use no máximo 2 parágrafos curtos e mostre as citações das fontes utilizadas."*
- **Estúdio (Infográfico):** *"Crie um infográfico focado APENAS na Camada 7 (Aplicação) do Modelo OSI e sua analogia com Redstone no Minecraft, baseado nas fontes. Mostre lado a lado: aplicativos e protocolos usados pelo usuário (HTTP, DNS, SMTP) versus botões, placas de pressão e lâmpadas de Redstone na superfície com a fiação complexa escondida embaixo. Estilo visual de blocos inspirado em Minecraft, fundo escuro e destaques em vermelho Redstone."*

</details>

A **Camada de Aplicação** é a camada mais alta do Modelo OSI e a mais próxima do usuário final, sendo a única que interage diretamente com os dados do usuário. Embora softwares como navegadores e clientes de e-mail não façam parte dela, eles dependem dessa camada para iniciar a comunicação e converter dados legíveis por máquina em respostas compreensíveis usando protocolos como **HTTP, DNS, SMTP, FTP, DHCP, POP3 e IMAP**.

Na engenharia de Redstone, essa camada equivale aos **mecanismos** e interfaces acionadas pelo jogador: enquanto os **circuitos** processam sinais nos bastidores, os mecanismos manipulam o ambiente na superfície — como **placas de pressão** atuando como entradas, **lâmpadas de Redstone** alterando a iluminação e **portas** automáticas abrindo —, podendo ocultar toda a fiação atrás de pisos, paredes ou tetos em designs **hipster** e **seamless**. *(Observação do NotebookLM: as fontes carregadas no notebook não documentam botões de Redstone; por isso, esse componente não foi incluído na analogia.)*

> **Fontes citadas pelo NotebookLM:** *Curso de Redes - Introdução ao Modelo OSI*; *OSI Model Explained | Real World Example (PowerCert)*; *T-REC-X.200-199407-I!!PDF-E.pdf*; *What Is The OSI Model? (Cloudflare)*; *What Is the OSI Model? (IBM)*; *Redstone circuits (Minecraft Wiki)*; *Redstone circuits/Transmission (Minecraft Wiki)*.

---

## 💬 Evidências do Chat com Citações

Prints diretos do chat no **Gemini Notebook (NotebookLM)** demonstrando as citações clicáveis vinculadas às **16 fontes** carregadas no notebook e a fidelidade rigorosa às fontes (recusando mecânicas não documentadas):

### Camada 6 — Apresentação (citações + aviso de fidelidade às fontes)

![Evidência do chat do NotebookLM — Camada 6 com citações](assets/evidencia-chat-camada-6.png)

### Camada 7 — Aplicação (prompt + resposta com citações clicáveis)

![Evidência do chat do NotebookLM — Camada 7 com citações](assets/evidencia-chat-camada-7.png)

---

## 📁 Estrutura do Repositório

```text
.
├── assets/
│   ├── 01-camada-fisica.png
│   ├── 02-camada-enlace.png
│   ├── 03-camada-rede.png
│   ├── 04-camada-transporte.png
│   ├── 05-camada-sessao.png
│   ├── 06-camada-apresentacao.png
│   ├── 07-camada-aplicacao.png
│   ├── evidencia-chat-camada-6.png
│   └── evidencia-chat-camada-7.png
├── docs/
│   └── respostas-notebooklm.pdf
├── LICENSE
└── README.md
```

---

## 📄 Licença

Este projeto está licenciado sob a **Licença MIT** — veja o arquivo [LICENSE](LICENSE) para mais detalhes.
