# JIBAKURE ローカル環境

VirtualBox、Vagrant、Dockerを使った開発環境簡単構築.

## Create VM with CoreOS 

<https://github.com/rpi-mokumoku-org/coreos#coreos-vagrant>
をやる。


## Create JIBAKUREI development on VM

1) Clone repository JIBAKUREI

```
git clone git@github.com:rpi-mokumoku-org/jibakurei.git ./{jibakurei dir}
cd {jibakurei dir}
```

2) Clone repository ITAKO

```
git clone git@github.com:rpi-mokumoku-org/itako.git ./{jibakurei dir}/itako
```

3) Clone repository SHAMAN

```
git clone git@github.com:rpi-mokumoku-org/shaman.git ./{jibakurei dir}/shaman
```

4) Startup

```
cd {jibakurei dir}
docker-compose up -d
```

4) Access ITAKO

```
http://localhost:53000
```

5) Access SHAMAN

```
http://localhost:53001
```
