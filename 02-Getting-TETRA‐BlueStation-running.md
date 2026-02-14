Cloning steps

Installing deps (soapy, and sxceiver-specific stuff)

Building with cargo

Configuration (maybe send to another page?)

Starting bluestation

## Basic usage example
**DISCLAIMER**: transmitting RF signals is only allowed under strict conditions and generally require a license. Make sure to comply with your local laws. 

- Connect a USRP, LimeSDR, LimeSDR Mini or sxceiver through USB
- Edit `example_bs_config.toml` and configure the properties of the network. The TOML format supports comments, making it easy to document your settings. Importantly, set the tx (downlink) and rx (uplink) frequencies, and make sure the `cell_info` values reflect these chosen frequencies. 
- Make a release build and start the base station stack. 
```
cargo build --release
./target/release/tetra-bluestation ./example_bs_config.toml
```
- You may want to run the applicaton as real-time for improved scheduling
```
chrt 99 ./target/release/tetra-bluestation ./example_bs_config.toml
```
