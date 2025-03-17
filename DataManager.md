## DataManager

### 사용 방법

- 저장할 데이터 클래스에 `ISavable` 인터페이스 상속
- 데이터 불러오기 : `LoadDataAsync` > `WaitForLoading` > `LoadData`
- 데이터 저장 : `SaveData` > `SaveAll`

### API

T : class, ISavable, new()

- SaveData\<T\>()
- SaveDataImmediately\<T\>()
- SaveAll()
- SaveAllAsync()
- LoadData\<T\>()
- LoadDataAsync\<T\>()
- WaitForLoading()
- UnloadData\<T\>()
- DeleteData\<T\>()
- DeleteAll()
