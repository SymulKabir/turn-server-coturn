### Install coturn
```bash
sudo apt update
sudo apt install coturn -y
```
### Enable coturn service
Edit the default config:
```bash
sudo nano /etc/default/coturn
```
Find and uncomment this line:
```bash
TURNSERVER_ENABLED=1
```
Save and exit.
### Configure TURN server
Edit main config file:
```bash
sudo nano /etc/turnserver.conf
```

```bash
sudo nano /etc/turnserver.conf
```

Add or update the following basic config:
###
```bash
listening-port=3478
listening-ip=0.0.0.0

fingerprint
lt-cred-mech

realm=mail.micple.com
server-name=mail.micple.com

user=webrtc:yourpassword123

external-ip=76.13.185.44

min-port=49152
max-port=65535

no-loopback-peers
no-multicast-peers

verbose
```

### Open firewall ports
If using UFW:
```bash
sudo ufw allow 3478/tcp
sudo ufw allow 3478/udp
sudo ufw allow 49152:65535/udp
```
These UDP ports are important for media relay. 

### Start and enable service
```bash
sudo systemctl restart coturn
sudo systemctl enable coturn
```
Check status: 
```bash
sudo systemctl status coturn
```
 