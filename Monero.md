Right now monero has two testnets, v6 and v7. To get sync working with testnet;

- download building binaries from https://build.getmonero.org/waterfall?show=monero-static-win64
- for a working testnet block-explorer check; https://testnet.xmrchain.com/

rpc daemon;

`monerod.exe --testnet --add-exclusive-node 5.9.100.248:28080 --rpc-login user:pass`

wallet daemon;

` monero-wallet-rpc.exe --testnet --rpc-login user:pass --rpc-bind-port 28085 --wallet-dir C:\ProgramData\bitmonero\testnet`