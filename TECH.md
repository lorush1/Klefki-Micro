# Technical notes (microcode)

**What the snippet does.** One micro-instruction sequence. It performs a single memory-XOR-key step: load word from address in R2, XOR with `SEC_KEY`, store result in R1, then advance PC and fetch next.

**Flow.**

- **MAR <- R2, READ**  
  Memory address register gets R2; issue read. Implicit wait for memory.

- **WAIT**  
  Explicit wait for memory data.

- **A <- MDR**  
  ALU input A = value read from memory (MDR).

- **B <- SEC_KEY**  
  ALU input B = secret key (register or constant).

- **ALU_OP: XOR**  
  ALU does XOR(A, B).

- **R1 <- ALU_OUT**  
  Result of XOR written to R1.

- **PC <- PC + 1**  
  Program counter incremented.

- **STATUS <- ALU_FLAGS**  
  Condition/status flags updated from ALU.

- **CLEAR_TEMP_REGS**  
  Scratch/temp registers cleared.

- **FETCH_NEXT**  
  Fetch next micro-instruction (or next macro-instruction, depending on your control logic).

**In one line:** read word at `[R2]`, XOR with `SEC_KEY`, put result in R1, then cleanup and fetch next. So it's one microcode “step” for a load-XOR-store crypto path (e.g. one word of a stream cipher or simple masking).
