# けん玉道リプル 集客専用LP
既存公式HPのロゴ、CSS、イラスト、フォント、教室情報を利用して制作した新規の独立LP。既存HPは変更しない。
## デプロイ
静的サイト。ビルド不要。index.html のあるディレクトリを Netlify の新規プロジェクト ripple-kendama-lp にデプロイする。公開URLが異なる場合、canonical、OGP、JSON-LD、robots.txt、sitemap.xmlを更新する。
## Claude Codeへの引き継ぎ
公式HPの既存UI、色、ロゴ、イラストを維持し、情報は公式サイトと照合する。料金、開催日、認定・大会等の実績を捏造しない。申込は公式HPの既存フォームへ誘導する。UIを変える場合はスマホ確認を行う。
## アクセス計測
既存サイトに公開されている GA4 計測IDを再利用。trial_click、line_click、phone_click はボタン押下のみを計測し、入会やフォーム送信完了ではない。GA4管理画面で hostname とイベントを確認。Search Console は新規URLプロパティの確認・サイトマップ送信が必要。GA4連携権限は現時点未確認。
