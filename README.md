> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_show_plans` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_show_plans/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_show_plans for Windows

Own-build packaging of upstream 2.1.8 (92ecb21f8f2307a4bc7db8f01623599e75930fc2), targeting PostgreSQL 15–18 x64. SQL extension default_version is 2.1; it is distinct from upstream 2.1.8. Requires shared_preload_libraries=pg_show_plans.

The build hook reuses the Catalog native pilot MSVC correction: PG_FUNCTION_INFO_V1 supplies the redundant function declaration. LICENSE is the exact upstream 2.1.8 PostgreSQL License, retained in each package. CI artifacts are unsigned; signing and publication use the shared owner-source route and remain separate owner operations.
