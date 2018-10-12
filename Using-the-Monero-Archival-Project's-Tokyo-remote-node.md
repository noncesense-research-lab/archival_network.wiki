# Using the Monero Archival Project's Tokyo remote node

## Requirements
-  Monero version 0.13.0.2

## Instructions for Connecting GUI wallet

1. Open the Monero Project's instructions for [How to use a remote node in the GUI wallet](https://getmonero.org/resources/user-guides/remote_node_gui.html).
  
2. Follow those instructions with these settings.

| Setting | Value |
| - | - |
| Wallet mode | Remote Node |
| Address | maptokyo.neptuneresearch.org |
| Port | 18081 |

## Instructions for Connecting CLI wallet

Add the following options to your wallet CLI command line or configuration file.

| Setting | Value |
| - | - |
| daemon-host | maptokyo.neptuneresearch.org |

#### Command line example

    monerod-wallet-cli --daemon-host maptokyo.neptuneresearch.org

#### Configuration file example

    daemon-host=maptokyo.neptuneresearch.org

## Instructions for Connecting Daemon

Add the following options to your daemon command line or configuration file.

| Setting | Value |
| - | - |
| add-exclusive-node | maptokyo.neptuneresearch.org |

#### Command line example

    monerod --add-exclusive-node maptokyo.neptuneresearch.org

#### Configuration file example

    add-exclusive-node=maptokyo.neptuneresearch.org