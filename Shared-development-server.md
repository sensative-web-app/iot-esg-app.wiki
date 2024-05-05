For facilitating pair programming, there is a development server hosted in CSCloud, which provides a shared desktop over VNC.

SSH address: `sensative@cscloud7-14.lnu.se` <br>
VNC address: `localhost::5901`

To connect, use SSH to login, forward a port through the tunnel and connect with a VNC client (such as [TigerVNC](https://tigervnc.org/)) to the forwarded port. Make sure you're connected to the LNU VPN to be able to access CSCloud.

Ask someone with access to server to add your public SSH key to `~/.ssh/authorized_keys`.

For example:

```
$ ssh -v -Nf -o ExitOnForwardFailure=yes -L 5901:localhost:5901 sensative@cscloud7-14.lnu.se
$ vncviewer localhost::5901
```

Or use the the `-via` option to set up the SSH tunnel automatically:

```
$ vncviewer localhost::5901 -via sensative@cscloud7-14.lnu.se
```

SSH host key fingerprints:
```
ED25519: SHA256:I0LSATwF9JrWZVEi0PSWydfl9lSDSgC42jroR7Ae7tY
RSA:     SHA256:QMhgPQsacatqwVUr1wlaYyk+ApTM3zCHFPCRbaqY63Y
ECDSA:   SHA256:O4DU2BskhNzGN6Ozi7BMj5qZZQLP9Co4EjzUI/6JAHw
```
