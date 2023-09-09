### 1) Add a reference to an abstract UdonLogger in your U# class

```csharp
using UdonSharp;
using UnityEngine;
using Varneon.VUdon.Logger.Abstract;

namespace Examples
{
    public class MyScript : UdonSharpBehaviour
    {
        [SerializeField]
        private UdonLogger logger;
    }
}
```

### 2) Invoke any logging methods on the declared logger

```csharp
using UdonSharp;
using UnityEngine;
using Varneon.VUdon.Logger.Abstract;

namespace Examples
{
    public class MyScript : UdonSharpBehaviour
    {
        [SerializeField]
        private UdonLogger logger;

        private void Start()
        {
            logger.Log("This is a normal log entry");

            logger.LogWarning("This is a warning log entry");

            logger.LogError("This is an error log entry");
        }
    }
}

```

### 3) Add UdonConsole into your scene

* Drag and drop the `UdonConsole` prefab from `Packages/com.varneon.vudon.logger/Runtime/Prefabs/UdonConsole.prefab` into your scene

![image](https://github.com/Varneon/VUdon-Logger/assets/26690821/6a90cb9f-9f47-4f18-bffd-f1d71aca8df3)

### 4) Assign the UdonConsole to your script

![image](https://github.com/Varneon/VUdon-Logger/assets/26690821/55c74a7f-3a07-4ab2-ad42-179ab75eba0c)

### 5) Enter play mode or build your world

![image](https://github.com/Varneon/VUdon-Logger/assets/26690821/de841f1e-166b-4043-839f-5cee727bb3be)