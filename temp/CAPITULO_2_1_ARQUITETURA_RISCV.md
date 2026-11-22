# Capítulo 2 — Fundamentação Teórica

## 2.1 A Arquitetura do Conjunto de Instruções RISC-V

A arquitetura de conjunto de instruções (*Instruction Set Architecture* — ISA) **RISC-V** foi originalmente concebida em 2010 no *Parallel Computing Laboratory* (Par Lab) da Universidade da Califórnia em Berkeley sob a liderança de Krste Asanović, David A. Patterson, Andrew Waterman e Yunsup Lee (WATERMAN et al., 2014 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-54.pdf; WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.pdf). Diferentemente de arquiteturas comerciais precedentes que acumularam décadas de retrocompatibilidade incremental ou artefatos específicos de uma única geração tecnológica — tais como o *branch delay slot* do MIPS, as janelas de registradores (*register windows*) do SPARC ou os sinalizadores de condição implícitos (*condition codes* / `NZCV`) do ARM e do x86 —, o RISC-V foi projetado a partir de uma base limpa (*clean-slate design*) orientada por três axiomas de engenharia de computadores (ASANOVIĆ; PATTERSON, 2014 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-146.pdf; PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6):

1. **Modularidade Estrita sobre uma Base Inteira Congelada:** A especificação divide-se em um conjunto base inteiro obrigatório mínimo (`RV32I`, `RV64I` ou `RV32E`), que nunca é redefinido ou invalidado, acrescido de extensões opcionais ortogonais padronizadas (`M` para multiplicação e divisão inteira, `A` para operações atômicas de memória, `F` e `D` para ponto flutuante IEEE 754, `C` / `Zc*` para instruções comprimidas de 16 bits, `Zicsr` para registradores de controle e estado, entre outras) (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/).
2. **Separação entre Especificação Não-Privilegiada e Privilegiada:** O modelo visível às aplicações de usuário (*Volume I: Unprivileged ISA* — https://docs.riscv.org/reference/isa/unpriv/) é completamente desacoplado da arquitetura de sistema operacional, virtualização e tratamento de interrupções (*Volume II: Privileged Architecture* — https://docs.riscv.org/reference/isa/priv/), permitindo que um núcleo embarcado implemente apenas o modelo de execução necessário ao seu domínio.
3. **Simplicidade de Decodificação e Ortogonalidade Microarquitetural:** A codificação binária das instruções prioriza a redução de lógica combinacional no caminho crítico dos estágios de busca e decodificação, viabilizando desde microcontroladores *single-issue* em ordem de baixíssimo consumo até processadores superescalares com execução fora de ordem (*out-of-order*) (WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.html).

---

### 2.1.1 O Conjunto Base Inteiro de 32 Bits (`RV32I`)

O conjunto **`RV32I`** constitui a base inteira de 32 bits da arquitetura RISC-V (`XLEN = 32`), sendo suficiente para servir como alvo completo de compiladores modernos (como GCC e LLVM/Clang) e suportar sistemas operacionais por meio de emulação em software de operações mais complexas (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/rv32.html).

#### Estado Arquitetural e Convenções da ABI

O estado arquitetural não-privilegiado visível ao programador no `RV32I` consiste em:
- **Um Contador de Programa (`pc`)** de 32 bits (`XLEN = 32`), que armazena o endereço em bytes da instrução atualmente em execução;
- **Trinta e dois registradores inteiros de propósito geral (`x0` a `x31`)**, cada um com largura de 32 bits. O registrador **`x0`** (`zero`) é conectado fisicamente à constante zero em hardware: leituras de `x0` sempre produzem `0x00000000` e escritas direcionadas a `x0` são descartadas sem efeito arquitetural.

Essa decisão de dedicar `x0` à constante nula simplifica significativamente o conjunto de instruções, pois permite sintetizar dezenas de pseudo-instruções comuns — tais como movimentação entre registradores (`mv rd, rs1` $\equiv$ `addi rd, rs1, 0`), operação nula (`nop` $\equiv$ `addi x0, x0, 0`), negação lógica (`not rd, rs1` $\equiv$ `xori rd, rs1, -1`) e saltos incondicionais sem salvamento de retorno (`j offset` $\equiv$ `jal x0, offset`) — sem acrescentar novos *opcodes* ao decodificador de hardware (WATERMAN et al., 2014 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-54.pdf).

Embora todos os registradores `x1` a `x31` sejam simétricos e intercambiáveis na base `RV32I` (com exceção da extensão comprimida `C`, que atribui papéis especiais a `x1`, `x2` e à faixa `x8`–`x15`), a Interface Binária de Aplicação padrão (*RISC-V Calling Convention / ABI* — https://github.com/riscv-non-isa/riscv-elf-psabi-doc) estabelece atribuições semânticas e regras de preservação entre chamadas de função, conforme sintetizado na Tabela 2.1.

**Tabela 2.1 — Banco de registradores inteiros do `RV32I`, nomes simbólicos na ABI e regras de preservação.**

| Registrador | Nome ABI | Papel na Convenção de Chamada | Preservação (*Saver*) | Relevância Especial na Microarquitetura (`RV32I + C`) |
| :---: | :---: | :--- | :---: | :--- |
| **`x0`** | `zero` | Constante zero fixada em hardware | — (Imutável) | Ignorado pela unidade de *forwarding* e *load-use stall*; destino de `NOP` e `HINTs`. |
| **`x1`** | `ra` | Endereço de retorno (*Return Address*) | *Caller-saved* | Destino implícito das instruções comprimidas de salto com ligação (`C.JAL` e `C.JALR`). |
| **`x2`** | `sp` | Ponteiro de pilha (*Stack Pointer*) | *Callee-saved* | Base implícita de `C.ADDI4SPN`, `C.ADDI16SP`, `C.LWSP` e `C.SWSP`. |
| **`x3`** | `gp` | Ponteiro global (*Global Pointer*) | — | Otimização de acesso a variáveis estáticas globais pelo *linker*. |
| **`x4`** | `tp` | Ponteiro de *thread* (*Thread Pointer*) | — | Armazenamento local de *thread* (*Thread-Local Storage* — TLS). |
| **`x5` – `x7`** | `t0` – `t2` | Registradores temporários | *Caller-saved* | `x5` pode atuar como registrador de ligação alternativo (*alternate link register*). |
| **`x8`** | `s0` / `fp` | Registrador salvo 0 / Ponteiro de quadro (*Frame Pointer*) | *Callee-saved* | Mapeado pelo índice compacto de 3 bits `r' = 3'b000` na extensão `RV32C`. |
| **`x9`** | `s1` | Registrador salvo 1 | *Callee-saved* | Mapeado pelo índice compacto de 3 bits `r' = 3'b001` na extensão `RV32C`. |
| **`x10` – `x11`** | `a0` – `a1` | Argumentos de função 0–1 e valores de retorno | *Caller-saved* | Mapeados pelos índices compactos `r' = 3'b010` e `3'b011` na extensão `RV32C`. |
| **`x12` – `x15`** | `a2` – `a5` | Argumentos de função 2–5 | *Caller-saved* | Mapeados pelos índices compactos `r' = 3'b100` a `3'b111` na extensão `RV32C`. |
| **`x16` – `x17`** | `a6` – `a7` | Argumentos de função 6–7 | *Caller-saved* | Acessíveis em instruções `RV32I` de 32 bits e formatos `CR`/`CI`/`CSS` de 16 bits. |
| **`x18` – `x27`** | `s2` – `s11` | Registradores salvos 2–11 | *Callee-saved* | Acessíveis em instruções `RV32I` de 32 bits e formatos `CR`/`CI`/`CSS` de 16 bits. |
| **`x28` – `x31`** | `t3` – `t6` | Registradores temporários 3–6 | *Caller-saved* | No arcabouço de testes deste projeto, `x30` atua como canário de *flush* e `x31` como marcador de término. |

#### Os Seis Formatos de Codificação e a Extração de Imediatos

No conjunto `RV32I` puro, o comprimento máximo e único das instruções é `ILEN = 32` bits e o requisito de alinhamento de endereço na memória de instruções é `IALIGN = 32` bits (4 bytes), de modo que os dois bits menos significativos de qualquer endereço válido de instrução são nulos (`pc[1:0] == 2'b00`) (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/rv32.html). Todas as instruções de 32 bits possuem os dois bits menos significativos do campo `opcode` fixados em `inst[1:0] == 2'b11` (e `inst[4:2] != 3'b111`).

A codificação das instruções `RV32I` distribui-se em quatro formatos principais (`R`, `I`, `S`, `U`) e duas variantes de alinhamento de imediato em múltiplos de 2 bytes (`B` e `J`), conforme detalhado na Tabela 2.2.

**Tabela 2.2 — Estrutura de bits dos seis formatos de instrução de 32 bits do conjunto `RV32I`.**

| Formato | Bits `[31:25]` | Bits `[24:20]` | Bits `[19:15]` | Bits `[14:12]` | Bits `[11:7]` | Bits `[6:0]` | Construção do Imediato de 32 Bits Estendido com Sinal (`ImmGen`) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Tipo-R** | `funct7[6:0]` | `rs2[4:0]` | `rs1[4:0]` | `funct3[2:0]` | `rd[4:0]` | `opcode[6:0]` | Não possui imediato (padrão `0x00000000`). |
| **Tipo-I** | `imm[11:0]` *(bits 31:20)* | *(cont. `imm`)* | `rs1[4:0]` | `funct3[2:0]` | `rd[4:0]` | `opcode[6:0]` | `{{20{inst[31]}}, inst[31:20]}` |
| **Tipo-S** | `imm[11:5]` | `rs2[4:0]` | `rs1[4:0]` | `funct3[2:0]` | `imm[4:0]` | `opcode[6:0]` | `{{20{inst[31]}}, inst[31:25], inst[11:7]}` |
| **Tipo-B** | `imm[12\|10:5]` | `rs2[4:0]` | `rs1[4:0]` | `funct3[2:0]` | `imm[4:1\|11]` | `opcode[6:0]` | `{{19{inst[31]}}, inst[31], inst[7], inst[30:25], inst[11:8], 1'b0}` |
| **Tipo-U** | `imm[31:12]` *(bits 31:12)* | *(cont. `imm`)* | *(cont. `imm`)* | *(cont. `imm`)* | `rd[4:0]` | `opcode[6:0]` | `{inst[31:12], 12'b0}` |
| **Tipo-J** | `imm[20\|10:1\|11\|19:12]` | *(cont. `imm`)* | *(cont. `imm`)* | *(cont. `imm`)* | `rd[4:0]` | `opcode[6:0]` | `{{11{inst[31]}}, inst[31], inst[19:12], inst[20], inst[30:21], 1'b0}` |

Duas propriedades de engenharia de hardware merecem destaque na Tabela 2.2 (WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.pdf):
1. **Invariância Posicional dos Especificadores de Registradores:** Os campos `rs1` (`[19:15]`), `rs2` (`[24:20]`) e `rd` (`[11:7]`) jamais mudam de posição entre os formatos que os utilizam. Isso permite que o estágio de decodificação (`ID`) enderece as portas de leitura do banco de registradores (`RegisterFile`) e a lógica de detecção de conflitos (*hazards*) imediatamente ao receber a palavra da instrução, em paralelo à decodificação do `opcode`.
2. **Posição Fixa do Bit de Sinal e Alinhamento de Fatias de Imediatos:** Em todos os formatos que possuem imediato (`I`, `S`, `B`, `U`, `J`), o bit de sinal do imediato está sempre localizado no bit mais significativo da instrução (`inst[31]`), de modo que o *fan-out* da extensão de sinal pode ser acionado antes mesmo de se conhecer o formato da instrução. Adicionalmente, os formatos `B` e `J` permutam seus bits em relação aos formatos `S` e `U` para que cada bit do imediato (como `imm[10:5]` em `[30:25]` ou `imm[19:12]` em `[19:12]`) permaneça na mesma posição física da instrução sempre que possível, reduzindo drasticamente o número de entradas nos multiplexadores do gerador de imediatos (`ImmGen`). Note-se ainda que nos formatos de desvio (`B`) e salto relativo (`J`), o bit menos significativo `imm[0]` é implicitamente zero (pois todos os alvos de instrução no RISC-V, mesmo com a extensão comprimida `C`, são múltiplos de 2 bytes), ampliando o alcance do deslocamento relativo pela metade sem gastar bits adicionais na palavra de instrução.

#### Taxonomia Funcional das Instruções `RV32I`

O conjunto base `RV32I` compreende 37 instruções não-privilegiadas de computação, controle e memória (além das instruções de sincronização e chamada de ambiente `FENCE`, `ECALL` e `EBREAK`, totalizando 40 mnemônicos na especificação base), organizadas em quatro grupos funcionais (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/rv32.html):

1. **Instruções Computacionais Inteiras (`OP-IMM`, `OP`, `LUI`, `AUIPC` — 21 instruções):**
   - *Operações Registrador-Imediato (`opcode = 7'b0010011`, Tipo-I):* `ADDI` soma um imediato de 12 bits com sinal ao registrador `rs1` (ignorando transbordo aritmético, já que toda a aritmética `RV32I` é modular em complemento de dois de 32 bits). `SLTI` (*Set Less Than Immediate*) e `SLTIU` gravam `1` em `rd` se `rs1` for estritamente menor que o imediato estendido com sinal (comparação com sinal em `SLTI` e sem sinal em `SLTIU`, respectivamente) e `0` caso contrário. `ANDI`, `ORI` e `XORI` executam operações lógicas bit a bit. Os deslocamentos por constante imediata `SLLI` (*Shift Left Logical Immediate*), `SRLI` (*Shift Right Logical Immediate*) e `SRAI` (*Shift Right Arithmetic Immediate*) deslocam `rs1` pela quantidade `shamt = inst[24:20]` (0 a 31 bits), utilizando o bit `inst[30]` (`funct7 = 7'b0100000`) para distinguir o preenchimento com zeros (`SRLI`) da replicação do bit de sinal (`SRAI`).
   - *Operações Registrador-Registrador (`opcode = 7'b0110011`, Tipo-R):* `ADD` e `SUB` (diferenciados por `funct7 = 7'b0000000` versus `7'b0100000`), as comparações `SLT` e `SLTU`, as operações lógicas `AND`, `OR` e `XOR`, e os deslocamentos variáveis `SLL`, `SRL` e `SRA` (nos quais apenas os 5 bits menos significativos do registrador `rs2[4:0]` determinam o deslocamento).
   - *Construção de Constantes e Endereços de 32 Bits (`Tipo-U`):* `LUI` (*Load Upper Immediate*, `opcode = 7'b0110111`) posiciona um imediato de 20 bits nos bits `[31:12]` de `rd` e preenche os 12 bits inferiores com zeros, permitindo sintetizar qualquer constante de 32 bits em par com um `ADDI`. `AUIPC` (*Add Upper Immediate to PC*, `opcode = 7'b0010111`) soma esse mesmo deslocamento de 20 bits deslocado à esquerda ao endereço `PC` da própria instrução `AUIPC` e grava o resultado em `rd`, fornecendo a base para código independente de posição (*Position-Independent Code* — PIC).
2. **Instruções de Transferência de Controle (`JAL`, `JALR`, `BRANCH` — 8 instruções):**
   - *Saltos Incondicionais:* `JAL` (*Jump and Link*, `opcode = 7'b1101111`, Tipo-J) soma um deslocamento com sinal de 21 bits (múltiplo de 2 bytes, alcance de $\pm 1\text{ MiB}$) ao `PC` da instrução para formar o endereço-alvo e grava no registrador `rd` o endereço da instrução fisicamente seguinte ($\text{PC} + 4$ na codificação de 32 bits). `JALR` (*Jump and Link Register*, `opcode = 7'b1100111`, Tipo-I, `funct3 = 3'b000`) calcula o endereço-alvo somando o imediato de 12 bits com sinal ao registrador base `rs1` e **forçando o bit menos significativo do resultado para zero** ($\text{alvo} = (\text{rs1} + \text{imm}) \land \text{0xFFFFFFFE}$), gravando igualmente o endereço de retorno em `rd`.
   - *Desvios Condicionais (`opcode = 7'b1100011`, Tipo-B):* Diferentemente de arquiteturas baseadas em *flags* de estado, o RISC-V realiza a comparação entre dois registradores (`rs1` e `rs2`) e o desvio relativo ao `PC` (alcance de $\pm 4\text{ KiB}$ em múltiplos de 2 bytes) em uma única instrução atômica no estágio de execução (`EX`): igualdade (`BEQ`, `funct3 = 000`), desigualdade (`BNE`, `funct3 = 001`), menor que com sinal (`BLT`, `funct3 = 100`), maior ou igual com sinal (`BGE`, `funct3 = 101`), menor que sem sinal (`BLTU`, `funct3 = 110`) e maior ou igual sem sinal (`BGEU`, `funct3 = 111`).
3. **Instruções de Acesso à Memória (`LOAD`, `STORE` — 8 instruções):**
   O `RV32I` é uma arquitetura estritamente *load-store*: apenas instruções de leitura e escrita acessam a memória de dados, calculando o endereço efetivo em bytes pela soma $\text{rs1} + \text{imm}_{12\text{ bits}}$ em formato *little-endian*:
   - *Leituras (`opcode = 7'b0000011`, Tipo-I):* `LW` (*Load Word*, `funct3 = 010`) carrega 32 bits para `rd`; `LH` (`funct3 = 001`) e `LHU` (`funct3 = 101`) carregam 16 bits e os estendem para 32 bits com sinal ou com zeros, respectivamente; `LB` (`funct3 = 000`) e `LBU` (`funct3 = 100`) carregam 8 bits com extensão de sinal ou de zeros.
   - *Escritas (`opcode = 7'b0100011`, Tipo-S):* `SW` (`funct3 = 010`), `SH` (`funct3 = 001`) e `SB` (`funct3 = 000`) copiam os 32, 16 ou 8 bits menos significativos do registrador fonte `rs2` para a memória de dados.
4. **Ordenação de Memória e Instruções de Sistema (`MISC-MEM`, `SYSTEM` — 3 instruções):**
   - `FENCE` (`opcode = 7'b0001111`, `funct3 = 000`) garante a ordenação visível entre acessos de memória e entrada/saída; em um processador *single-issue* em ordem com memória interna sem reordenação de acessos, sua execução arquitetural equivale legitimamente a uma operação nula (*no-op*) que se aposenta sem alterar registradores.
   - `ECALL` (`0x00000073`) e `EBREAK` (`0x00100073`), pertencentes ao `opcode = 7'b1110011` (`SYSTEM`), solicitam transferência para o ambiente de execução ou depurador; em um núcleo dedicado exclusivamente à execução não-privilegiada como o `Pipeline5`, tais instruções são interceptadas pelo decodificador e sinalizadas na porta `io.illegal` sem produzir efeitos colaterais no estado arquitetural.

---

### 2.1.2 A Extensão de Instruções Comprimidas (`RV32C` / `Zca`)

A extensão padrão **`C`** (*Compressed Instructions*, ratificada na versão 2.0 do manual não-privilegiado e recentemente fatorada na extensão **`Zca`** para representar especificamente o subconjunto de instruções comprimidas inteiras independentes de ponto flutuante) foi projetada para elevar a densidade de código do RISC-V a níveis competitivos ou superiores aos de arquiteturas CISC e de extensões como ARM Thumb-2, sem incorrer na complexidade de múltiplos modos de operação do processador (WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.pdf; RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html).

#### Filosofia de Projeto: Expansão Bijetiva 1-para-1 e Ausência de Modos de Estado

Diferentemente de arquiteturas históricas como o ARM7TDMI (no qual o processador precisava chavear um bit de estado interno via instrução `BX` para alternar entre o modo ARM de 32 bits e o modo Thumb de 16 bits), o RISC-V não possui bit de modo comprimido: **instruções de 16 bits e de 32 bits coexistem no mesmo fluxo de código e são distinguidas exclusivamente pelos dois bits menos significativos da própria meia-palavra buscada (`inst[1:0]`)** (WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.html):
- **`inst[1:0] == 2'b00` (Quadrante 0 — `Q0`):** Instrução comprimida de **16 bits** ($\text{comprimento} = 2\text{ bytes}$);
- **`inst[1:0] == 2'b01` (Quadrante 1 — `Q1`):** Instrução comprimida de **16 bits** ($\text{comprimento} = 2\text{ bytes}$);
- **`inst[1:0] == 2'b10` (Quadrante 2 — `Q2`):** Instrução comprimida de **16 bits** ($\text{comprimento} = 2\text{ bytes}$);
- **`inst[1:0] == 2'b11` (Quadrante 3 — `Q3`):** Prefixo de instrução base de **32 bits** ($\text{comprimento} = 4\text{ bytes}$, desde que `inst[4:2] != 3'b111`).

Além disso, a especificação `RV32C` impõe uma regra arquitetural rigorosa: **toda instrução comprimida válida de 16 bits expande-se, de forma determinística e sem estado, em uma única instrução canônica de 32 bits do conjunto base `RV32I`**. Essa decisão de engenharia permite que um processador em pipeline realize a descompressão inteiramente por meio de uma rede lógica combinacional no estágio de busca (`IF`), alimentando o estágio de decodificação (`ID`) sempre com instruções normalizadas de 32 bits e preservando intactos o `Controller`, o `ImmGen` e a `ULA`.

#### Os Nove Formatos de Codificação de 16 Bits e o Mapeamento Compacto de Registradores

Para acomodar código de operação, registradores e constantes imediatas em apenas 16 bits, a extensão `C` explora três mecanismos estatísticos observados em programas compilados (WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.pdf): (i) muitas operações sobrescrevem um dos próprios operandos fonte ($rd = rs1$); (ii) muitos acessos à memória e ajustes de quadro de função utilizam implicitamente o ponteiro de pilha (`x2`/`sp`), o endereço de retorno (`x1`/`ra`) ou o registrador zero (`x0`); e (iii) mais de 75% das referências a registradores concentradas pelo alocador do compilador recaem sobre um subconjunto de 8 registradores populares (`x8` a `x15`).

Com base nesses princípios, a especificação define **nove formatos de instrução comprimida de 16 bits** (`CR`, `CI`, `CSS`, `CIW`, `CL`, `CS`, `CA`, `CB` e `CJ`), detalhados na Tabela 2.3 (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html).

**Tabela 2.3 — Os nove formatos de codificação de 16 bits da extensão comprimida `RV32C` (`Zca`).**

| Formato | Significado | Estrutura dos Bits `[15:0]` | Especificadores de Registradores | Instruções `RV32C` Inteiras Representativas |
| :---: | :--- | :--- | :--- | :--- |
| **`CR`** | *Compressed Register* | `funct4[15:12] \| rd/rs1[11:7] \| rs2[6:2] \| op[1:0]` | 2 campos completos de 5 bits (`x0`–`x31`) | `C.JR`, `C.JALR`, `C.MV`, `C.ADD`, `C.EBREAK` |
| **`CI`** | *Compressed Immediate* | `funct3[15:13] \| imm[12] \| rd/rs1[11:7] \| imm[6:2] \| op[1:0]` | 1 campo completo de 5 bits (`x0`–`x31`) | `C.NOP`, `C.ADDI`, `C.LI`, `C.ADDI16SP`, `C.LUI`, `C.SLLI`, `C.LWSP` |
| **`CSS`** | *Stack-Relative Store* | `funct3[15:13] \| imm[12:7] \| rs2[6:2] \| op[1:0]` | `rs2` de 5 bits (`x0`–`x31`), base implícita `x2` (`sp`) | `C.SWSP` |
| **`CIW`** | *Wide Immediate* | `funct3[15:13] \| imm[12:5] \| rd'[4:2] \| op[1:0]` | `rd'` compacto de 3 bits (`x8`–`x15`), fonte `x2` (`sp`) | `C.ADDI4SPN` |
| **`CL`** | *Compressed Load* | `funct3[15:13] \| imm[12:10] \| rs1'[9:7] \| imm[6:5] \| rd'[4:2] \| op[1:0]` | `rs1'` e `rd'` compactos de 3 bits (`x8`–`x15`) | `C.LW` |
| **`CS`** | *Compressed Store* | `funct3[15:13] \| imm[12:10] \| rs1'[9:7] \| imm[6:5] \| rs2'[4:2] \| op[1:0]` | `rs1'` e `rs2'` compactos de 3 bits (`x8`–`x15`) | `C.SW` |
| **`CA`** | *Compressed Arithmetic* | `funct6[15:10] \| rd'/rs1'[9:7] \| funct2[6:5] \| rs2'[4:2] \| op[1:0]` | `rd'/rs1'` e `rs2'` compactos de 3 bits (`x8`–`x15`) | `C.SUB`, `C.XOR`, `C.OR`, `C.AND` |
| **`CB`** | *Branch / Bitwise-Shift* | `funct3[15:13] \| offset/imm[12:10] \| rs1'[9:7] \| offset/imm[6:2] \| op[1:0]` | `rs1'` compacto de 3 bits (`x8`–`x15`) | `C.BEQZ`, `C.BNEZ`, `C.SRLI`, `C.SRAI`, `C.ANDI` |
| **`CJ`** | *Compressed Jump* | `funct3[15:13] \| jump_target[12:2] \| op[1:0]` | Destino implícito `x0` (`C.J`) ou `x1`/`ra` (`C.JAL`) | `C.J`, `C.JAL` (exclusivo do RV32) |

Nos formatos que utilizam especificadores compactos de 3 bits (`rd'`, `rs1'`, `rs2'` nos bits `[4:2]` ou `[9:7]`), a tradução para o endereço de 5 bits do banco de registradores ocorre por simples concatenação do prefixo binário `2'b01` aos 3 bits do campo:

$$\text{expandReg}(r'_{2:0}) = \{2\text{'b01}, r'_{2:0}\} = 8 + r'_{2:0} \in \{x8, x9, \dots, x15\}$$

Observa-se ainda na Tabela 2.3 que os campos imediatos das instruções comprimidas são deliberadamente embaralhados (*scrambled*) para que os bits de maior ordem e os bits de sinal coincidam com as posições dos formatos de 32 bits (por exemplo, o bit de sinal de todos os imediatos com sinal na extensão `C` está invariavelmente no **bit 12** da meia-palavra) e são pré-escalados conforme o alinhamento natural da operação:
- Em `C.LW`, `C.SW`, `C.LWSP`, `C.SWSP` e `C.ADDI4SPN`, os imediatos sem sinal são **escalados por 4** (os dois bits menos significativos `imm[1:0]` são implicitamente `2'b00`), pois acessos à pilha e a palavras de 32 bits ocorrem em múltiplos de 4 bytes;
- Em `C.ADDI16SP`, o imediato com sinal é **escalado por 16** (`imm[3:0] = 4'b0000`), uma vez que a ABI do RISC-V mantém o ponteiro de pilha alinhado em blocos de 16 bytes;
- Em `C.BEQZ`, `C.BNEZ`, `C.J` e `C.JAL`, os deslocamentos de desvio e salto são **escalados por 2** (`imm[0] = 1'b0`), refletindo o alinhamento de instruções `IALIGN = 16` bits.

#### Codificações Reservadas (*Illegal*) versus Instruções *HINT*

Um ponto crítico para a corretude e segurança de um descompressor `RV32C` é a distinção rigorosa que a especificação faz entre **pontos de codificação reservados/ilegais** (que devem obrigatoriamente acionar o sinal de instrução ilegal `io.illegal = true`) e **instruções `HINT`** (dicas microarquiteturais que não alteram o estado arquitetural visível e devem ser executadas silenciosamente como `NOP`, com `io.illegal = false`) (RISC-V INTERNATIONAL, 2024 — https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html):

1. **Codificações Ilegais e Reservadas no `RV32C` (`Zca`):**
   - A meia-palavra inteiramente nula **`0x0000`** (`C.ADDI4SPN` com `nzuimm = 0`) é permanentemente definida como uma **instrução ilegal** pela arquitetura RISC-V, a fim de capturar rapidamente saltos acidentais para regiões de memória zeradas ou não inicializadas;
   - `C.ADDI16SP` (`op = 01`, `funct3 = 011`, `rd = x2`) com imediato `nzimm = 0` é reservado e ilegal;
   - `C.LUI` (`op = 01`, `funct3 = 011`, `rd != x0, x2`) com imediato `nzimm = 0` é reservado e ilegal;
   - `C.LWSP` (`op = 10`, `funct3 = 010`) com registrador destino `rd = x0` é reservado e ilegal;
   - `C.JR` (`op = 10`, `funct3 = 100`, `bit 12 = 0`, `rs2 = x0`) com registrador alvo `rs1 = x0` é reservado e ilegal;
   - No `RV32`, os deslocamentos comprimidos `C.SLLI`, `C.SRLI` e `C.SRAI` com o bit mais significativo do deslocamento ativo (`shamt[5] = inst[12] == 1`, que codificaria deslocamentos de 32 a 63 bits válidos apenas em `RV64`/`RV128`), bem como as instruções do formato `CA` com `inst[12] == 1` (`C.SUBW` e `C.ADDW` do `RV64`), são instruções não suportadas/reservadas e devem ser sinalizadas como ilegais;
   - Em um núcleo exclusivamente inteiro (`Zca`), todas as instruções comprimidas de ponto flutuante (`C.FLD`, `C.FLW`, `C.FSD`, `C.FSW` no Quadrante 0 e `C.FLDSP`, `C.FLWSP`, `C.FSDSP`, `C.FSWSP` no Quadrante 2) também são marcadas como ilegais.
2. **Codificações `HINT` Válidas (Mapeadas para `NOP` Silencioso):**
   - Codificações cujo efeito arquitetural seria escrever em `x0` ou somar/deslocar zero sem estarem marcadas como reservadas — tais como `C.NOP` com `nzimm != 0`, `C.ADDI` com `rd != x0` e `nzimm = 0`, `C.LI` com `rd = x0`, `C.LUI` com `rd = x0` e `nzimm != 0`, `C.MV` e `C.ADD` com `rd = x0` e `rs2 != x0`, e os deslocamentos `C.SLLI`, `C.SRLI` e `C.SRAI` com `shamt = 0` (ou `C.SLLI` com `rd = x0`) — são definidas pela especificação como `HINTs` válidos. O descompressor deve traduzi-las para a instrução canônica `NOP` (`addi x0, x0, 0` = `0x00000013`) mantendo `io.illegal = false`.

#### Implicações Microarquiteturais de `IALIGN = 16` sobre o Estágio de Busca e o Pipeline

A redução do parâmetro `IALIGN` de 32 para 16 bits altera profundamente o contrato entre o estágio de busca (`IF`) e os demais estágios do pipeline (WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.pdf):

$$\text{PC}_{\text{sequencial}} = \text{PC} + \text{length}, \quad \text{onde } \text{length} = \begin{cases} 2, & \text{se } \text{half}[1:0] \neq 2\text{'b11} \\ 4, & \text{se } \text{half}[1:0] = 2\text{'b11} \land \text{half}[4:2] \neq 3\text{'b111} \end{cases}$$

Como uma memória de instruções padrão de 32 bits é organizada em palavras alinhadas em múltiplos de 4 bytes ($\text{alignedPc} = \text{PC} \land \text{0xFFFFFFFC}$), o bit $\text{PC}[1]$ seleciona em qual metade da palavra de 32 bits a instrução atual se inicia:
- Quando $\text{PC}[1] = 0$, a instrução inicia na metade inferior (`word[15:0]`). Se for uma instrução comprimida ($\text{length} = 2$), a metade superior (`word[31:16]`) contém o início da próxima instrução sequencial ($\text{PC} + 2$) e pode ser retida em um registrador de buffer local na unidade de busca.
- Quando $\text{PC}[1] = 1$, a instrução inicia na metade superior (`word[31:16]`). Se seus dois bits inferiores forem `2'b11`, trata-se de uma **instrução de 32 bits que atravessa a fronteira entre duas palavras de memória (*cross-word instruction*)**: sua metade inferior (`inst[15:0]`) está em `word[31:16]` no endereço $\text{alignedPc}$, enquanto sua metade superior (`inst[31:16]`) está nos 16 bits inferiores da palavra seguinte, no endereço $\text{alignedPc} + 4$.

Consequentemente, um pipeline de cinco estágios que implemente `RV32I + RV32C` precisa (i) recompor transparentemente instruções de 32 bits desalinhadas no estágio `IF` antes de apresentá-las ao estágio `ID`, (ii) propagar o comprimento original da instrução ($\text{length} \in \{2, 4\}$) através dos pacotes registrados `IF/ID` e `ID/EX` para que o estágio `EX` calcule com exatidão o endereço de retorno $\text{PC} + \text{length}$ em instruções `JAL`, `JALR`, `C.JAL` e `C.JALR`, e (iii) invalidar de forma atômica o buffer de meia-palavra sempre que ocorrer um redirecionamento de fluxo (*flush*).
