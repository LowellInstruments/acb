# Sonde GUI

GUI for the so-called Acbotics SuperSonde.

It displays its interactions with a remote DDH that will pull files from it.

![Acbotics SuperSonde GUI](scripts/ss_screenshot.png)



## DDH requirements

The following is the list of requirements for a DDH to download a sonde:

- Create adhoc network SSID such as ``MY_ADHOC_2``.
- Create IP address such as 192.168.9.2, that is the 9.x range.
- Set [monitored_sondes] in file ``config.toml``. Add the sonde IP address (next section).
- Set [behavior][fol_remote_dat_files] in file ``config.toml`` with the sonde's proper path.
- Create SSH key pairs. Keep private key. Install public key to sonde.



## Sonde requirements

The following is the list of requirements for the Acbotics' sondes to work with the DDH system:

- Join adhoc network ``MY_ADHOC_2`` with an IP address such as 192.168.9.12, that is, in the 9.1x range.
- Activate SSH server.
- run the GUI in this repository by executing the file ``scripts/run_acb_ss_gui.sh``.




