## CurrencyManager
메서드명 | 파라미터 | 반환값 | 설명 | 외부 메서드
-- | -- | -- | -- | --
addCurrency | int amount | void | amount만큼의 화폐를 파일에 저장한다. | FileManager.loadCurrency, FileManager.saveCurrency
spendCurrency | int amount | boolean | amount가 현재 가지고 있는 화폐보다 크지 않으면, amount만큼 화폐를 감소시키고 true를 반환한다. 그렇지 않으면 false를 반환한다. | FileManager.loadCurrency, FileManager.saveCurrency
getCurrency | - | int | 파일에서 화폐량을 읽어와 반환한다. | FileManager.loadCurrency 사용
calculateCurrency | int score, double hitrate | int | 점수와 명중률을 바탕으로 얻는 화폐 양을 계산한다. 그 값을 반환한다. | -


## FileManager
메서드명 | 파라미터 | 반환값 | 설명 | 외부 메서드
-- | -- | -- | -- | --
loadCurrency | - | int | 'currency' 파일에서 화폐를 읽어와 반환한다. |
saveCurrency | int currency | - | currency의 양으로 'currency' 파일에 저장한다. |
loadGem      | - | int | 'currency' 파일에서 gem의 양을 읽어와 반환한다. |
saveGem      | int gem    | - | gem의 양으로 'currency' 파일에 gem을 저장한다. |
