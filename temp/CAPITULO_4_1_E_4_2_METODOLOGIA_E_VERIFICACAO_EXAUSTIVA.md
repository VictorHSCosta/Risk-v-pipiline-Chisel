# Capítulo 4 — Metodologia e Arquitetura de Verificação

## 4.1 Estratégia de Verificação Funcional em Pirâmide de Cinco Camadas

Em projetos de microprocessadores em pipeline, a verificação funcional não pode basear-se apenas na execução de um programa isolado ou na observação visual de formas de onda (*waveforms*). Como um processador de cinco estágios com suporte a instruções de comprimento variável (`RV32I + RV32C`) combina decodificação combinacional densa, estados sequenciais de buffer de busca (`word`, `wordAddress`, `wordValid`), três níveis de encaminhamento de operandos (`EX/MEM → EX`, `MEM/WB → EX` e `WB → ID`), paradas de intertravamento (*load-use stalls*) e descartes especulativos (*pipeline flushes*), um defeito localizado em um subbloco pode permanecer mascarado em programas simples ou, inversamente, manifestar-se muitos ciclos após a sua origem, dificultando o diagnóstico da causa-raiz (FOSTER, 2022 — https://blogs.sw.siemens.com/verificationhorizons/2022/10/10/part-1-the-2022-wilson-research-group-functional-verification-study/).

Para superar esse desafio e construir uma cadeia de evidências auditável e reproduzível — em conformidade com as diretrizes de engenharia do curso de Engenharia da Computação da Universidade de Brasília (UNIVERSIDADE DE BRASÍLIA, 2025 — https://ene.unb.br/wp-content/uploads/2025/08/ppc_eng_comp.pdf) —, a metodologia de verificação deste trabalho foi estruturada em uma **pirâmide de cinco camadas ortogonais**, implementada em linguagem Scala (`2.13.14`) sobre o arcabouço **`ChiselTest 0.6.1`** (https://github.com/ucb-bar/chiseltest; https://www.chisel-lang.org/docs/explanations/testing) e o motor de testes **`ScalaTest`** (`AnyFlatSpec with ChiselScalatestTester` — https://www.scalatest.org/), conforme ilustrado na Figura 4.1.

```mermaid
flowchart BT
    L1["Camada 1: Verificação Unitária Dirigida de Submódulos<br/>(ULATest, ImmGenTest, ControllerSpec, RegisterFileTest, MemoriasTest, InstructionFetchSpec)"]
    L2["Camada 2: Verificação Exaustiva por Força Bruta do Descompressor RVC<br/>(RvcDecompressorSpec: 11 suítes dirigidas + 100% das 65.536 entradas de 16 bits vs. RvcGoldenModel)"]
    L3["Camada 3: Verificação Dirigida de Integração por Família de Instruções e Hazards<br/>(Rv32iArithmeticSpec, Rv32iControlSpec, Rv32iMemorySpec, CompressedPipelineSpec, TrapHandlingSpec)"]
    L4["Camada 4: Verificação Caixa-Preta do Pipeline5 com Programa Misto 16/32b e Cobertura Funcional<br/>(pipeline5.CompressedProgramSpec + Coleta automatizada em target/pipeline5-functional-coverage.tsv)"]
    L5["Camada 5: Co-simulação Diferencial e Certificação Arquitetural com Oráculos Externos<br/>(ExternalProgramSpec + scripts/pipeline5-spike.py [Spike ISS] & Act4Spec + scripts/pipeline5-act.sh [Sail/ACT4])"]

    L1 --> L2 --> L3 --> L4 --> L5
```

A Tabela 4.1 sistematiza o escopo, o método de estímulo, o oráculo de verificação e a classe de defeitos interceptada por cada uma das cinco camadas da metodologia.

**Tabela 4.1 — Matriz metodológica das cinco camadas de verificação funcional implementadas no repositório.**

| Camada da Pirâmide | Escopo sob Teste (DUT) | Método de Geração de Estímulos | Oráculo de Comparação | Classe de Defeitos Interceptada |
| :--- | :--- | :--- | :--- | :--- |
| **1. Unitária de Submódulos** (`src/test/scala/riscv/unit/`) | `ULA`, `ImmGen`, `Controller`, `RegisterFile`, `InstructionMemory`, `DataMemory`, `InstructionFetch`, `CLINT` | Vetores dirigidos de operação, casos de borda aritméticos e sequências de *stall*/*flush* no buffer de busca | Funções de referência em Scala e valores esperados explícitos (`expect`) | Erros em operadores da ULA, extensão de sinal de imediatos, escrita em `x0`, *endianness* de memória e máquina de estados do buffer de busca |
| **2. Exaustiva de Domínio Completo** (`unit/compressed/`) | `RvcDecompressor` (envolvido por `RvcDecompressorTestWrapper`) | Varredura determinística exaustiva de todo o espaço de 16 bits (`0x0000` a `0xFFFF`, $2^{16} = 65.536$ entradas) | Modelo algorítmico independente `RvcGoldenModel.decode(raw)` em Scala puro | Qualquer divergência de bits na expansão 16 $\rightarrow$ 32 bits, falha no mapeamento de `HINTs` ou escape de codificação reservada/ilegal |
| **3. Integração Dirigida por Instrução** (`integration/pipeline3/`) | Processador completo executando microprogramas de 3 a 8 instruções | Gerador programático de código de máquina `Rv32iCode` (37 mnemônicos `RV32I` + sequências `RVC`) | Observação em caixa-preta das escritas públicas em registradores (`Rv32iBench.check`) e ausência de escritas em caminhos descartados | Erros de integração entre decodificação, execução, desvios tomados/não tomados, extensão `LB/LH/LBU/LHU` e *hazard* *load-use* |
| **4. Integração Caixa-Preta Mista e Cobertura** (`integration/pipeline5/`) | `Pipeline5` completo (5 estágios `IF, ID, EX, MEM, WB`) | Imagem mista `integer-program.hex` (25 instruções `RVC` + `RV32I`) e vetores de ordem de *commit* / rejeição de `MUL` e `SYSTEM` | Mapa de valores finais de 14 registradores, canário `x30` intocado, marcador `x31 = 1` e asserções de pontos de cobertura funcional (`.tsv`) | Falhas de *forwarding* em 3 níveis (`EX/MEM > MEM/WB`, `WB -> ID`), erro de recomposição de 32 bits cruzando palavra (*cross-word commit*) e *commits* fora de ordem |
| **5. Oráculos Independentes Externos** (`pipeline5/` + `scripts/`) | `Pipeline5` (modo memória interna `.hex` e modo `externalMemory = true` com RAM ELF de 8 MB) | Binários compilados ou montados externamente (`.elf` e `.hex`) | Log de aposentadoria (`--log-commits`) do simulador oficial **`Spike`** e assinaturas **`Sail RISC-V`** via símbolo `tohost` do **`ACT4`** | Falhas de modo comum (*common-mode failures*) onde o autor do RTL e do teste unitário poderiam compartilhar uma interpretação equivocada da ISA |

---

### 4.1.1 Protocolo dos Testes Unitários dos Submódulos Base (Camada 1)

Antes da integração nos pipelines de três e cinco estágios, cada bloco funcional de `src/main/scala/riscv/` é submetido à sua própria especificação unitária em `src/test/scala/riscv/unit/`:

1. **Verificação da Unidade Lógica e Aritmética (`ULATest.scala`):**
   Submete o módulo `ULA` a 28 vetores de teste cobrindo todas as 14 operações de `ALUOp` (`ADD`, `SUB`, `AND`, `OR`, `XOR`, `SLL`, `SRL`, `SRA`, `SLT`, `SLTU` e as quatro variantes de multiplicação `MUL`, `MULH`, `MULHU`, `MULHSU`). O teste enfatiza **casos de borda de 32 bits**, incluindo:
   - Transbordo aritmético modular em `ADD` (`0xFFFFFFFF + 1 == 0x00000000`) e `SUB` (`0 - 1 == 0xFFFFFFFF`);
   - Padrões alternados complementares em operações lógicas (`0xAAAAAAAA & 0x55555555 == 0` e `0xAAAAAAAA ^ 0x55555555 == 0xFFFFFFFF`);
   - Mascaramento estrito dos 5 bits inferiores da quantidade de deslocamento (`shamt = b(4, 0)`), verificando que um deslocamento lógico à esquerda por `40` ($40 \equiv 8 \pmod{32}$) desloca exatamente 8 bits (`1 << 40 == 256`) e um deslocamento à direita por `32` ($32 \equiv 0 \pmod{32}$) preserva o operando original (`0x80000000 >> 32 == 0x80000000`);
   - Preservação do bit de sinal em `SRA` para operandos negativos (`-16 >> 2 == -4` / `0xFFFFFFFC`) versus operandos positivos (`0x7FFFFFF0 >> 3 == 0x0FFFFFFE`);
   - Distinção entre comparação com sinal (`SLT`: `-5 < 2 == 1` e `5 < -2 == 0`) e comparação sem sinal (`SLTU`: `0xFFFFFFFF < 1 == 0`, pois `-1` em complemento de dois representa $2^{32}-1$ sem sinal).

2. **Verificação do Gerador de Imediatos (`ImmGenTest.scala`) e do Controlador (`ControllerSpec.scala`):**
   - `ImmGenTest` constrói programaticamente instruções nos formatos `I` (`imm = -1` / `0xFFF`), `S` (`imm = -16` / `0xFF0`), `B` (`imm = +16`), `U` (`imm = 0xABCDE << 12`), `J` (`imm = -4` / `0x1FFFFC`) e `R` (`0x00000033`), validando a recomposição exata das fatias embaralhadas e a extensão de sinal para 32 bits, além de confirmar que instruções Tipo-R produzem imediato nulo (`0`).
   - `ControllerSpec` valida a decodificação de instruções Tipo-R (`ADD` vs. `SUB` diferenciados por `funct7`), leituras de memória com e sem sinal (`LW` com `memSize = WORD, memUnsigned = false` vs. `LBU` com `memSize = BYTE, memUnsigned = true`), desvios condicionais (`BLTU` com `branchType = BLTU, aluOp = SLTU`) e a rejeição defensiva de combinações inválidas (como `Opcode.OP` com `funct3 = 001` [`SLL`] e `funct7 = 0100000`, confirmando `illegal = true` e `regWrite = false`).

3. **Verificação do Banco de Registradores (`RegisterFileTest.scala`) e das Memórias (`MemoriasTest.scala`):**
   - `RegisterFileTest` comprova três invariantes: (i) escrita síncrona em um registrador válido (`x5 = 42`) seguida de leitura simultânea nas duas portas (`readData1` e `readData2`); (ii) **imutabilidade absoluta de `x0`** mesmo após tentativa explícita de escrita com `regWrite = true, rd = 0, writeData = 99`; e (iii) bloqueio de escrita em qualquer registrador (`x10`) quando `regWrite = false`.
   - `MemoriasTest` verifica o acesso a palavras de 32 bits (`0xDEADBEEF`) na `DataMemory`, a extensão de sinal versus extensão por zeros para bytes com bit 7 ativo (`0x80` lido como `0xFFFFFF80` em `LB` e `0x00000080` em `LBU`) e meias-palavras com bit 15 ativo (`0x8001` lido como `0xFFFF8001` em `LH` e `0x00008001` em `LHU`), além do endereçamento em bytes da `InstructionMemory`.

4. **Verificação Unitária do Buffer de Busca e Cruzamento de Palavra (`InstructionFetchSpec.scala`):**
   Valida isoladamente a máquina de estados do módulo `InstructionFetch` por meio de um empacotador binário (`pack`) que serializa instruções de 16 e 32 bits em um fluxo contínuo de bytes agrupados em palavras de 32 bits:
   - *Caso 1 (Intermix 16, 32, 32, 16 bits e reuso de buffer):* Empacota uma instrução comprimida de 16 bits (`c.li x1, 5` em `PC = 0`) seguida imediatamente por duas instruções de 32 bits (`addi` em `PC = 2` e `add` em `PC = 6`) e três instruções comprimidas (`c.addi` em `PC = 10`, `c.nop` em `PC = 12` e `c.nop` em `PC = 14`). O teste verifica ciclo a ciclo que as duas instruções de 32 bits em `PC = 2` e `PC = 6` são reconstruídas perfeitamente atravessando os limites das palavras 0, 1 e 2 sem perda de ciclos, e que em `PC = 10` e `PC = 14` o sinal `memoryReadEnable` permanece **`false.B`**, comprovando que o módulo reutiliza a metade superior guardada no buffer `word` sem acessar a memória.
   - *Caso 2 (Salto para endereço desalinhado `PC = 2` com *stall* e *flush*):* Simula um salto direto para `PC = 2` onde inicia uma instrução de 32 bits com o buffer vazio (`hit = false`). Confirma que no Ciclo 1 `valid` é `false.B` enquanto a palavra 0 é lida; no Ciclo 2 aplica `enable = false.B` (*stall*) e verifica que a busca congela; no Ciclo 3 libera `enable = true.B` e verifica que o módulo busca o endereço `4`, concatena as metades e entrega `valid = true.B`; e, por fim, aplica `flush = true.B` e confirma a invalidação imediata do buffer.
   - *Caso 3 (Preservação de ilegalidade):* Confirma que a meia-palavra nula `0x0000` (ilegal no RVC) e o prefixo `0x001F` (comprimento $> 32$ bits) resultam em `illegal = true.B` e saída `NOP`.

---

## 4.2 Verificação Exaustiva por Força Bruta do Descompressor RVC (`RvcDecompressorSpec`)

Em um processador que suporta a extensão comprimida `RV32C` (`Zca`), qualquer erro de mapeamento de bits no descompressor de 16 para 32 bits é catastrófico: ele transforma silenciosamente uma instrução válida do programa em outra operação diferente ou permite que dados aleatórios executados por erro sejam interpretados como instruções válidas em vez de dispararem a flag `illegal` (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html).

Para eliminar 100% dos riscos de decodificação nessa fronteira, o arquivo `src/test/scala/riscv/unit/compressed/RvcDecompressorSpec.scala` implementa a **Camada 2** da pirâmide de verificação, combinando adaptação estrutural para o `ChiselTest`, 11 suítes de testes dirigidos por formato e um teste exaustivo por força bruta sobre todo o domínio de 16 bits.

---

### 4.2.1 O Invólucro de Teste (`RvcDecompressorTestWrapper`) para `RawModule`

Conforme descrito na Seção 3.2.1, o módulo de produção `RvcDecompressor` foi projetado como um `RawModule` puramente combinacional (sem portas de `clock` ou `reset`). Contudo, a API `ChiselScalatestTester` do framework `ChiselTest 0.6.1` exige que o módulo de topo passado à função `test(...)` seja uma subclasse de `chisel3.Module` (que possui sinais implícitos de controle de simulação).

Para preservar o `RvcDecompressor` estritamente combinacional no código de produção sem qualquer concessão ao ambiente de teste, definiu-se em `RvcDecompressorSpec.scala` um módulo invólucro mínimo (`RvcDecompressorTestWrapper`):

```scala
class RvcDecompressorTestWrapper extends Module {
  val io = IO(new Bundle {
    val inst_c = Input(UInt(16.W))
    val inst_out = Output(UInt(32.W))
    val illegal = Output(Bool())
  })

  val decompressor = Module(new RvcDecompressor)
  decompressor.io.inst_c := io.inst_c
  io.inst_out := decompressor.io.inst_out
  io.illegal := decompressor.io.illegal
}
```

Esse padrão de projeto (*Test Harness Wrapper*) permite que o simulador Treadle/Verilator estimule as portas combinacionais de `RvcDecompressor` mantendo o RTL sintetizável do descompressor completamente livre de sinais de relógio.

---

### 4.2.2 Arquitetura do Modelo de Referência Independente (`RvcGoldenModel`)

Para evitar que o teste apenas repetisse as mesmas expressões Chisel do hardware, foi construído o objeto `RvcGoldenModel` em Scala puro (`RvcDecompressorSpec.scala`, linhas 25–375). Enquanto o hardware em `CompressedInstructionDecoder.scala` utiliza concatenações de fios Chisel (`Cat`, `Fill`, `Mux`, `when/elsewhen`), o `RvcGoldenModel` opera exclusivamente sobre tipos inteiros nativos da JVM (`Int`, `Long`, `Boolean`) utilizando deslocamentos aritméticos, máscaras de bits (`bit(c, idx)`, `bits(c, hi, lo)`), extensão de sinal algébrica (`sext(v, bits)`) e casamento de padrões funcional do Scala (`op match { case 0 => ... }`):

```scala
def sext(v: Int, bits: Int): Int = {
  val mask = (1 << bits) - 1
  val x = v & mask
  if ((x & (1 << (bits - 1))) != 0) x - (1 << bits) else x
}

def decode(c: Int): (Long, Boolean) = { ... }
```

Para cada inteiro $c \in [0, 65535]$, a função `RvcGoldenModel.decode(c)` retorna o par ordenado $(\text{expectedOut}: \text{Long}, \; \text{expectedIllegal}: \text{Boolean})$, codificando de maneira independente todas as regras da especificação `RV32C` v2.0 (https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html) para os quadrantes `Q0`, `Q1`, `Q2` e `Q3`.

---

### 4.2.3 Varredura Exaustiva das 65.536 Combinações e Particionamento do Espaço de 16 Bits

Após executar 11 testes dirigidos que documentam explicitamente os casos clássicos de cada quadrante (`C.ADDI4SPN` com `nzuimm = 0`, `C.LW`/`C.SW`, rejeição de instruções de ponto flutuante `C.FLD`/`C.FLW`/`C.FSD`/`C.FSW`, `C.NOP`/`C.ADDI`, `C.JAL`/`C.J`, grupo `CA` com rejeição de `bit12 = 1`, `C.BEQZ`/`C.BNEZ`, `C.EBREAK`, rejeição de `C.JR` com `rs1 = 0` e `C.LWSP` com `rd = 0`, `C.LUI` como `HINT`, grupo `CR` e rejeição integral do Quadrante 3), a suíte executa o teste de força bruta:

```scala
it should "passar no teste exaustivo de forca bruta (65536 iteracoes contra o Golden Model)" in {
  test(new RvcDecompressorTestWrapper) { dut =>
    var mismatches = 0
    for (raw <- 0 until 65536) {
      val (expectedOut, expectedIllegal) = RvcGoldenModel.decode(raw)
      dut.io.inst_c.poke(raw.U(16.W))

      val gotOut = dut.io.inst_out.peek().litValue.toLong
      val gotIllegal = dut.io.illegal.peek().litToBoolean

      if (gotOut != expectedOut || gotIllegal != expectedIllegal) {
        mismatches += 1
      }
    }
    assert(mismatches == 0)
  }
}
```

A Tabela 4.2 apresenta o particionamento matemático exato de todas as $2^{16} = 65.536$ combinações de 16 bits verificadas por esse teste exaustivo.

**Tabela 4.2 — Particionamento completo do espaço de codificação de 16 bits ($2^{16} = 65.536$ entradas) verificado exaustivamente em `RvcDecompressorSpec`.**

| Quadrante (`inst_c[1:0]`) | Subconjunto de Codificações (`funct3` / Formato) | Qtd. de Combinações no Espaço | Comportamento Exigido e Verificado (`inst_out`, `illegal`) |
| :--- | :--- | :---: | :--- |
| **Q0 (`2'b00`)** (16.384 entradas) | `funct3 = 000` (`C.ADDI4SPN`) com `nzuimm != 0` | 2.040 | Expande para `addi rd', x2, nzuimm`, `illegal = false` |
| | `funct3 = 000` (`C.ADDI4SPN`) com `nzuimm == 0` (inclui `0x0000`) | 8 | Reservado $\rightarrow$ `NOP` (`0x00000013`), **`illegal = true`** |
| | `funct3 = 010` (`C.LW`) e `funct3 = 110` (`C.SW`) | 4.096 | Expande para `lw/sw reg', uimm(rs1')`, `illegal = false` |
| | `funct3 \in \{001, 011, 100, 101, 111\}` (FP `C.FLW/D`, `C.FSW/D` e reservado) | 10.240 | Fora do escopo inteiro `Zca` $\rightarrow$ `NOP`, **`illegal = true`** |
| **Q1 (`2'b01`)** (16.384 entradas) | `funct3 = 000` (`C.NOP`, `C.ADDI` e `HINTs`) | 2.048 | `C.ADDI` válido ou `NOP` silencioso (`HINT`), `illegal = false` |
| | `funct3 = 001` (`C.JAL`) e `funct3 = 101` (`C.J`) | 4.096 | Expande para `jal x1/x0, offset`, `illegal = false` |
| | `funct3 = 010` (`C.LI` e `HINT` com `rd = x0`) | 2.048 | Expande para `addi rd, x0, imm` ou `NOP` (`HINT`), `illegal = false` |
| | `funct3 = 011` (`C.ADDI16SP` válido, `C.LUI` válido e `C.LUI HINT`) | 1.983 | Expande para `addi x2, x2, imm10`, `lui rd, imm20` ou `NOP`, `illegal = false` |
| | `funct3 = 011` (`C.ADDI16SP` com `imm = 0` e `C.LUI` com `imm = 0`) | 65 | Reservados (1 de `ADDI16SP` + 64 de `LUI`) $\rightarrow$ `NOP`, **`illegal = true`** |
| | `funct3 = 100` (`C.SRLI`, `C.SRAI`, `C.ANDI`, `C.SUB/XOR/OR/AND` e `HINTs`) | 1.280 | Expande para shifts, `andi`, operações `CA` ou `NOP` (`HINT`), `illegal = false` |
| | `funct3 = 100` com `bit12 = 1` em `SRLI`, `SRAI` ou `CA` (RV64) | 768 | Reservados no `RV32` ($256 \times 3$) $\rightarrow$ `NOP`, **`illegal = true`** |
| | `funct3 = 110` (`C.BEQZ`) e `funct3 = 111` (`C.BNEZ`) | 4.096 | Expande para `beq/bne rs1', x0, offset`, `illegal = false` |
| **Q2 (`2'b10`)** (16.384 entradas) | `funct3 = 000` (`C.SLLI` válido e `HINTs` com `bit12 = 0`) | 1.024 | Expande para `slli rd, rd, shamt` ou `NOP` (`HINT`), `illegal = false` |
| | `funct3 = 000` (`C.SLLI` com `bit12 = 1`) | 1.024 | Reservado no `RV32` $\rightarrow$ `NOP`, **`illegal = true`** |
| | `funct3 = 010` (`C.LWSP` com `rd != x0`) | 1.984 | Expande para `lw rd, uimm(x2)`, `illegal = false` |
| | `funct3 = 010` (`C.LWSP` com `rd == x0`) | 64 | Reservado pela especificação $\rightarrow$ `NOP`, **`illegal = true`** |
| | `funct3 = 100` (`C.JR` válido, `C.MV`, `C.EBREAK`, `C.JALR`, `C.ADD` e `HINTs`) | 2.047 | Expande para `jalr`, `add`, `ebreak` ou `NOP` (`HINT`), `illegal = false` |
| | `funct3 = 100` (`C.JR` com `rs1 == x0`, `bit12 = 0`, `rs2 = 0`) | 1 | Reservado pela especificação $\rightarrow$ `NOP`, **`illegal = true`** |
| | `funct3 = 110` (`C.SWSP`) | 2.048 | Expande para `sw rs2, uimm(x2)`, `illegal = false` |
| | `funct3 \in \{001, 011, 101, 111\}` (FP `C.FLWSP/DSP`, `C.FSWSP/DSP`) | 8.192 | Fora do escopo inteiro `Zca` $\rightarrow$ `NOP`, **`illegal = true`** |
| **Q3 (`2'b11`)** (16.384 entradas) | Todos os valores com `op = 2'b11` (prefixos de 32 bits ou mais) | 16.384 | Inválidos para o descompressor de 16 bits $\rightarrow$ `NOP`, **`illegal = true`** |
| **Total do Domínio** | **100% do Espaço de Entrada de 16 Bits (`0x0000` a `0xFFFF`)** | **65.536** | **0 divergências (`mismatches == 0`) em ~31,4 segundos de simulação** |
