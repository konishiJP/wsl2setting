# wsl2setting

## wsl2

```sh
sudo nano /etc/wsl.conf
```

```sh
[boot]
systemd=true
### Windows側 PATH の引き継ぎを止める
[interop]
appendWindowsPath = false
```

## ~/bin

```sh
ln -s "$(pwd)/bin" "${HOME}/bin"
```
