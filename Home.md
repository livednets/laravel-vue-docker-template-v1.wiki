## 1.ファイル変更の反映方法まとめ

**Dockerfile追加後やソースコードの反映** \
image
```
docker compose build
```

container
```
docker compose up -d
```


**docker-compose.yml変更の反映** 
```
docker compose up -d
```

<br />

## 2. ashコマンド
超軽量でAlpine Linuxのコマンド。nginxのDockerfileで使用している。 \
Alpine Linuxはbashがサポートされていない。

```
OCI runtime exec failed: exec failed: container_linux.go:380: starting container process caused: exec: "bash": executable file not found in $PATH: unknown
```

`docker compose exec web bash`でdocker shellの中に入ろうとするとこのようにエラーが出る。



