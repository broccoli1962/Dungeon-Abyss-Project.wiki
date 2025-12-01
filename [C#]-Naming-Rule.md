# 개요

본 문서는 [Unity 공식 문서](https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity) 및 [Microsoft 공식 문서](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names)를 기반으로 작성된 명명 규칙 문서입니다.

Unity에서는 Microsoft 기반의 규칙을 추천하며 주요 설명은 다음과 같습니다.

# 설명

### Namespace

네임스페이스(Namespace)는 언더바(`_`)가 없는 파스칼 케이스을 이용하여 이름 짓는다.

**예시**

```csharp
namespace Backend.Character.Object
```

### Class/Struct

파스칼 케이스를 따르며 언더바를 사용하거나 `C`, `cls`, 또는 `I` 접두사를 사용하면 안된다. 클래스는 클래스를 포함하고 있는 네임스페이스와 같은 이름을 사용해서는 안된다. 3글자 이상의 어떠한 약어라도 파스칼 케이스를 따라 모두 대문자로 작성해서는 안된다. 가능하면 약어를 피해 명사를 사용하도록 권장한다.

> [!NOTE]
> 파일에 `MonoBehaviour`가 있는 경우, 소스 파일 이름이 일치해야 한다. 파일에 다른 내부 클래스가 있을 수 있지만 파일당 하나의 `MonoBehaviour`를 상속한 클래스가 있어야 한다.

**예시**

```csharp
namespace Backend.Example
{
    public class Sample
    {
        // ...
    }
}
```

```csharp
namespace Backend.Example
{
    public struct Sample
    {
        // ...
    }
}
```

### Interface

클래스 명명 규칙을 따르나 대문자 `I`로 시작한다.

**예시**

```csharp
namespace Backend.Example
{
    public interface ISample
    {
        // ...
    }
}
```

### Enum

파스칼 케이스를 따르며 언더바를 사용하거나 `E` 접두사를 사용하면 안된다. 열거자는 열거자를 포함하고 있는 네임스페이스와 같은 이름을 사용해서는 안된다. 3글자 이상의 어떠한 약어라도 파스칼 케이스를 따라 모두 대문자로 작성해서는 안된다. 가능하면 약어를 피해 명사를 사용하도록 권장한다.

> [!CAUTION]
> `System.FlagsAttribute`로 표시된 비트 열거형은 이 규칙의 예외이다. 두 개 이상의 유형을 나타내므로 일반적으로 이러한 유형을 복수화해야 한다.

**예시**

```csharp
namespace Backend.Example
{
    public enum Sample
    {
        // ...
    }
}
```

### Field

변수와 필드의 경우 다음 규칙을 고려해야 한다.

- 변수 이름에 명사를 사용한다. 변수 이름은 특정한 사물이나 상태를 나타내므로 명확하고 구체적이어야 한다. 변수가 `boolean` 형식인 경우를 제외하고 이름을 지정할 때 명사를 사용한다.
    - `boolean` 변수일 경우, 접두사를 동사(`is`, `has`)로 설정한다. 해당 변수는 `true` 또는 `false` 값을 나타낸다.
- 유의미한 이름을 사용해야 한다. 수학적이 아니라면 약어를 사용하지 않는 것을 권장한다. 변수 이름은 변수의 목적을 나타낸다.
- 단일 문자 변수는 루프(`for`, `while` 문)와 수식에 적합하지만 다른 상황에서는 약어를 사용하지 않는다. 명확성은 시간을 절약하는 것보다 더 중요하기 때문이다.

다음은 접근지정자 또는 수정자(modifier)에 대한 명명 규칙들이다.

- **`private`/`internal`**: 언더바(`_`)로 시작하는 카멜 케이스를 따른다.
- **`public`/`protected`**: 파스칼 케이스를 따르며, 언더바를 사용해서는 안된다. 약어를 사용하지 않는 것을 권장한다.
- **`[SerializeField]`** **`private`/`internal`/`protected`/`public`**: 카멜 케이스를 따른다. 약어를 사용하지 않는 것을 권장한다.
- **`const`**: 파스칼 케이스를 따르며, 언더바를 사용해서는 안된다. 약어를 사용하지 않는 것을 권장한다.

**예시**

```csharp
using UnityEngine;

namespace Backend.Example
{
    public class Sample : MonoBehaviour
    {
        [SerializeField] private float field01;
        [SerializeField] public float field02;

        private float _field03;
        internal float _field04;
        protected float Field05;
        public float Field06;

        private const string ConstantField;
        private static string _staticField;
    }
}
```

### Method

메서드같은 경우 다음과 같은 규칙을 고려해야 한다.

- 이름을 동사로 시작해야 한다.
    - `boolean` 형식을 반환하는 경우, 접두사를 동사(`Is`, `Has`)로 설정한다.
- 파스칼 케이스를 따르며 이벤트 핸들러를 제외하고 언더바(`_`)를 사용해서는 안된다. 약어를 사용하지 않는 것을 권장한다.
- 주체의 이벤트 발생 메서드는 `On`으로 접두사를 설정한다.

**예시**

```csharp
namespace Backend.Example
{
    public class Sample
    {
        public float DoSomething()
        {
            // ...
        }
    }
}
```

### Property

파스칼 케이스를 따르며, 언더바를 사용해서는 안된다. 약어를 사용하지 않는 것을 권장한다.

**예시**

```csharp
namespace Backend.Example
{
    public class Sample
    {
        public float Properties { get; private set; }
    }
}
```

### Parameter

카멜 케이스를 따른다. 약어를 사용하지 않는 것을 권장한다.

**예시**

```csharp
namespace Backend.Example
{
    public class Sample
    {
        public float DoSomething(float parameterValue)
        {
            // ...
        }
    }
}
```

# 참조

### Unity Technologies

- **[Naming and code style tips for C# scripting](https://unity.com/how-to/naming-and-code-style-tips-c-scripting-unity)**

### Microsoft

- **[C# identifier naming rules and conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names)**