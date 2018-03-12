# シェルでのコマンド補完
kubectlでは、
```
$ kubectl completion bash
```
などとすることで、シェル用の補完情報を生成することができる。

コマンド補完を有効化すると、
```
$ kubectl△（△は半角スペース）
```
と入力した段階でタブキーを押すことで、
```
$ kubectl 
alpha           config          explain         replace
annotate        convert         expose          rolling-update
api-versions    cordon          get             rollout
apply           cp              label           run
attach          create          logs            scale
auth            delete          options         set
autoscale       describe        patch           taint
certificate     drain           plugin          top
cluster-info    edit            port-forward    uncordon
completion      exec            proxy           version
```
のように、後続のコマンドの候補を表示することができる。

```
$ kubectl d
```
まで入力してタブキーを押せば、
```
$ kubectl kubectl d
delete    describe  drain
```
のように、候補を絞り込むこともできる。

## bashでのコマンド補完の有効化
bashを使用している場合、bash-completionが導入されていなければ、最初にbash-completionをインストールする必要がある。
```
[Mac]
$ brew install bash-completion
[CentOS]
$ sudo yum install bash-completion
```
Macの場合は、インストール時に表示されるとおり、~/.bash_profileに、
```
[ -f /usr/local/etc/bash_completion ] && . /usr/local/etc/bash_completion
```
と記載しておく。
CentOSの場合は、yumでのインストール時に
```
/etc/profile.d/bash_completion.sh
```
というファイルが作られるので、明示的に何かをする必要はない。

## kubectl用補完定義ファイルの生成
```
$ kubectl completion bash > kubectl
```
として補完定義ファイルを生成する。

これを、
```
[Mac]
$ sudo cp kubectl /usr/local/etc/bash_completion.d
[CentOS]
$ sudo cp kubectl /etc/bash_completion.d
```
のように、所定のディレクトリに配置すれば、kubectlコマンドへの補完が行われるようになる。

### kubectlコマンドにエイリアスを設定している場合
kubectlと打つのが面倒なので、
```
alias kc=kubectl
```
というエイリアスを設定しているが、この場合、上記手順だけでは
```
$ kc△
```
でタブキーを押した場合などに補完させることができない。

この場合にも補完を有効にするためには、kc用の補完定義ファイルを作成・配置しておく必要がある。

といっても、kubectlと同じ補完をしてくれればよいので、
```
$ kubectl completion bash | sed s/kubectl/kc/g > kc
$ sudo cp kc /usr/local/bash_completion.d
```
のようにすればよいだけである（CentOSの場合は、コピー先は/etc/bash_completion.d）。

いずれも、インストール・設定を行った後で、
```
. .bash_profile
```
などとして設定を読み込むか、新しくシェルを起動することで、補完が有効化される。
