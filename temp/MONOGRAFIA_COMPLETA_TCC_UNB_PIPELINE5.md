# Monografia Completa — Desenvolvimento e Verificação de um Processador RISC-V em Pipeline de Cinco Estágios com Descompressão RVC em Chisel

> **Universidade de Brasília (UnB)**
> **Departamento de Ciência da Computação (CIC) / Departamento de Engenharia Elétrica (ENE)**
> **Curso de Graduação em Engenharia da Computação**
> **Modalidade:** Desenvolvimento de Hardware e/ou Software (PPC 2025 — Apêndice E, Art. 7º)
> **Formatação de Referência:** Normas ABNT (NBR 14724 / NBR 6023 / NBR 10520) e Classe Oficial `UnB-CIC` (`TCC_Modelo_Monografia`).

---

## Elementos Pré-Textuais

### Resumo

O crescimento da arquitetura aberta de conjunto de instruções RISC-V tem impulsionado o desenvolvimento de processadores acadêmicos e industriais altamente customizáveis. Paralelamente, frameworks modernos de construção de hardware embarcados em linguagens de programação de alto nível, como o Chisel (*Constructing Hardware in a Scala Embedded Language*) sobre a linguagem Scala, oferecem mecanismos de abstração, tipagem forte e parametrização superiores às linguagens de descrição de hardware tradicionais, como VHDL e Verilog. Este Trabalho de Conclusão de Curso apresenta o projeto, a implementação em Chisel e a verificação funcional de um processador RISC-V de 32 bits organizado em um pipeline clássico de cinco estágios (`Pipeline5`: Busca, Decodificação, Execução, Memória e Escrita), evoluído a partir de uma arquitetura de referência de três estágios (`Pipeline3`). O núcleo implementado suporta integralmente o conjunto de instruções inteiras base não-privilegiado `RV32I` e incorpora um subsistema de busca desalinhada (`IALIGN = 16` bits) aliado a um módulo combinacional de descompressão da extensão de instruções comprimidas de 16 bits (`RV32C`/`Zca`). A microarquitetura resolve conflitos (*hazards*) de dados por meio de uma rede de encaminhamento (*forwarding*) em três níveis (`EX/MEM → EX`, `MEM/WB → EX` e `WB → ID`) combinada com detecção e inserção de bolha (*stall*) para dependências do tipo *load-use*, além de tratar conflitos de controle via redirecionamento dinâmico do Contador de Programa e invalidação (*flush*) de instruções especulativas nos estágios iniciais. De forma particular, o estágio de busca soluciona o problema estrutural de instruções de 32 bits que atravessam fronteiras de palavras de memória de 4 bytes (*cross-word fetch*) por meio de um buffer de meia-palavra integrado aos sinais de controle do pipeline. Para garantir a confiabilidade do hardware gerado, foi construído um arcabouço de verificação automatizado em camadas utilizando `ChiselTest` e `ScalaTest`, abrangendo testes unitários dirigidos, verificação exaustiva por força bruta de 100% do espaço de codificação de 16 bits do descompressor RVC (65.536 vetores contra um *Golden Model* independente), programas mistos de integração em caixa-preta com coleta automatizada de cobertura funcional, suporte a testes arquiteturais ELF32 (`ACT4`) e co-simulação diferencial de rastros de aposentadoria (*commit traces*) contra o simulador de referência oficial `Spike`. Os resultados demonstram conformidade funcional em todas as 20 suítes de teste (102 casos de verificação automatizados em integração contínua) e comprovam a emissão de código Verilog sintetizável e hierarquicamente auditável.

**Palavras-chave:** RISC-V. RV32IC. Pipeline de Cinco Estágios. Chisel. Verificação Funcional de Hardware. Instruções Comprimidas.

---

### Abstract

The rapid adoption of the open-source RISC-V instruction set architecture (ISA) has fostered the design of customizable academic and industrial processors. Concurrently, modern hardware construction languages embedded in high-level programming languages, such as Chisel (*Constructing Hardware in a Scala Embedded Language*), provide abstraction mechanisms, strong typing, and parameterization capabilities that surpass traditional hardware description languages like VHDL and Verilog. This undergraduate thesis presents the design, Chisel implementation, and functional verification of a 32-bit RISC-V processor structured as a classic five-stage in-order pipeline (`Pipeline5`: Fetch, Decode, Execute, Memory, and Writeback), evolved from a three-stage baseline architecture (`Pipeline3`). The proposed core implements the complete unprivileged base integer instruction set (`RV32I`) alongside an unaligned instruction fetch subsystem (`IALIGN = 16` bits) coupled with a purely combinational decompressor for 16-bit compressed instructions (`RV32C`/`Zca`). The microarchitecture resolves Read-After-Write (RAW) data hazards through a three-tier forwarding network (`EX/MEM → EX`, `MEM/WB → EX`, and `WB → ID`) and a hardware interlock unit for single-cycle *load-use* stalls, while addressing control hazards via dynamic Program Counter redirection and pipeline flushing. Notably, the fetch subsystem addresses the structural challenge of 32-bit instructions straddling 32-bit memory word boundaries (*cross-word fetch*) using an internal word buffer synchronized with pipeline stall and flush signals. To validate the design, a multi-layered automated verification framework was developed using `ChiselTest` and `ScalaTest`. The methodology combines unit testing, exhaustive brute-force verification of the entire 16-bit RVC encoding space (all 65,536 combinations against an independent Golden Model), mixed 16/32-bit black-box integration testing with functional coverage collection, ELF32 architectural test execution (`ACT4`), and differential commit-trace co-simulation against the official `Spike` reference simulator. Experimental results confirm 100% pass rates across all 20 test suites (102 automated checks in continuous integration) and validate the generation of synthesizable, hierarchically inspectable Verilog RTL.

**Keywords:** RISC-V. RV32IC. Five-Stage Pipeline. Chisel. Hardware Functional Verification. Compressed Instructions.

---

### Lista de Abreviaturas e Siglas

| Sigla | Significado |
| :--- | :--- |
| **ABI** | *Application Binary Interface* (Interface Binária de Aplicação) |
| **ACT4** | *RISC-V Architectural Certification Tests v4* (Testes de Certificação Arquitetural RISC-V) |
| **ALU / ULA** | *Arithmetic Logic Unit* (Unidade Lógica e Aritmética) |
| **Chisel** | *Constructing Hardware in a Scala Embedded Language* |
| **CI** | *Continuous Integration* (Integração Contínua) |
| **CLINT** | *Core Local Interruptor* (Controlador de Interrupções Locais do Núcleo) |
| **CPI** | *Cycles Per Instruction* (Ciclos por Instrução) |
| **CSR** | *Control and Status Register* (Registrador de Controle e Estado) |
| **DUT** | *Design Under Test* (Dispositivo ou Projeto Sob Teste) |
| **ELF** | *Executable and Linkable Format* (Formato Executável e Vinculável) |
| **EX** | *Execute Stage* (Estágio de Execução) |
| **FIRRTL** | *Flexible Intermediate Representation for RTL* (Representação Intermediária Flexível para RTL) |
| **FPGA** | *Field-Programmable Gate Array* (Arranjo de Portas Programável em Campo) |
| **HDL** | *Hardware Description Language* (Linguagem de Descrição de Hardware) |
| **ID** | *Instruction Decode Stage* (Estágio de Decodificação de Instrução) |
| **IF** | *Instruction Fetch Stage* (Estágio de Busca de Instrução) |
| **IPC** | *Instructions Per Cycle* (Instruções por Ciclo) |
| **ISA** | *Instruction Set Architecture* (Arquitetura do Conjunto de Instruções) |
| **ISS** | *Instruction Set Simulator* (Simulador de Conjunto de Instruções) |
| **MEM** | *Memory Access Stage* (Estágio de Acesso à Memória) |
| **PC** | *Program Counter* (Contador de Programa) |
| **RAW** | *Read-After-Write* (Dependência de Dados Leitura-Após-Escrita) |
| **RISC-V** | *Reduced Instruction Set Computer — Fifth Generation* |
| **RTL** | *Register-Transfer Level* (Nível de Transferência entre Registradores) |
| **RV32C / RVC** | *RISC-V 32-bit Compressed Extension* (Extensão de Instruções Comprimidas de 16 bits) |
| **RV32I** | *RISC-V 32-bit Base Integer Instruction Set* (Conjunto Base de Instruções Inteiras de 32 bits) |
| **RVFI** | *RISC-V Formal Interface* (Interface Formal RISC-V) |
| **WB** | *Writeback Stage* (Estágio de Escrita no Banco de Registradores) |

---

## Capítulo 1 — Introdução

*(Nota: As versões expandidas individuais das seções 1.1 e 1.2 encontram-se também em `temp/CAPITULO_1_1_CONTEXTUALIZACAO.md` e `temp/CAPITULO_1_2_DEFINICAO_DO_PROBLEMA_E_MOTIVACAO.md`)*

### 1.1 Contextualização
A arquitetura de conjunto de instruções (*Instruction Set Architecture* — ISA) constitui a fronteira fundamental de abstração entre o software e o hardware... *(ver texto integral expandido em `temp/CAPITULO_1_1_CONTEXTUALIZACAO.md`)*.

### 1.2 Definição do Problema e Motivação
No ensino e na pesquisa em Arquitetura de Computadores em cursos de Engenharia da Computação, a implementação de um processador em pipeline de cinco estágios... *(ver texto integral expandido em `temp/CAPITULO_1_2_DEFINICAO_DO_PROBLEMA_E_MOTIVACAO.md`)*.

### 1.3 Objetivos
- **1.3.1 Objetivo Geral:** Projetar, implementar na linguagem Chisel e verificar funcionalmente um processador RISC-V de 32 bits organizado em um pipeline em ordem (*in-order*) de cinco estágios (`Pipeline5`), com suporte ao conjunto de instruções inteiras base `RV32I` e ao subsistema de busca e descompressão de instruções comprimidas de 16 bits (`RV32C`), apoiado por um arcabouço automatizado de verificação em camadas e integração contínua.
- **1.3.2 Objetivos Específicos:**
  1. Desenvolver e validar modularmente os blocos fundamentais do processador (`ULA`, `RegisterFile`, `ImmGen`, `Controller`, `InstructionMemory`, `DataMemory`, `InstructionFetch` e `RvcDecompressor`), consolidando sua integração inicial no `Pipeline3`.
  2. Projetar a microarquitetura desacoplada de cinco estágios (`Pipeline5`: `FetchStage`, `DecodeStage`, `ExecuteStage`, `MemoryStage` e `WritebackStage`) conectados por pacotes tipados de fronteira (`FetchPacket`, `DecodePacket`, `ExecutePacket` e `WritebackPacket`).
  3. Implementar o tratamento completo de conflitos (*hazards*) de dados e de controle em cinco estágios (`EX/MEM → EX`, `MEM/WB → EX`, `WB → ID`, *load-use stall* e *flush* com link dinâmico `PC + 2` e `PC + 4`).
  4. Construir uma metodologia de verificação funcional em camadas (testes unitários, força bruta de 65.536 entradas no RVC, programa misto caixa-preta com cobertura funcional `.tsv`, suporte ELF32 `ACT4` e co-simulação diferencial com `Spike`).
  5. Garantir reprodutibilidade e geração de artefatos RTL em Integração Contínua (GitHub Actions).

### 1.4 Organização do Trabalho
- **Capítulo 2:** Fundamentação Teórica.
- **Capítulo 3:** Arquitetura e Implementação do Processador.
- **Capítulo 4:** Metodologia e Arquitetura de Verificação.
- **Capítulo 5:** Resultados e Discussão.
- **Capítulo 6:** Conclusão e Trabalhos Futuros.

---

## Capítulo 2 — Fundamentação Teórica

### 2.1 A Arquitetura do Conjunto de Instruções RISC-V
#### 2.1.1 O Conjunto Base Inteiro de 32 Bits (`RV32I`)
Define um estado arquitetural composto por um Contador de Programa (`pc`) de 32 bits e 32 registradores (`x0` a `x31`, com `x0` fixo em zero), organizados nos seis formatos regulares `R`, `I`, `S`, `B`, `U` e `J`.

#### 2.1.2 A Extensão de Instruções Comprimidas (`RV32C` / `Zca`)
Introduz instruções de 16 bits nos quadrantes `Q0` (`00`), `Q1` (`01`) e `Q2` (`10`) que expandem 1-para-1 em instruções `RV32I`, reduzindo o alinhamento para `IALIGN = 16` bits (2 bytes) e permitindo que instruções de 32 bits cruzem fronteiras de palavra (`pc[1:0] == 2'b10`).

### 2.2 Organização de Processadores em Pipeline e Tratamento de Hazards
Divisão nos cinco estágios clássicos (`IF`, `ID`, `EX`, `MEM`, `WB`) e resolução de *hazards* estruturais, de dados (`RAW` via *forwarding* em 3 níveis e *stall* de *load-use*) e de controle (*redirect* e *flush* em `EX`).

### 2.3 Construção de Hardware com Chisel e Representação FIRRTL
Modelagem RTL ciclo-precisa em Scala via `Module`, `RawModule`, `Bundle`, `WireDefault` e `RegInit`, com elaboração para FIRRTL e emissão de Verilog sintetizável.

### 2.4 Metodologias de Verificação Funcional de Processadores
Verificação unitária, verificação exaustiva de subblocos combinacionais, cobertura funcional vs. estrutural e co-simulação diferencial com oráculos independentes (`Spike` e `Sail`/`ACT4`).

### 2.5 Trabalhos Correlatos e Repositórios de Referência
Comparação com `riscv-sodor` (UC Berkeley), `DINO CPU` (UC Davis) e TCCs anteriores da UnB (SOUZA, 2019; NUNES, 2025).

---

## Capítulo 3 — Arquitetura e Implementação do Processador

### 3.1 Visão Geral do Repositório e Evolução Arquitetural (`Pipeline3` → `Pipeline5`)
Organização modular em `src/main/scala/riscv/` e delimitação formal do escopo não-privilegiado `RV32I + RVC` do `Pipeline5` (rejeitando `M`, `A` e `SYSTEM` via `io.illegal`).

### 3.2 Subsistema de Busca (`InstructionFetch`) e Descompressão (`RvcDecompressor`)
- **Descompressor Combinacional (`RvcDecompressor`):** Expansão 16 $\rightarrow$ 32 bits para os quadrantes `Q0`, `Q1` e `Q2`, tratando codificações reservadas como `illegal = true` e `HINTs` como `NOP` silencioso.
- **Buffer de Palavra e Cruzamento (`InstructionFetch`):** Registradores `word`, `wordAddress` e `wordValid` que reutilizam meias-palavras superiores sem releitura e concatenam `Cat(io.memoryData(15, 0), half)` em instruções de 32 bits desalinhadas (`bufferedCross` / `cross`).

### 3.3 Componentes Base de Decodificação, Execução e Memória
Implementação de `RegisterFile`, `ImmGen`, `Controller`, `ULA`, `InstructionMemory` e `DataMemory` *byte-addressable* *little-endian*.

### 3.4 Microarquitetura dos Cinco Estágios (`Pipeline5`)
Detalhamento de `FetchStage` (`FetchPacket`), `DecodeStage` (`DecodePacket`, *bypass* `WB → ID` e detecção de *load-use*), `ExecuteStage` (`ExecutePacket`, *forwarding* com prioridade `EX/MEM > MEM/WB`, avaliação de *branches* e links `PC + 2`/`PC + 4`), `MemoryStage` (`WritebackPacket`) e `WritebackStage` (interface pública de aposentadoria `commitValid`, `commitPc`, `commitInstr`).

---

## Capítulo 4 — Metodologia e Arquitetura de Verificação

- **4.1 Estratégia de Verificação em Camadas:** Pirâmide de 5 níveis (Unitários $\rightarrow$ Exaustivo RVC $\rightarrow$ Dirigidos RV32I/RVC $\rightarrow$ Caixa-Preta Misto com Cobertura Funcional $\rightarrow$ Oráculos Independentes Spike/ACT4).
- **4.2 Verificação Exaustiva do Descompressor RVC:** Varredura de 0 a 65.535 contra `RvcGoldenModel` em `RvcDecompressorSpec.scala`.
- **4.3 Observabilidade Arquitetural e Cobertura Funcional:** Coleta de `16-bit commit`, `32-bit commit`, `cross-word commit`, `load-use stall` e `opcodes` em `target/pipeline5-functional-coverage.tsv`.
- **4.4 Co-simulação Diferencial com Spike, Runner ELF32 (ACT4) e CI:** `scripts/pipeline5-spike.py`, `ExternalProgramSpec.scala`, `Act4Spec.scala` e workflow `.github/workflows/ci.yml`.

---

## Capítulo 5 — Resultados e Discussão

- **5.1 Resultados Consolidados:** 20 suítes de teste, 102 verificações automatizadas, 0 falhas e 0 erros.
- **5.2 Cobertura Funcional Observada no `Pipeline5`:** 42 commits no programa misto (29 de 16 bits, 13 de 32 bits, 8 *cross-word commits*, 2 *load-use stalls*), rejeição de `MUL`/`SYSTEM` e preservação do canário `x30` em *flushes*.
- **5.3 Elaboração de RTL (Verilog) e Visualização da Hierarquia:** Emissão limpa de `Pipeline5.v` e `hierarchy.html`.
- **5.4 Limitações e Alcance das Evidências:** Nomenclatura ISA (`RV32I + Zca/RV32C` sem `C.EBREAK`/`SYSTEM`), memória combinacional e compartilhamento das suítes dirigidas.

---

## Capítulo 6 — Conclusão e Trabalhos Futuros

- **6.1 Conclusão:** Síntese do cumprimento dos objetivos específicos.
- **6.2 Trabalhos Futuros:** Parametrização das 46 suítes dirigidas diretamente no `Pipeline5`, portas `Decoupled` para caches/memórias síncronas, integração de `CSR`/`CLINT` e síntese física em FPGA.
