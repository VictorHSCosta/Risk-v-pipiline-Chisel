# Capítulo 3 — Arquitetura e Implementação do Processador

## 3.1 Visão Geral do Repositório, Escopo Arquitetural e Evolução (`Pipeline3` → `Pipeline5`)

O desenvolvimento do hardware descrito nesta monografia foi conduzido sobre uma pilha tecnológica reprodutível composta pela linguagem **Scala `2.13.14`** (https://www.scala-lang.org/), pelo framework de construção de hardware **Chisel `3.6.1`** (`edu.berkeley.cs.chisel3` e `chisel3-plugin` — https://www.chisel-lang.org/), pela ferramenta de automação de compilação **`sbt`** e pela biblioteca de verificação funcional **`ChiselTest 0.6.1`** integrada ao **`ScalaTest`** (https://github.com/ucb-bar/chiseltest). A organização do código-fonte segue o princípio de engenharia de separação estrita entre definições da arquitetura do conjunto de instruções (`isa`), blocos fundamentais da base inteira (`base/rv32i`), modelos funcionais reutilizáveis de caminho de dados e controle (`core/models`), extensões ortogonais (`extensions/c`) e integrações de topo dos pipelines (`core/pipeline`), conforme representado na árvore de pacotes de `src/main/scala/riscv/`:

```text
src/main/scala/riscv/
├── isa/shared/
│   └── InstructionDefinitions.scala          # Constantes globais da ISA (Opcode, BranchType, MemorySize, Seletores)
├── base/rv32i/
│   ├── decode/ImmediateGenerator.scala       # Extrator e extensor de imediatos de 32 bits (ImmGen)
│   └── registers/IntegerRegisterFile.scala   # Banco de 32 registradores inteiros de 32 bits (RegisterFile)
├── extensions/c/
│   └── CompressedInstructionDecoder.scala    # Descompressor combinacional puro 16 -> 32 bits (RvcDecompressor)
├── core/
│   ├── models/
│   │   ├── fetch/InstructionFetch.scala      # Unidade de busca desalinhada com buffer de palavra e RVC
│   │   ├── decode/Controller.scala           # Decodificador principal de sinais de controle (ControlSignals)
│   │   ├── execute/ArithmeticLogicUnit.scala # Unidade Lógica e Aritmética combinacional (ULA e ALUOp)
│   │   └── memory/Memories.scala             # InstructionMemory e DataMemory byte-addressable little-endian
│   └── pipeline/
│       ├── pipeline3/                        # Linha de base: Núcleo compacto de 3 estágios (IF, ID/RF, EX/MEM/WB)
│       │   ├── Pipeline3.scala
│       │   └── Pipeline3Main.scala
│       └── pipeline5/                        # Núcleo principal: Pipeline clássico de 5 estágios (IF, ID, EX, MEM, WB)
│           ├── FetchStage.scala              # Estágio 1 (IF) e pacote registrado FetchPacket (IF/ID)
│           ├── DecodeStage.scala             # Estágio 2 (ID), DecodePacket (ID/EX), Bypass WB->ID e Load-Use Stall
│           ├── ExecuteStage.scala            # Estágio 3 (EX), ExecutePacket (EX/MEM), Forwarding e Redirect
│           ├── MemoryStage.scala             # Estágio 4 (MEM) e pacote registrado WritebackPacket (MEM/WB)
│           ├── WritebackStage.scala          # Estágio 5 (WB) e sinais de aposentadoria (Commit Interface)
│           ├── Pipeline5.scala               # Módulo de topo que instancia e coordena os 5 estágios
│           └── Pipeline5Main.scala           # Ponto de entrada ChiselStage para emissão do Verilog (Pipeline5.v)
├── privileged/csr/CSR.scala                  # Registradores de Controle e Estado M/S-Mode (escopo do Pipeline3)
└── platform/interrupts/CLINT.scala           # Controlador de Exceções e Interrupções Locais (escopo do Pipeline3)
```

---

### 3.1.1 Estratégia Evolutiva: Do Baseline de Três Estágios (`Pipeline3`) ao Pipeline de Cinco Estágios (`Pipeline5`)

Em vez de construir um pipeline de cinco estágios monolítico a partir do zero — abordagem em que eventuais defeitos nos submódulos de busca, descompressão ou decodificação se confundiriam com falhas temporais na rede de encaminhamento entre estágios —, o projeto adotou uma **metodologia evolutiva em duas fases arquiteturais**, preservando ambas as microarquiteturas funcionais e verificáveis no repositório:

1. **Fase 1 — A Linha de Base de Três Estágios (`Pipeline3`):**
   Implementado no pacote `riscv.core.pipeline.pipeline3` e inspirado na organização didática compacta do processador *Wildcat* (SCHOEBERL, 2025 — https://arxiv.org/abs/2502.20197; https://github.com/schoeberl/wildcat), o `Pipeline3` agrupa o caminho de dados em três domínios temporais separados por apenas duas fronteiras registradas (`IF/ID` e `ID/EX`, modelada por `DecodeExecuteBundle`):
   - **Estágio 1 (`IF`):** Busca, alinhamento de 16/32 bits e descompressão via `InstructionFetch`;
   - **Estágio 2 (`ID/RF`):** Decodificação (`Controller`), geração de imediato (`ImmGen`), leitura do `RegisterFile`, encaminhamento único a partir do estágio de execução (`EX → ID`) e pré-cálculo do endereço de memória (`decodedMemAddress = forwardedRs1 + imm`);
   - **Estágio 3 Combinado (`EX/MEM/WB`):** Execução na `ULA`, avaliação de desvios, acesso imediato à `DataMemory` e escrita de retorno no banco de registradores no mesmo ciclo, utilizando um registrador auxiliar de retenção (`lwWbValid`, `lwWbRd`, `lwWbData`) para absorver paradas de um ciclo em dependências *load-use*. O `Pipeline3` também serviu como bancada de experimentação para recursos de sistema (`CSR`, `CLINT` e operações atômicas `LR.W`/`SC.W`/`AMO`).
2. **Fase 2 — O Desdobramento para Cinco Estágios Desacoplados (`Pipeline5`):**
   Embora funcional, o agrupamento `EX/MEM/WB` em um único ciclo no `Pipeline3` acumula em série o atraso de propagação da `ULA`, o tempo de acesso combinacional da memória de dados e a lógica de seleção de *writeback*, além de exigir que o endereço de memória seja pré-calculado ainda no estágio `ID`. Para eliminar esse acoplamento e atingir a separação canônica de responsabilidades de um pipeline RISC clássico (PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6), projetou-se o **`Pipeline5`** (`riscv.core.pipeline.pipeline5`). No `Pipeline5`, o estágio final foi desmembrado em três estágios independentes — **Execução (`EX`)**, **Memória (`MEM`)** e **Escrita (`WB`)** —, cada qual encapsulado em seu próprio módulo Chisel e separado por pacotes registrados de fronteira fortemente tipados.

A Tabela 3.1 sintetiza as diferenças microarquiteturais estruturais entre a linha de base `Pipeline3` e o núcleo principal `Pipeline5`.

**Tabela 3.1 — Comparação microarquitetural entre o núcleo de linha de base (`Pipeline3`) e o núcleo de cinco estágios (`Pipeline5`).**

| Dimensão Microarquitetural | Núcleo Baseline (`Pipeline3`) | Núcleo Principal (`Pipeline5`) |
| :--- | :--- | :--- |
| **Organização de Estágios** | 3 estágios (`IF`, `ID/RF`, `EX/MEM/WB`) | **5 estágios explícitos (`IF`, `ID`, `EX`, `MEM`, `WB`)** |
| **Fronteiras Registradas** | 2 fronteiras (`ifId*` escalares e `idEx: DecodeExecuteBundle`) + registrador auxiliar `lwWb*` | **4 fronteiras tipadas (`FetchPacket`, `DecodePacket`, `ExecutePacket`, `WritebackPacket`)** |
| **Modularização em Chisel** | Monolítico (instancia submódulos diretamente em `Pipeline3.scala`) | **Hierárquico (5 módulos de estágio dedicados coordenados por `Pipeline5.scala`)** |
| **Cálculo de Endereço de Memória** | Somador dedicado no estágio `ID` (`forwardedRs1 + imm`) | **Centralizado na `ULA` do estágio `EX` (`exOperandA + exOperandB`)** |
| **Rede de Forwarding de Dados** | 1 nível (`EX/MEM/WB → ID`) | **3 níveis (`EX/MEM → EX`, `MEM/WB → EX` com prioridade temporal, e *bypass* `WB → ID`)** |
| **Mecanismo de Load-Use Stall** | Retenção manual em `lwWbValid/Rd/Data` durante o *stall* | **Progressão natural do `LOAD` para `MEM` e encaminhamento limpo via `MEM/WB → EX`** |
| **Interface de Memória** | Apenas memórias internas (`InstructionMemory` e `DataMemory`) | **Híbrida parametrizável (`externalMemory: Boolean` para RAM interna ou barramento externo ELF/ACT4)** |
| **Endereço Inicial de Busca (`PC`)** | Fixo em `0x00000000` | **Parametrizável via construtor (`resetPc: Long = 0`, suportando `0x80000000` para ELFs)** |
| **Observabilidade de Aposentadoria** | Apenas sinais de escrita em registrador (`writebackEnable/Rd/Data`) | **Interface completa de *Commit Trace* estilo RVFI (`commitValid`, `commitPc`, `commitInstr` + `writeback*`)** |

---

### 3.1.2 Delimitação Formal do Escopo Arquitetural (ISA) do `Pipeline5`

Para que a verificação funcional e a avaliação acadêmica de um processador sejam rigorosas, o contrato da arquitetura do conjunto de instruções implementada deve ser declarado sem ambiguidades. O `Pipeline5` implementa um **núcleo RISC-V de 32 bits estritamente não-privilegiado**, cujo conjunto de instruções suportado compreende:

1. **O Conjunto Base Inteiro Não-Privilegiado `RV32I` Completo (38 instruções executáveis):**
   - **Aritmética, Lógica e Comparações Registrador-Registrador (`Opcode.OP = 7'b0110011` — 10 instruções):** `ADD`, `SUB`, `SLL`, `SLT`, `SLTU`, `XOR`, `SRL`, `SRA`, `OR` e `AND`;
   - **Aritmética, Lógica e Deslocamentos com Imediato (`Opcode.OP_IMM = 7'b0010011` — 9 instruções):** `ADDI`, `SLTI`, `SLTIU`, `XORI`, `ORI`, `ANDI`, `SLLI`, `SRLI` e `SRAI`;
   - **Imediatos Superiores de 20 Bits (`Opcode.LUI = 7'b0110111` e `Opcode.AUIPC = 7'b0010111` — 2 instruções):** `LUI` e `AUIPC`;
   - **Leituras de Memória (`Opcode.LOAD = 7'b0000011` — 5 instruções):** `LB`, `LH`, `LW`, `LBU` e `LHU`;
   - **Escritas em Memória (`Opcode.STORE = 7'b0100011` — 3 instruções):** `SB`, `SH` e `SW`;
   - **Desvios Condicionais (`Opcode.BRANCH = 7'b1100011` — 6 instruções):** `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU` e `BGEU`;
   - **Saltos Incondicionais com Ligação (`Opcode.JAL = 7'b1101111` e `Opcode.JALR = 7'b1100111` — 2 instruções):** `JAL` e `JALR`;
   - **Sincronização de Memória (`opcode = 7'b0001111`, `funct3 = 3'b000` — 1 instrução):** `FENCE`, tratada legitimamente como operação nula (*no-op*) que se aposenta em ordem (`commitValid = true`, `regWrite = false`) visto que o núcleo executa instruções *single-issue* em ordem sem reordenação de leituras ou escritas.
2. **O Conjunto de Instruções Comprimidas Inteiras de 16 Bits `RV32C` / `Zca` (25 instruções executáveis + `C.NOP` e `HINTs`):**
   - **Imediatos e Ajustes de Pilha (5 instruções):** `C.LI`, `C.LUI`, `C.ADDI`, `C.ADDI4SPN` e `C.ADDI16SP`;
   - **Memória Compacta e Relativa à Pilha (4 instruções):** `C.LW`, `C.SW`, `C.LWSP` e `C.SWSP`;
   - **Operações Lógicas, Aritméticas e Deslocamentos Compactos (10 instruções):** `C.SLLI`, `C.SRLI`, `C.SRAI`, `C.ANDI`, `C.SUB`, `C.XOR`, `C.OR`, `C.AND`, `C.MV` e `C.ADD`;
   - **Transferência de Controle Comprimida (6 instruções):** `C.BEQZ`, `C.BNEZ`, `C.J`, `C.JAL`, `C.JR` e `C.JALR`;
   - **Operações Sem Efeito Arquitetural:** `C.NOP` e todas as codificações `HINT` especificadas pelo manual `RV32C` (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html).

#### Tratamento Determinístico de Instruções Fora do Escopo (`M`, `A`, `SYSTEM` e `C.EBREAK`)

Como os módulos compartilhados `Controller` e `ULA` também contêm decodificações usadas pelo `Pipeline3` para multiplicação (`M`), operações atômicas (`Opcode.ATOMIC`) e instruções privilegiadas/CSRs (`Opcode.SYSTEM`), o estágio de decodificação do `Pipeline5` (`DecodeStage.scala`) aplica um **filtro explícito de escopo arquitetural**:

```scala
val isMExtension = opcode === Opcode.OP && ifId.instr(31, 25) === 1.U
val idIllegal = ifId.illegal || controller.io.signals.illegal ||
  opcode === Opcode.ATOMIC || opcode === Opcode.SYSTEM || isMExtension
```

Dessa forma, qualquer instrução pertencente às extensões `M` (como `MUL`), `A` (como `LR.W`/`SC.W`), `SYSTEM` (`ECALL`, `EBREAK`, `MRET`, `CSRRW`, bem como a instrução comprimida `C.EBREAK`, que o `RvcDecompressor` expande para `EBREAK = 0x00100073`), instruções de ponto flutuante, prefixos maiores que 32 bits (`inst[4:0] == 5'b11111`) ou codificações reservadas tem seu sinal `signals.illegal` forçado para `true.B` na saída de `ID`. Quando essa instrução alcança o estágio `EX` (`ExecuteStage.scala`):
- O sinal interno de validade de execução é bloqueado (`exValid = idEx.valid && !idEx.signals.illegal`, resultando em `exValid = false.B`);
- Nenhum redirecionamento de fluxo (`controlRedirect`), escrita em memória (`next.store`), carregamento (`next.load`) ou escrita em registrador (`next.regWrite`) pode ser disparado;
- O pacote que avança para `MEM` e `WB` leva `valid = false.B`, impedindo que a instrução ilegal gere um evento de aposentadoria (`commitValid = false.B`);
- A porta pública `io.illegal` do `Pipeline5` é asserida (`io.illegal := idEx.valid && idEx.signals.illegal`), notificando imediatamente o ambiente de simulação ou verificação externa.

---

### 3.1.3 Parametrização do Gerador de Topo `Pipeline5` e Interface Pública de Sinais

Explorando a capacidade de metaprogramação do framework Chisel sobre Scala (CHIPS ALLIANCE, 2026 — https://www.chisel-lang.org/docs/explanations/modules), o módulo de topo `Pipeline5` (`src/main/scala/riscv/core/pipeline/pipeline5/Pipeline5.scala`) foi projetado como um gerador de hardware parametrizado por quatro argumentos de elaboração:

```scala
class Pipeline5(
    initialProgram: Seq[Long] = Seq.empty,
    memoryWords: Int = 1024,
    resetPc: Long = 0,
    externalMemory: Boolean = false
) extends Module
```

1. **`initialProgram: Seq[Long]`:** Sequência de palavras de 32 bits carregada estaticamente na `InstructionMemory` interna durante a elaboração do circuito para testes unitários, dirigidos e programas `.hex`.
2. **`memoryWords: Int`:** Profundidade em palavras de 32 bits (padrão de $1024 \text{ palavras} = 4096 \text{ bytes}$) tanto da `InstructionMemory` quanto da `DataMemory` internas.
3. **`resetPc: Long`:** Valor inicial carregado no registrador `pc` do `FetchStage` durante o `reset` síncrono (`0x00000000L` para testes locais ou o ponto de entrada ELF `entry >= 0x80000000L` nos testes de certificação `ACT4`).
4. **`externalMemory: Boolean`:** Quando `false` (padrão para síntese autônoma e testes `.hex`), o `FetchStage` e o `MemoryStage` instanciam internamente os módulos `InstructionMemory` e `DataMemory`. Quando `true` (utilizado pelo carregador ELF32 em `Act4Spec.scala`), as memórias internas não são elaboradas e o `Bundle` de topo cria condicionalmente — via `Option.when(externalMemory)(...)` da biblioteca Scala/Chisel — as portas externas de barramento `io.instructionMemory` e `io.dataMemory`, permitindo que o testbench simule uma memória RAM externa de 8 MB sem desperdiçar *flip-flops* na elaboração FIRRTL.

A Tabela 3.2 documenta todas as portas da interface pública `io` expostas pelo módulo de topo `Pipeline5`.

**Tabela 3.2 — Especificação completa da interface pública de entrada e saída (`io`) do módulo de topo `Pipeline5`.**

| Grupo Funcional | Nome da Porta (`dut.io.*`) | Direção e Tipo Chisel | Estágio de Origem / Destino | Descrição Técnica |
| :--- | :--- | :---: | :---: | :--- |
| **Monitoramento de Busca e Execução** | `pc` | `Output(UInt(32.W))` | `FetchStage` (`IF`) | Endereço atual em bytes do Contador de Programa (`PC`). |
| | `instr` | `Output(UInt(32.W))` | `FetchStage` (`IF/ID`) | Instrução de 32 bits (pós-descompressão) entregue ao estágio `ID`. |
| | `aluResult` | `Output(UInt(32.W))` | `ExecuteStage` (`EX`) | Resultado combinacional produzido pela `ULA` no ciclo atual. |
| **Estado e Exceções** | `illegal` | `Output(Bool())` | `ExecuteStage` (`EX`) | Ativo (`true`) quando uma instrução válida em `EX` possui codificação ilegal ou fora do escopo. |
| | `stalled` | `Output(Bool())` | `DecodeStage` (`ID`) | Ativo (`true`) durante o ciclo de intertravamento por dependência *load-use*. |
| **Escrita Arquitetural (*Writeback*)** | `writebackEnable` | `Output(Bool())` | `WritebackStage` (`WB`) | Indica escrita efetiva de uma instrução aposentada no banco de registradores ($rd \neq x0$). |
| | `writebackRd` | `Output(UInt(5.W))` | `WritebackStage` (`WB`) | Índice do registrador destino (`x1`–`x31`) atualizado em `WB`. |
| | `writebackData` | `Output(UInt(32.W))` | `WritebackStage` (`WB`) | Valor de 32 bits gravado no registrador `writebackRd`. |
| **Rastreamento de Aposentadoria (*Commit Trace* / RVFI)** | `commitValid` | `Output(Bool())` | `WritebackStage` (`WB`) | Ativo (`true`) para **toda** instrução válida concluída em `WB` (inclusive `STORE`, `BRANCH`, `FENCE` e `NOP`). |
| | `commitPc` | `Output(UInt(32.W))` | `WritebackStage` (`WB`) | Endereço `PC` original da instrução que está se aposentando em `WB`. |
| | `commitInstr` | `Output(UInt(32.W))` | `WritebackStage` (`WB`) | Codificação expandida de 32 bits da instrução aposentada em `WB`. |
| **Barramento Externo Opcional (`externalMemory = true`)** | `instructionMemory.address` | `Output(UInt(32.W))` | `FetchStage` (`IF`) | Endereço de palavra alinhado solicitado à memória de instruções externa. |
| | `instructionMemory.data` | `Input(UInt(32.W))` | `FetchStage` (`IF`) | Palavra de 32 bits retornada pela memória de instruções externa. |
| | `dataMemory.{address, load, store, size, unsigned, writeData}` | `Output(...)` | `MemoryStage` (`MEM`) | Sinais de comando de leitura/escrita em bytes para a memória de dados externa. |
| | `dataMemory.readData` | `Input(UInt(32.W))` | `MemoryStage` (`MEM`) | Dado de 32 bits (já estendido) retornado pela memória de dados externa. |

Por fim, o objeto executável `Pipeline5Main` (`src/main/scala/riscv/core/pipeline/pipeline5/Pipeline5Main.scala`) encapsula a chamada `(new ChiselStage).emitVerilog(new Pipeline5(), args)`, servindo como ponto de entrada oficial tanto para a geração local de RTL quanto para o pipeline de Integração Contínua no GitHub Actions.
