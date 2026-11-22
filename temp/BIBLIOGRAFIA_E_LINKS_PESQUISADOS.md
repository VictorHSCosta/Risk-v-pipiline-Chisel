# Bibliografia Completa e Registro de Todos os Links Pesquisados e Citados

Este arquivo reúne **absolutamente todos os links pesquisados, consultados e citados** durante a pesquisa aprofundada na web e na elaboração dos Capítulos **1 (1.1, 1.2, 1.3 e 1.4)** e **2 (2.1, 2.2, 2.3 e 2.4)** e do mapeamento normativo do TCC (CIC/ENE UnB & ABNT).

---

## 1. Artigos Científicos, Relatórios Técnicos e Livros Fundamentais (RISC-V & Arquitetura)

1. **ASANOVIĆ, Krste; PATTERSON, David A.** *Instruction Sets Should Be Free: The Case For RISC-V*. Technical Report No. UCB/EECS-2014-146, Electrical Engineering and Computer Sciences, University of California at Berkeley, 6 ago. 2014.
   - Link da página oficial (UC Berkeley EECS): https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-146.html
   - Link direto do PDF oficial: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-146.pdf

2. **WATERMAN, Andrew; LEE, Yunsup; PATTERSON, David A.; ASANOVIĆ, Krste.** *The RISC-V Instruction Set Manual, Volume I: User-Level ISA, Version 2.0*. Technical Report No. UCB/EECS-2014-54, Electrical Engineering and Computer Sciences, University of California at Berkeley, 6 maio 2014.
   - Link da página oficial (UC Berkeley EECS): https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-54.html
   - Link direto do PDF oficial: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2014/EECS-2014-54.pdf

3. **WATERMAN, Andrew Shell.** *Design of the RISC-V Instruction Set Architecture*. Ph.D. Dissertation (Doctor of Philosophy in Computer Science), Technical Report No. UCB/EECS-2016-1, University of California at Berkeley, jan. 2016. (Referência primária sobre a codificação do `RV32I`, a extensão comprimida `RVC` / `RV32C`, os 9 formatos comprimidos, alinhamento `IALIGN=16` e redução de 25%–30% no tamanho de código).
   - Link da página oficial (UC Berkeley EECS): https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.html
   - Link direto do PDF oficial: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-1.pdf

4. **ASANOVIĆ, Krste et al.** *The Rocket Chip Generator*. Technical Report No. UCB/EECS-2016-17, Electrical Engineering and Computer Sciences, University of California at Berkeley, abr. 2016.
   - Link da página oficial (UC Berkeley EECS): https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-17.html
   - Link direto do PDF oficial: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-17.pdf

5. **PATTERSON, David A.; HENNESSY, John L.** *Computer Organization and Design RISC-V Edition: The Hardware Software Interface*. 2. ed. Cambridge, MA: Morgan Kaufmann / Elsevier, 2021.
   - Link oficial da editora: https://www.elsevier.com/books/computer-organization-and-design-risc-v-edition/patterson/978-0-12-820331-6

6. **HENNESSY, John L.; PATTERSON, David A.** *Computer Architecture: A Quantitative Approach*. 6. ed. Cambridge, MA: Morgan Kaufmann / Elsevier, 2019. (Referência fundamental sobre a equação quantitativa de CPI em pipelines, taxonomia de hazards RAW/WAR/WAW e penalidades de controle no Apêndice C).
   - Link oficial da editora: https://www.elsevier.com/books/computer-architecture/hennessy/978-0-12-811905-1

---

## 2. Especificações Oficiais da RISC-V International e ABI

7. **RISC-V INTERNATIONAL.** *Portal Institucional da RISC-V International*.
   - Link: https://riscv.org/

8. **RISC-V INTERNATIONAL.** *The RISC-V Instruction Set Manual — Volume I: Unprivileged Architecture & Volume II: Privileged Architecture (Documentação Oficial Online)*.
   - Link geral da especificação não-privilegiada (Volume I): https://docs.riscv.org/reference/isa/unpriv/
   - Link geral da especificação privilegiada (Volume II): https://docs.riscv.org/reference/isa/priv/
   - Link específico da especificação Base Inteira `RV32I`: https://docs.riscv.org/reference/isa/unpriv/rv32.html
   - Link específico da Extensão de Instruções Comprimidas `"C"` (`RV32C` / `Zca`): https://docs.riscv.org/reference/isa/unpriv/c-st-ext.html

9. **RISC-V NON-ISA SPECIFICATIONS.** *RISC-V ELF psABI Document (Processor-Specific Application Binary Interface & Register Calling Conventions)*.
   - Link oficial do repositório GitHub: https://github.com/riscv-non-isa/riscv-elf-psabi-doc

---

## 3. Artigos e Documentação Oficial do Framework Chisel, FIRRTL e Linguagem Scala

10. **BACHRACH, Jonathan; VO, Huy; RICHARDS, Brian; LEE, Yunsup; WATERMAN, Andrew; AVIZIENIS, Rimas; WAWRZYNEK, John; ASANOVIĆ, Krste.** *Chisel: Constructing Hardware in a Scala Embedded Language*. In: Proceedings of the 49th Annual Design Automation Conference (DAC '12). São Francisco, CA: ACM/IEEE, jun. 2012, p. 1212–1221.
    - Link oficial ACM Digital Library (DOI): https://dl.acm.org/doi/10.1145/2228360.2228584
    - Link direto do PDF (UC Berkeley / Krste Asanović): https://people.eecs.berkeley.edu/~krste/papers/chisel-dac2012.pdf

11. **IZRAELEVITZ, Adam; KOENIG, Jack; LI, Patrick; LIN, Richard; WANG, Alex; MAGYAR, Albert; MAO, Howard; KIM, Donggyu; SCHMIDT, Colin; HOROWITZ, Mark; ASANOVIĆ, Krste; BACHRACH, Jonathan.** *Reusability is FIRRTL Ground: Hardware Construction Languages, Compiler Frameworks, and Transformations*. In: 2017 IEEE/ACM International Conference on Computer-Aided Design (ICCAD). Irvine, CA: IEEE, nov. 2017, p. 209–216. (Referência primária sobre os três níveis `High FIRRTL`, `Middle FIRRTL` e `Low FIRRTL` e as passagens de *lowering*).
    - Link oficial IEEE Xplore: https://ieeexplore.ieee.org/document/8203780
    - Link do repositório oficial do FIRRTL: https://github.com/chipsalliance/firrtl

12. **CHIPS ALLIANCE / CHISEL.** *Chisel Official Website & Documentation*.
    - Portal oficial: https://www.chisel-lang.org/
    - Documentação oficial: https://www.chisel-lang.org/docs/
    - Documentação de Módulos e Hierarquia (`Module` vs. `RawModule`): https://www.chisel-lang.org/docs/explanations/modules
    - Documentação de Interfaces, Bundles e Conexões: https://www.chisel-lang.org/docs/explanations/interfaces-and-connections
    - Cookbook de Hierarquia Chisel: https://www.chisel-lang.org/docs/cookbooks/hierarchy
    - Documentação de Testes em Chisel: https://www.chisel-lang.org/docs/explanations/testing
    - Guia de Migração e Contexto do ChiselTest: https://www.chisel-lang.org/docs/appendix/migrating-from-chiseltest
    - Repositório oficial do Chisel no GitHub: https://github.com/chipsalliance/chisel

13. **EPFL / SCALA.** *The Scala Programming Language Official Portal*.
    - Link: https://www.scala-lang.org/

---

## 4. Repositórios Acadêmicos, Artigos de Ensino e Processadores RISC-V de Referência

14. **UC BERKELEY ARCHITECTURE RESEARCH (UCB-BAR).** *RISC-V Sodor Educational Microarchitectures in Chisel (1-stage, 2-stage, 3-stage, 5-stage pipelines)*.
    - Link do repositório GitHub: https://github.com/ucb-bar/riscv-sodor

15. **AMID, Alon et al.** *Chipyard: Integrated Design, Simulation, and Implementation Framework for Custom SoCs*. IEEE Micro, v. 40, n. 4, p. 10–21, jul./ago. 2020.
    - Link da documentação oficial: https://chipyard.readthedocs.io/

16. **LOWE-POWER, Jason; NITTA, Christopher (UC DAVIS).** *The Davis In-Order (DINO) CPU: A Teaching-Focused RISC-V CPU Design*. In: Proceedings of the Workshop on Computer Architecture Education (WCAE '19). Phoenix, AZ: ACM, jun. 2019.
    - Link oficial ACM Digital Library (DOI): https://dl.acm.org/doi/10.1145/3338698.3338889
    - Link do repositório GitHub: https://github.com/jlpteaching/dinocpu

17. **SCHOEBERL, Martin (DTU).** *Wildcat: Educational RISC-V Microprocessors*. arXiv preprint arXiv:2502.20197, 2025. (Referência de inspiração do `Pipeline3` citada no código-fonte e análise comparativa entre pipelines de 3 e 5 estágios em Chisel).
    - Link oficial do artigo no arXiv: https://arxiv.org/abs/2502.20197
    - Link do repositório GitHub: https://github.com/schoeberl/wildcat

18. **LOWRISC.** *Ibex — An Embedded 32-bit RISC-V CPU Core (`RV32IMC`) with Prefetch Buffer and RVFI Verification*.
    - Link do repositório oficial GitHub: https://github.com/lowRISC/ibex

19. **CHIPS ALLIANCE.** *Rocket Chip Generator (Chisel RISC-V SoC Generator)*.
    - Link do repositório GitHub: https://github.com/chipsalliance/rocket-chip

20. **CHIPS ALLIANCE.** *Cores-VeeR-EL2 (Industrial RISC-V Core & Verification Documentation)*.
    - Link do repositório GitHub: https://github.com/chipsalliance/Cores-VeeR-EL2
    - Link do manual de verificação do VeeR EL2: https://chipsalliance.github.io/Cores-VeeR-EL2/html/main/docs_rendered/html/verification.html

21. **SOUZA, Fábio Trevizolo de.** *Modelagem de uma arquitetura RISC-V com aceleração por Cache*. Trabalho de Conclusão de Curso (Graduação em Engenharia de Computação) — Universidade de Brasília (UnB), Brasília, 2019. (Referência histórica analisada nos documentos do projeto).

22. **NUNES, Pedro Augusto C.** *Do Teórico ao Sintetizável: Desenvolvimento e Validação de um Processador RISC-V 32I Pipeline*. Trabalho de Conclusão de Curso (Graduação em Engenharia de Computação) — Universidade de Brasília (UnB), Brasília, 2025. (Referência histórica analisada nos documentos do projeto).

---

## 5. Estudos de Verificação Funcional, Simuladores de Referência (ISS) e Visualização RTL

23. **FOSTER, Harry (SIEMENS EDA).** *Part 1: The 2022 Wilson Research Group Functional Verification Study*. Verification Horizons, Siemens Digital Industries Software, 10 out. 2022.
    - Link oficial: https://blogs.sw.siemens.com/verificationhorizons/2022/10/10/part-1-the-2022-wilson-research-group-functional-verification-study/

24. **UCB-BAR.** *ChiselTest — Formal and Testing Library for Chisel*.
    - Link do repositório GitHub: https://github.com/ucb-bar/chiseltest

25. **CHIPS ALLIANCE.** *Treadle — Scala-Based FIRRTL Circuit Simulator (Default Backend for ChiselTest)*.
    - Link do repositório GitHub: https://github.com/chipsalliance/treadle

26. **ARTIMA / SCALATEST.** *ScalaTest — Testing Tool for Scala and Java Developers*.
    - Link oficial: https://www.scalatest.org/

27. **VERIPOOL / VERILATOR.** *Verilator Open-Source SystemVerilog Simulator and Structural Code Coverage*.
    - Guia oficial de simulação: https://verilator.org/guide/latest/
    - Documentação de simulação e cobertura: https://verilator.org/guide/latest/simulating.html
    - Documentação do utilitário `verilator_coverage`: https://verilator.org/guide/latest/exe_verilator_coverage.html

28. **RISC-V SOFTWARE SOURCE.** *Spike — RISC-V ISA Simulator (`riscv-isa-sim`, Golden Reference Model)*.
    - Link do repositório oficial GitHub: https://github.com/riscv-software-src/riscv-isa-sim

29. **RISC-V INTERNATIONAL.** *Sail RISC-V Formal ISA Specification Simulator (`sail-riscv`)*.
    - Link do repositório oficial GitHub: https://github.com/riscv/sail-riscv

30. **RISC-V INTERNATIONAL.** *RISC-V Architectural Certification Tests (ACT / ACT4) & Certification Test Plan (CTP)*.
    - Repositório oficial ACT4: https://github.com/riscv/riscv-arch-test
    - Perfil de referência CVW RV32I no ACT4: https://github.com/riscv/riscv-arch-test/tree/12f451d032197aeb747642f83c8d1f8b17064ad6/config/cores/cvw/cvw-rv32i
    - Plano de Testes de Certificação (CTP): https://riscv.github.io/riscv-arch-test/ctp.html
    - Repositório histórico `riscv-tests`: https://github.com/riscv-software-src/riscv-tests

31. **YOSYSHQ.** *riscv-formal & RISC-V Formal Interface (RVFI Specification)*.
    - Repositório oficial `riscv-formal`: https://github.com/YosysHQ/riscv-formal
    - Especificação oficial da interface RVFI: https://github.com/YosysHQ/riscv-formal/blob/main/docs/source/rvfi.rst

32. **CHIPS ALLIANCE.** *RISCV-DV — Universal Verification Methodology (UVM) Random Instruction Generator for RISC-V*.
    - Repositório oficial GitHub: https://github.com/chipsalliance/riscv-dv

33. **CHISELVERIFY.** *ChiselVerify — Functional Verification and Coverage Library for Chisel*.
    - Repositório oficial GitHub: https://github.com/chiselverify/chiselverify

34. **FERRAMENTAS DE TOOLCHAIN E VISUALIZAÇÃO RTL:**
    - GNU Toolchain for RISC-V (`riscv-gnu-toolchain`): https://github.com/riscv/riscv-gnu-toolchain
    - FIRRTL Diagrammer: https://index.scala-lang.org/freechipsproject/diagrammer
    - NetlistSVG: https://github.com/nturley/netlistsvg
    - VeriView: https://github.com/recepyazar/veriview

35. **BENCHMARKS DE DESEMPENHO DE PROCESSADORES:**
    - EEMBC CoreMark: https://github.com/eembc/coremark
    - SiFive Dhrystone Benchmark: https://github.com/sifive/benchmark-dhrystone
    - SPEC CPU 2017 Licenses & Documentation: https://www.spec.org/cpu2017/Docs/licenses.html

---

## 6. Documentos Normativos e Templates Oficiais da Universidade de Brasília (CIC/ENE UnB)

36. **UNIVERSIDADE DE BRASÍLIA (UnB) — DEPARTAMENTO DE CIÊNCIA DA COMPUTAÇÃO (CIC) & DEPARTAMENTO DE ENGENHARIA ELÉTRICA (ENE).** *Projeto Pedagógico do Curso (PPC) de Engenharia de Computação — Apêndice E: Regulamento de Trabalho de Conclusão de Curso (Aprovado em 24/04/2025)*.
    - Link direto do PDF oficial: https://ene.unb.br/wp-content/uploads/2025/08/ppc_eng_comp.pdf

37. **UNIVERSIDADE DE BRASÍLIA (UnB) — DEPARTAMENTO DE CIÊNCIA DA COMPUTAÇÃO (CIC).** *Página Oficial de Documentos e Modelo Oficial de Monografia (`TCC_Modelo_Monografia` / Classe LaTeX `UnB-CIC`)*.
    - Link oficial de documentos do CIC: https://cic.unb.br/informacoes/documentos
    - Link oficial do FAQ do CIC: https://www.cic.unb.br/informacoes/faq

38. **UNIVERSIDADE DE BRASÍLIA (UnB) — SECRETARIA DE ADMINISTRAÇÃO ACADÊMICA (SAA).** *Calendário Acadêmico de Graduação da UnB*.
    - Link oficial: https://saa.unb.br/calendario-academico-graduacao/
