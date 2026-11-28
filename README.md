# aws-xaas-practice

1つのアプリ（蔵書管理API）を、AWS 上で **IaaS / PaaS / CaaS / FaaS** の4つの形で構築するプロジェクトです。
同じアプリを載せ替えることで、サービスモデルごとに「自分で用意するもの」と「AWS に任せられるもの」の違いを比較します。

このリポジトリは全体の入口です。各構成のリポジトリと解説記事へのリンクをまとめています。

## アプリ：蔵書管理API

本を登録・一覧・削除する簡易 REST API です。どの構成でも同じ仕様で動かします。

| メソッド | パス | 内容 |
|---|---|---|
| `POST` | `/api/v1/books` | 書籍登録（ISBN から Google Books API でタイトル・著者を自動補完） |
| `GET` | `/api/v1/books` | 一覧取得 |
| `GET` | `/api/v1/books/{id}` | 詳細取得 |
| `DELETE` | `/api/v1/books/{id}` | 削除 |
| `GET` | `/api/health` | ヘルスチェック |

登録時に外部 API（Google Books API）を呼ぶため、どの構成でも「アプリから外部へ通信する経路」をどう用意するかが論点になります。

## 構成一覧

| モデル | リポジトリ | 主な AWS サービス | 状態 | 記事 |
|---|---|---|---|---|
| IaaS | [aws-xaas-practice-iaas](https://github.com/yuuta-09/aws-xaas-practice-iaas) | VPC, NAT Gateway, EC2, ALB, Auto Scaling | 構築中 | （準備中） |
| PaaS | bookshelf-paas | Elastic Beanstalk | 未着手 | - |
| CaaS | bookshelf-caas | （未定） | 未着手 | - |
| FaaS | bookshelf-faas | （未定） | 未着手 | - |

## Zenn 記事

| 記事 | 対応リポジトリ |
|---|---|
| （準備中） | - |

<!-- 公開後に追記: [記事タイトル](https://zenn.dev/<ユーザー名>/articles/<slug>) -->