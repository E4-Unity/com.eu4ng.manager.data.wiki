## DataManagerClient

### 설명

- 커스텀 데이터를 다루는 매니저 클래스에 `DataManagerClient`를 상속시키면 `DataManager` 클래스를 직접 사용하지 않으면서 데이터 저장 및 로드 기능을 사용할 수 있습니다.
- 일반적으로 `SaveData`, `DeleteData` 메서드만 사용하시면 됩니다.

### Protected 메서드

- SaveData
- LoadDataAsync
- LoadData
- UnLoadData

### 예시 코드

```csharp
using System;

namespace Eu4ng.Manager.Data.Sample
{
    [Serializable]
    public class SampleSaveData : ISavable
    {
        public int Gold;
    }

    public class SampleDataManagerClient : DataManagerClient<SampleDataManagerClient, SampleSaveData>
    {
        public int Gold
        {
            get => Data.Gold;
            set
            {
                Data.Gold = value;
                SaveData();
            }
        }
    }
}
```