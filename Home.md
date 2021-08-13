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
超軽量でAlpine Linuxのコマンド。nginxのDockerfileで使用する時に使う。 \
Alpine Linuxはbashがサポートされていないので、もしこのtemplate内のwebコンテナに入る場合はこのコマンド使う。

```
OCI runtime exec failed: exec failed: container_linux.go:380: starting container process caused: exec: "bash": executable file not found in $PATH: unknown
```

`docker compose exec web bash`でdocker shellの中に入ろうとするとこのようにエラーが出る。


## 3. Docker Image, volumesを一掃する

```
docker-compose down --rmi all --volumes --remove-orphans
```
編集中
https://qiita.com/suin/items/19d65e191b96a0079417

Docker for Macを確認すると、Image, volumes全て削除されているはず。


