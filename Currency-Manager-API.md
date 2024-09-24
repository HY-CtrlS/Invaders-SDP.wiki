메소드명 (Method Name) | 파라미터 (Parameters) | 반환값 (Return Type) | 설명 (Description)
-- | -- | -- | --
addCurrency | int amount | void | amount의 양만큼 화폐를 지급합니다. (Grants currency equal to the amount.)
spendCurrency | int amount | boolean | amount의 양만큼 화폐를 소비하며, 성공 시 true, 실패 시 false를 반환합니다. (Consumes currency equal to the amount; returns true if successful, false otherwise.)
getCurrency | - | int | 현재 보유 화폐량을 반환합니다. (Returns the current amount of currency.)

CurrencyManager는 FileManager, DrawManager와 같이 싱글톤 스타일 클래스이며, Core.getCurrencyManager()를 통해 객체를 사용할 수 있습니다.

CurrencyManager is a singleton class like FileManager and DrawManager, and the object can be accessed through Core.getCurrencyManager().

---
### 사용 예시 (Usage Example)

#### 예시 1: 화폐를 지급하는 경우 (Example 1: When granting currency)
```java
CurrencyManager currencyManager = Core.getCurrencyManager();
currencyManager.addCurrency(100); // 100 화폐 지급 (Grant 100 currency)
System.out.println("현재 보유 화폐 (Current currency balance): " + currencyManager.getCurrency());
```

#### 예시 2: 화폐를 소비하는 경우 (Example 2: When spending currency)
```java
CurrencyManager currencyManager = Core.getCurrencyManager();
if (currencyManager.spendCurrency(50)) {
    System.out.println("소비 성공! 남은 화폐 (Spending successful! Remaining currency): " + currencyManager.getCurrency());
} else {
    System.out.println("소비 실패! 화폐가 부족합니다. (Spending failed! Not enough currency.)");
}
```