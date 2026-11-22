# Capítulo 2 — Fundamentação Teórica

## 2.2 Organização de Processadores em Pipeline e Tratamento de Hazards

A técnica de *pipelining* constitui o método estrutural fundamental para explorar o paralelismo em nível de instrução (*Instruction-Level Parallelism* — ILP) em processadores digitais síncronos (HENNESSY; PATTERSON, 2019 — https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1; PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6). Em uma organização monociclo (*single-cycle*), todo o caminho de dados — compreendendo busca na memória de instruções, leitura do banco de registradores, operação na Unidade Lógica e Aritmética (`ULA`), acesso à memória de dados e escrita de retorno — deve se propagar dentro de um único período de relógio ($T_{\text{clk}}$). Como consequência, o período mínimo do relógio fica limitado pela instrução de maior atraso crítico (tipicamente a instrução de leitura de memória `LW`), degradando a frequência de operação para todas as demais instruções mais simples.

O particionamento do caminho de dados em $k$ estágios sequenciais isolados por bancos de registradores inter-estágios (*pipeline registers*) permite que até $k$ instruções distintas ocupem o processador simultaneamente em fases diferentes de seu ciclo de vida. Embora a latência individual de atravessamento (*execution latency*) de uma única instrução passe a ser de $k$ ciclos (acrescida do tempo de *setup* e propagação dos registradores de fronteira), a taxa de conclusão ou vazão (*throughput*) aproxima-se idealmente de uma instrução aposentada por ciclo de relógio.

---

### 2.2.1 A Decomposição Clássica em Cinco Estágios e Registradores de Fronteira

Para arquiteturas RISC *load-store* como o RISC-V, a divisão canônica equilibra os atrasos combinacionais das principais unidades funcionais (memória de instruções, banco de registradores, `ULA` e memória de dados) em **cinco estágios** (`IF`, `ID`, `EX`, `MEM` e `WB`), separados por **quatro fronteiras registradas** (`IF/ID`, `ID/EX`, `EX/MEM` e `MEM/WB`) (PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6; UCB-BAR, 2024 — https://github.com/ucb-bar/riscv-sodor):

1. **Estágio 1 — Busca de Instrução (*Instruction Fetch* — `IF`):**
   Endereça a memória de instruções por meio do Contador de Programa (`PC`). Em um processador com suporte à extensão comprimida (`RV32I + RV32C`), este estágio também aloja o buffer de alinhamento de palavra e o descompressor combinacional (`RvcDecompressor`), determinando se a instrução buscada possui comprimento original $\text{length} = 2$ bytes (16 bits) ou $\text{length} = 4$ bytes (32 bits), recompondo instruções de 32 bits que atravessam fronteiras de palavra (*cross-word fetch*) e calculando o próximo endereço sequencial $\text{PC} + \text{length}$. Ao final do ciclo, a instrução expandida de 32 bits, o seu `PC` de origem, o seu comprimento original e o seu bit de validade (`valid`) são capturados na fronteira registrada **`IF/ID`**.
2. **Estágio 2 — Decodificação e Leitura de Registradores (*Instruction Decode* — `ID`):**
   Consome o pacote registrado em `IF/ID`. Extrai os especificadores de registradores fonte (`rs1`, `rs2`) e destino (`rd`), aciona simultaneamente as duas portas de leitura combinacional do banco de registradores (`RegisterFile`), gera o imediato de 32 bits estendido com sinal (`ImmGen`) e decodifica os sinais de controle da instrução (`Controller`). Adicionalmente, verifica a validade/legalidade do `opcode` dentro do escopo arquitetural e opera a lógica de intertravamento para dependências *load-use*. Os operandos lidos, os índices dos registradores e os vetores de controle são armazenados na fronteira registrada **`ID/EX`**.
3. **Estágio 3 — Execução e Cálculo de Endereço (*Execute* — `EX`):**
   Consome o pacote registrado em `ID/EX`. Seleciona os operandos de entrada a partir dos registradores lidos ou dos caminhos de encaminhamento (*forwarding*), executa a operação aritmética, lógica ou de deslocamento na `ULA`, calcula o endereço efetivo de memória ($\text{rs1} + \text{imm}$) para instruções `LOAD` e `STORE`, avalia a condição booleana dos seis tipos de desvio condicional (`BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`) e computa o endereço-alvo de redirecionamento ($\text{PC} + \text{imm}$ ou $(\text{rs1} + \text{imm}) \land \text{0xFFFFFFFE}$ em `JALR`) bem como o endereço de retorno ($\text{PC} + \text{instrLength}$). O resultado selecionado, o dado de escrita em memória (`storeData`) e os sinais de controle remanescentes avançam para a fronteira registrada **`EX/MEM`**.
4. **Estágio 4 — Acesso à Memória de Dados (*Memory Access* — `MEM`):**
   Consome o pacote registrado em `EX/MEM`. Caso a instrução seja um `LOAD` válido, lê a memória de dados no endereço calculado e aplica o alinhamento e a extensão de sinal ou de zeros correspondente ao tamanho da operação (`BYTE`, `HALF` ou `WORD`). Caso seja um `STORE` válido, comanda a escrita síncrona dos bytes correspondentes na memória de dados. Para instruções que não acessam a memória, o resultado calculado em `EX` atravessa o estágio inalterado, sendo registrado na fronteira **`MEM/WB`**.
5. **Estágio 5 — Escrita de Retorno e Aposentadoria (*Writeback* — `WB`):**
   Consome o pacote registrado em `MEM/WB`. Roteia o dado final (`data`) e o sinal de habilitação de escrita (`enable`, condicionado a $rd \neq x0$ e à validade da instrução) de volta para a porta de escrita síncrona do `RegisterFile` localizado em `ID`, ao mesmo tempo em que sinaliza a aposentadoria arquitetural (*commit*) da instrução para observação externa.

```mermaid
flowchart LR
    subgraph Ciclo["Progressão Temporal em 5 Estágios e 4 Fronteiras Registradas"]
        IF["1. IF<br/>(Fetch & RVC)"] -->|"Reg IF/ID"| ID["2. ID<br/>(Decode & RegFile)"]
        ID -->|"Reg ID/EX"| EX["3. EX<br/>(ULA & Branch)"]
        EX -->|"Reg EX/MEM"| MEM["4. MEM<br/>(Data Memory)"]
        MEM -->|"Reg MEM/WB"| WB["5. WB<br/>(Writeback & Commit)"]
    end
```

---

### 2.2.2 Formulação Quantitativa de Desempenho e Classificação de Hazards

Em regime estacionário livre de conflitos, um pipeline de cinco estágios apresenta um número ideal de Ciclos por Instrução igual à unidade ($\text{CPI}_{\text{ideal}} = 1,0$). Contudo, a presença de dependências entre instruções em voo e de recursos compartilhados introduz ciclos de penalidade (*stalls* e *flushes* que injetam bolhas no pipeline). Segundo a formulação quantitativa clássica de Hennessy e Patterson (2019, Apêndice C — https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1), o $\text{CPI}$ real médio de um processador em pipeline é expresso por:

$$\text{CPI}_{\text{pipeline}} = \text{CPI}_{\text{ideal}} + \text{Stalls}_{\text{estruturais}} + \text{Stalls}_{\text{dados}} + \text{Stalls}_{\text{controle}} = 1 + \frac{N_{\text{bolhas}}}{N_{\text{commits}}}$$

onde $N_{\text{commits}}$ representa o total de instruções efetivamente aposentadas no estágio `WB` e $N_{\text{bolhas}}$ corresponde à soma de todos os ciclos nos quais o estágio `WB` recebe um pacote inválido (`valid = false`) decorrente de paradas de busca, intertravamentos de dados ou descartes de desvio.

Os conflitos (*hazards*) que impedem que a próxima instrução do fluxo seja executada no seu ciclo designado classificam-se em três categorias fundamentais:
1. **Hazards Estruturais (*Structural Hazards*):** Conflitos físicos pela posse simultânea de uma mesma unidade de hardware por dois estágios diferentes.
2. **Hazards de Dados (*Data Hazards*):** Conflitos gerados quando a sobreposição temporal do pipeline altera a ordem de leituras e escritas sobre operandos compartilhados em relação à execução sequencial do programa.
3. **Hazards de Controle (*Control Hazards*):** Conflitos causados pela incerteza sobre qual deve ser o próximo `PC` logo após a busca de uma instrução de desvio condicional ou salto incondicional.

---

### 2.2.3 Hazards Estruturais e o Problema da Busca Cruzando Palavras (*Cross-Word Fetch*)

Em um pipeline RISC clássico de cinco estágios, os dois potenciais *hazards* estruturais primários são resolvidos diretamente pela topologia do caminho de dados (PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6):
- **Acesso Simultâneo à Memória (`IF` vs. `MEM`):** Enquanto o estágio `IF` busca uma instrução em todo ciclo ativo, o estágio `MEM` lê ou escreve um dado durante a execução de `LOAD`/`STORE`. Uma memória física de porta única sofreria colisão estrutural nesse ciclo. O conflito é eliminado pela adoção de uma arquitetura Harvard no nível do núcleo, separando fisicamente a porta da Memória de Instruções (`InstructionMemory`) da porta da Memória de Dados (`DataMemory`).
- **Acesso Simultâneo ao Banco de Registradores (`ID` vs. `WB`):** No mesmo ciclo de relógio, o estágio `ID` lê até dois registradores fonte (`rs1`, `rs2`) enquanto o estágio `WB` escreve um registrador destino (`rd`). O conflito estrutural é evitado dotando o `RegisterFile` de duas portas de leitura combinacionais independentes e uma porta de escrita síncrona dedicada.

Todavia, a incorporação da extensão comprimida `RV32C` (`IALIGN = 16` bits) sobre uma memória de instruções com largura de porta de 32 bits introduz um **hazard estrutural específico de busca**: quando o fluxo de execução salta diretamente para um endereço desalinhado em meia-palavra (`pc[1:0] == 2'b10`) onde se inicia uma instrução de **32 bits**, os 32 bits dessa instrução estão divididos entre duas palavras consecutivas de memória ($\text{alignedPc}$ e $\text{alignedPc} + 4$) (WATERMAN, 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.pdf). Como a porta da memória de instruções fornece apenas uma palavra alinhada de 32 bits por ciclo:
- Se a palavra inferior ($\text{alignedPc}$) **já tiver sido lida no ciclo anterior** (por exemplo, durante a execução sequencial da instrução comprimida de 16 bits localizada nos bits `[15:0]` daquela mesma palavra) e estiver retida em um registrador de buffer no estágio `IF` (`hit = true`), o estágio `IF` pode buscar imediatamente a palavra seguinte ($\text{alignedPc} + 4$) e concatenar as duas metades **sem nenhuma penalidade de ciclo** ($\text{Stalls}_{\text{estruturais}} = 0$).
- Se a palavra inferior **não estiver no buffer** (`hit = false`, o que ocorre exclusivamente quando o alvo de um desvio ou salto recai sobre um endereço `...2` que inicia uma instrução de 32 bits), o estágio `IF` utiliza o primeiro ciclo para carregar $\text{alignedPc}$ no buffer (emitindo `valid = false` para a fronteira `IF/ID`) e o segundo ciclo para buscar $\text{alignedPc} + 4$ e entregar a instrução completa de 32 bits (`valid = true`), resolvendo o conflito estrutural de banda de memória de maneira autônoma e transparente para os estágios seguintes.

---

### 2.2.4 Hazards de Dados (RAW), Rede de Forwarding em Três Níveis e Prioridade Temporal

Na literatura de arquitetura de computadores, as dependências de dados entre uma instrução anterior $i$ e uma instrução posterior $j$ subdividem-se em três tipos (HENNESSY; PATTERSON, 2019 — https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1):
- **RAW (*Read-After-Write* — Dependência Verdadeira):** A instrução $j$ tenta ler um registrador fonte antes que a instrução anterior $i$ tenha concluído a escrita do novo valor nesse registrador.
- **WAR (*Write-After-Read* — Antidependência):** A instrução $j$ tenta sobrescrever um registrador antes que a instrução anterior $i$ o tenha lido.
- **WAW (*Write-After-Write* — Dependência de Saída):** A instrução $j$ tenta escrever em um registrador antes que a instrução anterior $i$ realize a sua escrita no mesmo registrador.

Em um pipeline **em ordem (*in-order*) e *single-issue* de cinco estágios** como o `Pipeline5`, todas as leituras de registradores ocorrem estritamente em ordem de programa no estágio `ID` (Estágio 2) e todas as escritas arquiteturais em registradores ocorrem estritamente em ordem de programa no estágio `WB` (Estágio 5). Por essa razão, **hazards do tipo WAR e WAW são estruturalmente impossíveis** no banco de registradores inteiros; **apenas hazards de dependência verdadeira (RAW) podem ocorrer**.

Considere uma instrução produtora $I_k$ que escreve em um registrador destino $rd \neq x0$. Quando $I_k$ avança pelo pipeline, três instruções subsequentes ($I_{k+1}$, $I_{k+2}$ e $I_{k+3}$) entram nos estágios anteriores antes que a escrita síncrona de $I_k$ seja efetivada na borda de subida do relógio ao final do estágio `WB`:

```text
Ciclo:          T1      T2      T3      T4      T5      T6
Ik   (produtor): IF  ->  ID  ->  EX  ->  MEM ->  WB  (valor gravado no RegFile ao final de T5)
Ik+1 (dist. 1) :         IF  ->  ID  -> [EX] ->  MEM ->  WB   (precisa do operando em EX no ciclo T4: Ik está em MEM [EX/MEM])
Ik+2 (dist. 2) :                 IF  ->  ID  -> [EX] ->  MEM  (precisa do operando em EX no ciclo T5: Ik está em WB  [MEM/WB])
Ik+3 (dist. 3) :                         IF  -> [ID] ->  EX   (lê o RegFile em ID no ciclo T5: Ik está escrevendo em WB no mesmo ciclo T5)
```

Para evitar que qualquer dependência RAW imponha até 3 ciclos de parada ao pipeline, projeta-se uma **rede de encaminhamento (*forwarding / bypassing*) em três níveis**, detalhada na Tabela 2.4.

**Tabela 2.4 — Os três níveis da rede de encaminhamento (*forwarding*) em um pipeline RISC-V de cinco estágios.**

| Nível / Caminho | Distância no Programa | Estágio Produtor (Pacote Fonte) | Estágio Consumidor | Condição Booleana de Ativação (para $rs \in \{rs1, rs2\}$) | Restrição de Precedência / Exceção |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **Nível 1: `EX/MEM → EX`** | 1 instrução ($I_{k} \rightarrow I_{k+1}$) | Início de `MEM` (`exMem.result`) | Entrada de `EX` | `exMem.regWrite && !exMem.load && (exMem.rd == idEx.rs)` | **Prioridade Máxima (1º)**. Bloqueado se `exMem.load == true` (dado ainda não lido da memória). |
| **Nível 2: `MEM/WB → EX`** | 2 instruções ($I_{k} \rightarrow I_{k+2}$) | Estágio `WB` (`memWb.data`) | Entrada de `EX` | `memWb.enable && (memWb.rd == idEx.rs)` | **Prioridade Secundária (2º)**: só é selecionado se o Nível 1 (`EX/MEM → EX`) não coincidir com `idEx.rs`. |
| **Nível 3: `WB → ID` (*Internal Bypass*)** | 3 instruções ($I_{k} \rightarrow I_{k+3}$) | Estágio `WB` (`memWb.data`) | Saída de `ID` (`DecodeStage`) | `memWb.enable && (memWb.rd == idRs)` | Substitui combinacionalmente a leitura antiga de `regFile.io.readData` que seria sobrescrita na mesma borda de *clock*. |

*(Nota: Em todos os níveis da Tabela 2.4, os sinais `exMem.regWrite` e `memWb.enable` já incorporam a qualificação de validade da instrução produtora e a condição obrigatória $rd \neq 0$, garantindo que o registrador constante `x0` jamais dispare encaminhamento).*

#### A Regra de Prioridade Temporal entre `EX/MEM` e `MEM/WB` (`Double Data Hazard`)

Um caso clássico de falha em pipelines de cinco estágios ocorre quando duas instruções consecutivas atualizam o **mesmo registrador destino** e uma terceira instrução logo a seguir consome esse registrador (por exemplo: $I_1$: `addi x1, x0, 10`; $I_2$: `addi x1, x1, 20`; $I_3$: `add x2, x1, x0`) (PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6).

Quando $I_3$ encontra-se no estágio `EX`, a instrução $I_2$ está em `EX/MEM` (com `exMem.rd = x1`) e a instrução $I_1$ está em `MEM/WB` (também com `memWb.rd = x1`). Ambas as condições de comparação de registrador são simultaneamente verdadeiras. Pela semântica sequencial do programa, $I_2$ sobrescreveu o valor produzido por $I_1$; logo, o estado arquitetural válido de `x1` para $I_3$ é aquele contido em **`EX/MEM`**. Por conseguinte, a equação de encaminhamento para cada operando $rs \in \{rs1, rs2\}$ no estágio `EX` deve ser implementada como uma cadeia de multiplexadores aninhados com prioridade estrita para `EX/MEM`:

$$\text{Operando}_{\text{EX}}(rs) = \begin{cases} \text{exMem.result}, & \text{se } \text{exMem.regWrite} \land \neg\text{exMem.load} \land (\text{exMem.rd} = \text{idEx.}rs) \\ \text{memWb.data}, & \text{se } \neg(\text{condição EX/MEM}) \land \text{memWb.enable} \land (\text{memWb.rd} = \text{idEx.}rs) \\ \text{idEx.rsValue}, & \text{caso contrário (valor lido ou encaminhado em ID)} \end{cases}$$

Importa ressaltar que, no estágio `EX`, os operandos encaminhados $\text{Operando}_{\text{EX}}(rs1)$ e $\text{Operando}_{\text{EX}}(rs2)$ alimentam **três caminhos simultâneos**:
1. As entradas `A` e `B` da `ULA` (antes da multiplexação com `PC`, `0` ou `imm`);
2. A unidade comparadora de desvios condicionais (`BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`);
3. O caminho de dados de escrita em memória (`next.storeData := rs2`), garantindo que uma instrução `STORE` cujo dado `rs2` acabou de ser calculado por uma instrução anterior encaminhe o valor atualizado para o estágio `MEM`.

---

### 2.2.5 Intertravamento de Load-Use (*Load-Use Hazard Interlock*)

O único conflito de dados RAW em um pipeline de cinco estágios que **não pode ser eliminado apenas por encaminhamento** é a dependência imediata após uma leitura de memória (*load-use hazard*) (PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6).

Quando uma instrução $I_k$ do tipo `LOAD` (`LB`, `LH`, `LW`, `LBU`, `LHU`, `C.LW`, `C.LWSP`) está no estágio `EX`, ela apenas calcula na `ULA` o endereço de memória $\text{rs1} + \text{imm}$; o dado armazenado naquele endereço só será lido da `DataMemory` durante o ciclo seguinte, quando $I_k$ estiver no estágio `MEM` (ficando disponível no pacote `MEM/WB` ao final daquele ciclo). Se a instrução imediatamente seguinte $I_{k+1}$ (atualmente no estágio `ID`) necessitar do registrador `rd` carregado por $I_k$ logo no início do seu estágio `EX`, haveria uma violação de causalidade temporal (seria necessário encaminhar o dado "para trás no tempo").

Para resolver esse conflito, a **Unidade de Detecção de Hazard (*Hazard Detection Unit*)** opera no estágio `ID` verificando quatro premissas conjuntas:
1. O pacote atualmente no estágio `ID` é válido e representa uma instrução legal (`ifId.valid && !idIllegal`);
2. A instrução atualmente no estágio `EX` é uma leitura de memória válida (`io.loadInExecute == true`) cujo registrador destino não é `x0` (`io.executeRd != 0`);
3. O `opcode` da instrução em `ID` **efetivamente lê** o campo `rs1` (`usesRs1`, verdadeiro para `OP`, `OP_IMM`, `LOAD`, `STORE`, `BRANCH` e `JALR`) ou o campo `rs2` (`usesRs2`, verdadeiro para `OP`, `STORE` e `BRANCH`);
4. O índice do registrador fonte efetivamente lido coincide com o destino do `LOAD` em `EX`:

$$\text{stall}_{\text{load-use}} = \text{ifId.valid} \land \neg\text{idIllegal} \land \text{loadInExecute} \land (\text{executeRd} \neq 0) \land \big[(\text{usesRs1} \land \text{idRs1} = \text{executeRd}) \lor (\text{usesRs2} \land \text{idRs2} = \text{executeRd})\big]$$

A qualificação explícita pelos sinais `usesRs1` e `usesRs2` é uma boa prática crucial de projeto RTL: sem ela, uma instrução como `addi x5, x0, 3` logo após `lw x3, 0(x1)` sofreria um *stall* falso positivo simplesmente porque os bits `[24:20]` do imediato `3` coincidem com o campo `idRs2 = 3`.

Quando $\text{stall}_{\text{load-use}} = 1$, o pipeline executa três ações coordenadas durante 1 ciclo de relógio:
1. **Congela o estágio `IF`:** O registrador `PC`, o buffer de palavra do `InstructionFetch` e o registrador de fronteira `IF/ID` mantêm seus estados atuais inalterados (`enable = !stall`);
2. **Injeta uma bolha (*bubble*) na fronteira `ID/EX`:** O bit de validade do pacote que avança de `ID` para `EX` é forçado para falso (`idEx.valid := false.B`), transformando a etapa seguinte em uma operação inócua sem efeitos em registradores ou memória;
3. **Permite o avanço dos estágios `EX`, `MEM` e `WB`:** O `LOAD` que estava em `EX` avança normalmente para `MEM`, lê a memória de dados e chega a `MEM/WB` no ciclo seguinte, momento em que a instrução consumidora retida em `ID` finalmente avança para `EX` e recebe o dado carregado através do caminho de encaminhamento de Nível 2 (`MEM/WB → EX`).

---

### 2.2.6 Hazards de Controle, Resolução no Estágio EX e Semântica de Flush

Os *hazards* de controle emergem sempre que o fluxo linear do Contador de Programa é desviado por uma instrução de transferência de controle:
- Um salto incondicional direto (`JAL`, `C.J`, `C.JAL`) ou indireto via registrador (`JALR`, `C.JR`, `C.JALR`);
- Um desvio condicional (`BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`, `C.BEQZ`, `C.BNEZ`) cuja condição booleana avaliada resulte em **desvio tomado (*branch taken*)**.

No `Pipeline5`, tanto o cálculo do endereço-alvo de salto quanto a avaliação dos comparadores de desvio condicional sobre os operandos encaminhados (`rs1` e `rs2`) são centralizados no **estágio de Execução (`EX`, Estágio 3)**. Concentrar a resolução de controle em `EX` (em vez de duplicar somadores e comparadores antecipados no estágio `ID`) evita a introdução de ciclos extras de *stall* quando um `BRANCH` ou `JALR` depende de uma operação de `ULA` imediatamente anterior e mantém o caminho crítico do estágio `ID` curto (PATTERSON; HENNESSY, 2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6).

Enquanto a instrução de desvio avança até o estágio `EX`, o estágio `IF` continua buscando sequencialmente as instruções seguintes ($\text{PC} + \text{length}$), o que equivale a uma política implícita de predição estática **"desvio não tomado" (*predict-not-taken*)**:
- **Caso o desvio condicional NÃO seja tomado (`branchTaken = false`):** As instruções já buscadas nos estágios `IF` e `ID` pertencem ao caminho correto do programa; o pipeline prossegue sem qualquer penalidade ($\text{penalidade} = 0\text{ ciclos}$).
- **Caso o desvio condicional SEJA tomado ou a instrução em `EX` seja um salto (`controlRedirect = true`):** As duas instruções mais jovens que já ingressaram no pipeline — atualmente posicionadas na fronteira **`IF/ID`** (entrando em `ID`) e na fronteira **`ID/EX`** (saindo de `ID`) — pertencem ao caminho sequencial incorreto e devem ser anuladas antes que alcancem os estágios `MEM` ou `WB`.

Para garantir que nenhuma instrução do caminho descartado altere o estado arquitetural, o sinal de redirecionamento (`redirect.valid = controlRedirect`) comanda um **descarte sincronizado (*pipeline flush*)** com penalidade exata de 2 bolhas:
1. O registrador `PC` no `FetchStage` é atualizado imediatamente com o endereço-alvo do desvio (`pc := redirect.bits`);
2. O buffer interno de palavra do `InstructionFetch` é invalidado (`wordValid := false.B`), descartando qualquer meia-palavra superior remanescente do fluxo antigo;
3. O bit de validade do registrador de fronteira `IF/ID` é limpo (`ifId.valid := false.B`);
4. O sinal `decode.io.flush := execute.io.redirect.valid` limpa simultaneamente o bit de validade do registrador de fronteira `ID/EX` (`idEx.valid := false.B`).

Por fim, a microarquitetura estabelece uma **regra clara de precedência e exclusão mútua entre `redirect` (*flush*) e `stall`**: como o sinal `redirect.valid` só pode ser ativado por uma instrução de desvio ou salto válida posicionada no estágio `EX`, enquanto o sinal `stall` só pode ser ativado quando a instrução posicionada nesse mesmo estágio `EX` é uma leitura de memória (`LOAD`), ambos os eventos são **mutuamente exclusivos por construção** na instrução em `EX`. Ainda assim, na lógica de controle do `FetchStage` e do `DecodeStage`, o redirecionamento de controle (`redirect.valid` / `flush`) detém prioridade máxima sobre o `stall`, assegurando que um desvio tomado jamais seja bloqueado por uma instrução do caminho descartado que estava em `ID`.
