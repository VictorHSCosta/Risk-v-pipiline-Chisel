# Projeto RISC-V em Chisel

Implementacao de uma CPU RISC-V RV32I em Chisel (Scala), organizada em blocos reutilizaveis, pipeline e testes.

## Requisitos

- Linux (testado em Ubuntu)
- Java 21
- sbt 1.12.8 ou compativel

Comandos uteis para conferir versoes:

```bash
java -version
sbt --version
```

## Pipeline5

O núcleo executa instruções inteiras de aritmética, lógica, comparação, salto, desvio e memória do RV32I nos estágios IF, ID, EX, MEM e WB. O fetch expande instruções comprimidas inteiras RV32C. FENCE é aceito como operação sem efeito. Instruções SYSTEM, atômicas e da extensão M são ilegais.

Os testes dirigidos de RV32I e de programas comprimidos ficam em `src/test/scala/riscv/integration/pipeline5/`. O teste unitário do descompressor compara as 65.536 entradas de 16 bits com o modelo de referência do projeto.

```bash
PIPELINE5_HEX=src/test/resources/rv32c/integer-program.hex RV32I_HEX=src/test/resources/diagnostics/rv32i-add.hex sbt test
sbt 'runMain riscv.core.pipeline.pipeline5.Pipeline5Main --target-dir target/verilog'
```

Veja a [documentação do Pipeline5](src/main/scala/riscv/core/pipeline/pipeline5/README.md) para executar os testes com Spike e ACT4.
## Dependencias principais

- Scala `2.13.14`
- Chisel `3.6.1`
- chiseltest `0.6.1`
- Scalafmt `3.10.7`
