# Capítulo 3 — Arquitetura e Implementação do Processador

## 3.4 Microarquitetura Detalhada dos Cinco Estágios do `Pipeline5`, Pacotes de Fronteira e Controle de Hazards

A implementação do núcleo principal **`Pipeline5`** (`src/main/scala/riscv/core/pipeline/pipeline5/`) materializa a separação temporal e estrutural de um pipeline RISC-V clássico em ordem (*in-order*) de cinco estágios: **Busca (`FetchStage`)**, **Decodificação (`DecodeStage`)**, **Execução (`ExecuteStage`)**, **Memória (`MemoryStage`)** e **Escrita (`WritebackStage`)**, coordenados pelo módulo integrador de topo **`Pipeline5.scala`** (PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6; CHIPS ALLIANCE, 2026 — https://www.chisel-lang.org/docs/cookbooks/hierarchy).

Diferentemente de implementações em que os registradores inter-estágios ficam dispersos como dezenas de variáveis escalares no arquivo de topo, o `Pipeline5` adota o padrão arquitetural de **posse localizada de fronteira (*stage-owned boundary registers*)** com pacotes fortemente tipados via subclasses de `Bundle` (https://www.chisel-lang.org/docs/explanations/interfaces-and-connections):
- Cada um dos quatro primeiros estágios (`IF`, `ID`, `EX` e `MEM`) calcula combinacionalmente um fio estruturado `next` do tipo do seu pacote de saída e o registra na borda de subida do relógio (`RegInit` ou `RegNext`), entregando a saída registrada diretamente à entrada `io.in` do estágio seguinte;
- O quinto estágio (`WB`) consome o pacote registrado `MEM/WB` no mesmo ciclo de relógio — sem introduzir um sexto ciclo de latência — e fecha o laço de realimentação distribuindo os comandos de escrita no banco de registradores, os barramentos de encaminhamento (*forwarding*) e os sinais públicos de aposentadoria (*commit trace*).

A Figura 3.2 ilustra o diagrama esquemático completo de interconexão de dados, pacotes de fronteira, caminhos de *forwarding* e linhas de controle de *hazard* (`stall`, `redirect` e `flush`) implementados no `Pipeline5`.

```mermaid
flowchart TB
    subgraph TOP["Módulo de Topo: Pipeline5.scala"]
        direction LR
        subgraph S1["1. FetchStage.scala (IF)"]
            PC["RegInit(resetPc)<br/>pc (32b)"] --> IF_UNIT["InstructionFetch +<br/>RvcDecompressor"]
            IMEM["InstructionMemory /<br/>io.external"] <--> IF_UNIT
            IF_UNIT --> REG_IFID["RegInit(FetchPacket)<br/>[Fronteira IF/ID]"]
        end

        subgraph S2["2. DecodeStage.scala (ID)"]
            REG_IFID --> DEC_LOGIC["Controller + ImmGen +<br/>Filtro Escopo (idIllegal)"]
            REG_IFID --> RF["RegisterFile (32x32)"]
            RF --> BYP["fromWriteback<br/>(Bypass WB -> ID)"]
            REG_IFID --> HDU["Load-Use Hazard Unit<br/>(usesRs1 / usesRs2)"]
            DEC_LOGIC --> REG_IDEX["RegInit(DecodePacket)<br/>[Fronteira ID/EX]"]
            BYP --> REG_IDEX
        end

        subgraph S3["3. ExecuteStage.scala (EX)"]
            REG_IDEX --> FWD_MUX["Forwarding Network<br/>(Prioridade EX/MEM > MEM/WB)"]
            FWD_MUX --> ULA_BR["ULA + Comparador Branch +<br/>Alvo Jump/JALR + PC+length"]
            ULA_BR --> REG_EXMEM["RegNext(ExecutePacket)<br/>[Fronteira EX/MEM]"]
        end

        subgraph S4["4. MemoryStage.scala (MEM)"]
            REG_EXMEM --> DMEM["DataMemory (Byte/Half/Word) /<br/>io.external"]
            DMEM --> MUX_MEM["Mux(exMem.load,<br/>readData, exMem.result)"]
            REG_EXMEM --> MUX_MEM
            MUX_MEM --> REG_MEMWB["RegNext(WritebackPacket)<br/>[Fronteira MEM/WB]"]
        end

        subgraph S5["5. WritebackStage.scala (WB)"]
            REG_MEMWB --> WB_OUT["Writeback & Commit Outputs<br/>(commitValid/Pc/Instr, writeback*)"]
        end

        %% Caminhos de Forwarding e Controle
        REG_EXMEM -.->|"io.mem (EX/MEM -> EX)"| FWD_MUX
        WB_OUT -.->|"io.wb (MEM/WB -> EX)"| FWD_MUX
        WB_OUT -.->|"io.wb (Write & Bypass WB -> ID)"| RF
        WB_OUT -.->|"io.wb"| BYP
        ULA_BR -.->|"loadInExecute, executeRd"| HDU
        HDU -.->|"stall (congela PC e IF/ID,<br/>bolha em ID/EX)"| S1
        HDU -.->|"stall"| REG_IDEX
        ULA_BR -.->|"redirect (Valid[UInt32])<br/>(atualiza PC, limpa IF/ID e ID/EX)"| S1
        ULA_BR -.->|"flush = redirect.valid"| S2
    end
```

---

### 3.4.1 Especificação Estrutural dos Quatro Pacotes de Fronteira (`Bundles`)

Para eliminar o transporte de sinais ociosos ao longo do pipeline, cada pacote de fronteira carrega estritamente as informações necessárias aos estágios subsequentes, conforme sintetizado na Tabela 3.5.

**Tabela 3.5 — Detalhamento campo a campo dos quatro pacotes de fronteira registrados do `Pipeline5`.**

| Fronteira Registrada | Bundle Chisel (`private[pipeline5]`) | Campo | Tipo e Largura | Descrição e Papel no Estágio Seguinte |
| :--- | :--- | :--- | :---: | :--- |
| **1. `IF / ID`** (`FetchStage.scala`) | `FetchPacket` | `valid` | `Bool()` | Indica se a instrução buscada é válida (`false` durante *reset*, bolha de *cross-word miss* ou *flush*). |
| | | `illegal` | `Bool()` | Sinaliza erro de busca (`pc[0] == 1`, instrução $> 32\text{b}$ ou erro no `RvcDecompressor`). |
| | | `pc` | `UInt(32.W)` | Endereço original da instrução em bytes (usado em `AUIPC`, `BRANCH`, `JAL`/`JALR` e `commitPc`). |
| | | `instr` | `UInt(32.W)` | Instrução normalizada de 32 bits (nativa ou descomprimida a partir de 16 bits). |
| | | `length` | `UInt(3.W)` | Tamanho original da instrução na memória (`2.U` para RVC ou `4.U` para RV32I). |
| **2. `ID / EX`** (`DecodeStage.scala`) | `DecodePacket` | `valid` | `Bool()` | Qualifica a instrução em `EX` (`false` se houve *stall* de *load-use* ou *flush* de desvio). |
| | | `instr` / `pc` | `UInt(32.W)` | Propagados até `WB` para rastreamento de aposentadoria (`commitInstr` e `commitPc`). |
| | | `instrLength` | `UInt(3.W)` | Propagado para calcular o link de retorno dinâmico `idEx.pc + idEx.instrLength` em `EX`. |
| | | `rs1` / `rs2` / `rd` | `UInt(5.W)` | Índices de 5 bits dos registradores fonte (para *forwarding* em `EX`) e destino. |
| | | `rs1Value` / `rs2Value` | `UInt(32.W)` | Valores de 32 bits lidos do `RegisterFile` (já corrigidos pelo *bypass* `WB → ID`). |
| | | `imm` | `UInt(32.W)` | Constante imediata de 32 bits estendida com sinal pelo `ImmGen`. |
| | | `signals` | `ControlSignals` | Feixe de sinais do `Controller` com `signals.illegal` atualizado pelo filtro de escopo. |
| **3. `EX / MEM`** (`ExecuteStage.scala`) | `ExecutePacket` | `valid` | `Bool()` | `exValid = idEx.valid && !idEx.signals.illegal` (bloqueia instruções ilegais antes de `MEM`). |
| | | `pc` / `instr` | `UInt(32.W)` | Propagados para o pacote de aposentadoria final. |
| | | `rd` | `UInt(5.W)` | Registrador destino da instrução em `MEM` (comparado na unidade de *forwarding* `EX/MEM → EX`). |
| | | `regWrite` | `Bool()` | `exValid && idEx.signals.regWrite && idEx.rd =/= 0.U` (habilita *forwarding* e escrita futura). |
| | | `load` / `store` | `Bool()` | Indicam leitura (`WritebackSel.MEM`) ou escrita (`memWrite`) válidas na memória de dados. |
| | | `size` / `unsigned` | `UInt(2.W)` / `Bool()` | Tamanho do acesso (`BYTE`, `HALF`, `WORD`) e seleção de extensão sem sinal (`LBU`/`LHU`). |
| | | `result` | `UInt(32.W)` | Saída selecionada em `EX` (resultado da `ULA`, endereço de memória, link `PC+length` ou `imm` de `LUI`). |
| | | `storeData` | `UInt(32.W)` | Valor encaminhado do operando `rs2` a ser gravado na `DataMemory` em instruções `STORE`. |
| **4. `MEM / WB`** (`MemoryStage.scala`) | `WritebackPacket` | `valid` | `Bool()` | Aciona diretamente `io.commitValid` na saída pública do processador. |
| | | `pc` / `instr` | `UInt(32.W)` | Alimentam diretamente `io.commitPc` e `io.commitInstr`. |
| | | `rd` / `enable` | `UInt(5.W)` / `Bool()` | Alimentam `regFile.io.rd`, `regFile.io.regWrite`, a rede de *forwarding* `MEM/WB` e `io.writeback*`. |
| | | `data` | `UInt(32.W)` | Dado final muxado entre `readData` da memória (para `LOAD`) e `exMem.result` (demais instruções). |

---

### 3.4.2 Estágio 1: Busca de Instruções (`FetchStage.scala`)

O módulo `FetchStage` (`src/main/scala/riscv/core/pipeline/pipeline5/FetchStage.scala`) encapsula o registrador do Contador de Programa (`val pc = RegInit(resetPc.U(32.W))`), a instância de `InstructionFetch` (que por sua vez aloja o `RvcDecompressor`), a memória de instruções (`InstructionMemory` interna ou o bundle opcional `io.external`) e o registrador de fronteira `IF/ID` (`val output = RegInit(0.U.asTypeOf(new FetchPacket))`).

A coordenação entre o avanço sequencial do `PC`, as paradas solicitadas pelo estágio de decodificação (`io.stall`) e os redirecionamentos de fluxo oriundos do estágio de execução (`io.redirect`, do tipo `Valid(UInt(32.W))`) é implementada por duas estruturas condicionais prioritárias:

```scala
fetch.io.pc := pc
fetch.io.enable := !io.stall
fetch.io.flush := io.redirect.valid

when(io.redirect.valid) { pc := io.redirect.bits }
  .elsewhen(fetch.io.valid) { pc := pc + fetch.io.length }

val output = RegInit(0.U.asTypeOf(new FetchPacket))
when(io.redirect.valid) {
  output.valid := false.B
}.elsewhen(!io.stall) {
  output := next
}
io.out := output
```

Observam-se três propriedades fundamentais nessa implementação:
1. **Prioridade Absoluta do Redirecionamento (`io.redirect.valid`):** Sempre que um desvio condicional é tomado ou um salto (`JAL`/`JALR`) é resolvido em `EX`, `io.redirect.valid` assume `true.B`. No mesmo ciclo, o registrador `pc` é carregado com o endereço-alvo `io.redirect.bits`, o buffer interno de `InstructionFetch` é limpo via `fetch.io.flush := true.B` e o pacote registrado na fronteira `IF/ID` é imediatamente invalidado (`output.valid := false.B`), descartando a instrução que estava sendo buscada no caminho sequencial antigo.
2. **Incremento Dinâmico Condicionado à Validade da Busca (`fetch.io.valid`):** Na ausência de redirecionamento, o `pc` só avança por `fetch.io.length` (`2.U` ou `4.U`) quando `fetch.io.valid` é verdadeiro. Como `fetch.io.enable` recebe `!io.stall`, durante um ciclo de parada (*load-use stall*) ou durante o primeiro ciclo de espera de uma instrução de 32 bits cruzando palavra após salto (*cross-word miss*), `fetch.io.valid` é `false.B` e o registrador `pc` permanece estático.
3. **Congelamento da Fronteira `IF/ID` sob *Stall*:** Quando `io.stall` é verdadeiro (e `io.redirect.valid` é falso), o bloco `.elsewhen(!io.stall)` não é executado, mantendo todos os campos do registrador `output` (`FetchPacket`) congelados para que o `DecodeStage` reprocesse a mesma instrução no ciclo seguinte.

---

### 3.4.3 Estágio 2: Decodificação, Bypass `WB → ID` e Detecção de Load-Use (`DecodeStage.scala`)

O módulo `DecodeStage` (`src/main/scala/riscv/core/pipeline/pipeline5/DecodeStage.scala`) recebe o `FetchPacket` (`ifId = io.in`) e o pacote de retorno do quinto estágio (`memWb = io.wb`), instanciando internamente o `RegisterFile`, o `ImmGen` e o `Controller`.

#### 1. Filtro de Escopo Arquitetural e Proteção contra Extensões Não Suportadas
O estágio extrai `opcode = ifId.instr(6, 0)`, `idRs1 = ifId.instr(19, 15)` e `idRs2 = ifId.instr(24, 20)` e combina a flag de ilegalidade vinda da busca (`ifId.illegal`) com a flag do `Controller` e com a proibição explícita das extensões `M`, `A` e `SYSTEM` no `Pipeline5`:

```scala
val isMExtension = opcode === Opcode.OP && ifId.instr(31, 25) === 1.U
val idIllegal = ifId.illegal || controller.io.signals.illegal ||
  opcode === Opcode.ATOMIC || opcode === Opcode.SYSTEM || isMExtension
```

#### 2. Encaminhamento Interno de Terceiro Nível (`WB → ID` / `fromWriteback`)
As entradas de escrita do `RegisterFile` são conectadas diretamente ao pacote `memWb` (`regFile.io.rd := memWb.rd`, `regFile.io.regWrite := memWb.enable`, `regFile.io.writeData := memWb.data`). Como a escrita no `RegisterFile` é síncrona, caso a instrução atualmente em `ID` leia um registrador `reg` que está simultaneamente sendo escrito por `WB` (`memWb.enable && memWb.rd === reg`), a saída combinacional `regFile.io.readData` ainda exibiria o valor antigo. O `DecodeStage` resolve esse conflito por meio da função de *bypass* combinacional `fromWriteback`:

```scala
def fromWriteback(reg: UInt, value: UInt): UInt =
  Mux(memWb.enable && memWb.rd === reg, memWb.data, value)

next.rs1Value := fromWriteback(idRs1, regFile.io.readData1)
next.rs2Value := fromWriteback(idRs2, regFile.io.readData2)
```

Como `memWb.enable` só pode ser verdadeiro quando `memWb.rd =/= 0.U` (garantido na geração de `regWrite` em `EX`), uma leitura de `x0` nunca sofre *bypass* indevido e retorna sempre `0.U`.

#### 3. Unidade de Detecção de Hazard Load-Use e Injeção de Bolha em `ID/EX`
Para detectar se a instrução em `ID` depende imediatamente do dado de um `LOAD` atualmente posicionado no estágio `EX`, o `DecodeStage` classifica inicialmente quais famílias de `opcode` realmente consomem os campos `rs1` e `rs2`:

```scala
val usesRs2 =
  opcode === Opcode.OP || opcode === Opcode.STORE || opcode === Opcode.BRANCH
val usesRs1 = usesRs2 || opcode === Opcode.OP_IMM || opcode === Opcode.LOAD ||
  opcode === Opcode.JALR
val stall =
  ifId.valid && !idIllegal && io.loadInExecute && io.executeRd =/= 0.U &&
    ((usesRs1 && idRs1 === io.executeRd) || (usesRs2 && idRs2 === io.executeRd))
```

Por fim, o registrador de saída da fronteira `ID/EX` (`output`) captura os sinais decodificados e qualifica o bit `output.valid` conjuntamente pela ausência de `stall` e pela ausência de `io.flush` (redirecionamento em `EX`):

```scala
val output = RegInit(0.U.asTypeOf(new DecodePacket))
output := next
output.valid := next.valid && !stall && !io.flush
io.out := output
```

Dessa maneira, tanto uma parada de *load-use* (`stall = true`) quanto um desvio tomado (`io.flush = true`) convertem o pacote que entra no `ExecuteStage` no próximo ciclo em uma bolha inócua (`output.valid = false.B`).

---

### 3.4.4 Estágio 3: Execução, Rede de Forwarding Prioritária e Resolução de Desvios (`ExecuteStage.scala`)

O módulo `ExecuteStage` (`src/main/scala/riscv/core/pipeline/pipeline5/ExecuteStage.scala`) constitui o núcleo computacional e de decisão de fluxo do `Pipeline5`. Ele recebe o pacote decodificado `idEx = io.in`, o seu próprio pacote de saída registrado no ciclo anterior (que representa a instrução atualmente no estágio de memória: `exMem = io.mem`) e o pacote do estágio de escrita (`memWb = io.wb`).

#### 1. Rede de Encaminhamento em Dois Níveis com Prioridade Estrita (`EX/MEM > MEM/WB`)
Antes de selecionar as entradas da `ULA` ou avaliar desvios, os operandos `rs1` e `rs2` passam pela função `forward`:

```scala
def fromWriteback(reg: UInt, value: UInt): UInt =
  Mux(memWb.enable && memWb.rd === reg, memWb.data, value)

def forward(reg: UInt, value: UInt): UInt =
  Mux(
    exMem.regWrite && !exMem.load && exMem.rd === reg,
    exMem.result,
    fromWriteback(reg, value)
  )

val rs1 = forward(idEx.rs1, idEx.rs1Value)
val rs2 = forward(idEx.rs2, idEx.rs2Value)
```

A estrutura aninhada de `Mux` garante matematicamente que:
- Se a instrução imediatamente anterior (em `EX/MEM`) escreve em um registrador válido diferente de `x0` (`exMem.regWrite == true`), **não é uma leitura de memória** (`!exMem.load`) e seu destino `exMem.rd` coincide com o registrador fonte, o valor **`exMem.result`** é selecionado com prioridade máxima;
- Somente quando a condição de `EX/MEM` não é satisfeita, o multiplexador interno `fromWriteback` verifica se a instrução duas posições à frente (em `MEM/WB`) escreve no mesmo registrador (`memWb.enable && memWb.rd === reg`), selecionando **`memWb.data`** (o que inclui o dado recém-lido da memória por um `LOAD` após 1 ciclo de *stall*);
- Caso nenhuma das duas instruções em voo altere o registrador, utiliza-se o valor base `idEx.rs1Value` / `idEx.rs2Value` vindo do `DecodeStage`.

#### 2. Multiplexação de Operandos da ULA e Avaliação de Desvios e Saltos
Os sinais encaminhados `rs1` e `rs2` alimentam os seletores dos operandos `A` e `B` da `ULA`:
- `exOperandA` inicia em `rs1`, podendo ser substituído por `idEx.pc` (em `AUIPC`, quando `operandASel === OperandASel.PC`) ou por `0.U` (em `LUI`, quando `operandASel === OperandASel.ZERO`);
- `exOperandB` inicia em `rs2`, sendo substituído por `idEx.imm` quando `operandBSel === OperandBSel.IMM` (`OP-IMM`, `LOAD`, `STORE`, `AUIPC`, `LUI`, `JALR`).

Paralelamente à `ULA`, o `ExecuteStage` calcula os alvos de transferência de controle e avalia os seis tipos de desvio condicional diretamente sobre os valores encaminhados `rs1` e `rs2`:

```scala
val jalrTarget = ula.io.result & "hFFFFFFFE".U(32.W)
val pcRelativeTarget = idEx.pc + idEx.imm

val branchTaken = WireDefault(false.B)
switch(idEx.signals.branchType) {
  is(BranchType.BEQ)  { branchTaken := rs1 === rs2 }
  is(BranchType.BNE)  { branchTaken := rs1 =/= rs2 }
  is(BranchType.BLT)  { branchTaken := rs1.asSInt < rs2.asSInt }
  is(BranchType.BGE)  { branchTaken := rs1.asSInt >= rs2.asSInt }
  is(BranchType.BLTU) { branchTaken := rs1 < rs2 }
  is(BranchType.BGEU) { branchTaken := rs1 >= rs2 }
}

val controlRedirect = idEx.valid && !idEx.signals.illegal &&
  (idEx.signals.jump || (idEx.signals.branchType =/= BranchType.NONE && branchTaken))
val redirectTarget = Mux(idEx.signals.jalr, jalrTarget, pcRelativeTarget)
```

Note-se que `jalrTarget` aplica a máscara `"hFFFFFFFE".U(32.W)` sobre a soma `rs1 + imm` calculada pela `ULA`, cumprindo a regra da especificação `RV32I` de limpar o bit menos significativo do endereço-alvo em instruções `JALR`, `C.JR` e `C.JALR`.

#### 3. Montagem do Pacote `EX/MEM` e Cálculo Dinâmico do Endereço de Retorno (`PC + 2` / `PC + 4`)
A validade efetiva da instrução que avança para o estágio de memória é definida por `val exValid = idEx.valid && !idEx.signals.illegal`. A partir de `exValid`, o estágio gera os sinais de intertravamento para `ID` (`io.loadInExecute := exLoad` e `io.executeRd := idEx.rd`), o sinal público de exceção (`io.illegal := idEx.valid && idEx.signals.illegal`) e o pacote `ExecutePacket`:

```scala
next.valid := exValid
next.regWrite := exValid && idEx.signals.regWrite && idEx.rd =/= 0.U
next.load := exLoad
next.store := exValid && idEx.signals.memWrite
next.result := MuxLookup(idEx.signals.writebackSel, ula.io.result)(
  Seq(
    WritebackSel.PC4 -> (idEx.pc + idEx.instrLength),
    WritebackSel.IMM -> idEx.imm
  )
)
next.storeData := rs2
io.out := RegNext(next, 0.U.asTypeOf(new ExecutePacket))
```

Destaca-se a linha `WritebackSel.PC4 -> (idEx.pc + idEx.instrLength)`: graças à propagação do comprimento original da instrução desde o `InstructionFetch`, uma instrução comprimida `C.JAL` ou `C.JALR` ($\text{instrLength} = 2$) grava em `rd` exatamente $\text{PC} + 2$, ao passo que uma instrução de 32 bits `JAL` ou `JALR` ($\text{instrLength} = 4$) grava $\text{PC} + 4$.

---

### 3.4.5 Estágios 4 e 5: Acesso à Memória (`MemoryStage.scala`), Escrita (`WritebackStage.scala`) e Integração de Topo (`Pipeline5.scala`)

1. **Estágio 4 (`MemoryStage.scala`):**
   Recebe o pacote registrado `exMem = io.in`. Quando configurado com memória interna (`externalMemory = false`), conecta `exMem.result` ao endereço da `DataMemory`, `exMem.storeData` ao dado de escrita e `exMem.store` (que já é falso para bolhas ou instruções ilegais) ao sinal `writeEnable`. Quando configurado com memória externa (`externalMemory = true`), roteia esses mesmos campos além de `exMem.load`, `exMem.size` e `exMem.unsigned` para o bundle `io.external.get`. O dado final destinado ao estágio de escrita é selecionado por:
   ```scala
   next.valid := exMem.valid
   next.pc := exMem.pc
   next.instr := exMem.instr
   next.rd := exMem.rd
   next.enable := exMem.regWrite
   next.data := Mux(exMem.load, readData, exMem.result)
   io.out := RegNext(next, 0.U.asTypeOf(new WritebackPacket))
   ```
2. **Estágio 5 (`WritebackStage.scala`):**
   Atua como o estágio terminal de distribuição arquitetural (`io.out := io.in`), expondo o pacote `WritebackPacket` registrado na fronteira `MEM/WB` sem adicionar latência extra.
3. **Coordenação Global no Topo (`Pipeline5.scala`):**
   No arquivo `Pipeline5.scala`, a interconexão entre os cinco estágios resume-se a atribuições estruturais diretas sobre os pacotes tipados:
   ```scala
   fetch.io.stall := decode.io.stall
   fetch.io.redirect := execute.io.redirect
   decode.io.flush := execute.io.redirect.valid
   decode.io.in := fetch.io.out
   decode.io.wb := writeback.io.out
   decode.io.loadInExecute := execute.io.loadInExecute
   decode.io.executeRd := execute.io.executeRd
   execute.io.in := decode.io.out
   execute.io.mem := execute.io.out
   execute.io.wb := writeback.io.out
   memory.io.in := execute.io.out
   writeback.io.in := memory.io.out
   ```
   Observa-se a clareza da conexão `execute.io.mem := execute.io.out`: como `execute.io.out` é o registrador de fronteira `EX/MEM` (que alimenta `memory.io.in`), realimentá-lo na porta `execute.io.mem` entrega ao `ExecuteStage` exatamente o estado da instrução que está atravessando o `MemoryStage` naquele ciclo. Por fim, as saídas de aposentadoria (`io.commitValid`, `io.commitPc`, `io.commitInstr`) e de escrita no banco (`io.writebackEnable`, `io.writebackRd`, `io.writebackData`) são conectadas diretamente a `writeback.io.out`, concluindo a arquitetura do processador.
