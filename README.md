# Awesome Pipe

A curated list of awesome pipe libraries and programming languages.

- [Awesome Pipe](#awesome-pipe)
  - [Aiken](#aiken)
  - [Babel](#babel)
  - [C++](#c)
  - [Clojure](#clojure)
  - [D](#d)
  - [Elixir](#elixir)
  - [Elm](#elm)
  - [F#](#f)
  - [Flix](#flix)
  - [Gleam](#gleam)
  - [Hack](#hack)
  - [Haskell](#haskell)
  - [Idris](#idris)
  - [Isabelle/ML](#isabelleml)
  - [JavaScript](#javascript)
  - [jq](#jq)
  - [Julia](#julia)
  - [KQL](#kql)
  - [Lean](#lean)
  - [LiveScript](#livescript)
  - [MoonBit](#moonbit)
  - [Nim](#nim)
  - [Nix](#nix)
  - [Nushell](#nushell)
  - [OCaml](#ocaml)
  - [PHP](#php)
  - [PowerShell](#powershell)
  - [PRQL](#prql)
  - [PureScript](#purescript)
  - [Python](#python)
  - [R](#r)
  - [Raku](#raku)
  - [ReasonML](#reasonml)
  - [ReScript](#rescript)
  - [Roc](#roc)
  - [Ruby](#ruby)
  - [Rust](#rust)
  - [Scala](#scala)
  - [SQL](#sql)
  - [Unison](#unison)
  - [Unix Shell](#unix-shell)
  - [Wolfram Language](#wolfram-language)

## Aiken

- [Piping](https://aiken-lang.org/language-tour/control-flow) - Pipe operator (`|>`) in Aiken, with `_` function capture syntax

## Babel

- [@babel/plugin-proposal-pipeline-operator](https://babeljs.io/docs/babel-plugin-proposal-pipeline-operator) - Babel plugin for the TC39 JavaScript pipeline operator proposal

## C++

- [Ranges library (C++20)](https://en.cppreference.com/w/cpp/ranges) - Composable lazy view pipelines using `operator|` in `std::ranges`
- [Pipable functions in C++14](http://pfultz2.com/blog/2014/09/05/pipable-functions/)
- [joboccara/pipes](https://github.com/joboccara/pipes)

## Clojure

- [Threading Macros Guide](https://clojure.org/guides/threading_macros) - Built-in threading macros (`->`, `->>`, `as->`) for linear function pipelines

## D

- [Uniform Function Call Syntax (UFCS)](https://dlang.org/spec/function.html#pseudo-member) - Chain free functions left-to-right like methods using `.`

## Elixir

- [|>/2](https://hexdocs.pm/elixir/Kernel.html#|%3E/2) - Elixir Documentation
- [Pipe Operator](https://elixirschool.com/en/lessons/basics/pipe-operator/) - Elixir School

## Elm

- [Operators](https://elm-lang.org/docs/syntax) - Forward (`|>`) and backward (`<|`) pipe operators in Elm's `Basics` module

## F#

- [Pipelines](https://learn.microsoft.com/en-us/dotnet/fsharp/tour) - Forward (`|>`, `||>`, `|||>`) and backward (`<|`) pipe operators in F#
- [Understanding the “pipe” function](https://fsharpforfunandprofit.com/posts/partial-application/#understanding-the-pipe-function) - F# for fun and profit

## Flix

- [Pipelines](https://doc.flix.dev/functions.html) - Curried pipeline operator (`|>`) in Flix

## Gleam

- [Pipelines](https://tour.gleam.run/functions/pipelines/) - Pipe operator (`|>`) passing values as the first argument or into a `_` capture placeholder

## Hack

- [Operators: Pipe Operator](https://docs.hhvm.com/hack/operators/pipe-operator) - Hack Documentation (`|>` with `$$` placeholder)

## Haskell

- [Data.Function](https://hackage.haskell.org/package/base/docs/Data-Function.html) - Reverse application (`&`) and forward application (`$`) operators in `base`

## Idris

- [Prelude.Basics](https://idris-lang.org/Idris2/prelude/docs/Prelude.Basics.html) - Forward (`|>`) and backward (`<|`) pipeline operators in Idris 2

## Isabelle/ML

- [Isabelle Documentation](https://isabelle.in.tum.de/documentation.html) - Origin of the `|>` pipe operator (1994)
- [The origin of the pipeline operator (`|>`)](https://batsov.com/articles/2025/05/22/the-origin-of-the-pipeline-operator/) - Historical background on `|>` in Isabelle/ML and F#

## JavaScript

- [TC39 Proposal: Pipeline Operator](https://github.com/tc39/proposal-pipeline-operator) - Stage 2 ECMAScript proposal for `|>` (Hack-style topic reference `%`)

## jq

- [jq Manual](https://jqlang.org/manual/) - Filter pipelines (`|`) for transforming JSON data streams

## Julia

- [Function composition and piping](https://docs.julialang.org/en/v1/manual/functions/) - Pipe operator (`|>`) and broadcasted piping (`.|>`) in Julia

## KQL

- [Kusto Query Language (KQL) overview](https://learn.microsoft.com/en-us/kusto/query/?view=microsoft-fabric) - Tabular query language built around the `|` pipe operator

## Lean

- [Pipeline Syntax](https://lean-lang.org/doc/reference/latest/Terms/Function-Application/) - Right pipe (`|>`), left pipe (`<|`), and pipeline dot (`|>.`) in Lean 4
- [Pipe Operators in Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/Monad-Transformers/Additional-Conveniences/) - Guide to Lean 4 pipeline operators

## LiveScript

- [Piping](https://livescript.net/#piping) - A language which compiles to JavaScript (`|>` and `<|`) *(unmaintained)*

## MoonBit

- [Pipe Operator](https://docs.moonbitlang.com/en/latest/language/fundamentals.html) - Pipe operator (`|>`) for chaining function calls and arrow functions in MoonBit

## Nim

- [Method Call Syntax (UFCS)](https://nim-lang.org/docs/manual.html#procedures-method-call-syntax) - Chain procedures left-to-right using `.` via Uniform Function Call Syntax

## Nix

- [Experimental Features: `pipe-operators`](https://nix.dev/manual/nix/stable/development/experimental-features) - Experimental `|>` and `<|` operators in Nix 2.25+
- [Operators](https://nix.dev/manual/nix/2.35/language/operators) - Nix Reference Manual entry for `|>` and `<|`

## Nushell

- [Pipelines](https://www.nushell.sh/book/pipelines.html) - Structured data (tables and records) pipelines using `|`

## OCaml

- [Stdlib](https://ocaml.org/api/Stdlib.html) - Reverse-application pipe operator (`|>`) in OCaml's standard library (since 4.01)

## PHP

- [Functional Operators: Pipe](https://www.php.net/manual/en/language.operators.functional.php) - Native pipe operator (`|>`) introduced in PHP 8.5 (paired with Partial Function Application in PHP 8.6)
- [PHP 8.5 Release Announcement](https://www.php.net/releases/8.5/en.php) - Official overview of the PHP 8.5 pipe operator

## PowerShell

- [about_Pipelines](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines?view=powershell-7.6) - .NET object stream pipelines using `|`

## PRQL

- [PRQL Language Book](https://prql-lang.org/book/) - Pipelined Relational Query Language (`|`) that compiles to SQL

## PureScript

- [Data.Function](https://pursuit.purescript.org/packages/purescript-prelude/docs/Data.Function) - Reverse function application (`#`) and forward application (`$`) in `purescript-prelude`

## Python

- [Coconut](https://coconut-lang.org/) - Simple, elegant, Pythonic functional programming (`|>`, `<|`, `|*>`, `|?>`)
- [dg(dogelang)](https://pyos.github.io/dg/) - A programming language for the CPython VM *(unmaintained)*
- [Mochi](https://github.com/i2y/mochi) - Dynamically typed functional programming language *(unmaintained)*
- [pipe](https://pypi.org/project/pipe/) - Module enabling a sh-like infix syntax (using pipes)

## R

- [Forward Pipe Operator](https://search.r-project.org/R/refmans/base/help/pipeOp.html) - Native pipe operator (`|>`, since R 4.1; `_` placeholder since R 4.2)
- [magrittr](https://magrittr.tidyverse.org/) - Classic forward-pipe operator (`%>%`) package for R and the tidyverse

## Raku

- [Feed Operator (`==>`)](https://docs.raku.org/routine/==%3E) - Feed operators (`==>`, `<==`) for passing sequences through a pipeline

## ReasonML

- [Overview](https://reasonml.github.io/docs/en/overview) - Pipe-last (`|>`) function chaining in ReasonML
- [Pipe First](https://reasonml.github.io/docs/en/pipe-first) - Pipe-first (`->`) operator passing values as the first argument

## ReScript

- [Pipe](https://rescript-lang.org/docs/manual/pipe/) - Zero-cost pipe-first operator (`->`) in ReScript

## Roc

- [The pipe operator](https://www.roc-lang.org/tutorial/) - First-argument pipe operator (`|>`) in Roc

## Ruby

- [pipe_envy](https://github.com/hopsoft/pipe_envy) - Elixir style pipe operator for Ruby *(unmaintained)*
- [piped_ruby](https://github.com/tiagopog/piped_ruby) - Pipe things in Ruby *(unmaintained)*
- [chainable_methods](https://github.com/akitaonrails/chainable_methods) - The most complete implementation of an Elixir/F#-like "Pipe" for Ruby in the form of "chainable methods" *(unmaintained)*

## Rust

- [pipeline.rs](https://github.com/johannhof/pipeline.rs) - ☔️ => ⛅️ => ☀️

## Scala

- [scala.util.ChainingOps](https://www.scala-lang.org/api/2.13.x/scala/util/ChainingOps.html) - Standard library `.pipe` and `.tap` chaining methods

## SQL

- [GoogleSQL Pipe Query Syntax](https://docs.cloud.google.com/bigquery/docs/pipe-syntax-guide) - Pipe syntax (`|>`) in BigQuery, Spanner, and Cloud Logging
- [Apache Spark SQL Pipe Syntax](https://spark.apache.org/docs/latest/sql-pipe-syntax.html) - Pipe syntax (`|>`) in Apache Spark SQL 4.0+
- [Databricks SQL Piped Operation](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-qry-select-pipeop) - Chained query operations using `|>` in Databricks SQL
- [Snowflake Flow Operators](https://docs.snowflake.com/en/sql-reference/operators-flow) - Pipe operator (`->>`) chaining SQL statement results in Snowflake

## Unison

- [Operators for function application](https://www.unison-lang.org/docs/fundamentals/values-and-functions/function-application-operators/) - Pipe-forward (`|>`) and pipe-backward (`<|`) operators in Unison

## Unix Shell

- [Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) - Process stdout-to-stdin pipelines (`|`) in Bash and Unix shells (sh, Zsh, Fish)
- [Pipeline (Unix)](https://en.wikipedia.org/wiki/Pipeline_%28Unix%29) - Overview and history of Unix shell pipelines

## Wolfram Language

- [Postfix](https://reference.wolfram.com/language/ref/Postfix.html) - Postfix function application (`expr // f // g`) in Wolfram Language / Mathematica
