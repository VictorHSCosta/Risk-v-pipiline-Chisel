# Capítulo 4 — Metodologia e Arquitetura de Verificação

## 4.3 Observabilidade Arquitetural em Caixa-Preta, Testes Dirigidos de Integração e Cobertura Funcional

Uma vez assegurada a corretude isolada dos submódulos na Camada 1 e a equivalência matemática de 100% do domínio de 16 bits do descompressor `RvcDecompressor` na Camada 2, as **Camadas 3 e 4** da metodologia concentram-se na verificação do processador integrado. A diretriz arquitetural que governa essas duas camadas é o **encapsulamento estrito em caixa-preta (*architectural black-box testing*)**: nenhuma especificação de integração tem permissão para ler registradores internos de pipeline (`IF/ID`, `ID/EX`, `EX/MEM`, `MEM/WB`), nem para acoplar suas asserções a um número fixo e frágil de ciclos de latência (CHIPS ALLIANCE, 2026 — https://www.chisel-lang.org/docs/explanations/testing). Toda a verificação baseia-se exclusivamente nos eventos arquiteturais visíveis nas portas públicas de *writeback* e de *commit* do processador.

---

### 4.3.1 A Bancada Dirigida `Rv32iBench` e as Suítes por Família de Instruções (Camada 3)

Para testar sistematicamente os 38 mnemônicos não-privilegiados do conjunto base `RV32I` (https://docs.riscv.org/reference/isa/unpriv/rv32.html) e as interações de instruções comprimidas com *hazards* de dados e controle, foi desenvolvido o arcabouço `Rv32iBench` (`src/test/scala/riscv/integration/pipeline3/support/Rv32iBench.scala`).

O `Rv32iBench` compõe-se de três elementos reutilizáveis:
1. **Codificador Programático `Rv32iCode`:** Objeto Scala que implementa funções puras de montagem binária de 32 bits para os seis formatos da ISA (`r(f3, f7, rd, rs1, rs2)`, `i(op, f3, rd, rs1, imm)`, `s(f3, rs1, rs2, imm)`, `b(f3, rs1, rs2, imm)`, `u(op, rd, imm)` e `j(rd, imm)`), além dos atalhos `addi`, `load` e `nop` (`0x00000013L`). Isso permite construir microprogramas parametrizados diretamente em Scala sem depender de montadores externos para os testes unitários/dirigidos.
2. **Adaptador de Topo `Rv32iBlackBox`:** Classe que isola a instanciação do núcleo sob teste e expõe a fronteira pública de *writeback* (`writebackEnable`, `writebackRd`, `writebackData`).
3. **Verificador de Efeitos Arquiteturais `check(program, expected, absent)`:** Executa o microprograma por uma janela limitada de ciclos (`maxCycles = math.max(40, program.size * 4 + 16)`), registrando em um buffer mutável `writes` todas as tuplas `(rd, data)` nas quais `writebackEnable == true` e `rd != 0`. Ao final, o verificador comprova duas propriedades:
   - **Completude e Unicidade (`expected: Map[Int, BigInt]`):** Cada registrador destino esperado deve ter recebido exatamente o valor de 32 bits especificado (`value & 0xFFFFFFFFL`) uma única vez (garantindo que bolhas de *stall* não causem escritas duplicadas);
   - **Silêncio do Caminho Descartado (`absent: Set[Int]`):** Nenhum registrador listado no conjunto `absent` (utilizado por instruções posicionadas imediatamente após desvios tomados ou saltos) pode aparecer no histórico de escritas `writes`, comprovando a eficácia do mecanismo de *flush*.

Sobre o `Rv32iBench`, a Camada 3 organiza 49 verificações dirigidas distribuídas em quatro especificações principais:
- **`Rv32iArithmeticSpec.scala` (21 testes):** Valida individualmente as 10 instruções Tipo-R (`ADD`, `SUB`, `SLL`, `SLT`, `SLTU`, `XOR`, `SRL`, `SRA`, `OR`, `AND`) operando sobre pares de operandos com sinais opostos (`x1 = -8`, `x2 = 3`), as 9 instruções Tipo-I (`ADDI`, `SLTI`, `SLTIU`, `XORI`, `ORI`, `ANDI`, `SLLI`, `SRLI`, `SRAI` com `0x403`), `LUI` (`0x12345000`) e `AUIPC` (verificando a soma exata com o `PC = 4` da instrução, resultando em `0x12345004`).
- **`Rv32iControlSpec.scala` (15 testes):** Exercita os 6 desvios condicionais (`BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`) tanto na condição **tomada** (confirmando que a instrução seguinte `addi x10, x0, 99` é descartada via `absent = Set(10)` e que o alvo `addi x11, x0, 42` é executado) quanto na condição **não tomada** (confirmando que `x10 = 99` e `x11 = 42` são ambos gravados), além de `JAL` (link `PC + 4`), `JALR` (testando um endereço-alvo ímpar `17` para comprovar a limpeza do bit menos significativo para `16` e gravação de `PC + 4 = 8`) e `FENCE` como barreira sem alteração de registradores.
- **`Rv32iMemorySpec.scala` (10 testes):** Verifica `LB`, `LH`, `LW`, `LBU` e `LHU` sobre o valor negativo `-128` (`0xFF80` / `0xFFFFFF80`), confirmando a extensão de sinal em `LB`/`LH` (`-128`) versus a extensão por zeros em `LBU` (`128`) e `LHU` (`0x0000FF80`). Valida as escritas parciais `SB`, `SH` e `SW` lendo o byte imediatamente vizinho (`nextByte` em `+1`, `+2` e `+4`) para provar que bytes adjacentes não são corrompidos (`x6 = 0`). Por fim, valida dois casos críticos de *hazard* *load-use*: (i) uma instrução `ADD` consumindo imediatamente o registrador `x3` carregado por um `LW` anterior (`42 + 42 = 84`); e (ii) a **ausência de falso *stall*** na sequência `lw x3, 0(x1); addi x5, x0, 3`, onde o campo imediato `3` coincide numericamente com o índice `rd = 3` do `LW`, mas a instrução `addi` lê apenas `rs1 = x0`.
- **`CompressedPipelineSpec.scala` (3 testes de hazards mistos 16/32 bits):** Verifica (i) a execução intercalada de `c.li`, `addi`, `add` e `c.addi` sem repetição de instruções durante bolhas; (ii) a gravação do endereço de retorno **`PC + 2`** em `C.JAL` (`ra = 2`) e `C.JALR` (`ra = 12`) com descarte completo das instruções de 32 e 16 bits nos caminhos saltados; e (iii) a ocorrência de exatamente 1 ciclo de *stall* (`stalls == 1`) seguido de encaminhamento correto quando a instrução imediatamente dependente de um `LW` de 32 bits é uma instrução comprimida de 16 bits (`c.addi x3, 1`).

---

### 4.3.2 Verificação Caixa-Preta do `Pipeline5` e Coleta Automatizada de Cobertura Funcional (Camada 4)

A **Camada 4**, localizada em `src/test/scala/riscv/integration/pipeline5/CompressedProgramSpec.scala` e apoiada pelo objeto compartilhado `src/test/scala/riscv/integration/support/CompressedProgram.scala`, valida o núcleo de cinco estágios **`Pipeline5`** completo através de sua interface pública de aposentadoria (`commitValid`, `commitPc`, `commitInstr`, `illegal`, `stalled` e `writeback*`), estruturando três ensaios complementares:

1. **Verificação da Rejeição de Extensões Fora do Escopo (`MUL` / Extensão `M`):**
   O primeiro teste carrega na memória do `Pipeline5` a instrução `mul x3, x1, x2` (`0x022081b3L`) seguida de um laço `jal x0, 0` (`0x0000006fL`) e avança o relógio por 12 ciclos. O ensaio monitora ciclo a ciclo os sinais `dut.io.illegal` e `dut.io.commitValid`, comprovando simultaneamente que:
   - `sawIllegal == true`: o `DecodeStage` e o `ExecuteStage` identificam a codificação `funct7 = 0000001` sob `Opcode.OP` e acionam `io.illegal`;
   - `committedMul == false`: a instrução ilegal é convertida em pacote inválido antes de `MEM` e `WB`, jamais gerando `commitValid = true` para `PC = 0`.
2. **Verificação da Ordem Estrita de Aposentadoria (*In-Order Commit*) para Instruções sem Escrita em Registrador:**
   O segundo teste executa a sequência de cinco palavras `[0x00100093 (addi x1, x0, 1), 0x0330000f (fence), 0x00000073 (ecall), 0x00100073 (ebreak), 0x00108113 (addi x2, x1, 1)]`. Coletando todos os pares `(commitPc, commitInstr)` em que `commitValid` é verdadeiro, o teste demonstra que o `Pipeline5` aposenta exatamente a sequência ordenada `PC = 0` (`addi`), `PC = 4` (`fence`) e `PC = 16` (`addi`), provando que instruções válidas sem escrita em registrador (`FENCE`) são reportadas na porta de *commit* enquanto instruções de sistema fora do escopo (`ECALL` em `PC = 8` e `EBREAK` em `PC = 12`) são suprimidas.
3. **Execução do Programa Misto `integer-program.hex` e Instrumentação de Cobertura Funcional (`.tsv`):**
   O terceiro teste carrega as 35 palavras de 32 bits do programa misto `src/test/resources/rv32c/integer-program.hex` (`CompressedProgram.words`) no `Pipeline5` e invoca o verificador `CompressedProgram.check(...)`. Esse programa sintético foi construído para exercitar em uma única execução contínua todas as **25 instruções comprimidas inteiras suportadas** (`C.LI`, `C.LUI`, `C.ADDI`, `C.ADDI4SPN`, `C.ADDI16SP`, `C.LW`, `C.SW`, `C.LWSP`, `C.SWSP`, `C.SLLI`, `C.SRLI`, `C.SRAI`, `C.ANDI`, `C.SUB`, `C.XOR`, `C.OR`, `C.AND`, `C.MV`, `C.ADD`, `C.BEQZ`, `C.BNEZ`, `C.J`, `C.JAL`, `C.JR`, `C.JALR`, além de `C.NOP` e um `HINT`) intercaladas com instruções nativas de 32 bits (`RV32I`), forçando desalinhamentos de meia-palavra, dependências *load-use*, cadeias de *forwarding* e desvios sobre instruções que tentam escrever no registrador canário `x30`.
   O programa encerra ao gravar o marcador `x31 = 1`, momento em que `CompressedProgram.check` valida a ausência absoluta de escritas em `x30` (`!writes.contains(30)`) e confronta o estado final de 14 registradores arquiteturais contra o mapa de referência:

   $$\text{expected} = \{x1 \mapsto 126, \; x2 \mapsto 144, \; x8 \mapsto 132, \; x9 \mapsto -5, \; x10 \mapsto -4096, \; x11 \mapsto -5, \; x12 \mapsto 3, \; x14 \mapsto 6, \; x15 \mapsto 1, \; x16 \mapsto 102, \; x20 \mapsto 2, \; x21 \mapsto 1, \; x22 \mapsto 3, \; x23 \mapsto 3\}$$

   Simultaneamente à execução de `CompressedProgram.check`, um *callback* de observação por ciclo (`observeCycle`) coleta métricas de cobertura funcional diretamente das portas públicas do `Pipeline5`:

   ```scala
   if (dut.io.stalled.peekBoolean()) hit("load-use stall")
   if (dut.io.commitValid.peekBoolean()) {
     val pc = dut.io.commitPc.peekInt().toInt
     val half = (words(pc / 4) >>> ((pc % 4) * 8)) & 0xffffL
     if ((half & 3) != 3) hit("16-bit commit")
     else {
       hit("32-bit commit")
       if (pc % 4 == 2) hit("cross-word commit")
     }
     val opcode = dut.io.commitInstr.peekInt().toInt & 0x7f
     hit(f"opcode 0x$opcode%02x")
   }
   ```

   Ao término do programa, o teste exige por asserção que os pontos críticos `16-bit commit`, `32-bit commit` e `cross-word commit` tenham sido atingidos (`counts(point) > 0`) e persiste a tabela ordenada de cobertura funcional no artefato `target/pipeline5-functional-coverage.tsv`.

---

## 4.4 Co-simulação Diferencial com Spike, Runner ELF32 (ACT4) e Integração Contínua

A **Camada 5** completa a pirâmide de verificação conectando o `Pipeline5` a ferramentas externas de padrão industrial e automatizando toda a cadeia no pipeline de Integração Contínua (CI).

```mermaid
flowchart LR
    subgraph Oraculo1["1. Co-simulação Diferencial com Spike"]
        PROG["Programa Binário<br/>(program.elf & program.hex)"] --> SPIKE["Spike Official ISS<br/>(spike --isa=rv32ic --log-commits)"]
        SPIKE --> TRACE["Trace Arquitetural<br/>(trace.txt: PC, rd, data)"]
        PROG --> EXTSPEC["ExternalProgramSpec.scala<br/>(Pipeline5 no ChiselTest)"]
        TRACE -->|"assert(commits == trace)"| EXTSPEC
    end

    subgraph Oraculo2["2. Runner de Certificação ACT4 / Sail"]
        UDB["Configuração UDB & Linker<br/>(config/act4/pipeline5-rv32i/)"] --> ACTGEN["Gerador ACT4 + Sail ISS<br/>(sail_riscv_sim + gcc)"]
        ACTGEN --> ELFS["ELFs Autoverificáveis<br/>+ manifest.tsv (tohost)"]
        ELFS --> ACTSPEC["Act4Spec.scala<br/>(Pipeline5 externalMemory=true)"]
    end
```

---

### 4.4.1 Co-simulação Diferencial contra o Simulador Oficial Spike (`scripts/pipeline5-spike.py` e `ExternalProgramSpec.scala`)

Para eliminar o risco de falha de modo comum entre o código Scala dos testes e o código Chisel do processador, o script `scripts/pipeline5-spike.py` automatiza um fluxo de co-simulação diferencial *lockstep* contra o simulador oficial da *RISC-V International*, o **`Spike`** (`riscv-isa-sim` — https://github.com/riscv-software-src/riscv-isa-sim):

1. **Geração Simultânea de ELF32 e Imagem `.hex`:** O script empacota a sequência de instruções mistas de 16 e 32 bits em um arquivo executável ELF32 *little-endian* válido mapeado no endereço base padrão do Spike (`0x80000000`, com cabeçalho ELF `0x7fELF`, `e_machine = EM_RISCV = 243` e segmento `PT_LOAD`) e grava as mesmas palavras de 32 bits alinhadas em `program.hex` (com endereço inicial `0x00000000` para a `InstructionMemory` do `Pipeline5`).
2. **Execução e Extração do Rastro de Aposentadoria do Spike:** O script invoca `spike --isa=rv32ic --instructions=64 --log-commits -m1 program.elf`. Através de expressão regular sobre o fluxo de diagnóstico do Spike, extrai para cada instrução aposentada o deslocamento relativo do Contador de Programa ($\text{pc} = \text{pc}_{\text{Spike}} - \text{0x80000000}$), o registrador destino modificado (`rd`, ou `0` caso a instrução não altere registradores) e o valor hexadecimal de 32 bits gravado (`data`), interrompendo a captura ao atingir o marcador de término `rd == 31` e salvando o arquivo `trace.txt` no formato canônico:
   ```text
   <pc_8_digitos_hex> <rd_decimal> <data_8_digitos_hex>
   ```
3. **Comparação Exata no `ExternalProgramSpec.scala`:** O script aciona `sbt "testOnly riscv.integration.pipeline5.ExternalProgramSpec"` passando as variáveis de ambiente `PIPELINE5_HEX` e `PIPELINE5_TRACE`. O teste `ExternalProgramSpec` (`src/test/scala/riscv/integration/pipeline5/ExternalProgramSpec.scala`) dimensiona automaticamente a profundidade da memória em potência de dois (`depth = math.max(64, Integer.highestOneBit(words.size * 2 - 1))`), avança o `Pipeline5` verificando a ausência de instruções ilegais (`!dut.io.illegal.peekBoolean()`), reconstrói a mesma string formatada `${pc}%08x $rd%d ${data}%08x` a cada ciclo em que `dut.io.commitValid` é verdadeiro e executa a asserção final de igualdade estrita de sequências:
   ```scala
   assert(result.contains(BigInt(1)), s"expected x31=1 before timeout, got $result")
   expected.foreach(trace => assert(commits.result() == trace))
   ```

---

### 4.4.2 Infraestrutura para Testes de Certificação Arquitetural (`ACT4` / `Sail`) e Loader ELF32 (`Act4Spec.scala`)

Com o objetivo de permitir a execução direta de binários da suíte oficial de certificação arquitetural **`RISC-V ACT4`** (`riscv-arch-test` — https://github.com/riscv/riscv-arch-test), o repositório integra tanto o perfil de configuração declarativa do núcleo quanto um carregador nativo de executáveis ELF32 no testbench Scala:

1. **Perfil Arquitetural `config/act4/pipeline5-rv32i/`:**
   Adaptado a partir do perfil não-privilegiado de referência *Core-V Wally RV32I* do repositório oficial ACT4 (https://github.com/riscv/riscv-arch-test/tree/12f451d032197aeb747642f83c8d1f8b17064ad6/config/cores/cvw/cvw-rv32i), o diretório contém:
   - `pipeline5-rv32i.yaml`: Especificação *Unified Database* (UDB) declarando `MXLEN = 32`, `M_MODE_ENDIANNESS = little`, extensão inteira `I` v2.1 e ausência de unidade privilegiada/CSRs (`MISA_CSR_IMPLEMENTED = false`, `PRECISE_SYNCHRONOUS_EXCEPTIONS = false`, `TRAP_ON_ECALL_FROM_M = false`, `TRAP_ON_EBREAK = false`);
   - `test_config.yaml` e `sail.json`: Configuração do gerador ACT4 apontando para o compilador GNU RISC-V e para o simulador formal de referência `sail_riscv_sim` (`Sail RISC-V` — https://github.com/riscv/sail-riscv), com `include_priv_tests: False`;
   - `link.ld`: Script de *linker* posicionando a origem da memória RAM em `RAM_ORIGIN = 0x80000000` com tamanho `RAM_LENGTH = 0x00800000` (8 MiB), alinhando as seções `.text.init`, `.text.rvtest`, `.rodata`, `.data`, `.bss` e `.tohost`;
   - `rvmodel_macros.h`: Macros de plataforma para comunicação *Host-Target Interface* (HTIF) mapeada em memória, nas quais `RVMODEL_HALT_PASS` grava o valor `1` na palavra inferior do símbolo global `tohost` (e `0` na palavra superior `tohost + 4`), enquanto `RVMODEL_HALT_FAIL` grava o valor `3` em `tohost`.
2. **Script Orquestrador `scripts/pipeline5-act.sh` e Runner ELF32 `Act4Spec.scala`:**
   O script `scripts/pipeline5-act.sh` invoca o `make` do ACT4 para compilar os testes da extensão `I`, extrai o endereço hexadecimal exato do símbolo `tohost` de cada arquivo `.elf` gerado utilizando `riscv64-unknown-elf-nm` e monta o manifesto `manifest.tsv`.
   Em seguida, a especificação `Act4Spec` (`src/test/scala/riscv/integration/pipeline5/Act4Spec.scala`) lê cada entrada do manifesto e executa o binário ELF32 diretamente sobre o `Pipeline5`:
   - **Parser ELF32 Nativo em Scala:** Lê os bytes do arquivo em ordem *little-endian* (`ByteBuffer.wrap(bytes).order(ByteOrder.LITTLE_ENDIAN)`), valida a assinatura mágica ELF (`0x464c457f`), classe 32 bits (`ELFCLASS32 = 1`), codificação *little-endian* (`ELFDATA2LSB = 1`), tipo executável (`ET_EXEC = 2`) e arquitetura RISC-V (`EM_RISCV = 243`). Em seguida, percorre a tabela de cabeçalhos de programa (`e_phoff`, `e_phnum`) e copia todos os segmentos carregáveis (`PT_LOAD == 1`) para um vetor de memória simulada de 8 MiB (`val ram = new Array[Byte](0x800000)`) deslocado da base `0x80000000L`.
   - **Co-simulação de Barramento de Memória Externa (`externalMemory = true`):** Instancia `new Pipeline5(resetPc = entry, externalMemory = true)` iniciando exatamente no ponto de entrada `e_entry` do cabeçalho ELF. A cada ciclo de relógio, o laço de simulação serve combinacionalmente a palavra de 32 bits solicitada por `dut.io.instructionMemory.get.address`, processa leituras (`data.load`) com deslocamento e extensão de sinal/zero em 64 bits para tamanhos de 1, 2 ou 4 bytes (`size = 1 << data.size.peekInt()`) e processa escritas (`data.store`) atualizando os bytes correspondentes no array `ram`.
   - **Detecção de Término via `tohost`:** Quando o processador executa uma escrita de 4 bytes no endereço `tohost` com a palavra superior `tohost + 4` zerada (`address == tohost && size == 4 && read(tohost + 4, 4) == 0`), a simulação captura o código de retorno `result = value` e verifica `assert(result == 1)`, comprovando que a assinatura de resultados calculada pelo `Pipeline5` coincidiu integralmente com a assinatura do modelo formal `Sail`.

---

### 4.4.3 Automação em Integração Contínua (`.github/workflows/ci.yml`) e Exportação da Hierarquia RTL

Para assegurar que nenhuma modificação no código quebre o estilo, a funcionalidade dos módulos ou a capacidade de síntese em Verilog, todo o fluxo de verificação está automatizado no GitHub Actions (`.github/workflows/ci.yml`), estruturado em três *jobs* encadeados:

1. **Job 1 — `Lint / Scalafmt`:** Executa `sbt scalafmtCheckAll` em uma máquina virtual `ubuntu-latest` com Java 21 (distribuição Eclipse Temurin) e cache do `sbt`, bloqueando alterações que violem as regras de formatação definidas em `.scalafmt.conf`.
2. **Job 2 — `Tests / ChiselTest`:**
   - **Regressão Completa (`sbt test`):** Executa todas as 20 suítes de teste do projeto com as variáveis de ambiente `RV32I_HEX=src/test/resources/diagnostics/rv32i-add.hex` e `PIPELINE5_HEX=src/test/resources/rv32c/integer-program.hex` definidas, garantindo que tanto os testes unitários e dirigidos quanto o `ExternalProgramSpec` do `Pipeline5` sejam sempre executados e gerem o relatório `target/pipeline5-functional-coverage.tsv`.
   - **Elaboração do Verilog Sintetizável:** Executa `sbt "runMain riscv.core.pipeline.pipeline5.Pipeline5Main --target-dir target/ci-verilog"`, validando que o grafo Chisel atravessa sem erros todas as passagens de *lowering* do compilador FIRRTL e emite o arquivo `target/ci-verilog/Pipeline5.v`.
   - **Extração e Publicação da Hierarquia de Módulos RTL (`scripts/pipeline5-diagram.py`):** Um analisador sintático em Python inspeciona as declarações `module ... endmodule` e as instanciações estruturais dentro do arquivo `Pipeline5.v` recém-gerado, construindo uma árvore HTML5 interativa expansível (`<details open><summary>...`) gravada em `target/ci-verilog/hierarchy.html`. O *step* seguinte (`actions/upload-artifact@v4`) publica `hierarchy.html` e `pipeline5-functional-coverage.tsv` no pacote de artefatos auditáveis `pipeline5-reports`.
3. **Job 3 — `CI Required` (`required`):** Atua como *gatekeeper* único de proteção da branch principal (`main`), exigindo que tanto `lint` quanto `test` tenham resultado `success` antes de autorizar a integração de qualquer *pull request*.
