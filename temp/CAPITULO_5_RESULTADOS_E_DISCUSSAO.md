# Capítulo 5 — Resultados e Discussão

Este capítulo apresenta e analisa os resultados experimentais obtidos na verificação funcional em camadas, na coleta de cobertura funcional arquitetural, na co-simulação diferencial e na elaboração em nível de transferência entre registradores (RTL) do processador **`Pipeline5`** (e de seus submódulos compartilhados com a linha de base **`Pipeline3`**). Todos os experimentos foram executados de maneira automatizada e reprodutível utilizando a ferramenta `sbt`, o framework **Chisel `3.6.1`** sobre a linguagem **Scala `2.13.14`** (https://www.chisel-lang.org/), o motor de simulação ciclo-preciso **`Treadle`** acoplado ao **`ChiselTest 0.6.1`** (https://github.com/ucb-bar/chiseltest) e o simulador de referência oficial **`Spike`** (`riscv-isa-sim` — https://github.com/riscv-software-src/riscv-isa-sim).

---

## 5.1 Resultados Consolidados da Regressão Funcional Automatizada

A execução integral da suíte de verificação do projeto (`sbt scalafmtCheckAll test`), cujos relatórios XML padrão JUnit são gerados pelo `ScalaTest` (https://www.scalatest.org/) no diretório `target/test-reports/`, avalia **20 especificações de teste independentes (`TestSuites`)**, totalizando **102 casos de verificação automatizados** (sendo que o caso de força bruta em `RvcDecompressorSpec` engloba internamente 65.536 subiterações e o teste `ULATest` engloba 28 subvetores).

Em todas as execuções de regressão, o sistema obteve **100% de aprovação (102 testes aprovados, 0 falhas, 0 erros e 0 testes ignorados)**, com tempo total acumulado de simulação de **430,66 segundos** ($\approx 7,18\text{ minutos}$, executados em paralelo pelo `sbt` em menos de 2 minutos de tempo de relógio real). A Tabela 5.1 apresenta o inventário quantitativo completo extraído dos relatórios `TEST-*.xml` gerados na campanha de validação.

**Tabela 5.1 — Resultados quantitativos consolidados das 20 suítes de verificação funcional (`target/test-reports/TEST-*.xml`).**

| Camada da Pirâmide | Especificação ScalaTest (`riscv.*`) | Módulo / Subsistema Alvo (DUT) | Casos de Teste | Falhas / Erros | Tempo de CPU (s) | Resultado |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **1. Unitária** | `unit.execute.ULATest` | `ULA` (14 operações `ALUOp`, bordas 32b) | 1 (28 vetores) | 0 / 0 | 4,870 | **Aprovado** |
| **1. Unitária** | `unit.decode.ControllerSpec` | `Controller` (`OP`, `LOAD`, `BRANCH`, ilegais) | 5 | 0 / 0 | 5,548 | **Aprovado** |
| **1. Unitária** | `unit.decode.ImmGenTest` | `ImmGen` (formatos `I, S, B, U, J` e `R`) | 2 | 0 / 0 | 5,619 | **Aprovado** |
| **1. Unitária** | `unit.registers.RegisterFileTest` | `RegisterFile` (portas `rs1/rs2`, `rd` e invariante `x0`) | 3 | 0 / 0 | 7,431 | **Aprovado** |
| **1. Unitária** | `unit.memory.MemoriasTest` | `InstructionMemory` e `DataMemory` (*little-endian*) | 3 | 0 / 0 | 3,571 | **Aprovado** |
| **1. Unitária** | `unit.fetch.InstructionFetchSpec` | `InstructionFetch` (buffer, *cross-word*, *stall*, *flush*) | 3 | 0 / 0 | 4,483 | **Aprovado** |
| **1. Unitária (P3)** | `unit.privileged.CLINTSpec` | `CLINT` (exceções síncronas, timer e delegação M/S) | 7 | 0 / 0 | 5,992 | **Aprovado** |
| **2. Exaustiva** | `unit.compressed.RvcDecompressorSpec` | `RvcDecompressor` (11 dirigidos + **65.536 entradas**) | 12 | 0 / 0 | 31,376 | **Aprovado** |
| **3. Dirigida ISA** | `integration.rv32i.arithmetic.Rv32iArithmeticSpec` | 10 instruções `OP`, 9 `OP-IMM`, `LUI` e `AUIPC` | 21 | 0 / 0 | 100,967 | **Aprovado** |
| **3. Dirigida ISA** | `integration.rv32i.control.Rv32iControlSpec` | 6 `BRANCH` (tomado e não tomado), `JAL`, `JALR`, `FENCE` | 15 | 0 / 0 | 72,228 | **Aprovado** |
| **3. Dirigida ISA** | `integration.rv32i.memory.Rv32iMemorySpec` | 5 `LOAD`, 3 `STORE`, *load-use* real e falso positivo | 10 | 0 / 0 | 56,415 | **Aprovado** |
| **3. Dirigida RVC** | `integration.rv32c.CompressedPipelineSpec` | Intermix 16/32b, `PC+2` em `C.JAL/R` e *load-use* RVC | 3 | 0 / 0 | 18,615 | **Aprovado** |
| **3. Dirigida (P3)** | `integration.pipeline.ProgramExecutionSpec` | *Flush* de instrução seguinte em `BEQ` tomado | 1 | 0 / 0 | 2,775 | **Aprovado** |
| **3. Caixa-Preta (P3)** | `integration.blackbox.rv32i.Rv32iPipelineBlackBoxSpec` | Sequência `ADDI`/`ADD` pela fronteira pública | 1 | 0 / 0 | 9,353 | **Aprovado** |
| **3. Caixa-Preta (P3)** | `integration.blackbox.rv32c.CompressedProgramSpec` | Programa misto `integer-program.hex` no `Pipeline3` | 1 | 0 / 0 | 19,105 | **Aprovado** |
| **3. Privilegiada (P3)** | `integration.privileged.TrapHandlingSpec` | `CSR`, `ECALL`, `EBREAK`, `MRET`, `SRET` e *forwarding* CSR | 8 | 0 / 0 | 45,126 | **Aprovado** |
| **Diagnóstico** | `diagnostics.Rv32iHexTraceSpec` | Rastreamento ciclo a ciclo de `rv32i-add.hex` | 1 | 0 / 0 | 6,868 | **Aprovado** |
| **4. Integração P5** | `integration.pipeline5.CompressedProgramSpec` | `Pipeline5`: rejeição `MUL`, ordem de *commit* e cobertura | 3 | 0 / 0 | 20,705 | **Aprovado** |
| **5. Oráculo P5** | `integration.pipeline5.ExternalProgramSpec` | `Pipeline5`: execução `.hex` externo e *trace* diferencial | 1 | 0 / 0 | 8,112 | **Aprovado** |
| **5. Oráculo P5** | `integration.pipeline5.Act4Spec` | `Pipeline5`: carregador ELF32 (`externalMemory = true`) | 1 | 0 / 0 | 1,519 | **Aprovado** |
| **Total Geral** | **20 Suítes de Verificação Automatizadas** | **Todos os Blocos e Pipelines (`Pipeline3` e `Pipeline5`)** | **102** | **0 / 0** | **430,678 s** | **100% OK** |

---

### 5.1.1 Análise dos Resultados da Verificação Unitária e Exaustiva (Camadas 1 e 2)

A análise detalhada das Camadas 1 e 2 na Tabela 5.1 evidencia três resultados técnicos fundamentais para a confiabilidade do `Pipeline5`:

1. **Conformidade Exaustiva de 100% no Descompressor `RV32C` (`RvcDecompressorSpec`):**
   A varredura completa das $2^{16} = 65.536$ entradas de 16 bits no módulo `RvcDecompressor` concluiu em 31,38 segundos (incluindo o tempo de elaboração FIRRTL e os 11 testes dirigidos) com **zero divergências (`mismatches == 0`)** em relação ao `RvcGoldenModel`. Isso comprova empiricamente que:
   - Todas as 27.646 codificações válidas de instruções comprimidas inteiras e `HINTs` nos Quadrantes 0, 1 e 2 expandem bit a bit para a instrução `RV32I` de 32 bits determinada pela especificação oficial (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html);
   - Todas as 37.890 codificações inválidas, reservadas ou pertencentes a extensões não implementadas (incluindo `0x0000`, `C.ADDI16SP`/`C.LUI` com imediato zero, `C.LWSP` com `rd = x0`, `C.JR` com `rs1 = x0`, deslocamentos e instruções `CA` de 64 bits com `bit 12 = 1`, ponto flutuante comprimido e todo o Quadrante 3) acionam rigorosamente `io.illegal = true.B` e forçam `io.inst_out = 0x00000013` (`NOP`).
2. **Validação da Máquina de Busca Desalinhada sob Cruzamento de Palavra (`InstructionFetchSpec`):**
   Os resultados de `InstructionFetchSpec` confirmam que o buffer de palavra (`word`, `wordAddress`, `wordValid`) no estágio de busca opera sem *hazards* estruturais durante transições mistas de `16 → 32 → 32 → 16` bits. Verifica-se que duas instruções consecutivas de 32 bits desalinhadas (`PC = 2` e `PC = 6`), iniciadas após uma única instrução comprimida de 16 bits (`PC = 0`), são recompostas em ciclos consecutivos (`valid = true.B`) concatenando os 16 bits superiores retidos no buffer com os 16 bits inferiores lidos do endereço seguinte (`alignedPc + 4`), e que a meia-palavra superior residual em `PC = 10` é consumida diretamente do buffer com `memoryReadEnable = false.B`.
3. **Coerência dos Blocos de Execução, Decodificação e Memória (`ULATest`, `ControllerSpec`, `ImmGenTest`, `RegisterFileTest`, `MemoriasTest`):**
   Os testes unitários confirmam a ausência de erros de extensão de sinal nos cinco formatos de imediato (`I`, `S`, `B`, `U`, `J`), a proteção estrita do registrador `x0` contra escritas síncronas e a integridade da memória de dados *little-endian* em leituras e escritas parciais de 8, 16 e 32 bits.

---

## 5.2 Análise da Execução Mista no `Pipeline5` e Cobertura Funcional Observada

A validação integrada do núcleo de cinco estágios **`Pipeline5`** (`FetchStage`, `DecodeStage`, `ExecuteStage`, `MemoryStage` e `WritebackStage`) por meio das suítes `pipeline5.CompressedProgramSpec` e `pipeline5.ExternalProgramSpec` comprova a corretude da interação temporal entre as quatro fronteiras registradas (`IF/ID`, `ID/EX`, `EX/MEM` e `MEM/WB`).

### 5.2.1 Verificação dos Registradores Arquiteturais e Proteção de Caminho Descartado (*Flush Canary*)

Durante a execução da imagem mista `src/test/resources/rv32c/integer-program.hex` no `Pipeline5`, o núcleo processa uma sequência intercalada de instruções comprimidas de 16 bits e instruções nativas de 32 bits até aposentar a escrita do marcador de término `x31 = 1` no estágio `WB` (dentro do limite estrito de 256 ciclos). A Tabela 5.2 apresenta a comparação entre os valores finais esperados e os valores efetivamente coletados nas portas públicas `writebackEnable`, `writebackRd` e `writebackData` do `Pipeline5`.

**Tabela 5.2 — Estado arquitetural final verificado nas portas públicas de *writeback* do `Pipeline5` após a execução do programa misto `integer-program.hex`.**

| Registrador (`rd`) | Nome ABI | Valor Esperado (Com Sinal) | Valor Hexadecimal de 32 Bits (`writebackData`) | Valor Observado no `Pipeline5` | Mecanismos Microarquiteturais Exercitados para Produzir o Valor |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **`x1`** | `ra` | `126` | `0x0000007E` | `0x0000007E` | Gravação dinâmica de retorno **`PC + 2`** por `C.JAL` e **`C.JALR`** no `ExecuteStage`. |
| **`x2`** | `sp` | `144` | `0x00000090` | `0x00000090` | Inicialização de pilha e ajuste por **`C.ADDI16SP`** com *forwarding* `EX/MEM → EX`. |
| **`x8`** | `s0` | `132` | `0x00000084` | `0x00000084` | Expansão de registrador compacto (`r' = 0`) em **`C.ADDI4SPN`** relativo a `x2` (`sp`). |
| **`x9`** | `s1` | `-5` | `0xFFFFFFFB` | `0xFFFFFFFB` | Carregamento de imediato negativo com extensão de sinal via **`C.LI`** e escrita/leitura **`C.SW`/`C.LW`**. |
| **`x10`** | `a0` | `-4096` | `0xFFFFF000` | `0xFFFFF000` | Carregamento de imediato alto negativo via **`C.LUI`** (`WritebackSel.IMM`). |
| **`x11`** | `a1` | `-5` | `0xFFFFFFFB` | `0xFFFFFFFB` | Leitura de memória **`C.LW`** seguida de consumo dependente (*load-use hazard*). |
| **`x12`** | `a2` | `3` | `0x00000003` | `0x00000003` | Cadeia de deslocamentos e máscara lógica (**`C.SLLI`**, **`C.SRLI`**, **`C.SRAI`**, **`C.ANDI`**). |
| **`x14`** | `a4` | `6` | `0x00000006` | `0x00000006` | Operações aritméticas e lógicas formato `CA` (**`C.SUB`**, **`C.XOR`**, **`C.OR`**, **`C.AND`**) com *forwarding*. |
| **`x15`** | `a5` | `1` | `0x00000001` | `0x00000001` | Desvios condicionais **`C.BEQZ`** e **`C.BNEZ`** avaliados sobre operandos encaminhados em `EX`. |
| **`x16`** | `a6` | `102` | `0x00000066` | `0x00000066` | Movimentação e soma formato `CR` (**`C.MV`**, **`C.ADD`**) e acesso à pilha **`C.SWSP`/`C.LWSP`**. |
| **`x20`** | `s4` | `2` | `0x00000002` | `0x00000002` | Instrução de 32 bits desalinhada (*cross-word*) executada após salto **`C.J`**. |
| **`x21`** | `s5` | `1` | `0x00000001` | `0x00000001` | Execução após salto **`C.JAL`** e verificação de *hint* / **`C.NOP`**. |
| **`x22`** | `s6` | `3` | `0x00000003` | `0x00000003` | Salto indireto via registrador **`C.JR`** com limpeza do bit 0 e *flush* do pipeline. |
| **`x23`** | `s7` | `3` | `0x00000003` | `0x00000003` | Salto indireto com ligação **`C.JALR`** e encaminhamento de registrador alvo para `EX`. |
| **`x30`** | `t5` | **Ausente** | *(Nenhuma escrita)* | **Ausente (`None`)** | **Canário de *Flush*:** Posicionado nas sombras de todos os desvios/saltos tomados; comprova que `IF/ID` e `ID/EX` foram invalidados a tempo. |
| **`x31`** | `t6` | `1` | `0x00000001` | `0x00000001` | Marcador final de conclusão do programa em ordem. |

A ausência absoluta de escritas no registrador canário `x30` durante toda a simulação é uma evidência microarquitetural particularmente forte: no `integer-program.hex`, cada instrução de desvio tomado (`C.BEQZ`, `C.BNEZ`, `BEQ`, `BNE`) e cada salto (`C.J`, `C.JAL`, `C.JR`, `C.JALR`) é imediatamente sucedido na memória estática por uma instrução `addi x30, x0, <codigo_erro>`. Como a resolução de desvios no `Pipeline5` ocorre no estágio `EX` (Estágio 3), essas instruções `addi x30, ...` chegam a ser buscadas no estágio `IF` e a ingressar no estágio `ID`. O fato de `x30` jamais aparecer na porta `writebackRd` comprova que os sinais `fetch.io.redirect.valid` e `decode.io.flush` limpam de maneira atômica os bits `valid` de `IF/ID` e `ID/EX` antes que qualquer instrução especulativa alcance os estágios `MEM` ou `WB`.

---

### 5.2.2 Análise das Métricas de Cobertura Funcional (`target/pipeline5-functional-coverage.tsv`)

A Tabela 5.3 apresenta a distribuição quantitativa completa dos eventos de aposentadoria e parada coletados automaticamente no arquivo `target/pipeline5-functional-coverage.tsv` durante a execução do programa misto no `Pipeline5`.

**Tabela 5.3 — Relatório de cobertura funcional observada do `Pipeline5` (`target/pipeline5-functional-coverage.tsv`).**

| Categoria do Coverpoint | Nome do Ponto (`point`) | Contagem (`hits`) | Proporção Relativa | Interpretação e Evidência Microarquitetural |
| :--- | :--- | :---: | :---: | :--- |
| **Comprimento e Alinhamento de Busca** | `16-bit commit` | **29** | 69,05% dos commits | 29 instruções comprimidas (`RV32C`) buscadas, descomprimidas em `IF` e aposentadas em `WB` com incremento `PC + 2`. |
| | `32-bit commit` | **13** | 30,95% dos commits | 13 instruções base de 32 bits (`RV32I`) aposentadas em `WB` com incremento `PC + 4`. |
| | `cross-word commit` | **8** | **61,54% das instr. 32b** (19,05% do total) | 8 das 13 instruções de 32 bits iniciaram em endereços desalinhados (`pc % 4 == 2`), exigindo recomposição entre duas palavras pelo buffer do `InstructionFetch`. |
| **Intertravamento de Dados** | `load-use stall` | **2** | 2 ciclos de bolha | 2 ocorrências reais de dependência imediata pós-`LOAD` (`C.LW` / `C.LWSP`), congelando `IF` por 1 ciclo, inserindo bolha em `ID/EX` e encaminhando via `MEM/WB → EX`. |
| **Distribuição por Opcode Aposentado (Total = 42 commits)** | `opcode 0x03` (`LOAD`) | **2** | 4,76% | 2 leituras de memória (`C.LW` e `C.LWSP` expandidas para `LW`) aposentadas com sucesso. |
| | `opcode 0x13` (`OP-IMM`) | **23** | 54,76% | 23 instruções imediatas (`ADDI`, `C.LI`, `C.ADDI`, `C.ADDI4SPN`, `C.ADDI16SP`, `C.SLLI`, `C.SRLI`, `C.SRAI`, `C.ANDI`, `C.NOP`, `HINT`) aposentadas. |
| | `opcode 0x23` (`STORE`) | **2** | 4,76% | 2 escritas em memória (`C.SW` e `C.SWSP` expandidas para `SW`) aposentadas em `WB` (`commitValid = true`, `writebackEnable = false`). |
| | `opcode 0x33` (`OP`) | **6** | 14,29% | 6 operações registrador-registrador (`C.SUB`, `C.XOR`, `C.OR`, `C.AND`, `C.MV`, `C.ADD`) aposentadas. |
| | `opcode 0x37` (`LUI`) | **1** | 2,38% | 1 instrução `C.LUI` expandida para `LUI` aposentada. |
| | `opcode 0x63` (`BRANCH`) | **4** | 9,52% | 4 desvios condicionais (`C.BEQZ` e `C.BNEZ` tomados e não tomados) aposentados. |
| | `opcode 0x67` (`JALR`) | **2** | 4,76% | 2 saltos indiretos (`C.JR` e `C.JALR`) aposentados com gravação de retorno `PC + 2`. |
| | `opcode 0x6f` (`JAL`) | **2** | 4,76% | 2 saltos relativos (`C.J` e `C.JAL`) aposentados com gravação de retorno `PC + 2`. |

A soma das contagens por `opcode` na Tabela 5.3 ($2 + 23 + 2 + 6 + 1 + 4 + 2 + 2 = 42$) coincide exatamente com a soma dos comprimentos de instrução aposentados ($29\text{ de 16 bits} + 13\text{ de 32 bits} = 42\text{ commits}$). Essa igualdade atesta a integridade do contador de aposentadoria do `WritebackStage`: toda instrução válida é contabilizada exatamente uma vez quando atinge o quinto estágio, independentemente de realizar ou não escrita no banco de registradores.

---

## 5.3 Resultados da Elaboração de RTL (Verilog) e Preservação da Hierarquia Modular

A execução do ponto de entrada de síntese `Pipeline5Main` (`sbt "runMain riscv.core.pipeline.pipeline5.Pipeline5Main --target-dir target/ci-verilog"`) elabora a descrição em Chisel através do compilador FIRRTL (IZRAELEVITZ et al., 2017 — https://ieeexplore.ieee.org/document/8203780), gerando os três artefatos de saída no diretório `target/ci-verilog/`:
1. **`Pipeline5.fir` (724.051 bytes):** Representação intermediária `High FIRRTL` contendo a estrutura tipada dos pacotes e memórias;
2. **`Pipeline5.anno.json` (193 bytes):** Metadados de anotação das passagens do compilador FIRRTL;
3. **`Pipeline5.v` (9.736.073 bytes / 108.720 linhas de código Verilog IEEE 1364):** Netlist RTL sintetizável completa do processador com memórias internas de 1024 palavras ($4096\text{ bytes}$) elaboradas e inicializadas. *(Nota: O volume de linhas do arquivo `.v` decorre diretamente da inicialização explícita sob reset dos 4.096 registradores de 8 bits da `DataMemory` e das 1.024 palavras da `InstructionMemory` quando `externalMemory = false`; os módulos lógicos dos cinco estágios e da ULA são extremamente enxutos).*

A inspeção do artefato `target/ci-verilog/hierarchy.html`, gerado automaticamente pelo script `scripts/pipeline5-diagram.py` a partir da análise sintática do arquivo `Pipeline5.v`, comprova que o compilador Chisel/FIRRTL preservou sem achatamento indesejado todos os 12 módulos projetados na arquitetura, reproduzindo no Verilog exatamente a árvore hierárquica de engenharia:

```text
Pipeline5 (module Pipeline5)
├── fetch (module FetchStage)
│   └── fetch (module InstructionFetch)
│       └── [RvcDecompressor inline / combinacional + InstructionMemory]
├── decode (module DecodeStage)
│   ├── regFile (module RegisterFile)
│   ├── immGen (module ImmGen)
│   └── controller (module Controller)
├── execute (module ExecuteStage)
│   └── ula (module ULA)
├── memory (module MemoryStage)
│   └── dataMem (module DataMemory)
└── writeback (module WritebackStage)
```

Essa correspondência 1-para-1 entre as classes Scala/Chisel e os módulos Verilog gerados permite que ferramentas de síntese lógica e análise estática de tempo (*Static Timing Analysis* — STA) reportem a área ocupada (LUTs e *Flip-Flops*) e a folga de tempo (*slack*) separadamente para cada um dos cinco estágios do pipeline.

---

## 5.4 Discussão Crítica: Alcance das Evidências, Limitações e Ameaças à Validade

Em um trabalho acadêmico de engenharia de computação, é fundamental distinguir com transparência o que os resultados experimentais provam matematicamente ou empiricamente daquilo que permanece como limitação de escopo ou oportunidade de extensão futura:

1. **Força da Evidência por Camada (Prova Exaustiva vs. Verificação por Amostragem):**
   - Para o módulo **`RvcDecompressor`**, o resultado obtido em `RvcDecompressorSpec` constitui uma **prova exaustiva de domínio completo**: como o circuito não possui estado interno (`RawModule`) e todas as $2^{16} = 65.536$ entradas possíveis foram verificadas contra o `RvcGoldenModel`, não existem combinações de 16 bits não testadas nesse bloco.
   - Para o **pipeline completo de cinco estágios (`Pipeline5`)**, cujo estado sequencial abrange o `PC`, o buffer de busca, os quatro pacotes de fronteira, os 32 registradores e a memória de dados, os testes dirigidos, o programa misto `integer-program.hex` e a co-simulação com o `Spike` constituem **evidência empírica de conformidade funcional nos cenários exercitados**, mas não equivalem a uma prova formal exaustiva sobre sequências arbitrárias de comprimento infinito (YOSYSHQ, 2024 — https://github.com/YosysHQ/riscv-formal).
2. **Nomenclatura Rigorosa do Conjunto de Instruções (`RV32I + Zca` Não-Privilegiado):**
   Conforme verificado na Seção 3.1.2 e confirmado pelos testes de `pipeline5.CompressedProgramSpec`, o `Pipeline5` exclui deliberadamente o modo privilegiado (`CSR`, `CLINT`, `MRET`, `SRET`) e classifica o `Opcode.SYSTEM` (`0x73`) como instrução ilegal (`io.illegal = true`). Como a especificação da extensão comprimida `C` inclui a instrução `C.EBREAK` (`0x9002`), que o `RvcDecompressor` traduz corretamente para `EBREAK` (`0x00100073`), essa instrução é interceptada como ilegal no `DecodeStage` do `Pipeline5` em vez de gerar uma exceção de *breakpoint*. Portanto, a declaração técnica precisa adotada nesta monografia é que o `Pipeline5` implementa **o conjunto base não-privilegiado `RV32I` aliado ao conjunto de instruções comprimidas inteiras `RV32C`/`Zca`, tratando instruções de sistema (`ECALL`, `EBREAK` e `C.EBREAK`) e extensões `M`/`A` como ilegais por contrato arquitetural**.
3. **Acoplamento Atual do Adaptador `Rv32iBlackBox` e Execução Local da Suíte `ACT4`:**
   - Na versão atual do código-fonte, as 46 verificações individuais de instruções `RV32I` (`Rv32iArithmeticSpec`, `Rv32iControlSpec`, `Rv32iMemorySpec`) e os 3 testes de `CompressedPipelineSpec` instanciam o adaptador `Rv32iBlackBox` (`src/test/scala/riscv/integration/pipeline3/support/Rv32iBench.scala`), que herda por padrão de `Pipeline3`. Embora os submódulos internos (`ULA`, `Controller`, `ImmGen`, `RegisterFile`, `DataMemory`, `InstructionFetch` e `RvcDecompressor`) sejam exatamente os mesmos módulos Chisel utilizados pelo `Pipeline5`, conectar o `Rv32iBench` diretamente ao `Pipeline5` é uma melhoria imediata que amplia a contagem de testes de integração direta sobre os cinco estágios sem exigir alteração na interface pública.
   - Similarmente, o carregador ELF32 `Act4Spec.scala` e o perfil `config/act4/pipeline5-rv32i/` estão integralmente implementados e validados estruturalmente, dependendo apenas da presença externa do compilador cruzado `riscv32-unknown-elf-gcc` / `riscv64-unknown-elf-gcc` e do simulador `sail_riscv_sim` no ambiente do sistema operacional para gerar o manifesto de ELFs da suíte oficial `ACT4` (https://github.com/riscv/riscv-arch-test).
4. **Hipótese de Memória Combinacional e Ausência de Síntese Física em FPGA neste Escopo:**
   Tanto as memórias internas (`InstructionMemory` e `DataMemory`) quanto as portas do modo `externalMemory = true` operam sob protocolo combinacional de latência zero (o dado lido é disponibilizado no mesmo ciclo em que o endereço é apresentado, sem sinais de *handshake* `ready`/`valid`). Essa hipótese é padrão em modelos RTL acadêmicos (como o *Sodor* e o *DINO CPU* — https://github.com/ucb-bar/riscv-sodor e https://github.com/jlpteaching/dinocpu), mas implica que a futura conexão a memórias SRAM síncronas (*Block RAMs* de FPGA com 1 ciclo de latência de leitura) ou caches com *misses* variáveis exigirá a introdução de um sinal de espera de memória (`memStall`) conectado aos registradores de fronteira. Por fim, a validação RTL neste trabalho encerra-se na geração e verificação estrutural do código Verilog sintetizável (`Pipeline5.v`) e de sua hierarquia (`hierarchy.html`), ficando a caracterização física de área (LUTs/FFs) e frequência máxima ($F_{\max}$) em placa FPGA específica reservada para trabalhos futuros.
