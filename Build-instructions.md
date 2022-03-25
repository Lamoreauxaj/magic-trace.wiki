Magic-trace is written in [OCaml](https://ocaml.org/). It uses [opam](https://opam.ocaml.org/doc/Install.html) as its package manager, and [dune](https://dune.build/) as its build system.

1. [Install opam](https://opam.ocaml.org/doc/Install.html)

```sh
bash -c "sh <(curl -fsSL https://raw.githubusercontent.com/ocaml/opam/master/shell/install.sh)"
opam init --bare
```

2. Select the 4.13.1 OCaml compiler

```sh
opam switch create 4.13.1 4.13.1
eval $(opam env --switch=4.13.1)
```

3. Add the ability to fetch some extra dependencies

```sh
opam repo add janestreet-bleeding https://ocaml.janestreet.com/opam-repository
```

4. Clone the magic-trace repo
```sh
git clone https://github.com/janestreet/magic-trace.git magic-trace
cd magic-trace
```

5. Install dependencies
```sh
opam install ./magic-trace.opam --deps-only
opam install ocamlformat
```

6. Build, test, and autoformat it

```sh
dune build @default @runtest @fmt --auto-promote
```

7. Run it

```sh
_build/default/bin/magic_trace_bin.exe -help
```

8. [Set up your editor.](https://ocaml.org/learn/tutorials/up_and_running.html#Editor-support-for-OCaml)

9. Hit up the [issue tracker](https://github.com/janestreet/magic-trace/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) to find a bug to work on.