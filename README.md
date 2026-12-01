![Ovia Inc — llm.asm bare-metal Qwen3-0.6B OS VGA console, from the upstream repository's own assets](assets/baremetal-vga.png)

## Ovia Inc — llm.asm fork

This repository is a fork of [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm), held in the Ovia Inc collection for evaluation. Modifications by Ovia Inc: this header (Ovia section, story, and reference note), added December 2026 as part of the weekly email-digest fork pass. Upstream code and content are otherwise unchanged from the fork point, except where a later commit says so. All credit for the project belongs to the upstream authors and contributors; the licence is MIT, as recorded in the upstream repository.

### What this is

llm.asm is model inference and training written in pure x86-64 NASM assembly, with zero C, zero libc and zero runtime dependencies. Its projects, as described in its own README, are: Qwen3-0.6B inference as a 15.1 KB static ELF, reported at 126.8 tok/s (40 threads) with 64/64 PyTorch parity and +18% to +36% against llama.cpp CPU in its own benchmarks; a 27.2 KB bootable bare-metal OS running the same inference; a 33.9 KB from-scratch Mini-GPT trainer with a live 80x24 Braille TUI; and further phases covering a Ring -1 SVM hypervisor, a Linux eBPF LSM, and a zero-app ephemeral OS. Sizes stay in tens of kilobytes throughout.

### Story

Model infrastructure usually grows by adding layers: a runtime, a framework, a serving stack. llm.asm takes the opposite direction and asks how much of that stack is actually required to run a small model, by writing inference, a bootable OS and a trainer directly in assembly and measuring the result against llama.cpp and PyTorch. That minimal-stack question is the part worth studying: what a dependency-free inference binary makes possible for edge and embedded deployment, and what it costs in maintainability. We forked alesha-pro/llm.asm in December 2026 for the model-infrastructure shelf, where it sits beside the collection's llama.cpp, vLLM, Ollama and AirLLM forks as the extreme low-level end of the same shelf.

### What we evaluate

- The inference benchmarks in practice: the reported gains against llama.cpp CPU on comparable hardware, and the PyTorch parity claims.
- The bare-metal OS shape: boot time, footprint, and what a zero-dependency deployment surface means for edge use.
- The Mini-GPT trainer as a teaching artefact: a complete training loop small enough to read end to end.
- Maintainability of a pure-assembly codebase, and where the later hypervisor and eBPF phases fit beside the inference core.

### Version française — section Ovia

Ce dépôt est un fork de [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm), conservé dans la collection Ovia Inc à des fins d'évaluation. Modifications par Ovia Inc : cet en-tête, ajouté en décembre 2026 dans le cadre du passage hebdomadaire des forks issus du courriel digest. Le code et le contenu en amont sont par ailleurs inchangés par rapport au point de fork. Tout le crédit du projet revient aux auteurs et contributeurs en amont; la licence est MIT, telle qu'enregistrée dans le dépôt en amont. Nous évaluons l'inférence Qwen3-0.6B en assembleur pur, le système bootable bare-metal et l'entraîneur Mini-GPT, sur l'étagère infrastructure de modèles, aux côtés des forks llama.cpp, vLLM, Ollama et AirLLM de la collection.

### Versión en español — sección Ovia

Este repositorio es un fork de [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm), conservado en la colección de Ovia Inc con fines de evaluación. Modificaciones de Ovia Inc: este encabezado, añadido en diciembre de 2026 como parte del pase semanal de forks del correo digest. El código y el contenido originales permanecen por lo demás sin cambios desde el punto de fork. Todo el crédito del proyecto corresponde a los autores y colaboradores originales; la licencia es MIT, según consta en el repositorio original. Evaluamos la inferencia de Qwen3-0.6B en ensamblador puro, el sistema bare-metal arrancable y el entrenador Mini-GPT, en el estante de infraestructura de modelos, junto a los forks de llama.cpp, vLLM, Ollama y AirLLM de la colección.

---
