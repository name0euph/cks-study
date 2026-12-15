# kubelet の認証・認可

- 学習日: 2026-12-15
- CKS 分野: Cluster Setup / クラスタのセキュリティ強化
- 状態: 座学（実機演習は未実施）

## 1. 何を守るのか

各 Node の kubelet は Pod の実行管理だけでなく、HTTPS API（通常 TCP 10250）も提供する。メトリクス取得などに使われる一方、コンテナ操作にもつながるため、アクセス制御が重要。

ここでは kubelet **への** リクエストの認証・認可を扱う。kubelet **から** kube-apiserver への Node 認証・Node authorizer とは別の話。

## 2. 認証と認可の流れ

```text
Prometheus 等のクライアント（Bearer token）
        │ HTTPS :10250
        ▼
      kubelet
        │ ① TokenReview: このトークンは誰のもの？
        ├─────────────────────► kube-apiserver
        │ ◄─────────────────── ユーザー名・グループ等
        │
        │ ② SubjectAccessReview: このユーザーが
        │    この Node の subresource を操作してよい？
        ├─────────────────────► kube-apiserver
        │                       Authorizer（RBAC 等）
        │ ◄─────────────────── allowed / denied
        ▼
      kubelet が実際の要求を許可・拒否
```

- 認証 (Authentication): 呼び出し元の身元を確定する。
  - X.509 クライアント証明書: kubelet が信頼する CA で検証する。
  - Bearer token: Webhook 認証を使用する場合、API Server の TokenReview に照会する。
  - 匿名認証: 有効なら、他の認証方式で拒否されなかった認証情報なしの要求は匿名として扱われる。通常は無効にする。
- 認可 (Authorization): 認証した主体が要求した操作を実行できるか判定する。
  - AlwaysAllow: 認証後の要求をすべて許可する。
  - Webhook: SubjectAccessReview で API Server に判定を委譲する。

**今回の理解ポイント:** 各 Node に個別の RBAC ルールを書くわけではない。kubelet は認可処理を API Server に問い合わせ、クラスタ全体で管理するポリシー（RBAC など）を利用する。API Server が元の HTTPS リクエストを中継する必要はない。Webhook の結果はキャッシュされる場合があり、毎回ネットワーク越しに照会するとは限らない。

### API の使い分け

| API | API group/version | 役割 |
| --- | --- | --- |
| TokenReview | authentication.k8s.io/v1 | トークンの検証とユーザー情報取得 |
| SubjectAccessReview | authorization.k8s.io/v1 | 特定ユーザーの操作可否を照会 |
| ClusterRole / ClusterRoleBinding | rbac.authorization.k8s.io/v1 | 権限そのものを定義・付与 |

通常の設定では、Review オブジェクトを人間が YAML で作り続ける必要はない。kubelet が自身の kubeconfig の資格情報を使って Review を発行する。Review の作成権限と、呼び出し元に与える kubelet API の操作権限は別。Review は永続化するポリシーではない。

## 3. kubelet の URL と RBAC の対応

kubelet が HTTP リクエストのメソッド・パスを Kubernetes の認可属性に変換する。

| HTTP method | 認可 verb |
| --- | --- |
| GET / HEAD | get |
| POST | create |
| PUT | update |
| PATCH | patch |
| DELETE | delete |

従来のパス対応（Fine-grained authorization の追加チェックを除く）:

| kubelet API のパス | RBAC resources |
| --- | --- |
| /stats または /stats/... | nodes/stats |
| /metrics または /metrics/... | nodes/metrics |
| /logs または /logs/... | nodes/log |
| /spec または /spec/... | nodes/spec |
| /checkpoint または /checkpoint/... | nodes/checkpoint |
| その他 | nodes/proxy |

Node はクラスタスコープのリソース。API group と namespace は空文字列、resource name は対象 kubelet の Node 名。

例えば worker01 の `GET /metrics/cadvisor` は `get nodes/metrics`（resourceName: worker01）としてチェックされる。kubelet の URL が Kubernetes API Server 上に存在するという意味ではなく、認可属性へのマッピングである。

Kubernetes v1.36 から安定機能になった KubeletFineGrainedAuthz が有効なら、/pods と /runningPods は nodes/pods、/healthz は nodes/healthz、/configz は nodes/configz を先にチェックし、許可されない場合は nodes/proxy へフォールバックする。試験環境のバージョンと feature gate を確認する。

**注意:** nodes/proxy は強い権限。GET でも WebSocket などを用いたコンテナ操作が可能な場合があり、読み取り専用とは考えない。メトリクス収集だけが目的なら nodes/metrics に限定する。

## 4. kubeadm 環境における設定箇所

一般的な kubeadm 環境では Node 上の `/var/lib/kubelet/config.yaml` を編集する。実際の起動引数、設定パス、上書き設定は環境によって異なるため、事前に確認する。

```bash
sudo systemctl cat kubelet
ps -ef | grep '[k]ubelet'
sudo cat /var/lib/kubelet/kubeadm-flags.env
```

KubeletConfiguration の関連部分（既存設定にマージし、他項目を消さない）:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
  x509:
    clientCAFile: /etc/kubernetes/pki/ca.crt
authorization:
  mode: Webhook
readOnlyPort: 0
```

- clientCAFile は既存の正しい CA パスを維持する。これは kubelet がクライアント証明書を検証するための CA であり、kubelet のサーバー証明書とは用途が異なる。
- 旧来の unauthenticated read-only port（通常 10255）を 0 で無効化。
- 起動フラグ `--anonymous-auth=false`、`--authentication-token-webhook=true`、`--authorization-mode=Webhook`、`--read-only-port=0` による設定もある。設定ファイルとの競合・優先順位に注意する。
- kubeadm の初期設定と kubelet 単体のデフォルトは同一とは限らない。

## 5. CKS 想定問題と解答

以下は学習用のオリジナル問題であり、実際の試験問題ではない。コマンドは kubeadm / systemd の演習環境を想定している。

### Q1. kubelet のハードニング（10分）

worker01 にログインして、次の条件を満たすよう kubelet を設定せよ。

- 匿名認証を無効化
- Bearer token の Webhook 認証を有効化
- 認可モードを Webhook に設定
- read-only port を無効化
- kubelet 再起動後も Node が Ready で、無認証アクセスが拒否されることを確認

<details>
<summary>解答</summary>

```bash
ssh worker01
sudo cp -a /var/lib/kubelet/config.yaml /var/lib/kubelet/config.yaml.bak
sudoedit /var/lib/kubelet/config.yaml
```

既存の YAML の対応箇所を変更する（CA 設定等の他フィールドは保持）。

```yaml
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
authorization:
  mode: Webhook
readOnlyPort: 0
```

```bash
sudo systemctl restart kubelet
sudo systemctl is-active kubelet
sudo journalctl -u kubelet -n 50 --no-pager
sudo ss -lntp | grep -E ':10250|:10255'
curl -ksS -o /dev/null -w '%{http_code}\n' https://127.0.0.1:10250/metrics
exit
kubectl get node worker01
kubectl wait --for=condition=Ready node/worker01 --timeout=120s
```

期待値: kubelet が active、10255 が LISTEN していない、curl が 401、Node が Ready。必要に応じて既存の kubectl logs / 監視の動作も確認する。curl の -k は演習で localhost の TLS 証明書名の不一致を回避するためだけに使う。本番クライアントでは信頼する CA と一致するホスト名で TLS 検証を行う。

もし systemd unit / drop-in の設定も変更した場合は再起動前に `sudo systemctl daemon-reload` が必要。config.yaml だけの変更なら通常不要。起動失敗時は journal を確認し、必要ならバックアップを戻す。

</details>

### Q2. メトリクス収集用 ServiceAccount に最小権限を付与（10分）

既存 namespace monitoring の ServiceAccount metrics-reader に、worker01 の kubelet HTTPS API の /metrics と /metrics/cadvisor を GET する権限を与えよ。nodes/proxy や Secret の読み取り権限は付与しない。

<details>
<summary>解答</summary>

kubelet では Webhook 認証・認可が有効であり、ServiceAccount のトークンが受理されることを前提とする。

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: metrics-reader
  namespace: monitoring
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: worker01-metrics-reader
rules:
  - apiGroups: [""]
    resources: ["nodes/metrics"]
    resourceNames: ["worker01"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: worker01-metrics-reader
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: worker01-metrics-reader
subjects:
  - kind: ServiceAccount
    name: metrics-reader
    namespace: monitoring
```

YAML を metrics-reader.yaml として保存し、適用する。

```bash
kubectl apply -f metrics-reader.yaml
kubectl auth can-i get nodes/worker01 --subresource=metrics \
  --as=system:serviceaccount:monitoring:metrics-reader
kubectl auth can-i get nodes/worker01 --subresource=proxy \
  --as=system:serviceaccount:monitoring:metrics-reader
kubectl auth can-i get secrets -n monitoring \
  --as=system:serviceaccount:monitoring:metrics-reader
```

期待値は順に yes / no / no（別の既存権限がない場合）。can-i は API Server 側の認可確認であり kubelet の認証やネットワーク疎通までは保証しない。

実際に呼び出せることを確認する例（演習環境で Node への名前解決・経路と適切な kubelet サーバー CA が用意されている場合）:

```bash
TOKEN=$(kubectl -n monitoring create token metrics-reader --duration=10m)
curl --cacert /path/to/kubelet-serving-ca.crt \
  -H "Authorization: Bearer ${TOKEN}" \
  https://worker01:10250/metrics
unset TOKEN
```

HTTP 200 を確認。Node の情報を Kubernetes API Server の proxy 経由で取得する方式とは、必要な権限が異なることに注意。トークンはログや Git に残さない。

</details>

### Q3. SubjectAccessReview と URL のマッピング（理解確認）

metrics-reader が worker01 の `GET /metrics/cadvisor` にアクセスした。kubelet は API Server にどのような SubjectAccessReview を送るか。これは人間が作成する必要があるか。

<details>
<summary>解答</summary>

リクエストの認可属性の模式例（実際は kubelet が生成する。ユーザー情報の extra などは省略）。

```yaml
apiVersion: authorization.k8s.io/v1
kind: SubjectAccessReview
spec:
  user: system:serviceaccount:monitoring:metrics-reader
  groups:
    - system:serviceaccounts
    - system:serviceaccounts:monitoring
    - system:authenticated
  resourceAttributes:
    group: ""
    namespace: ""
    verb: get
    resource: nodes
    subresource: metrics
    name: worker01
```

API Server は `status.allowed` などで可否を回答し、kubelet が要求を処理するか決定する。通常、人間がこの YAML を作って配置する必要はない。人間が管理するのは ClusterRole / ClusterRoleBinding 等のポリシーと kubelet の設定。

</details>

### Q4. トラブルシューティング（5分）

Webhook 認証・認可を有効化後、監視システムから kubelet へのアクセスが失敗した。401、403、接続失敗の場合にどこを確認するか。

<details>
<summary>解答</summary>

| 症状 | 最初に確認すること |
| --- | --- |
| 401 Unauthorized | 認証情報の有無、期限、audience、TokenReview、クライアント証明書 |
| 403 Forbidden | 呼び出し主体、HTTP method と subresource の対応、ClusterRoleBinding、SubjectAccessReview |
| TLS 検証エラー | サーバー証明書の CA・SAN・有効期限、クライアント側の接続先 |
| Timeout / connection refused | kubelet の起動状況、port、FW、ネットワーク経路 |
| Review API エラー | kubelet の kubeconfig、API Server への到達性、Review API の呼び出し権限 |

`kubectl auth can-i` は認可の切り分けに使い、実際の HTTP レスポンス、kubelet ログ、Node Ready をあわせて調べる。原因不明のまま AlwaysAllow や匿名認証へ戻さない。

</details>

## 6. 復習チェック

- [ ] kubelet へのアクセスと kubelet から API Server へのアクセスを区別できる
- [ ] TokenReview と SubjectAccessReview の役割と API group を説明できる
- [ ] URL と HTTP method を RBAC の認可属性に変換できる
- [ ] kubelet 設定変更・再起動・Ready 確認・401 確認まで実施できる
- [ ] ServiceAccount に nodes/metrics だけを付与して正負の認可を確認できる
- [ ] nodes/proxy の危険性を説明できる

## 参考資料

- [Kubelet authentication/authorization](https://kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/)
- [Kubelet Configuration (v1beta1)](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/)
- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Authorization Overview](https://kubernetes.io/docs/reference/access-authn-authz/authorization/)
