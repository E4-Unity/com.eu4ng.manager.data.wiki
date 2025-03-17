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

### 클래스 다이어그램

- 최신

  ![image](https://github.com/E4-Unity/com.eu4ng.utilities/assets/59055049/2ddef34d-27aa-40c5-a9fc-57ebb5006a34)

- Project Island Monkey v0.1.0
  
  ![image](https://github.com/E4-Unity/com.eu4ng.utilities/assets/59055049/c7e434df-1b33-4368-9992-04605b98b790)

- Project Dont Stop v0.1.0

  ![image](https://github.com/E4-Unity/com.eu4ng.utilities/assets/59055049/3970f3d9-170b-42d9-b57a-56e423e0067b)
