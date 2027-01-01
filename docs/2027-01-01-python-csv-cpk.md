# 2027-01-01 Python CSV集計ツール

- 項目別に分類したCSVの集計ツールを作成（設備ごとの測定値を集計し、平均・標準偏差・Cp・Cpkを算出）
- 使った部品: csv.DictReader、dict.setdefault、statistics.mean / stdev、f文字列の書式指定（{値:.3f}）
- 読み込みと集計は2段階に分ける。測定値は文字列で入るので float() で変換