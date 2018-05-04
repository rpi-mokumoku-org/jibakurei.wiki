# JIBAKURE ローカル環境

VirtualBox、Vagrant、Dockerを使った開発環境簡単構築.

## Create VM with CoreOS 

<https://github.com/rpi-mokumoku-org/coreos#coreos-vagrant>
をやる。


## Create JIBAKUREI on VM

1) Clone repository JIBAKUREI

```
git clone git@github.com:rpi-mokumoku-org/jibakurei.git {*}/share/jibakurei
cd {*}/share/jibakurei
```
※{*}/share：Create VM with CoreOS で作成したディレクトリ

2) Clone repository ITAKO

git cloneはwindows環境でもできるが、coreos内で行うこと。そうしないとファイルシステムの違い問題でclone直後に差分が発生する。
```
cd {coreos}
vagrant ssh
git clone git@github.com:rpi-mokumoku-org/itako.git {*}/share/jibakurei/itako
```

3) Clone repository SHAMAN

git cloneはwindows環境でもできるが、coreos内で行うこと。そうしないと...同上
```
cd {coreos}
vagrant ssh
git clone git@github.com:rpi-mokumoku-org/shaman.git {*}/share/jibakurei/shaman
```

4) Startup

```
cd {coreos}
vagrant ssh
cd share/jibakurei/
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
