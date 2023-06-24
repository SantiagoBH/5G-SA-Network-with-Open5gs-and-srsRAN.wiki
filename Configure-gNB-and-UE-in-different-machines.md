For the configuration of the multi-cell 5G network with srsRAN and Open5GS, it is necessary to modify the IP addresses of the computers that will be used. In our case, we used the 192.168.1.0/24 network. Table shows the IP addresses assigned to each computer and the software they have installed.

| Computadora   | Dirección IP        | Software     |
|---------------|--------------------|--------------|
| Computadora 1 | 192.168.1.5/24    | Open5GS       |
| Computadora 2 | 192.168.1.6/24     | srsRAN      |

# Configure gNB
To configure the simulated gNB, you need to set up the PLMN (MCC and MNC), the IP address for communication with open5gs, and indicate that the connection and communication will be done through the ZMQ controller. To access the gNB configuration file, use the following commands:

```python
sudo su    # Entrar en modo superusuario.
cd         # Ir a la carpeta raíz.
cd /root/.config/srsran/    # Entrar a los archivos de srsran.
nano enb.conf               # Editar archivo gNB.conf.
```

First, we will configure the PLMN and the IP address for communication with the core network. To do this, we need to configure the enb. In this case, we need to specify that the mme_addr is the IP address where Open5GS is running. Additionally, we need to set the gtp_bind_addr and s1c_bind_addr to the IP address where srsRAN will be executed, indicating that the communication will take place through the Ethernet port assigned to that IP address.

```python
[...]
[enb]
enb_id = 0x19B
mcc = 460
mnc = 00
mme_addr = 192.168.1.5
gtp_bind_addr = 192.168.1.6
s1c_bind_addr = 192.168.1.6
s1c_bind_port = 0
n_prb = 50
[...]
```

If you want to have more cells, you just need to configure the `gtp_bind_addr` and `s1c_bind_addr` by entering the IP address where it is being executed. Next, you need to enable communication through the ZMQ software to ensure the connection between the simulated enb and ue. Additionally, the same process can be done to connect it with a USRP. In this case, we simulated the connection. This is done in the `rf` section.

```python
[...]
[rf]
rx_gain = 40
tx_gain = 80

# Example for ZMQ-based operation with TCP transport for I/Q samples
device_name = zmq
device_args = fail_on_disconnect = true,tx_port=tcp://*:2000,rx_port=tcp://localhost:2001,id=enb,base_srate=11.52e6
[...]
```

The `enb.conf` file have the next information:

# Configure UE
To modify the UE, the following commands should be used:
```python
sudo su  # Entrar en modo superusuario.
cd       # Ir a la carpeta raíz.
cd /root/.config/srsran/  # Entrar a los archivos de srsran.
nano ue.conf              # Editar archivo ue.conf.
```

First, you need to enable communication through ZMQ software to ensure the connection between the eNB and the simulated UE. This is done in the "rf" section.
```python
[...]
[rf]
freq_offset = 0
tx_gain = 80
srate = 11.52e6

device_name = zmq
device_args = tx_port=tcp://*:2001,rx_port=tcp://localhost:2000,id=ue,base_srate=11.52e6
[...]
```

Next, the `rat.eutra` (Evolved Universal Terrestrial Radio Access) needs to be modified. It is responsible for establishing the connection between a UE and the 4G LTE telecommunications network. In this case, as a 5G network is being implemented, the operators need to be disabled.
```python
[...]
[rat.eutra]
dl_earfcn = 2850
nof_carriers = 0
[...]
```

The `rat.nr` (New Radio) refers to the wireless connection between a UE and the 5G NR telecommunications network.
```python
[...]
[rat.nr]
bands = 3,78
nof_carriers = 1
[...]
```

In addition, the `usim` (Universal Subscriber Identity Module) needs to be modified. It stores the information of IMSI, Ki, and OPc. It is important to note the values entered as they will need to be configured in the UDM to allow the UE's connection.
```python
[...]
[usim]
mode = soft
algo = milenage
opc  = 63BFA50EE6523365FF14C1F45F88737D
k    = 00112233445566778899aabbccddeeff
imsi = 460000123456780
imei = 353490069873319
[...]
```

The `rrc` (Radio Resource Control) is responsible for controlling access to the radio channel, establishing and maintaining the connection between the UE and the mobile network, and managing the necessary radio resources for communication.
```python
[...]
[rrc]
release = 15
[...]
```

On the other hand, the `nas` (Non-Access Stratum) refers to the apn, which manages user identity and authentication, as well as session management and network services used by the user, such as messaging and internet browsing. The same apn name and protocol need to be set in the UDM.
```python
[...]
[nas]
apn = srsapn
apn_protocol = ipv4
[...]
```

Lastly, you add the interface of the UE network that you are going to create.
```python
[...]
[gw]
#netns =
ip_devname = tun_srsue
ip_netmask = 255.255.255.0
[...]
```

The `ue.conf` file have the next information:

