<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-ipaddr/brand/main/social/go-ruby-ipaddr.png" alt="go-ruby-ipaddr" width="640"></p>

<h1 align="center">go-ruby-ipaddr</h1>
<p align="center"><strong>Ruby's IPAddr in pure Go — parsing, masking, predicates & operators, MRI byte-exact, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-ipaddr.github.io">Website</a> ·
  📚 <a href="https://go-ruby-ipaddr.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-ipaddr.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-ipaddr/ipaddr/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-ipaddr is a pure-Go (no cgo) reimplementation of Ruby's **IPAddr** standard library — MRI's `IPAddr` class. It models an IP address together with a netmask (IPv4 or IPv6) and reproduces MRI's parsing, masking, string formatting, set predicates, bitwise operators and comparison semantics **byte-for-byte**, without any Ruby runtime. The arithmetic is carried in `math/big.Int`, so the full 128-bit IPv6 space and MRI's unbounded-integer behaviour are matched exactly. It is a standalone, reusable module — a sibling of go-ruby-regexp, go-ruby-erb and go-ruby-yaml — and the `IPAddr` backend for [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby).

## Repositories

| Repo | What it is |
|------|------------|
| [**ipaddr**](https://github.com/go-ruby-ipaddr/ipaddr) | the library: Ruby's IPAddr in pure Go |
| [**docs**](https://github.com/go-ruby-ipaddr/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-ipaddr.github.io/docs/) |
| [**go-ruby-ipaddr.github.io**](https://github.com/go-ruby-ipaddr/go-ruby-ipaddr.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-ipaddr/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Extracted from rbgo, reusable by anyone.** A standalone library that `rbgo`
  binds as a native module, the same pattern as go-ruby-regexp and go-ruby-erb.
- **MRI byte-exact.** Output matches reference Ruby exactly, validated by a
  differential oracle against the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

<strong>Complete — MRI byte-exact.</strong> Faithful port of Ruby's <code>IPAddr</code>: <strong>parsing</strong> (prefixlen / netmask / bracketed IPv6 / <code>%zone</code> / embedded IPv4), <strong>formatting</strong> (<code>to_s</code> / <code>to_string</code> / <code>cidr</code> / <code>inspect</code>), <strong>masking</strong>, <strong>membership</strong> (<code>include?</code> / <code>to_range</code>), the <strong>bitwise / arithmetic</strong> operators, <strong>comparison</strong>, the <strong>predicates</strong> and <strong>conversions</strong>, all in <code>math/big.Int</code>. Validated by a <strong>differential oracle</strong> against the system <code>ruby -ripaddr</code>.
Differential-tested against MRI at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x) and three operating systems. It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
