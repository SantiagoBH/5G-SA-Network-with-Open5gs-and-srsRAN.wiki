# Configure gNB
First, we will configure the eNB, where it is necessary to modify the PLMN (MCC and MNC) of the SIM Cards being used. In our case, the MCC is set to 460 and the MNC is set to 00. Additionally, it is necessary to configure the connection to be made through UHD in order to connect with the USRP.

```python
sudo su    # Entrar en modo superusuario.
cd         # Ir a la carpeta raíz.
cd /root/.config/srsran/    # Entrar a los archivos de srsran.
nano enb.conf               # Editar archivo gNB.conf.
```

First, we will configure the PLMN (Public Land Mobile Network) and the IP address through which the eNB will communicate with the core network.
```python
[...]
[enb]
enb_id = 0x19B
mcc = 460
mnc = 00
mme_addr = 127.0.0.2
gtp_bind_addr = 127.0.1.1
s1c_bind_addr = 127.0.1.1
s1c_bind_port = 0
n_prb = 50
[...]
```

Next, we need to enable communication through the UHD software to establish a connection between the eNB and the USRP. This can be done in the `rf` section of the configuration.

```python
[...]
[rf]
tx_gain = 30
rx_gain = 40

device_name = auto
[...]
```

The `ue.conf` file have the next information:

# USRP
To run the 5G cellular network, it is first necessary to have the USRP connected to a USB 3.0 port and ensure that the computer is reading it correctly. To do this, you need to execute the following command.
```python
sudo uhd_usrp_probe # Prueba la conexión con la USRP.
```