## Basic usage example
- Make a release build and start the base station stack. 
```
./target/release/tetra-bluestation ./example_bs_config.toml
```
- You may want to run the applicaton as real-time for improved scheduling
```
chrt 99 ./target/release/tetra-bluestation ./example_bs_config.toml
```
