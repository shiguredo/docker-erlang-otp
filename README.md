# Erlang/OTP Dockerfile 置き場

## 対応プラットフォーム

- Ubuntu x86_64
  - 26.04
  - 24.04
- Ubuntu arm64v8
  - 26.04
  - 24.04
- RHEL x86_64
  - 10
  - 9
  - 8

## AWS-LC

- Erlang/OTP は [AWS-LC](https://github.com/aws/aws-lc) を利用してビルドしています
- OpenSSL 版は 29.0.x までで、29.1 以降は AWS-LC のみを提供しています
- ML-KEM / ML-DSA に対応した耐量子暗号 (PQC) パッケージは `-aws-lc-pqc-` 付きのタグで提供しています

## 管理ポリシー

- Erlang/OTP 入りイメージ
- Erlang/OTP のリリースに追従していく

## ライセンス

Apache License 2.0

```text
Copyright 2015 Shiguredo Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
