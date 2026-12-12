<div align="center">

  ![Typing](https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=700&size=22&pause=1200&color=3B82F6&center=true&vCenter=true&width=700&lines=Compiler+engineer+%C2%B7+LLVM+%2F+MLIR;NVPTX+%C2%B7+AMDGPU+GlobalISel+%C2%B7+MLIR+SCF;37+merged+PRs+in+llvm-project;Identifies+identifiers+%28pun+intended%29;Coimbatore+%C2%B7+Fedora)

<p align="center">
  <a href="https://starone01.me/opensource">llvm work</a> ·
  <a href="https://github.com/llvm/llvm-project/pulls?q=is%3Apr+author%3AStarOne01">my PRs</a> ·
  <a href="https://starone01.me">starone01.me</a> ·
  <a href="https://www.linkedin.com/in/StarOne01/">linkedin</a> ·
  <a href="https://x.com/iamstarone01">x @iamstarone01</a> ·
  <a href="mailto:ping@starone01.me">ping@starone01.me</a>
</p>

  <p>The hardest part is starting. Once you get that out of the way, you'll find the rest of the journey much easier!</p>

</div>

---

```mlir
// pipeline.mlir — how i think about building
func.func @starone01(%idea: !prod.prototype) -> !prod.shipped {
  %ast     = "frontend.parse"(%idea)       : (!prod.prototype) -> !ir.ast
  %lowered = "midend.lower"(%ast)          : (!ir.ast) -> !mlir.module
  // did someone ask for canonicalization? no. here it is anyway
  %opt     = "midend.canonicalize"(%lowered): (!mlir.module) -> !mlir.module
  %bin     = "backend.emit"(%opt) {target = "prod", opt = "-O3"} : (!mlir.module) -> !prod.shipped
  return %bin : !prod.shipped
} // scroll ↓ to execute each pass
```

### about

I'm Prashanth, **StarOne01**. Final-year EEE student who got curious about where hardware meets software and fell into the compilers hole.

I have 37 merged PRs in llvm-project (NVPTX, X86, MLIR SCF and Vector, Clang, libc docs) and LLVM commit access, with AMDGPU GlobalISel patches in review. The full list is at [starone01.me/opensource](https://starone01.me/opensource). The maintainers have been nice about it.

Started coding on a phone with Termux. Since then I've helped build a clinical AI system, built a film recommendation engine (not collaborative filtering!), and played with embeddings and multilingual LLM work.

### stack

<p align="left">

  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=go,py,cpp,ts,nextjs,postgres,aws,gcp,docker,linux&perline=10" alt="stack" /></a>

</p>

```
Languages  →  Go · Python · C++ · TS / Next.js
Systems    →  LLVM · MLIR · NVPTX · GlobalISel · Local Inference · CUDA (learning)
ML / AI    →  SFT / QLoRA · ASR · Embeddings · RAG
Infra      →  AWS · GCP · Postgres · Qdrant · Fedora
```

---

### currently

- AMDGPU GlobalISel: VGPR rebanking for divergent phis and a NaN-safe fmed3 combine (in review)
- NVPTX and MLIR SCF / Vector fixes, plus reviewing other contributors' MLIR patches
- working through Cornell CS 6120 (advanced compilers), with llama.cpp / vLLM internals on the side

---

<div align="center">
  <p>Coimbatore, India </p>
  <br/>
  <sub><a href="https://starone01.me">starone01.me</a> · <a href="https://www.linkedin.com/in/StarOne01/">linkedin</a> · <a href="https://x.com/iamstarone01">x</a> · <a href="mailto:ping@starone01.me">ping@starone01.me</a></sub>
</div>
