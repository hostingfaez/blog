1. Installation (server)

```bash
sudo apt install -y x11vnc
```

2. Make Folder

```bash
sudo mkdir -p /root/.vnc
```

2. Setup Password

```bash
sudo x11vnc -storepasswd /root/.vnc/passwd
```

2. Auth (server)

```bash
x11vnc -auth guess -display :0 -rfbport 5900 -localhost -forever -bg -rfbauth ~/.vnc/passwd
```

3. Open SSH tunnel (client)

```bash
ssh -L 5900:localhost:5900 zahid@100.108.94.26
```

4. Open Renmina / TigerVNC 

```
localhost:5900
```

![[Pasted image 20261217104249.png]]

![[Pasted image 20261217104945.png]]