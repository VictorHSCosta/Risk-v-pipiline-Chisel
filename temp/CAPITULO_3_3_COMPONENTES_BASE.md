# Capítulo 3 — Arquitetura e Implementação do Processador

## 3.3 Componentes Base de Decodificação, Banco de Registradores, Execução e Memória

Com a normalização realizada pelo subsistema `InstructionFetch` + `RvcDecompressor`, todas as instruções que atravessam a fronteira `IF/ID` ingressam nos estágios internos do processador representadas como palavras canônicas de 32 bits do conjunto `RV32I` (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/rv32.html). Essa decisão de projeto permite que os cinco componentes fundamentais do caminho de dados e de controle — o Banco de Registradores (`RegisterFile`), o Gerador de Imediatos (`ImmGen`), a Unidade de Controle (`Controller`), a Unidade Lógica e Aritmética (`ULA`) e os Subsistemas de Memória (`InstructionMemory` e `DataMemory`) — sejam construídos como blocos modulares independentes e compartilhados entre os pipelines do repositório (CHIPS ALLIANCE, 2026 — https://www.chisel-lang.org/docs/explanations/modules).

---

### 3.3.1 Banco de Registradores Inteiros (`RegisterFile`)

Implementado em `src/main/scala/riscv/base/rv32i/registers/IntegerRegisterFile.scala`, o módulo `RegisterFile` modela o estado arquitetural dos 32 registradores inteiros de uso geral (`x0` a `x31`), cada um com largura `XLEN = 32` bits. A estrutura de armazenamento sequencial é instanciada por meio de um vetor de registradores inicializados sincronamente em zero durante o `reset`:

```scala
val regs = RegInit(VecInit(Seq.fill(32)(0.U(32.W))))
```

O circuito atende aos três requisitos temporais e semânticos da especificação `RV32I` (WATERMAN et al., 2014 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-54.pdf):
1. **Duas Portas de Leitura Combinacionais Independentes (`rs1`, `rs2` $\rightarrow$ `readData1`, `readData2`):**
   As leituras ocorrem de forma puramente combinacional no mesmo ciclo em que os endereços de 5 bits `io.rs1` e `io.rs2` são apresentados pelo estágio de decodificação (`ID`), com multiplexação explícita para garantir que o registrador `x0` retorne sempre `0.U`:
   ```scala
   io.readData1 := Mux(io.rs1 === 0.U, 0.U, regs(io.rs1))
   io.readData2 := Mux(io.rs2 === 0.U, 0.U, regs(io.rs2))
   ```
2. **Uma Porta de Escrita Síncrona Protegida (`rd`, `writeData`, `regWrite`):**
   A atualização de um registrador ocorre exclusivamente na borda de subida do sinal `clock` quando o sinal de comando `io.regWrite` (proveniente do estágio `WB`) está ativo e o endereço de destino é estritamente diferente de zero:
   ```scala
   when(io.regWrite && io.rd =/= 0.U) {
     regs(io.rd) := io.writeData
   }
   ```
3. **Imutabilidade Dupla de `x0`:**
   Observa-se que a invariante $x0 \equiv 0$ é protegida em hardware de forma redundante tanto na porta de escrita (`io.rd =/= 0.U`, impedindo que a célula `regs(0)` seja alterada) quanto nas duas portas de leitura (`Mux(io.rs1 === 0.U, 0.U, ...)`), o que permite ao compilador FIRRTL (IZRAELEVITZ et al., 2017 — https://ieeexplore.ieee.org/document/8203780) otimizar e eliminar os 32 *flip-flops* correspondentes ao índice zero durante a síntese lógica.

---

### 3.3.2 Gerador e Extensor de Imediatos (`ImmGen`)

Implementado em `src/main/scala/riscv/base/rv32i/decode/ImmediateGenerator.scala`, o módulo combinacional `ImmGen` recebe a instrução de 32 bits (`io.instr`) no estágio `ID` e reconstrói a constante imediata de 32 bits (`io.imm`) estendida em complemento de dois.

Aproveitando a regularidade posicional dos formatos `RV32I` (PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6), o módulo primeiro extrai em paralelo os cinco barramentos brutos (`immI`, `immS`, `immB`, `immU` e `immJ`) e realiza suas extensões de sinal replicando o bit mais significativo (que corresponde invariavelmente ao bit `io.instr(31)`) por meio da primitiva `Fill` do Chisel:

```scala
val immI = io.instr(31, 20)
val immS = Cat(io.instr(31, 25), io.instr(11, 7))
val immB = Cat(io.instr(31), io.instr(7), io.instr(30, 25), io.instr(11, 8), 0.U(1.W))
val immU = Cat(io.instr(31, 12), 0.U(12.W))
val immJ = Cat(io.instr(31), io.instr(19, 12), io.instr(20), io.instr(30, 21), 0.U(1.W))

val signExtI = Cat(Fill(20, immI(11)), immI)
val signExtS = Cat(Fill(20, immS(11)), immS)
val signExtB = Cat(Fill(19, immB(12)), immB)
val signExtJ = Cat(Fill(11, immJ(20)), immJ)
```

Em seguida, inicializa a saída com o valor padrão seguro `io.imm := 0.U(32.W)` (que atende automaticamente às instruções Tipo-R sem imediato) e seleciona o formato apropriado em função dos 7 bits do `opcode = io.instr(6, 0)`:
- **`Opcode.LOAD`, `Opcode.OP_IMM`, `Opcode.JALR`:** seleciona `signExtI`;
- **`Opcode.STORE`:** seleciona `signExtS`;
- **`Opcode.BRANCH`:** seleciona `signExtB` (múltiplo de 2 bytes, com bit 0 explícito em `0.U(1.W)`);
- **`Opcode.LUI`, `Opcode.AUIPC`:** seleciona `immU` (20 bits superiores alinhados aos bits `[31:12]`);
- **`Opcode.JAL`:** seleciona `signExtJ` (múltiplo de 2 bytes, com bit 0 explícito em `0.U(1.W)`).

---

### 3.3.3 Unidade de Controle Principal (`Controller` e `ControlSignals`)

Implementada em `src/main/scala/riscv/core/models/decode/Controller.scala` com constantes compartilhadas de `src/main/scala/riscv/isa/shared/InstructionDefinitions.scala`, a Unidade de Controle traduz os campos de identificação da instrução (`io.opcode` de 7 bits, `io.funct3` de 3 bits e `io.funct7` de 7 bits) em um pacote estruturado `ControlSignals` que governa o comportamento dos estágios `EX`, `MEM` e `WB`.

A filosofia central do `Controller` é a **decodificação defensiva (*fail-safe decoding*)**:
1. Todos os sinais de habilitação de efeito arquitetural (`regWrite`, `memWrite`, `jump`, `jalr`) são inicializados em **`false.B`**, e `branchType` é inicializado em **`BranchType.NONE`**;
2. Um fio interno `val illegal = WireDefault(true.B)` assume inicialmente que **toda instrução é ilegal** até que seu `opcode` entre em um ramo válido do bloco `switch(io.opcode)` e seus subcampos `funct3` e `funct7` satisfaçam as restrições exatas da especificação `RV32I` (https://docs.riscv.org/reference/isa/unpriv/rv32.html):
   - Em **`Opcode.OP`** (`0110011`), `ADD`/`SUB` e `SRL`/`SRA` aceitam exclusivamente `funct7 == 0000000` ou `0100000`, enquanto `SLL`, `SLT`, `SLTU`, `XOR`, `OR` e `AND` exigem estritamente `funct7 == 0000000` (`illegal := io.funct7 =/= "b0000000".U`);
   - Em **`Opcode.OP_IMM`** (`0010011`), os deslocamentos imediatos `SLLI` (`funct3 = 001`) e `SRLI`/`SRAI` (`funct3 = 101`) validam os 7 bits superiores (`io.funct7`), rejeitando como ilegais codificações com bits superiores inválidos;
   - Em **`Opcode.LOAD`** (`0000011`), apenas os cinco códigos válidos de `funct3` (`000` para `LB`, `001` para `LH`, `010` para `LW`, `100` para `LBU` e `101` para `LHU`) são aceitos; valores reservados (`011`, `110`, `111`) acionam `illegal := true.B`;
   - Em **`Opcode.STORE`** (`0100011`), apenas `funct3` em `{000, 001, 010}` (`SB`, `SH`, `SW`) é permitido;
   - Em **`Opcode.BRANCH`** (`1100011`), os códigos reservados `funct3 == 010` e `011` acionam `illegal := true.B`;
   - Em **`Opcode.JALR`** (`1100111`) e **`FENCE`** (`0001111`), exige-se estritamente `funct3 === "b000".U`.
3. Ao final do módulo, uma barreira de segurança (`when(illegal)`) zera explicitamente `regWrite`, `memWrite`, `jump` e `branchType`, garantindo que nenhuma instrução malformada produza sinais ativos de controle mesmo que tenha coincidido parcialmente com um `opcode` conhecido.

A Tabela 3.4 apresenta a matriz completa da verdade dos sinais de controle gerados pelo `Controller` para todas as classes de instruções `RV32I` executadas no `Pipeline5`.

**Tabela 3.4 — Matriz de decodificação de sinais de controle (`ControlSignals`) do módulo `Controller` para o conjunto `RV32I`.**

| Classe / Instrução (`opcode`) | `regWrite` | `operandASel` | `operandBSel` | `aluOp` | `branchType` | `jump` / `jalr` | `memWrite` | `memSize` / `memUnsigned` | `writebackSel` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`OP` (`0110011`)** (`ADD..AND`) | `true` | `RS1` | `RS2` | Conforme `f3/f7` | `NONE` | `false / false` | `false` | `WORD / false` | `ALU` |
| **`OP-IMM` (`0010011`)** (`ADDI..ANDI`) | `true` | `RS1` | `IMM` | Conforme `f3/f7` | `NONE` | `false / false` | `false` | `WORD / false` | `ALU` |
| **`LOAD` (`0000011`)** (`LB, LH, LW, LBU, LHU`) | `true` | `RS1` | `IMM` | `ADD` | `NONE` | `false / false` | `false` | `BYTE/HALF/WORD` e `u` conforme `f3` | **`MEM`** |
| **`STORE` (`0100011`)** (`SB, SH, SW`) | `false` | `RS1` | `IMM` | `ADD` | `NONE` | `false / false` | **`true`** | `BYTE/HALF/WORD / false` | `ALU` |
| **`BRANCH` (`1100011`)** (`BEQ..BGEU`) | `false` | `RS1` | `RS2` | `SUB/SLT/SLTU` | `BEQ..BGEU` | `false / false` | `false` | `WORD / false` | `ALU` |
| **`LUI` (`0110111`)** | `true` | `ZERO` | `IMM` | `ADD` | `NONE` | `false / false` | `false` | `WORD / false` | **`IMM`** |
| **`AUIPC` (`0010111`)** | `true` | **`PC`** | `IMM` | `ADD` | `NONE` | `false / false` | `false` | `WORD / false` | `ALU` |
| **`JAL` (`1101111`)** | `true` | `RS1` | `RS2` | `ADD` | `NONE` | **`true / false`** | `false` | `WORD / false` | **`PC4`** |
| **`JALR` (`1100111`)** | `true` | `RS1` | `IMM` | `ADD` | `NONE` | **`true / true`** | `false` | `WORD / false` | **`PC4`** |
| **`FENCE` (`0001111`)** | `false` | `RS1` | `RS2` | `ADD` | `NONE` | `false / false` | `false` | `WORD / false` | `ALU` |
| **Ilegal / Fora do Escopo** | **`false`** | `RS1` | `RS2` | `ADD` | **`NONE`** | **`false / false`** | **`false`** | `WORD / false` | `ALU` |

*(Nota: O seletor `WritebackSel.PC4` é utilizado historicamente como nome simbólico para o caminho de endereço de retorno de saltos; no `ExecuteStage` do `Pipeline5`, esse seletor grava dinamicamente `idEx.pc + idEx.instrLength`, produzindo $\text{PC} + 2$ para `C.JAL`/`C.JALR` e $\text{PC} + 4$ para `JAL`/`JALR`).*

---

### 3.3.4 Unidade Lógica e Aritmética (`ULA`)

Implementada em `src/main/scala/riscv/core/models/execute/ArithmeticLogicUnit.scala`, a `ULA` é um módulo puramente combinacional que recebe dois operandos de 32 bits (`io.a` e `io.b`) e um seletor de operação de 4 bits (`io.op`, definido no objeto `ALUOp`), produzindo o resultado `io.result` de 32 bits no mesmo ciclo.

As operações fundamentais do escopo `RV32I` são sintetizadas diretamente sobre tipos `UInt(32.W)` e `SInt(32.W)` do framework Chisel:
- **Aritmética Modular (`ADD = 0`, `SUB = 1`):** Os operadores `+` e `-` do Chisel sobre `UInt(32.W)` truncam o transporte de saída para 32 bits, implementando exatamente a aritmética modular de complemento de dois especificada pelo `RV32I`:
  ```scala
  is(ADD) { res := io.a + io.b }
  is(SUB) { res := io.a - io.b }
  ```
- **Operações Lógicas Bit a Bit (`AND = 2`, `OR = 3`, `XOR = 4`):** Executam `io.a & io.b`, `io.a | io.b` e `io.a ^ io.b`.
- **Deslocamentos Lógicos e Aritmético (`SLL = 5`, `SRL = 6`, `SRA = 7`):** Conforme a especificação `RV32I`, apenas os 5 bits menos significativos do segundo operando (`shamt = io.b(4, 0)`, valores de 0 a 31) determinam o deslocamento. No caso do deslocamento aritmético à direita (`SRA`), o operando `io.a` é convertido para inteiro com sinal (`io.a.asSInt`) antes da operação `>>` para forçar a replicação do bit de sinal `io.a(31)`, sendo reconvertido para `UInt(32.W)` na saída:
  ```scala
  is(SLL) { res := io.a << io.b(4, 0) }
  is(SRL) { res := io.a >> io.b(4, 0) }
  is(SRA) { res := (io.a.asSInt >> io.b(4, 0)).asUInt }
  ```
- **Comparações de Ordem com e sem Sinal (`SLT = 8`, `SLTU = 9`):** `SLT` reinterpreta ambos os operandos em complemento de dois (`io.a.asSInt < io.b.asSInt`), enquanto `SLTU` compara diretamente as magnitudes sem sinal (`io.a < io.b`), produzindo `1.U(32.W)` quando verdadeiro e `0.U(32.W)` quando falso:
  ```scala
  is(SLT)  { res := Mux(io.a.asSInt < io.b.asSInt, 1.U(32.W), 0.U(32.W)) }
  is(SLTU) { res := Mux(io.a < io.b, 1.U(32.W), 0.U(32.W)) }
  ```

---

### 3.3.5 Memória de Instruções (`InstructionMemory`) e Memória de Dados (`DataMemory`)

O arquivo `src/main/scala/riscv/core/models/memory/Memories.scala` define os dois módulos de memória interna utilizados na configuração autônoma do processador (`externalMemory = false`):

1. **`InstructionMemory(depthWords: Int = 1024, initialData: Seq[Long] = Seq.empty)`:**
   Modela uma memória somente leitura (*ROM / Preloaded Instruction RAM*) de `depthWords` palavras de 32 bits (4 KiB por padrão). Durante a elaboração na JVM, a sequência `initialData` é preenchida com zeros até `depthWords` (`initialData.padTo(depthWords, 0L)`) e materializada como um vetor `VecInit`. O endereço recebido em bytes (`io.address`) é convertido em índice de palavra descartando os 2 bits inferiores (`wordIndex = io.address(log2Ceil(depthWords) + 1, 2)`), fornecendo leitura combinacional qualificada por `io.readEnable`:
   ```scala
   io.readData := Mux(io.readEnable, mem(wordIndex), 0.U)
   ```
2. **`DataMemory(depthWords: Int = 1024)`:**
   Modela uma memória de dados *little-endian* endereçada ao nível de byte com capacidade de $\text{depthBytes} = \text{depthWords} \times 4$ bytes (4096 bytes por padrão), estruturada como um vetor de registradores de 8 bits:
   ```scala
   private val mem = RegInit(VecInit(Seq.fill(depthBytes)(0.U(8.W))))
   private val byteAddress = io.address(addrBits - 1, 0)
   ```
   - **Caminho de Leitura Combinacional com Extensão de Sinal/Zero (`LB`, `LBU`, `LH`, `LHU`, `LW`):**
     A partir do endereço de byte `byteAddress`, o módulo monta em paralelo o byte (`mem(byteAddress)`), a meia-palavra *little-endian* de 16 bits (`half = Cat(mem(byteAddress + 1.U), mem(byteAddress))`) e a palavra *little-endian* de 32 bits (`word = Cat(mem(byteAddress + 3.U), mem(byteAddress + 2.U), mem(byteAddress + 1.U), mem(byteAddress))`). Em seguida, aplica a extensão de 8 para 32 bits (`byteExtended`) e de 16 para 32 bits (`halfExtended`) governada pelo sinal `io.unsignedLoad` (`true` para `LBU`/`LHU`, preenchendo com zeros; `false` para `LB`/`LH`, replicando os bits de sinal `byte(7)` e `half(15)` via `Fill(24, ...)` e `Fill(16, ...)`), selecionando a saída final `io.readData` através de `MuxLookup(io.memSize, word)(...)`.
   - **Caminho de Escrita Síncrona Seletiva por Tamanho (`SB`, `SH`, `SW`):**
     Quando `io.writeEnable` está ativo na borda de subida do relógio, um bloco `switch(io.memSize)` atualiza exclusivamente as células de 8 bits correspondentes ao tamanho da operação em ordem *little-endian*: apenas `mem(byteAddress)` recebe `io.writeData(7, 0)` em `MemorySize.BYTE` (`SB`); `byteAddress` e `byteAddress + 1.U` são atualizados em `MemorySize.HALF` (`SH`); e os quatro bytes consecutivos `byteAddress` a `byteAddress + 3.U` são atualizados em `MemorySize.WORD` (`SW`), preservando intactos todos os bytes vizinhos da palavra.
