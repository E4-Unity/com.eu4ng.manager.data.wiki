## DataManagerClient

### 설명

커스텀 데이터를 다루는 매니저 클래스에 `DataManagerClient`를 상속시키면 `DataManager` 클래스를 직접 사용하지 않으면서 데이터 저장 및 로드 기능을 사용할 수 있습니다.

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

        /* MonoSingleton */

        protected override void OnInitialize()
        {
            base.OnInitialize();

            ++Gold;
        }
    }
}
```