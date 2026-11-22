# Capítulo 2 — Fundamentação Teórica

## 2.4 Trabalhos Correlatos e Repositórios Acadêmicos de Referência

Para posicionar adequadamente as decisões de arquitetura, o escopo de implementação e a metodologia de verificação do núcleo **`Pipeline5`** (e de sua linha de base **`Pipeline3`**), é fundamental analisar o estado da arte dos processadores RISC-V acadêmicos descritos com o framework Chisel sobre a linguagem Scala, bem como compará-los com núcleos industriais abertos de referência e com Trabalhos de Conclusão de Curso anteriores defendidos na Universidade de Brasília (UnB).

---

### 2.4.1 Processadores Educacionais RISC-V Construídos com o Framework Chisel

A adoção do framework Chisel (BACHRACH et al., 2012 — https://people.eecs.berkeley.edu/~krste/papers/chisel-dac2012.pdf) em universidades de referência originou três projetos principais de código aberto voltados ao ensino e à pesquisa em microarquitetura RISC-V:

1. **UC Berkeley RISC-V Sodor (`riscv-sodor`):**
   Mantido pelo laboratório *UC Berkeley Architecture Research* (UCB-BAR — https://github.com/ucb-bar/riscv-sodor) e integrado ao ecossistema de geração de SoCs *Chipyard* (AMID et al., 2020 — https://chipyard.readthedocs.io/), o projeto Sodor reúne uma família de cinco microarquiteturas inteiras `RV32I` didáticas: núcleos de 1 estágio, 2 estágios, 3 estágios, **5 estágios** (configurável entre totalmente intertravado ou totalmente encaminhado) e uma variante microcodificada baseada em barramento. O pipeline de 5 estágios do Sodor constitui uma referência histórica importante para a separação entre caminho de dados (`Datapath`) e caminho de controle (`CtrlPath`) utilizando `Bundles` em Chisel. Entretanto, o Sodor restringe-se estritamente a instruções de 32 bits alinhadas em fronteiras de 4 bytes (`IALIGN = 32`), não implementando descompressão `RV32C` (`Zca`), avanço variável de `PC` (`+2`/`+4`) nem bufferização para instruções de 32 bits que cruzam fronteiras de palavras de memória (*cross-word fetch*).
2. **UC Davis DINO CPU (*Davis In-Order CPU*):**
   Apresentado por Lowe-Power e Nitta no *Workshop on Computer Architecture Education* (WCAE/ISCA'19) (LOWE-POWER; NITTA, 2019 — https://dl.acm.org/doi/10.1145/3338698.3338889; repositório oficial em https://github.com/jlpteaching/dinocpu), o DINO CPU foi projetado na Universidade da Califórnia em Davis para espelhar diretamente os diagramas de caminho de dados do livro-texto de Patterson e Hennessy (2021 — https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6). O projeto destaca-se pela utilização de `ScalaTest` para testes automatizados graduais (monociclo, pipeline de 5 estágios e preditores de desvio). Assim como o Sodor, todavia, o DINO CPU opera exclusivamente sobre instruções `RV32I` de largura fixa de 32 bits (`PC + 4`), omitindo os desafios estruturais da busca desalinhada de 16/32 bits e não expondo uma interface padronizada de rastreamento de aposentadoria para co-simulação contra o simulador `Spike` ou execução de testes oficiais `ACT4`.
3. **DTU Wildcat (*Educational RISC-V Microprocessors*):**
   Desenvolvido por Martin Schoeberl na Universidade Técnica da Dinamarca (DTU) (SCHOEBERL, 2025 — https://arxiv.org/abs/2502.20197; repositório oficial em https://github.com/schoeberl/wildcat), o Wildcat propõe uma organização enxuta de três estágios em Chisel voltada ao ensino de arquitetura e à prototipação rápida em FPGA e silício aberto (*Tiny Tapeout*). O núcleo de linha de base **`Pipeline3`** desenvolvido na primeira etapa deste Trabalho de Conclusão de Curso (`src/main/scala/riscv/core/pipeline/pipeline3/Pipeline3.scala`) inspirou-se diretamente nessa filosofia compacta de três agrupamentos temporais (`IF`, `ID/RF` e `EX/MEM/WB`). Contudo, conforme discutido pelo próprio Schoeberl (2025 — https://arxiv.org/abs/2502.20197), a evolução para um pipeline de **cinco estágios temporalmente explícitos** (como o **`Pipeline5`** deste trabalho) altera fundamentalmente a dinâmica de conflitos de dados, exigindo o desacoplamento entre a execução na `ULA` e o acesso à memória de dados, além de uma rede de encaminhamento multinível com resolução explícita de prioridade temporal (`EX/MEM` sobre `MEM/WB` e *bypass* `WB → ID`).

---

### 2.4.2 Núcleos Industriais de Referência com Suporte a `RV32IC` (Ibex, Rocket Chip e VeeR EL2)

No segmento de núcleos RISC-V abertos com qualidade industrial (*production-grade*), o tratamento da busca desalinhada de 16 e 32 bits (`RV32IC`) e a verificação por rastros de aposentadoria são requisitos obrigatórios:

- **LowRISC Ibex (anteriormente `zero-riscy` / PULP):** Núcleo `RV32IMC` em SystemVerilog de 2/3 estágios amplamente utilizado em sistemas de segurança como o *OpenTitan* (LOWRISC, 2026 — https://github.com/lowRISC/ibex). O Ibex ilustra a importância de um *prefetch buffer* dedicado no estágio de busca para alinhar e descomprimir instruções de 16 bits antes da decodificação principal, além de utilizar intensivamente a interface formal **RVFI** (https://github.com/YosysHQ/riscv-formal/blob/main/docs/source/rvfi.rst) para co-simulação contra o **Spike** (https://github.com/riscv-software-src/riscv-isa-sim).
- **Rocket Chip Generator e VeeR EL2 (CHIPS Alliance):** O gerador **Rocket Chip** em Chisel/Scala (ASANOVIĆ et al., 2016 — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-17.html; https://github.com/chipsalliance/rocket-chip) implementa um pipeline em ordem de 5 estágios altamente parametrizável (`RV32G`/`RV64GC`), enquanto o **VeeR EL2** (CHIPS ALLIANCE, 2026 — https://github.com/chipsalliance/Cores-VeeR-EL2) demonstra a decomposição modular rigorosa por unidades funcionais (`IFU`, `DEC`, `EXU`, `LSU`, `WBU`). Ambos serviram de inspiração arquitetural para a decomposição do **`Pipeline5`** deste projeto em cinco módulos Chisel proprietários de suas fronteiras registradas (`FetchStage`, `DecodeStage`, `ExecuteStage`, `MemoryStage` e `WritebackStage`), mantendo a clareza didática de um núcleo acadêmico sem a sobrecarga de barramentos TileLink ou caches complexas fora do escopo do TCC.

---

### 2.4.3 Trabalhos de Conclusão de Curso Anteriores na Universidade de Brasília (UnB)

No âmbito específico do curso de Engenharia da Computação da Universidade de Brasília (responsabilidade conjunta dos departamentos CIC e ENE — https://ene.unb.br/wp-content/uploads/2025/08/ppc_eng_comp.pdf), destacam-se duas monografias precedentes diretamente relacionadas ao projeto de processadores RISC-V:

1. **SOUZA (2019) — *"Modelagem de uma arquitetura RISC-V com aceleração por Cache"*:**
   Desenvolveu um processador RISC-V `RV32I` em linguagem **VHDL**, com foco na modelagem de memória cache e síntese lógica na ferramenta *Intel Quartus Prime* para a placa FPGA Altera DE2-115, utilizando o simulador RARS para montagem de programas de teste. O trabalho concentrou-se exclusivamente em instruções de 32 bits alinhadas (`RV32I` puro), sem suporte à extensão comprimida `RV32C` e com verificação funcional baseada em simulação manual de ondas.
2. **NUNES (2025) — *"Do Teórico ao Sintetizável: Desenvolvimento e Validação de um Processador RISC-V 32I Pipeline"*:**
   Projetou e validou um processador `RV32I` em pipeline de cinco estágios também em linguagem **VHDL**, avançando metodologicamente ao construir um fluxo de testagem automatizada combinando o simulador *GHDL*, o visualizador *GTKWave* e o simulador *RARS* como referência para casos de teste dirigidos. Apesar desse avanço na automação de testes em VHDL, o escopo permaneceu restrito ao conjunto `RV32I` alinhado em 4 bytes (`IALIGN = 32`), não abordando o framework moderno **Chisel/Scala**, a descompressão `RV32C`, a recomposição de instruções de 32 bits cruzando palavras de memória (*cross-word fetch*), a verificação exaustiva de subblocos ou a integração nativa com os oráculos oficiais da RISC-V International (`Spike` e `ACT4`).

---

### 2.4.4 Síntese Comparativa e Diferenciais Técnicos deste Trabalho

A Tabela 2.5 consolida a comparação direta entre os trabalhos correlatos da literatura e da UnB e os dois núcleos desenvolvidos neste repositório (`Pipeline3` e `Pipeline5`).

**Tabela 2.5 — Comparação técnica e metodológica entre processadores acadêmicos de referência, TCCs anteriores da UnB e o núcleo `Pipeline5` proposto.**

| Característica / Critério | UC Berkeley Sodor (5-Stage) | UC Davis DINO CPU (5-Stage) | DTU Wildcat (Schoeberl) | Souza (TCC UnB, 2019) | Nunes (TCC UnB, 2025) | **Este Trabalho (`Pipeline5`)** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Paradigma / HDL** | Framework Chisel (Scala) | Framework Chisel (Scala) | Framework Chisel (Scala) | VHDL Clássico | VHDL Clássico | **Framework Chisel 3.6 (Scala 2.13)** |
| **Profundidade do Pipeline** | 5 estágios | 5 estágios | 3 estágios | Multiciclo / Cache | 5 estágios | **5 estágios (`IF, ID, EX, MEM, WB`) + Baseline 3 estágios (`Pipeline3`)** |
| **Conjunto de Instruções (ISA)** | `RV32I` | `RV32I` | `RV32I` | `RV32I` | `RV32I` | **`RV32I` + Extensão Comprimida `RV32C` (`Zca`)** |
| **Alinhamento de Busca (`IALIGN`)** | 32 bits (fixo `PC+4`) | 32 bits (fixo `PC+4`) | 32 bits (fixo `PC+4`) | 32 bits (fixo `PC+4`) | 32 bits (fixo `PC+4`) | **16 bits variável (`PC+2` / `PC+4`)** |
| **Busca de 32 bits Cruzando Palavra (*Cross-Word Fetch*)** | Não suportado | Não suportado | Não suportado | Não suportado | Não suportado | **Suportado com buffer de meia-palavra (`word`, `hit`, `bufferedCross`)** |
| **Verificação do Descompressor RVC** | N/A | N/A | N/A | N/A | N/A | **Exaustiva por força bruta: 100% das 65.536 entradas vs. *Golden Model*** |
| **Rede de Forwarding e Hazards** | Completa (5 estágios) | Completa (5 estágios) | Simplificada (3 estágios) | N/A | Completa (5 estágios) | **3 Níveis (`EX/MEM > MEM/WB`, `WB -> ID`), *Load-Use Stall* e *Flush*** |
| **Observabilidade de Aposentadoria (*Commit Trace*)** | Debug / Log interno | Porta de Debug | Simulador próprio | Formas de onda | Dump via GHDL | **Interface pública estilo RVFI (`commitValid`, `commitPc`, `commitInstr`)** |
| **Coleta de Cobertura Funcional e Oráculos (`Spike` / `ACT4`)** | `riscv-tests` | Testes ScalaTest | Testes ChiselTest | Inspeção no RARS | Comparação RARS/GHDL | **Cobertura Funcional `.tsv` + Co-simulação `Spike` + Loader ELF32 `ACT4`** |

Depreende-se da Tabela 2.5 que o presente Trabalho de Conclusão de Curso preenche uma lacuna concreta na produção acadêmica de Engenharia da Computação: une a **modernidade do framework Chisel/Scala** à resolução de um **problema microarquitetural real de processadores embarcados (`RV32I + RV32C` com busca desalinhada e cruzamento de palavras em 5 estágios)**, sustentado por um **arcabouço de verificação automatizada, exaustiva e diferencial** alinhado aos padrões internacionais da *RISC-V International* e do consórcio *CHIPS Alliance*.
