# Namespace

네임스페이스의 루트는 Backend로 고정.

```csharp
namespace Backend.<Directory-Name>
```

# Statement

`for`, `while`, `if` 문에 대하여 중괄호 들여쓰기를 사용

```csharp
if (a == b)
{
    a = b;
}
```

# Type

`var` 타입 사용에 대하여 가독성이 모호해질 우려가 있어 권장하지 않음. 

아래는 예외 사항의 목록입니다.

- `for` 문의 초기식, `foreach` 문에서의 사용은 권장합니다.
- 타입이 명확하게 주어지는 제네릭 형식에서의 사용은 권장합니다.

```csharp
for (var i = 0; i < 10; i++)
{
    // ...
}

foreach (var value in values)
{
    // ...
}

TryGetComponent<SpriteRenderer>(out var component);
```

