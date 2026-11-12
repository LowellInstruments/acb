# Sonde GUI

GUI showing what is going on in the so-called ``supersonde``.

It READS from its LOCAL redis server, which is WRITTEN by the on-boat DDH.



## DDH requirements

The following is the list of requirements for DDH to download Acbotics sondes:

- Create adhoc network SSID such as ``MY_ADHOC_2``.
- Create IP address such as 192.168.9.2, that is the 9.x range.
- Set [monitored_sondes] in file ``config.toml``. This is where the sonde IP address (next section) will go.
- Set [behavior][fol_remote_dat_files] in file ``config.toml`` to pull files from sondes.
- Create SSH private key and install public key to sonde.



## Sonde requirements

The following is the list of requirements for the Acbotics' sondes to work with the DDH system:

- Join adhoc network ``MY_ADHOC_2`` with an IP address such as 192.168.9.12, that is, in the 9.1x range.
- Activate SSH server.




