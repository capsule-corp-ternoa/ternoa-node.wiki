Building the WASM file for a runtime upgrade can be done by executing the following command:
```bash
cargo build --release -p alphanet-runtime
```
Just make sure that `alphanet-runtime` flag is replaced with `mainnet-runtime` when doing runtime upgrades on Mainnet.

One the command is done the wasm file will be located in the following directory: `target/release/wbuild/alphanet-runtime`. 3 wasm files should be there but we care only about the `.compact.wasm` one.

Click [here](https://docs.substrate.io/tutorials/get-started/upgrade-a-running-network/) for additional information.