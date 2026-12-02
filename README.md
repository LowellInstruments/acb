# Sonde GUI

GUI for the so-called Acbotics SuperSonde.

It displays its interactions with a remote DDH that will pull files from it.

![Acbotics SuperSonde GUI](scripts/ss_screenshot.png)



## Sonde requirements

The following is the list of requirements for the Acbotics' sondes to work with the DDH system:

- Set adhoc network ``MYADHOC`` with IP address 192.168.9.1x. See section ``notes`` if you have more than one pair of DDH / sondes.
- Activate SSH server.
- run the GUI in this repository by executing the file ``scripts/run_acb_ss_gui.sh``.



## DDH requirements

The following is the list of requirements for a DDH to download a sonde:

- Set adhoc network ``MYADHOC``.
- Set IP address 192.168.9.x. Careful, network-manager has bugs, just mess around until ``save`` button is not greyed out.
- Set [monitored_sondes] in file ``config.toml``. Add the sonde IP address. 
- Set [behavior][fol_remote_dat_files] in file ``config.toml`` with path to DAT files in sonde. Default seems to be ``/home/acbotics/offload``.
- Create SSH key pairs. DDH stores private key. Install public key to sonde.
  
```console
ssh-keygen -t ed25519
ssh-copy-id -i id_key_ss.pub acbotics@192.168.9.3
```



## Notes

For another set of DDH and sondes, remember to create network ADHOC2, ADHOC3, and go on.DDH IP end in 9.x. Sondes IP end in 9.1x.
If they are NOT using network-manager, you can find scripts for adhoc networks called ``run_adhoc.sh`` in ``/home/acbotics``.






