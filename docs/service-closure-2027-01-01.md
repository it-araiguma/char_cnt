# 文字数カウント（count.it-araiguma.com）閉鎖記録

- 実施日: 2027年1月1日
- 対象サービス: 文字数カウント（`https://count.it-araiguma.com/`）
- リポジトリ: `it-araiguma/char_cnt`
- 閉鎖理由: 管理対象およびセキュリティ維持負担の削減（直近28日間の実績: 表示1,458回、クリック2回、利用者12人）。

## 閉鎖方式

- `count.it-araiguma.com` の HTTP / HTTPS の全パスで、HTTP `410 Gone` と静的な終了案内（`このサービスは終了しました。`）を返却。
- 広告（AdSense）、計測（GA4）、外部リソース読み込み、他サイトへの誘導は一切含めない。
- `Clear-Site-Data: "cache", "storage"`、`Cache-Control: no-store, no-cache, must-revalidate`、`X-Robots-Tag: noindex, nofollow` を応答ヘッダーに付与。
- 端末側に残った旧 PWA Service Worker を確実に解除するため、`/sw.js` のみ HTTP `200` で自己解除・全キャッシュ削除・クライアント再ナビゲーションを行う静的スクリプトを返却。
- 元の配置ディレクトリ（`dist/pwa` を含むソース一式）、ログ、SSL証明書、DNS レコードは削除せず保持。

## 変更対象（VPS）

- Apache 仮想ホスト設定: `/etc/httpd/conf.d/char_cnt.conf`（`apachectl configtest` 後に `apachectl graceful` 反映）
- 閉鎖用静的配信ディレクトリ（新規作成）: `/home/appuser/public_html/char_cnt_closed_410/`
  - `410.html`（終了案内）
  - `sw.js`（旧 Service Worker 自己解除・キャッシュ削除スクリプト）
- 既存サイト側の参照除去:
  - `it-araiguma.com` 固定ページ ID `971`（個人開発）から文字数カウントのブロックを除去
  - `it-araiguma.com` 子テーマ `swell_child/inc/schema-itemlist.php` から文字数カウントの ItemList 要素を除去

## 控えの保存場所

- `/home/appuser/backups/char_cnt_closure_20270101/`
  - `char_cnt.conf.orig`（閉鎖前の Apache 仮想ホスト設定）
  - `schema-itemlist.php.orig`（閉鎖前の子テーマ ItemList 定義）
  - `wp_post_971.html.orig`（閉鎖前の固定ページ ID `971` 本文）
- 元アプリ・配信ファイル一式: `/home/appuser/public_html/char_cnt/`（未削除で保持）
- 既存の過去控え: `/etc/httpd/conf.d/char_cnt.conf.bak-20261121`

## 戻す手順

1. Apache 仮想ホスト設定を復元し、構文確認後にリロードする。
   ```bash
   sudo cp -a /home/appuser/backups/char_cnt_closure_20270101/char_cnt.conf.orig /etc/httpd/conf.d/char_cnt.conf
   sudo /usr/sbin/apachectl configtest
   sudo /usr/sbin/apachectl graceful
   ```
2. 必要に応じて `it-araiguma.com` の案内と構造化データを復元する。
   ```bash
   sudo cp -a /home/appuser/backups/char_cnt_closure_20270101/schema-itemlist.php.orig /home/appuser/public_html/it-araiguma/wp-content/themes/swell_child/inc/schema-itemlist.php
   sudo -u apache /usr/local/bin/wp --path=/home/appuser/public_html/it-araiguma post update 971 /home/appuser/backups/char_cnt_closure_20270101/wp_post_971.html.orig
   ```
3. `https://count.it-araiguma.com/` が HTTP `200` でアプリを返すことを確認する。

## 2027年1月31日以降の削除対象（検索インデックス消去確認後）

- Cloudflare DNS レコード: `count.it-araiguma.com`（A / AAAA / CNAME 等の該当レコード）
- Let's Encrypt 証明書および更新設定:
  - `/etc/letsencrypt/live/count.it-araiguma.com/`
  - `/etc/letsencrypt/archive/count.it-araiguma.com/`
  - `/etc/letsencrypt/renewal/count.it-araiguma.com.conf`
- Apache 仮想ホスト設定:
  - `/etc/httpd/conf.d/char_cnt.conf`
  - `/etc/httpd/conf.d/char_cnt.conf.bak-20261121`
- 閉鎖用静的配信ディレクトリ:
  - `/home/appuser/public_html/char_cnt_closed_410/`
- 必要に応じて元ディレクトリ・ログ（保持判断後）:
  - `/home/appuser/public_html/char_cnt/`
  - `/home/appuser/logs/char_cnt/`
