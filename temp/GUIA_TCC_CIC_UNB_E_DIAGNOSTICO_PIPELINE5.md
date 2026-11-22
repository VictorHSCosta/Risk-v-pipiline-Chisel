# Guia Completo do TCC (CIC/ENE UnB & ABNT) e Diagnóstico de Verificação do Pipeline5

Este documento consolida toda a pesquisa sobre:
1. **As etapas oficiais e entregáveis obrigatórios do TCC** em Engenharia da Computação na Universidade de Brasília (CIC/ENE UnB) segundo o PPC/Regulamento vigente (2025) e as normas da ABNT (classe `UnB-CIC`).
2. **A estrutura detalhada de capítulos da monografia**, mapeando cada seção diretamente para os arquivos e módulos em Chisel deste repositório (`Pipeline3`, `Pipeline5`, `InstructionFetch`, `RvcDecompressor`).
3. **A avaliação acadêmica do `Pipeline5` (RV32I + RVC)** frente a repositórios de referência (UC Berkeley Sodor, UC Davis DINO CPU, YatCPU).
4. **O diagnóstico completo de testes e cobertura atual do `Pipeline5`**, incluindo o que já está coberto e os ajustes recomendados para o Capítulo de Resultados.

---

## 1. Etapas e Entregáveis Obrigatórios do TCC (Regulamento CIC/ENE UnB)

De acordo com o **Projeto Pedagógico do Curso (PPC 2025) de Engenharia da Computação da UnB (código SIGAA 1741, responsabilidade conjunta CIC e ENE)**, Apêndice E (*Regulamento de Trabalho de Conclusão de Curso*, aprovado em 24/04/2025, arts. 7º a 13):

- **Enquadramento do Trabalho (Art. 7º):** O projeto se enquadra na modalidade **"Desenvolvimento de Hardware e/ou Software"**. Nessa modalidade, o produto desenvolvido deve ser acompanhado de uma monografia contendo documentação técnica detalhada da arquitetura, decisões de projeto, implementação, protocolo de verificação, resultados e limitações.
- **Os 4 Produtos Avaliados em Projeto Final 2 — CIC0292 (Art. 9º):**
  1. **Relatório Escrito (Monografia):** Elaborado no modelo oficial disponibilizado na página do CIC (`TCC_Modelo_Monografia` / pacote LaTeX `UnB-CIC`), compatível com as normas da ABNT. Pode ser redigido em português ou inglês, exigindo resumo nos dois idiomas (*Resumo* e *Abstract*). A antecedência de envio à banca é acordada com o orientador.
  2. **Vídeo de Divulgação Científica (mínimo de 10 minutos):** Deve apresentar o trabalho ao público externo em linguagem acessível a não especialistas (explicando o que é um processador RISC-V, como funciona um pipeline de 5 estágios, o problema dos *hazards* e como os testes garantem o funcionamento).
  3. **Participação na Feira de TCCs (Pôster A3):** Exposição ao final do semestre com um pôster em formato A3 sintetizando a arquitetura dos 5 estágios, o mecanismo de busca/descompressão RVC e os resultados de verificação.
  4. **Defesa Oral em Sessão Pública:** Apresentação seguida de arguição perante banca examinadora composta pelo orientador e mais dois membros (sendo pelo menos dois docentes do CIC ou ENE). Deve ocorrer dentro do período oficial de aulas do semestre letivo.

### Links Oficiais da UnB e Normas
- **PPC e Regulamento de TCC (CIC/ENE UnB 2025):** `https://ene.unb.br/wp-content/uploads/2025/08/ppc_eng_comp.pdf`
- **Modelos e Documentos Oficiais do CIC/UnB (`TCC_Modelo_Monografia`):** `https://cic.unb.br/informacoes/documentos`
- **FAQ Administrativo do CIC/UnB:** `https://www.cic.unb.br/informacoes/faq`
- **Calendário Acadêmico SAA/UnB:** `https://saa.unb.br/calendario-academico-graduacao/`

---

## 2. Estrutura Detalhada de Capítulos da Monografia (Padrão ABNT / `UnB-CIC`)

Abaixo está o esqueleto completo da monografia, estruturado em **6 capítulos** (padrão clássico de TCCs de arquitetura de processadores no CIC/UnB), já vinculado aos módulos reais do seu projeto:

### Elementos Pré-Textuais (Normas ABNT NBR 14724 / Template `UnB-CIC`)
- **Capa e Folha de Rosto** (Título, Autor, Orientador, Brasília/DF, Ano).
- **Ficha Catalográfica** (gerada eletronicamente via módulo da Biblioteca Central — BCE/UnB).
- **Folha de Aprovação** (assinada pela banca após a defesa).
- **Dedicatória e Agradecimentos** (opcionais).
- **Resumo e Palavras-chave** (em português) / **Abstract and Keywords** (em inglês).
- **Lista de Figuras**, **Lista de Tabelas** e **Lista de Abreviaturas e Siglas** (`ISA`, `RISC-V`, `RV32I`, `RVC`, `Chisel`, `FIRRTL`, `RTL`, `ULA`, `RAW`, `IPC`, `CPI`, `ISS`).
- **Sumário**.

---

### Capítulo 1 — Introdução
- **1.1 Contextualização:**
  - O impacto das arquiteturas de conjunto de instruções abertas (*Open-Source ISAs*), com foco no RISC-V na academia e na indústria.
  - A transição das linguagens de descrição de hardware tradicionais (VHDL/Verilog) para frameworks modernos de construção e geração de hardware baseados em linguagens de alto nível, como o framework **Chisel** (*Constructing Hardware in a Scala Embedded Language*) sobre a linguagem **Scala**.
- **1.2 Definição do Problema e Motivação:**
  - Desafios microarquiteturais ao evoluir um processador educacional para um pipeline clássico de 5 estágios capaz de buscar instruções de tamanho variável (16 bits comprimidas e 32 bits base misturadas livremente, inclusive desalinhadas em fronteiras de palavra de 32 bits) e resolver conflitos (*hazards*) de dados e controle sem corromper o estado arquitetural.
  - A lacuna de verificação funcional em projetos acadêmicos de hardware e a necessidade de testes automatizados em camadas e oráculos independentes.
- **1.3 Objetivos:**
  - **Objetivo Geral:** Projetar, implementar em Chisel e verificar funcionalmente um processador RISC-V em pipeline de cinco estágios (`Pipeline5`) com suporte ao conjunto base `RV32I` e ao módulo de descompressão de instruções de 16 bits (`RVC`).
  - **Objetivos Específicos:**
    1. Modelar e validar modularmente os blocos fundamentais do caminho de dados e controle (`InstructionFetch`, `RvcDecompressor`, `Controller`, `ImmGen`, `RegisterFile`, `ULA`, `Memories`), estabelecendo o `Pipeline3` como linha de base (*baseline*).
    2. Projetar a microarquitetura de cinco estágios (`IF`, `ID`, `EX`, `MEM`, `WB`) no `Pipeline5` com pacotes tipados de fronteira, *forwarding* em múltiplos níveis, *stall* de *load-use* e *flush* de desvios.
    3. Suportar busca mista de instruções de 16 e 32 bits (`IALIGN=16`), incluindo a recomposição de instruções de 32 bits que atravessam limites de palavras de memória (*cross-word fetch*).
    4. Construir um arcabouço de verificação automatizado em camadas utilizando `ChiselTest`/`ScalaTest`, verificação exaustiva do descompressor, rastreamento de aposentadoria (*commit trace*), cobertura funcional observada e co-simulação diferencial com o simulador de referência `Spike`.
- **1.4 Organização do Trabalho:**
  - Breve descrição do conteúdo dos Capítulos 2 a 6.

---

### Capítulo 2 — Fundamentação Teórica
- **2.1 A Arquitetura RISC-V:**
  - Filosofia modular da ISA RISC-V.
  - O conjunto de instruções inteiras base de 32 bits (`RV32I`): registradores (`x0`–`x31` e `pc`), formatos de instrução (`R`, `I`, `S`, `B`, `U`, `J`), extensão de sinal e operações de memória *little-endian*.
  - A extensão de instruções comprimidas (`RV32C` / `Zca`): relaxamento do alinhamento de instruções para 16 bits (`IALIGN=16`), quadrantes (`Q0`, `Q1`, `Q2`), registradores compactos (`x8`–`x15`), instruções `HINT`, codificações reservadas e expansão 1-para-1 em instruções `RV32I`.
- **2.2 Organização de Processadores em Pipeline:**
  - Divisão clássica de 5 estágios (`IF`, `ID`, `EX`, `MEM`, `WB`) e registradores inter-estágios (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`).
  - Classificação e solução de *hazards*:
    - *Estruturais:* separação de memórias de instrução e dados.
    - *De Dados (RAW):* encaminhamento (*forwarding/bypassing*) de `EX/MEM → EX`, `MEM/WB → EX` e `WB → ID`, além da bolha (*stall*) obrigatória em dependências do tipo *load-use*.
    - *De Controle:* resolução de *branches* e *jumps* (`JAL`/`JALR`) e invalidação (*flush*) das instruções buscadas no caminho especulativo incorreto.
- **2.3 Construção de Hardware com Chisel, FIRRTL e Verificação:**
  - Abstrações do Chisel sobre Scala (módulos, `Bundle`, `Wire`, `RegInit`, `MuxLookup`).
  - Fluxo de compilação: código Scala/Chisel → representação intermediária FIRRTL → emissão de Verilog sintetizável.
  - Metodologias de verificação funcional: testes unitários dirigidos, *golden models*, cobertura funcional vs. cobertura estrutural de código, e oráculos independentes (ISS como *Spike* e *Sail*).
- **2.4 Trabalhos Correlatos:**
  - Comparação com processadores acadêmicos em Chisel (*UC Berkeley RISC-V Sodor*, *UC Davis DINO CPU*, *YatCPU*) e TCCs anteriores da UnB em VHDL/Verilog, destacando o diferencial do suporte integrado a instruções comprimidas desalinhadas e verificação exaustiva/diferencial em Scala.

---

### Capítulo 3 — Arquitetura e Implementação do Processador
*(Mapeamento direto dos arquivos em `src/main/scala/riscv/`)*

- **3.1 Visão Geral do Repositório e Linha de Base (`Pipeline3`):**
  - Organização modular do código e reaproveitamento dos componentes validados entre o `Pipeline3` e o `Pipeline5`.
  - Definição formal do escopo do `Pipeline5`: instruções não-privilegiadas `RV32I` + subconjunto inteiro de instruções comprimidas (`RVC`), com sinalização explícita em `io.illegal` para instruções fora do escopo (extensões `M`, `A` e instruções `SYSTEM` como `ECALL`, `EBREAK` e `C.EBREAK`).
- **3.2 Subsistema de Busca (`InstructionFetch.scala`) e Descompressão (`CompressedInstructionDecoder.scala`):**
  - **Descompressor Combinacional (`RvcDecompressor`):** Implementação como `RawModule` puramente combinacional que converte 16 bits (`inst_c`) em 32 bits (`inst_out`) e sinaliza `illegal`. Tratamento de `HINTs` como `NOP` silencioso.
  - **Alinhamento e Cruzamento de Palavra (`InstructionFetch`):** Explicação detalhada do buffer de palavra (`word`, `wordAddress`, `wordValid`). Como o módulo reutiliza a metade superior da palavra em acessos sequenciais de 16 bits e como concatena os 16 bits superiores da palavra guardada com os 16 bits inferiores da palavra seguinte (`Cat(io.memoryData(15, 0), half)`) quando uma instrução de 32 bits inicia em `pc(1) === 1.U`.
- **3.3 Componentes Base de Decodificação, Execução e Memória:**
  - `Controller.scala` e `ImmediateGenerator.scala` (`ImmGen`).
  - `IntegerRegisterFile.scala` (`RegisterFile` com proteção de `x0`).
  - `ArithmeticLogicUnit.scala` (`ULA`).
  - `Memories.scala` (`InstructionMemory` e `DataMemory` *byte-addressable* *little-endian* com suporte a `BYTE`, `HALF`, `WORD` com e sem sinal, além do modo `externalMemory`).
- **3.4 Microarquitetura dos Cinco Estágios (`Pipeline5.scala`):**
  - Diagrama de blocos e hierarquia RTL gerada (`scripts/pipeline5-diagram.py`).
  - **Estágio 1 — Busca (`FetchStage.scala`) e `FetchPacket` (`IF/ID`):** Gerenciamento do `pc`, incremento dinâmico de `+2` ou `+4` bytes (`fetch.io.length`), resposta a `stall` e `redirect`.
  - **Estágio 2 — Decodificação (`DecodeStage.scala`) e `DecodePacket` (`ID/EX`):** Leitura do banco de registradores com *bypass* `fromWriteback` (`WB → ID`), detecção de ilegalidade e lógica de *stall* para *load-use*.
  - **Estágio 3 — Execução (`ExecuteStage.scala`) e `ExecutePacket` (`EX/MEM`):** Multiplexadores de *forwarding* com prioridade do estágio mais recente (`EX/MEM` sobre `MEM/WB`), cálculo de endereço de retorno dinâmico (`idEx.pc + idEx.instrLength`, suportando links `+2` para `C.JAL`/`C.JALR` e `+4` para `JAL`/`JALR`), limpeza do bit 0 no `JALR` e geração de `redirect`.
  - **Estágio 4 — Memória (`MemoryStage.scala`) e `WritebackPacket` (`MEM/WB`):** Acesso à memória interna ou porta externa.
  - **Estágio 5 — Escrita (`WritebackStage.scala`):** Sinais públicos de aposentadoria (`commitValid`, `commitPc`, `commitInstr`) e sinais de escrita no banco (`writebackEnable`, `writebackRd`, `writebackData`).

---

### Capítulo 4 — Metodologia e Arquitetura de Verificação
*(Mapeamento direto dos arquivos em `src/test/scala/riscv/` e `scripts/`)*

- **4.1 Estratégia de Verificação em Pirâmide/Camadas:**
  - Por que nenhuma camada isolada garante correção absoluta e como as camadas se complementam:
    1. Testes Unitários Dirigidos dos Blocos (`src/test/scala/riscv/unit/`).
    2. Teste Exaustivo por Força Bruta do Descompressor (`RvcDecompressorSpec.scala`).
    3. Testes Dirigidos de Instruções e Hazards (`src/test/scala/riscv/integration/`).
    4. Teste de Programa Misto `RV32I+C` Caixa-Preta e Cobertura Funcional (`CompressedProgramSpec.scala`).
    5. Co-simulação Diferencial contra Oráculo Independente (`scripts/pipeline5-spike.py` e `Act4Spec.scala`).
- **4.2 Verificação Exaustiva do Descompressor RVC (65.536 Casos):**
  - Descrição do `RvcGoldenModel` independente escrito em Scala puro e da varredura completa de `0x0000` a `0xFFFF` validando tanto a instrução expandida de 32 bits quanto a flag `illegal`.
- **4.3 Observabilidade Arquitetural e Cobertura Funcional:**
  - Contratos de observação via interface pública sem violar o encapsulamento dos estágios internos.
  - Instrumentação de cobertura funcional em `CompressedProgramSpec` gerando `target/pipeline5-functional-coverage.tsv` (`16-bit commit`, `32-bit commit`, `cross-word commit`, `load-use stall` e distribuição por `opcode`).
- **4.4 Co-simulação com Spike, Suporte a ACT4 e Integração Contínua (CI):**
  - Comparação de *trace* de commits (`PC`, `rd`, `data`) contra `spike --isa=rv32ic --log-commits`.
  - Infraestrutura de carregamento ELF32 e verificação via `tohost` em `Act4Spec.scala`.
  - Automação no GitHub Actions (`.github/workflows/ci.yml`): formatação (`scalafmtCheckAll`), regressão completa (`sbt test`), geração de Verilog (`Pipeline5Main`) e exportação da hierarquia RTL (`hierarchy.html`).

---

### Capítulo 5 — Resultados e Discussão
- **5.1 Resultados dos Testes Unitários e Exaustivos:**
  - Tabela consolidada com todas as suítes unitárias (`ULATest`, `ControllerSpec`, `ImmGenTest`, `RegisterFileTest`, `MemoriasTest`, `InstructionFetchSpec`, `RvcDecompressorSpec`) — 100% de aprovação e 0 divergências nas 65.536 entradas de 16 bits.
- **5.2 Resultados de Integração do `Pipeline5` (RV32I + RVC e Hazards):**
  - Tabela de conformidade das instruções `RV32I` (Aritmética/Lógica, Imediatos, Loads/Stores com extensão de sinal/zero, Branches tomados/não tomados, `JAL`/`JALR`, `LUI`/`AUIPC`, `FENCE`) e das 25 instruções comprimidas `RVC`.
  - Verificação da rejeição segura de instruções fora do escopo (`MUL` / `SYSTEM` marcadas como `illegal` sem comitar ou alterar registradores).
- **5.3 Métricas de Cobertura Funcional Observada e Comportamento Temporal:**
  - Apresentação dos dados de `target/pipeline5-functional-coverage.tsv`:
    - `16-bit commit`: 29 ocorrências
    - `32-bit commit`: 13 ocorrências
    - `cross-word commit` (32 bits desalinhados cruzando palavra): 8 ocorrências
    - `load-use stall`: 2 ocorrências
    - Cobertura de opcodes no programa misto e verificação de ausência de escrita pelo caminho descartado (`x30` intocado nos *flushes*).
- **5.4 Geração de RTL (Verilog) e Visualização da Hierarquia:**
  - Análise do Verilog elaborado pelo Chisel (`Pipeline5.v`) e da estrutura modular dos 5 estágios.
- **5.5 Limitações e Validade das Evidências:**
  - Discussão rigorosa sobre o modelo de memória combinacional, o tratamento de `C.EBREAK`/`SYSTEM` como fora do escopo não-privilegiado, e a diferença entre validação funcional por simulação/oráculo e verificação formal completa.

---

### Capítulo 6 — Conclusão e Trabalhos Futuros
- **6.1 Conclusão:**
  - Retomada dos objetivos específicos e síntese das evidências obtidas.
- **6.2 Trabalhos Futuros:**
  - Adoção de interface com *backpressure* (`Decoupled` / `ready-valid`) para memórias síncronas e caches L1.
  - Integração do módulo de CSRs e `CLINT` (já presentes no repositório para o `Pipeline3`) ao `Pipeline5`.
  - Habilitação das extensões `M` e `A` no pipeline de 5 estágios.
  - Síntese física e prototipação em placa FPGA com periféricos mapeados em memória (UART/GPIO).

---

## 3. Avaliação Acadêmica do `Pipeline5` e Diagnóstico Atual dos Testes

### 3.1 Comparação com Repositórios Acadêmicos de Referência
Comparado a cores educacionais amplamente utilizados como **UC Berkeley Sodor (`riscv-sodor`)**, **UC Davis DINO CPU** e **YatCPU**:
- **Acima da média em Busca e Decodificação:** A maioria dos pipelines acadêmicos de 5 estágios assume instruções estritamente alinhadas em 4 bytes (`PC + 4`). O `Pipeline5` implementa busca de tamanho variável (`+2` e `+4` bytes), descompressão combinacional completa do conjunto inteiro `RV32C` e recomposição de instruções de 32 bits que cruzam fronteiras de palavra (`pc % 4 == 2`), interagindo com *stall* e *flush*.
- **Verificação Exaustiva do Descompressor:** O teste de força bruta das 65.536 combinações de 16 bits em `RvcDecompressorSpec.scala` é uma evidência matemática completa para o bloco descompressor.
- **Interface de Aposentadoria Limpa:** Os sinais `commitValid`, `commitPc`, `commitInstr` e o modo `externalMemory` seguem o padrão de observabilidade de cores reais para integração com *Spike* e *ACT4*.

### 3.2 Diagnóstico Atual da Suíte de Testes (102 testes passando em 20 suítes)

| Categoria | Arquivos | Qtd. Testes | O que cobre hoje |
| :--- | :--- | :---: | :--- |
| **Integração `Pipeline5`** | `pipeline5/CompressedProgramSpec.scala`, `pipeline5/ExternalProgramSpec.scala`, `pipeline5/Act4Spec.scala` | 4 (+ ACT4 via env) | Programa misto RV32I+C (42 commits), cobertura funcional TSV, rejeição da extensão M, ordem de commits com `FENCE`/`ECALL`/`EBREAK` e loader ELF/HEX. |
| **Unitários (Módulos usados no `Pipeline5`)** | `RvcDecompressorSpec`, `InstructionFetchSpec`, `ControllerSpec`, `ImmGenTest`, `ULATest`, `MemoriasTest`, `RegisterFileTest` | 29 | Todos os blocos internos do `Pipeline5`, incluindo 65.536 casos no RVC e cruzamento de palavra com *stall*/*flush* no `InstructionFetch`. |
| **Suíte Dirigida RV32I e Hazards RVC** | `Rv32iArithmeticSpec`, `Rv32iControlSpec`, `Rv32iMemorySpec`, `CompressedPipelineSpec`, `ProgramExecutionSpec`, `Rv32iPipelineBlackBoxSpec`, `blackbox/rv32c/CompressedProgramSpec` | 53 | **Atualmente instanciam apenas o `Pipeline3`** (via `Rv32iBlackBox` ou diretamente). |
| **Privilegiado (`Pipeline3`)** | `TrapHandlingSpec`, `CLINTSpec`, `Rv32iHexTraceSpec` | 16 | Traps, CSRs e CLINT (exclusivos do escopo do `Pipeline3`). |
