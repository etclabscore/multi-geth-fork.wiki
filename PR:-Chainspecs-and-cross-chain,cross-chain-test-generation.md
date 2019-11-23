> :fork_and_knife: https://github.com/etclabscore/multi-geth/pull/64

### OVERVIEW

__Structural changes__

- `core.Genesis` _et al_ moved to `params/types/genesis.go`. 
  + Geneses are parameters. They were vestigial antiques and/or afterthoughts in core/. 
- `params/` has been massively refactored to reflect concepts of  __values__ and __types__.  
  + _Values_ live directly underneath params/, eg. `params/config.go`; "values" means non-generic configuration values, ie user-facing and/or default variables, eg `ClassicChainConfig`. 
  + `params/types/`  are abstracted types and data structures that are used to hold the value data. These are packaged as `paramtypes` to avoid a name conflict with `core/types`. (You'll notice the architecture parallel.)  
  + `params/convert/` holds logic for converting between, say, Parity and go-ethereum data structures. This logic was originally taken (and has since replaced) the logic from [`cmd/puppeth/genesis.go`](https://github.com/ethereum/go-ethereum/blob/59177bc8c09f60772b2445ad4fc28a30ce6ab80d/cmd/puppeth/genesis.go).

__Test-Equivalence changes__

- Existing state tests use [a global map variable `Forks` to define test chain configs](https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/tests/init.go#L27). If [an environment variable](https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/tests/init_mgen.go#L15-L20) is set, these [are modified](https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/tests/params.go#L101) to respective alternate chain configurations.
- In addition to the tests showing that Forks/Features are implemented adequately against the given tests, the tests using configs defined by `MULTIGETH_TESTS_CHAINCONFIG_PARITY_SPECS` also serve to show that Parity chainspecs are read appropriately.

__Test-Generation changes__

Tests are generated for State and Difficulty tests only. 
- Reasons.

Test generation is engineered as follows:
1. Define a map of chain configurations:` <existing>:<new>`
2. Run tests for existing, ensure they pass.
3. For each test depending on `<existing>` chain config, re-run that test with `<new>` chain config.
4. Instead of _verifying_ output (ie test `PostState`), _write_ it.

Code is implemented with a file naming scheme intended to segregate upstream logic from new logic, using `_mgen` pattern to distinguish multi-geth/generation logic, eg. https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/tests/difficulty_mgen_test.go

Fields are added to tests including information about test chain configuration and test provenance.
  + Example State test fields added: https://github.com/meowsbits/tests/commit/fd9819cf7edd94b65aaf742e281378b9b42f020f#diff-5aba2494f5526184c44fafa36e621766R11-R58
  + Example difficulty test field added:

```json
"chainspec":{"filename":"difficulty_json_difficulty_test.json","sha1sum":"0b54dc3d6ae2531f18035e3f59c673e4a07ea156"}
```
> https://github.com/meowsbits/tests/blob/multigeth/BasicTests/mgen_difficulty.ndjson

Difficulty test output is written in newline-delimited JSON (`.ndjson`) format, and [the test runner logic is augmented to be able to parse this format](https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/tests/init_mgen_test.go). NDJSON is used because it is better. No must-have-in-memory maps. No must-use-specificially-named-files-to-specify-chainconfig. Just lines of tests. To support clients not supporting NDJSON yet, the data can be easily translated to JSON with a command line JSON tool. 

__Chain spec changes__

- In order to read and act on Parity chainspecs, `params/types/ChainConfig` now use [BlockReward- and DifficultyBombDelay schedules](https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/params/types/config.go#L195-L196). This importantly impacts consensus logic.
  + https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/consensus/ethash/consensus.go#L370-L384
  + https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/consensus/ethash/consensus.go#L556

- With https://github.com/etclabscore/multi-geth/pull/64/commits/db4b4b7a439313c8e92e01dcc5d699d4603798cf, type `params/types/ChainConfig` is refactored to use `params/types/goethereum/ChainConfig` as an embedded value. This conceptually aligns the data structures and can simplify chainspec conversions.

---

### FIXME

- [x] FIXME: Ensure new `params.[BlockReward|DifficultyBombDelay]Schedule`s' JSON encodings don't break preexisting native genesis configs, eg. read `[Constantinople|EIP1234]Block` -> new supported map types. These values either need to be set when an external chainconfig is read in, or as a constructor-like method for `ChainConfig{}`.
  + https://github.com/etclabscore/multi-geth/pull/64/commits/5360d08d7d21d489f4061a4dd5521b09f7af757b
  + https://github.com/etclabscore/multi-geth/pull/64/commits/dabce5a51a2bf31f06aff92e2ae5e198f904f796
- [ ] Fix .gitmodules to use a real remote (need to decide ethereum/ or xxx/) https://github.com/etclabscore/multi-geth/blob/feat/x-chainspec-types-and-tests/.gitmodules#L3
- [ ] Update README.md with relevant changes, reflecting both alterations and additions.

---

### DISCUSS

- [ ] Deprecating or otherwise lifetime-planning for `EIP649`/`EIP1234`/`ConstantinopleBlock`/`ByzantiumBlock` JSON configurations fields. They are superseded by BlockReward and DifficultyBombDelay schedules.
- [ ] The variance of the resulting codebase given this change relative to upstream ethereum/go-ethereum. This changeset is definitely the most structurally drastic yet and it's definitely better. But will be more challenging to merge indefinitely.

---

### NEXT

- [ ] write a ./cmd/exspec command line toool to convert chain parameter JSON data types
- [ ] Abstract `params/types/ChainConfig` idea to a `type ChainConfigurator interface`, enabling abstracted and easy x-chain -> y-chain conversion.
- [ ] Add further support for Parity config features; CHTs, etc.