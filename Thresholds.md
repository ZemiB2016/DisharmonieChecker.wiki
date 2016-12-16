# 基本的なmetrics
* AVG(Average): 平均
* STDEV(Standard deviation): 標準偏差

# 主なThresholds
* Low: `AVG - STDEV`
* High: `AVG + ATDEV`
* Very High: `(AVG + STDEV) * 1.5`

# よく使われるmetrics
* NOM: 1クラスあたりのメソッドの数の平均
* LOC: 1メソッドあたりのコードの行数
* CYCLO: 1行あたりの循環的複雑度
* WMC: `CYCLO/LOC * LOC/Method * NOM/Class`