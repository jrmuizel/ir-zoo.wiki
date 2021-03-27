
https://github.com/AnyDSL/thorin - The Higher-Order Intermediate Representation - sort of sea of nodes like

MLIR - https://www.tensorflow.org/mlir
- block parameters instead of phis

Cranelift
- https://github.com/bytecodealliance/wasmtime/blob/main/cranelift/docs/compare-llvm.md
- block parameters instead of phis
- started with with EBBs but switched to BBs: https://github.com/bytecodealliance/cranelift/issues/796
- started with a single IR with machine-specific legalization but switched to a machine-specific IR called Vcode: https://hacks.mozilla.org/2020/10/a-new-backend-for-cranelift-part-1-instruction-selection/

Value State Dependence Graph - https://www.cl.cam.ac.uk/techreports/UCAM-CL-TR-705.pdf (2007)

## JS

B3
- https://webkit.org/docs/b3/intermediate-representation.html

V8 - TurboFan
- Uses a graph IR
- https://docs.google.com/presentation/d/1Z9iIHojKDrXvZ27gRX51UxHD-bKf1QcPzSijntpMJBM

  We like:
  - Uniform data, control.
  - No need to worry about placing nodes, splitting basic blocks etc.

  We dislike:
  - IR inspection, generated code reading is harder.
  - Graphs are bigger.
  - Graph visitation is often expensive.
  - Hard to write control-flow sensitive analyses.
  - Hard to change control flow if effect flow is involved.


## GPU

NIR
https://cgit.freedesktop.org/mesa/mesa/tree/src/compiler/nir/README


Mesa IR

 https://blogs.igalia.com/apinheiro/2016/06/introducing-mesa-intermediate-representations-on-intel-drivers-with-a-practical-example/

 Summary:
 https://lists.freedesktop.org/archives/mesa-dev/2014-August/065888.html


https://archive.fosdem.org/2014/schedule/event/intel_glsl/

SPIRV-cross just used SPIRV as the IR
it did multiple passes to determine multiple uses of a variable
and forwarded expressions that did not get used twice

# Links
- [Removing and restoring control flow with the Value State Dependence Graph](http://sro.sussex.ac.uk/id/eprint/7576/1/Stanier%2C_James.pdf) (Stanier 2011)
- Intermediate representations in imperative compilers: A survey (Stanier 2013) - https://dl.acm.org/doi/abs/10.1145/2480741.2480743 (http://kameken.clique.jp/Lectures/Lectures2013/Compiler2013/a26-stanier.pdf)
  Looks at javac, Java HotSpot server VM, Jikes RVM, GCC, lcc (simple compiler), [tcc](https://web.stanford.edu/~engler/tickc.pdf), LLVM, Mono, Open64.
- https://compilerteaching.org/paris2017/Paris1a.pdf
- [RVSDG: An Intermediate Representation for Optimizing Compilers](https://arxiv.org/pdf/1912.05036.pdf) (2019)
  https://github.com/phate/jlm (this seems to be the state-of-the-art for graph representations, seems relatively practical to transform into and transform out of. Prior VSDG proposals had challenges in this area) https://llvm.discourse.group/t/mlir-for-rvsdg/471/5

Term rewriting -> e-graphs/equality saturation (apply all rules until timeout or fixed point and then extract the result)
