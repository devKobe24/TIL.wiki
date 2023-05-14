# do-catch 구문

---

> Swift에서 ‘`**do-catch**`’구문을 사용하여 에러 처리를 할 수 있습니다.
이 구문을 사용하면 코드 실행 중 발생하는 에러를 잡아내고 처리할 수 있습니다.
> 

Swift의 에러 처리는 구조화된 접근 방식을 따라 에러를 우아하게 처리하며 적절하게 대응할 수 있도록합니다.

‘`**do-catch**`’구문은 ‘`**do**`’ 블록과 ‘`**catch**`’ 블록으로 구성됩니다.

‘`**do**`’블록 내에는 에러를 발생시킬 수 있는 코드를 작성합니다.

만약 에러가 발생하면 ‘`**do**`’ 블록을 벗어나 에러가 전파됩니다.

‘`**catch**`’ 블록은 특정 타입의 에러를 처리하기 위해 사용됩니다.

여러 개의 ‘`**catch**`’ 블록을 사용하여 각각 다른 종류의 에러를 개별적으로 처리할 수 있습니다.

각 ‘`**catch**`’ 블록에는 던져진 에러와 일치하는 패턴이 포함되며, 

해당 패턴과 일치하는 경우에만 ‘`**catch**`’ 블록 내의 코드가 실행됩니다.

다음은 ‘`**do-catch**`’ 구문을 보여주는 간단한 예제입니다.

```swift
do {
	// 에러를 발생시킬 수 있는 코드
	let result = try someFunctionThatThrows()
	// 성공적인 결과를 처리하는 코드
} catch {
	// 에러를 처리하는 코드
	print("에러가 발생했습니다: \(error)")
}
```

이 예제에서, 만약 ‘`**someFunctionThatThrows()**`’가 에러를 던진다면, 해당 에러는 ‘`**catch**`’ 블록에 의해 잡히고, ‘`**catch**`’ 블록 내의 코드가 실행됩니다.

에러 객체는 ‘`**error**`’ 상수로 사용할 수 있으며, 에러에 대한 정보에 접근할 수 있습니다.

또한 여러 개의 ‘`**catch**`’ 블록을 사용하여 특정 타입의 에러를 잡아낼 수도 있습니다.

예를 들면 다음과 같습니다

```swift
do {
    // 에러를 발생시킬 수 있는 코드
    let result = try someFunctionThatThrows()
    // 성공적인 결과를 처리하는 코드
} catch SpecificErrorType.errorCase1 {
    // 특정한 에러 케이스를 처리하는 코드
} catch SpecificErrorType.errorCase2 {
    // 다른 특정한 에러 케이스를 처리하는 코드
} catch {
    // 다른 어떤 타입의 에러를 처리하는 코드
    print("에러가 발생했습니다: \(error)")
}
```

이 경우, ‘**`someFunctionThatThrows()`**’ 가 ‘`**SpecificErrorType.errorCase1**`’ 타입의 에러를 던진다면 첫 번째 ‘`**catch**`’ 블록이 실행됩니다.

만약 ‘`**SpecificErrorType.errorCase2**`’ 타입의 에러를 던진다면 두 번째 ‘`**catch**`’ 블록이 실행됩니다.

`**그외의 error**`은 **`catch`** 블록에서 처리합니다.