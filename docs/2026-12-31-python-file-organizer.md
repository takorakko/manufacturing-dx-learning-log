# 2026-12-31 Pythonファイル整理ツール

- 対象フォルダ内のファイルを拡張子ごとにフォルダ整理するツールを作成
- 使った部品: pathlib（Path.iterdir / suffix / is_file）、mkdir(exist_ok=True)、rename、continue
- フォルダ自体は is_file で除外、拡張子なしは「その他」へ