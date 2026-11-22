# Capítulo 3 — Arquitetura e Implementação do Processador

## 3.2 Subsistema de Busca Desalinhada (`InstructionFetch`) e Descompressão Combinacional (`RvcDecompressor`)

O subsistema de busca e pré-decodificação constitui um dos componentes mais críticos e inovadores da microarquitetura proposta neste trabalho. Diferentemente de pipelines didáticos convencionais que assumem instruções estritamente alinhadas em fronteiras de 4 bytes (`IALIGN = 32` bits), o presente processador opera sob o parâmetro arquitetural **`IALIGN = 16` bits** definido pela extensão de instruções comprimidas **`RV32C` (`Zca`)** (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html; WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.pdf).

Para suportar a execução intercalada de instruções de 16 bits e de 32 bits mantendo o restante do pipeline (`ID`, `EX`, `MEM` e `WB`) unificado em torno de palavras de instrução canônicas de 32 bits, o subsistema foi particionado em dois módulos cooperantes escritos com o framework Chisel sobre Scala (https://www.chisel-lang.org/docs/explanations/modules):
1. **`RvcDecompressor`** (`src/main/scala/riscv/extensions/c/CompressedInstructionDecoder.scala`): Um circuito puramente combinacional (`RawModule`) que traduz qualquer meia-palavra comprimida de 16 bits em sua instrução `RV32I` equivalente de 32 bits e valida sua legalidade;
2. **`InstructionFetch`** (`src/main/scala/riscv/core/models/fetch/InstructionFetch.scala`): Uma unidade sequencial e combinacional dotada de um buffer interno de palavra de 32 bits (`word`, `wordAddress`, `wordValid`) que gerencia o endereçamento alinhado da memória de instruções, reutiliza meias-palavras superiores sem releitura desnecessária e recompõe instruções de 32 bits que atravessam o limite físico entre duas palavras consecutivas de memória (*cross-word instruction fetch*).

---

### 3.2.1 Implementação do Descompressor Combinacional (`RvcDecompressor`)

No arquivo `src/main/scala/riscv/extensions/c/CompressedInstructionDecoder.scala`, o descompressor é declarado estendendo a classe `RawModule` do framework Chisel:

```scala
class RvcDecompressor extends RawModule {
  val io = IO(new Bundle {
    val inst_c = Input(UInt(16.W))
    val inst_out = Output(UInt(32.W))
    val illegal = Output(Bool())
  })
```

A escolha de `RawModule` em lugar de `Module` garante que o compilador FIRRTL (IZRAELEVITZ et al., 2017 — https://ieeexplore.ieee.org/document/8203780) elabore o circuito sem portas implícitas de `clock` ou `reset`, resultando em uma rede lógica estritamente combinacional e sem estado interno. Para evitar qualquer possibilidade de inferência de *latches* durante a síntese em Verilog, os sinais de saída são inicializados com valores padrão seguros (*fail-safe*) através da primitiva `WireDefault`:

```scala
val NOP = "h00000013".U(32.W) // addi x0, x0, 0
val outWire = WireDefault(NOP)
val illegalWire = WireDefault(true.B)
```

Dessa forma, toda combinação de 16 bits que não seja explicitamente reconhecida por um ramo válido da árvore de decodificação permanece automaticamente marcada como ilegal (`illegalWire = true.B`) e emite a instrução inócua `NOP` (`0x00000013`) em `inst_out`.

#### Funções Construtoras de Formatos de 32 Bits e Expansão de Registradores

Para montar as instruções expandidas de 32 bits sem erros de posicionamento de campos, o módulo define seis métodos privados de construção em Scala (`mkR`, `mkI`, `mkS`, `mkB`, `mkU` e `mkJ`) baseados no operador de concatenação de bits `Cat` do Chisel, além da função `expandReg` para traduzir especificadores compactos de 3 bits (`r'`) nos registradores `x8` a `x15` da ABI (https://github.com/riscv-non-isa/riscv-elf-psabi-doc):

```scala
private def expandReg(r3: UInt): UInt = Cat("b01".U(2.W), r3) // 8 + r3 (x8..x15)

private def mkR(funct7: UInt, rs2: UInt, rs1: UInt, funct3: UInt, rd: UInt, opcode: UInt): UInt =
  Cat(funct7, rs2, rs1, funct3, rd, opcode)

private def mkI(imm12: UInt, rs1: UInt, funct3: UInt, rd: UInt, opcode: UInt): UInt =
  Cat(imm12(11, 0), rs1, funct3, rd, opcode)

private def mkS(imm12: UInt, rs2: UInt, rs1: UInt, funct3: UInt, opcode: UInt): UInt =
  Cat(imm12(11, 5), rs2, rs1, funct3, imm12(4, 0), opcode)

private def mkB(imm13: UInt, rs2: UInt, rs1: UInt, funct3: UInt, opcode: UInt): UInt =
  Cat(imm13(12), imm13(10, 5), rs2, rs1, funct3, imm13(4, 1), imm13(11), opcode)

private def mkU(imm20: UInt, rd: UInt, opcode: UInt): UInt =
  Cat(imm20(19, 0), rd, opcode)

private def mkJ(imm21: UInt, rd: UInt, opcode: UInt): UInt =
  Cat(imm21(20), imm21(10, 1), imm21(11), imm21(19, 12), rd, opcode)
```

A partir da extração dos campos comuns da meia-palavra de entrada — `op = io.inst_c(1, 0)`, `funct3 = io.inst_c(15, 13)`, `rd3 = io.inst_c(4, 2)`, `rs1_3 = io.inst_c(9, 7)`, `rs2_3 = io.inst_c(4, 2)`, `rd5 = io.inst_c(11, 7)` e `rs2_5 = io.inst_c(6, 2)` —, um bloco `switch(op)` particiona a decodificação nos quatro quadrantes da extensão `RV32C` (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html):

1. **Quadrante 0 (`op === "b00".U`):**
   - **`C.ADDI4SPN` (`funct3 === "b000".U`):** Reconstrói o imediato sem sinal de 10 bits escalado por 4 via `nzuimm = Cat(io.inst_c(10, 7), io.inst_c(12, 11), io.inst_c(5), io.inst_c(6), 0.U(2.W))`. Se `nzuimm === 0.U` (o que inclui a instrução nula `0x0000`), mantém `illegalWire := true.B` e `outWire := NOP`. Caso contrário, emite `mkI(Cat(0.U(2.W), nzuimm), SP, F3_ADD_SUB, expandReg(rd3), OPC_OP_IMM)` (`addi rd', x2, nzuimm`).
   - **`C.LW` (`funct3 === "b010".U`) e `C.SW` (`funct3 === "b110".U`):** Reconstroem o deslocamento de memória sem sinal de 7 bits escalado por 4 via `uimm = Cat(io.inst_c(5), io.inst_c(12, 10), io.inst_c(6), 0.U(2.W))` e emitem respectivamente `lw rd', uimm(rs1')` e `sw rs2', uimm(rs1')`.
   - **Demais `funct3` (`001`, `011`, `100`, `101`, `111`):** Correspondem a cargas/escritas de ponto flutuante (`C.FLD`, `C.FLW`, `C.FSD`, `C.FSW`) ou codificações reservadas, permanecendo no estado padrão `illegalWire = true.B`.
2. **Quadrante 1 (`op === "b01".U`):**
   - **`C.NOP` e `C.ADDI` (`funct3 === "b000".U`):** Extrai o imediato de 6 bits com sinal `imm6 = Cat(io.inst_c(12), io.inst_c(6, 2))` e o estende para 12 bits via `imm12 = Cat(Fill(6, imm6(5)), imm6)`. Se `rd5 === 0.U` (`C.NOP` ou `HINT`) ou `imm6 === 0.U` (`HINT` de `C.ADDI`), emite `NOP` silencioso (`illegalWire := false.B`). Caso contrário, emite `addi rd5, rd5, imm12`.
   - **`C.JAL` (`funct3 === "b001".U`) e `C.J` (`funct3 === "b101".U`):** Desembaralham o deslocamento de salto de 12 bits com sinal `imm12 = Cat(io.inst_c(12), io.inst_c(8), io.inst_c(10, 9), io.inst_c(6), io.inst_c(7), io.inst_c(2), io.inst_c(11), io.inst_c(5, 3), 0.U(1.W))`, estendem o sinal para 21 bits (`imm21 = Cat(Fill(9, imm12(11)), imm12)`) e invocam `mkJ(imm21, RA, OPC_JAL)` para `C.JAL` (gravando o retorno em `x1`/`ra`) ou `mkJ(imm21, X0, OPC_JAL)` para `C.J` (descartando o retorno em `x0`).
   - **`C.LI` (`funct3 === "b010".U`):** Se `rd5 === 0.U`, trata como `HINT` (`NOP` silencioso); senão, emite `addi rd5, x0, imm12`.
   - **`C.ADDI16SP` e `C.LUI` (`funct3 === "b011".U`):** Quando `rd5 === SP` (`x2`), seleciona `C.ADDI16SP`, montando o imediato de 10 bits múltiplo de 16 `imm10 = Cat(io.inst_c(12), io.inst_c(4, 3), io.inst_c(5), io.inst_c(2), io.inst_c(6), 0.U(4.W))`; se `imm10 === 0.U`, sinaliza `illegalWire := true.B`; caso contrário, emite `addi x2, x2, imm12`. Quando `rd5 =/= SP`, seleciona `C.LUI`: se `imm6 === 0.U`, marca como reservado/ilegal (`illegalWire := true.B`); se `rd5 === 0.U` com `imm6 =/= 0.U`, trata como `HINT` (`NOP` silencioso); nos demais casos, emite `mkU(Cat(Fill(14, imm6(5)), imm6), rd5, OPC_LUI)`.
   - **Grupo Aritmético e Lógico `CB`/`CA` (`funct3 === "b100".U`):** Inspeciona `subOp = io.inst_c(11, 10)`, `bit12 = io.inst_c(12)` e `shamt = io.inst_c(6, 2)`:
     - Para `C.SRLI` (`subOp === "b00".U`) e `C.SRAI` (`subOp === "b01".U`), rejeita `bit12 === 1.U` como ilegal no `RV32`, trata `shamt === 0.U` como `HINT` e emite o deslocamento imediato correspondente sobre `expandReg(rs1_3)`.
     - Para `C.ANDI` (`subOp === "b10".U`), estende o sinal de 6 para 12 bits e emite `andi rs1', rs1', imm12`.
     - Para o formato `CA` (`subOp === "b11".U`), rejeita `bit12 === 1.U` (reservado para `C.SUBW`/`C.ADDW` do `RV64`) e seleciona por `caOp = io.inst_c(6, 5)` entre `C.SUB` (`F7_ALT`, `F3_ADD_SUB`), `C.XOR` (`F7_ZERO`, `F3_XOR`), `C.OR` (`F7_ZERO`, `F3_OR`) e `C.AND` (`F7_ZERO`, `F3_AND`).
   - **`C.BEQZ` (`funct3 === "b110".U`) e `C.BNEZ` (`funct3 === "b111".U`):** Reconstroem o deslocamento de desvio condicional de 9 bits com sinal `imm9 = Cat(io.inst_c(12), io.inst_c(6, 5), io.inst_c(2), io.inst_c(11, 10), io.inst_c(4, 3), 0.U(1.W))`, estendem o sinal para 13 bits e emitem `beq rs1', x0, imm13` ou `bne rs1', x0, imm13`.
3. **Quadrante 2 (`op === "b10".U`):**
   - **`C.SLLI` (`funct3 === "b000".U`):** Rejeita `bit12 === 1.U` como ilegal, converte `rd5 === 0.U` ou `shamt === 0.U` em `HINT` (`NOP` silencioso) e emite `slli rd5, rd5, shamt`.
   - **`C.LWSP` (`funct3 === "b010".U`):** Reconstrói o offset de pilha de 8 bits `uimm = Cat(io.inst_c(3, 2), io.inst_c(12), io.inst_c(6, 4), 0.U(2.W))`. Se `rd5 === 0.U`, aciona `illegalWire := true.B` conforme exigido pela especificação; senão, emite `lw rd5, uimm(x2)`.
   - **Grupo `CR` (`funct3 === "b100".U`):**
     - Com `bit12 === 0.U` e `rs2_5 === 0.U` (`C.JR`): se `rd5 === 0.U`, marca como reservado/ilegal; senão, emite `jalr x0, 0(rd5)`.
     - Com `bit12 === 0.U` e `rs2_5 =/= 0.U` (`C.MV`): se `rd5 === 0.U`, trata como `HINT`; senão, emite `add rd5, x0, rs2_5`.
     - Com `bit12 === 1.U` e `rs2_5 === 0.U`: se `rd5 === 0.U` (`C.EBREAK`), emite `EBREAK` (`0x00100073`); senão (`C.JALR`), emite `jalr x1, 0(rd5)`.
     - Com `bit12 === 1.U` e `rs2_5 =/= 0.U` (`C.ADD`): se `rd5 === 0.U`, trata como `HINT`; senão, emite `add rd5, rd5, rs2_5`.
   - **`C.SWSP` (`funct3 === "b110".U`):** Reconstrói `uimm = Cat(io.inst_c(8, 7), io.inst_c(12, 9), 0.U(2.W))` e emite `sw rs2_5, uimm(x2)`.
4. **Quadrante 3 (`op === "b11".U`):**
   Representa instruções de 32 bits ou mais; caso consultado diretamente na saída do descompressor de 16 bits, permanece marcado com `illegalWire := true.B` e `outWire := NOP`.

---

### 3.2.2 Arquitetura da Unidade de Busca com Buffer de Palavra (`InstructionFetch`)

O módulo `InstructionFetch` (`src/main/scala/riscv/core/models/fetch/InstructionFetch.scala`) faz a ponte entre o Contador de Programa (`io.pc`), a memória de instruções de 32 bits (`io.memoryAddress`, `io.memoryReadEnable`, `io.memoryData`) e o restante do pipeline (`io.instr`, `io.length`, `io.illegal`, `io.valid`).

Para solucionar tanto a economia de acessos em instruções consecutivas de 16 bits quanto a montagem de instruções de 32 bits que começam na metade superior de uma palavra de memória (`io.pc(1) === true.B`), o módulo instancia três registradores de estado para o **buffer de palavra**:

```scala
val word = RegInit(0.U(32.W))
val wordAddress = RegInit(0.U(32.W))
val wordValid = RegInit(false.B)
```

A lógica combinacional e sequencial do `InstructionFetch`, ilustrada na Figura 3.1, opera em cinco etapas encadeadas a cada ciclo de relógio:

```mermaid
flowchart TD
    PC["Entrada: io.pc (32 bits)<br/>alignedPc = {io.pc[31:2], 2'b00}"] --> HIT{"Buffer Hit?<br/>wordValid &&<br/>(wordAddress == alignedPc)"}
    
    HIT -->|"Sim (hit = true)"| BCROSS{"bufferedCross?<br/>io.pc[1] == 1 &&<br/>word[17:16] == 2'b11 &&<br/>word[20:18] != 3'b111"}
    HIT -->|"Não (hit = false)"| MEM_CUR["Lê Memória em alignedPc<br/>memoryReadEnable = active<br/>memoryAddress = alignedPc<br/>firstWord = io.memoryData"]
    
    BCROSS -->|"Não (16b na metade sup.<br/>ou 32b alinhado)"| NO_READ["Reusa Buffer sem ler Memória!<br/>memoryReadEnable = false<br/>firstWord = word"]
    BCROSS -->|"Sim (32b cruzando palavra<br/>com 1ª metade no buffer)"| MEM_NEXT["Lê Próxima Palavra (alignedPc + 4)!<br/>memoryReadEnable = active<br/>memoryAddress = alignedPc + 4<br/>firstWord = word"]
    
    MEM_CUR --> HALF["Seleciona meia-palavra inicial:<br/>half = io.pc[1] ? firstWord[31:16] : firstWord[15:0]"]
    NO_READ --> HALF
    MEM_NEXT --> HALF
    
    HALF --> CLASS{"Classificação de Comprimento:<br/>compressed = (half[1:0] != 2'b11)<br/>cross = io.pc[1] && !compressed"}
    
    CLASS -->|"compressed == true (16 bits)"| RVC["RvcDecompressor(half)<br/>io.length = 2.U<br/>io.valid = active<br/>io.instr = decompressor.io.inst_out"]
    CLASS -->|"compressed == false && !cross<br/>(32 bits alinhado: pc[1]==0)"| ALIGN32["32 bits Alinhado<br/>io.length = 4.U<br/>io.valid = active<br/>io.instr = firstWord"]
    CLASS -->|"cross == true<br/>(32 bits desalinhado: pc[1]==1)"| CROSS32["32 bits Cruzando Palavra<br/>io.length = 4.U<br/>io.valid = active && hit<br/>io.instr = Cat(io.memoryData[15:0], half)"]
```

#### Análise Detalhada das Equações Lógicas do `InstructionFetch`

1. **Alinhamento de Endereço e Detecção de *Hit* no Buffer:**
   Como a memória de instruções é indexada em palavras de 4 bytes, os dois bits inferiores do `PC` são zerados para formar o endereço da palavra base:
   ```scala
   val alignedPc = Cat(io.pc(31, 2), 0.U(2.W))
   val hit = wordValid && wordAddress === alignedPc
   ```
   Se `hit` for verdadeiro, a palavra correspondente ao endereço alinhado de `io.pc` já foi lida em um ciclo anterior e encontra-se armazenada no registrador `word`.

2. **Detecção Antecipada de Cruzamento a partir do Buffer (`bufferedCross`) e Endereçamento da Memória:**
   Quando `hit` é verdadeiro e o Contador de Programa aponta para a metade superior da palavra guardada (`io.pc(1) === true.B`), o circuito inspeciona diretamente os bits `[17:16]` e `[20:18]` do registrador `word` (que correspondem aos bits `[1:0]` e `[4:2]` da instrução iniciada naquela metade superior):
   ```scala
   val bufferedCross = hit && io.pc(1) && word(17, 16) === 3.U &&
     word(20, 18) =/= 7.U
   val active = io.enable && !io.flush
   io.memoryReadEnable := active && (!hit || bufferedCross)
   io.memoryAddress := Mux(bufferedCross, alignedPc + 4.U, alignedPc)
   ```
   Essa equação resolve com elegância os três casos de acesso à memória quando o estágio está ativo (`active = true`):
   - **Reuso puro do buffer (`hit = true` e `bufferedCross = false`):** Ocorre quando `io.pc(1) == 1` contém uma instrução comprimida de 16 bits (ou quando o `PC` permaneceu na mesma palavra). Nesse caso, `io.memoryReadEnable` torna-se **`false.B`**, economizando um acesso à memória de instruções e reutilizando `word(31, 16)`.
   - **Busca da palavra base (`hit = false`):** Ocorre no início do programa, ao avançar para uma nova fronteira múltipla de 4 bytes (`pc[1:0] == 2'b00`) ou logo após um salto. O módulo ativa `io.memoryReadEnable = true.B` e solicita o endereço `alignedPc`.
   - **Busca da segunda metade em cruzamento de palavra (`hit = true` e `bufferedCross = true`):** Como a primeira metade da instrução de 32 bits (`inst[15:0]`) já está retida em `word(31, 16)`, o módulo ativa `io.memoryReadEnable = true.B` e solicita à memória diretamente a **palavra seguinte (`alignedPc + 4.U`)**, obtendo os 16 bits superiores da instrução (`inst[31:16]`) em `io.memoryData(15, 0)` no mesmo ciclo.

3. **Seleção da Meia-Palavra Inicial, Descompressão e Recomposição de 32 Bits:**
   A palavra base (`firstWord`) é selecionada entre o buffer `word` (se `hit = true`) e o barramento `io.memoryData` (se `hit = false`). A meia-palavra inferior da instrução (`half`) é extraída conforme o bit `io.pc(1)`:
   ```scala
   val firstWord = Mux(hit, word, io.memoryData)
   val half = Mux(io.pc(1), firstWord(31, 16), firstWord(15, 0))
   val compressed = half(1, 0) =/= 3.U
   val unsupportedLength = !compressed && half(4, 2) === 7.U
   val cross = io.pc(1) && !compressed && !unsupportedLength
   ```
   A meia-palavra `half` alimenta permanentemente a instância `decompressor.io.inst_c`. Para instruções de 32 bits, a palavra completa `fullInstr` é montada por:
   ```scala
   val fullInstr = Mux(cross, Cat(io.memoryData(15, 0), half), firstWord)
   ```
   Se `cross` for falso (instrução de 32 bits alinhada em `pc(1) == 0`), `fullInstr` recebe `firstWord` integralmente. Se `cross` for verdadeiro (instrução de 32 bits iniciada em `pc(1) == 1`), `fullInstr` concatena os 16 bits inferiores da palavra seguinte (`io.memoryData(15, 0)`, vindos do endereço `alignedPc + 4`) como metade mais significativa `[31:16]` e `half` (`word(31, 16)`, vindo do endereço `alignedPc`) como metade menos significativa `[15:0]`, respeitando estritamente a ordenação *little-endian* do RISC-V.

4. **Controle de Validade (`io.valid`), Ilegalidade (`io.illegal`) e Proteção de Saída:**
   ```scala
   io.valid := active && (!cross || hit)
   io.length := Mux(compressed, 2.U, 4.U)
   io.illegal := io.pc(0) || unsupportedLength ||
     (compressed && decompressor.io.illegal)
   io.instr := Mux(
     io.valid && !io.illegal,
     Mux(compressed, decompressor.io.inst_out, fullInstr),
     "h00000013".U
   )
   ```
   A expressão `io.valid := active && (!cross || hit)` sintetiza o controle exato de sincronismo:
   - Se a busca estiver pausada por `stall` (`io.enable = false`) ou sendo limpa por `flush` (`io.flush = true`), `active` é falso e `io.valid` torna-se `false.B`.
   - Se uma instrução de 32 bits cruzar fronteira de palavra (`cross = true`) e a sua primeira metade já estiver no buffer (`hit = true`), `io.valid` é **`true.B` imediatamente (zero ciclos de penalidade)**.
   - Se um salto direcionar o `PC` diretamente para um endereço desalinhado `...2` onde começa uma instrução de 32 bits (`cross = true`), no primeiro ciclo o buffer ainda não contém a palavra inicial (`hit = false`); logo, `io.valid` torna-se **`false.B`** durante esse ciclo enquanto a palavra base `alignedPc` é gravada no buffer `word`. No ciclo imediatamente seguinte, `hit` passa a ser verdadeiro, `bufferedCross` busca `alignedPc + 4` e `io.valid` torna-se `true.B` com a instrução de 32 bits perfeitamente montada.
   - Adicionalmente, `io.illegal` captura três categorias de erro de busca: endereço desalinhado em byte ímpar (`io.pc(0) === 1.U`, violando `IALIGN = 16`), codificação de instrução maior que 32 bits (`unsupportedLength`, quando `half(4, 0) === "b11111".U`) e erro reportado pelo descompressor em instruções de 16 bits (`compressed && decompressor.io.illegal`). Sempre que `!io.valid || io.illegal`, a saída `io.instr` é forçada para `NOP` (`0x00000013`), garantindo que nenhum lixo binário perturbe o estágio de decodificação.

5. **Atualização Síncrona do Buffer de Palavra sob `stall` e `flush`:**
   ```scala
   when(io.flush) {
     wordValid := false.B
   }.elsewhen(io.memoryReadEnable) {
     word := io.memoryData
     wordAddress := io.memoryAddress
     wordValid := true.B
   }
   ```
   A Tabela 3.3 resume o comportamento completo de transição de estados do `InstructionFetch` em todos os cenários operacionais do pipeline.

**Tabela 3.3 — Matriz de comportamento operacional do módulo `InstructionFetch` por alinhamento, tipo de instrução e estado do buffer.**

| Cenário de Busca | `pc[1:0]` | Tipo na Posição `half` | Estado do Buffer (`hit`) | `memoryReadEnable` e `memoryAddress` | `io.valid` | `io.length` | Atualização do Buffer (`word`, `wordAddress`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1. 16 bits na metade inferior (Buffer Frio)** | `2'b00` | 16 bits (`RVC`) | `false` | `true` $\rightarrow$ `alignedPc` | `true` | `2.U` | Guarda `memoryData` em `alignedPc` (`wordValid = true`) |
| **2. 16 bits na metade superior (Reuso)** | `2'b10` | 16 bits (`RVC`) | `true` | **`false`** (sem leitura!) | `true` | `2.U` | Mantém `word` atual inalterado |
| **3. 16 bits na metade superior (Após Salto)** | `2'b10` | 16 bits (`RVC`) | `false` | `true` $\rightarrow$ `alignedPc` | `true` | `2.U` | Guarda `memoryData` em `alignedPc` (`wordValid = true`) |
| **4. 32 bits alinhado na palavra** | `2'b00` | 32 bits (`RV32I`) | `false` / `true` | `true` $\rightarrow$ `alignedPc` (se `!hit`) | `true` | `4.U` | Guarda `memoryData` em `alignedPc` |
| **5. 32 bits cruzando palavra (Fluxo Sequencial)** | `2'b10` | 32 bits (*Cross-Word*) | **`true`** (1ª metade já no buffer) | `true` $\rightarrow$ **`alignedPc + 4`** | **`true`** (0 stall!) | `4.U` | Substitui buffer pela nova palavra `alignedPc + 4` |
| **6. 32 bits cruzando palavra (Alvo de Salto — Ciclo 1)** | `2'b10` | 32 bits (*Cross-Word*) | **`false`** (buffer vazio) | `true` $\rightarrow$ `alignedPc` (busca 1ª metade) | **`false`** (espera 1 ciclo) | `4.U` | Guarda 1ª metade (`alignedPc`) no buffer (`wordValid = true`) |
| **7. 32 bits cruzando palavra (Alvo de Salto — Ciclo 2)** | `2'b10` | 32 bits (*Cross-Word*) | **`true`** (agora com *hit*) | `true` $\rightarrow$ **`alignedPc + 4`** (busca 2ª metade) | **`true`** (entrega 32b!) | `4.U` | Guarda 2ª metade (`alignedPc + 4`) no buffer |
| **8. Pipeline em Parada (*Load-Use Stall*)** | Qualquer | Qualquer | Qualquer | **`false`** (`active = false`) | **`false`** | `2.U`/`4.U` | Congelado (preserva `word`, `wordAddress` e `wordValid`) |
| **9. Redirecionamento de Desvio (*Flush*)** | Qualquer | Qualquer | Qualquer | **`false`** (`active = false`) | **`false`** | `2.U`/`4.U` | **Invalida buffer (`wordValid := false.B`)** |
