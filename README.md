# Flow vault compatibility replay

For maintainers of [Flow](https://github.com/flowexec/flow) and [vault](https://github.com/flowexec/vault). This [Commitkin](https://www.commitkin.com) demo supplies the library change in [vault PR 18](https://github.com/flowexec/vault/pull/18). The [consumer](https://github.com/commitkin/demo-flow-cli) runs the original empty and demo vault test.

The root and crypto packages contain the original non-test Go files, go.mod and go.sum from flowexec/vault under the included Apache 2.0 license. The main branch uses 93e0e04bdf2c and the PR uses 8305c840b713. This independent historical replay is for compilation testing only.
