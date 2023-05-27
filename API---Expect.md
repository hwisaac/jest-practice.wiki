# Expect
테스트를 작성할 때, 종종 값이 특정 조건을 충족하는지 확인해야 합니다. `expect`는 여러 가지 `"matcher"`에 접근할 수 있도록 해주어 다양한 테스트를 할 수 있습니다.

> 팁: Jest 커뮤니티에서 유지 관리하는 추가 Jest matcher를 사용하려면 jest-extended를 확인하세요.

> 정보: 이 페이지의 TypeScript 예제는 TypeScript와 함께 Jest를 설정하는 방법에 대한 자세한 내용은 Getting Started 가이드를 참조하세요.

## 참조
- Expect
  - expect(value)
- Modifiers
  - .not
  - .resolves
  - .rejects
- Matchers
  - .toBe(value)
  - .toHaveBeenCalled()
  - .toHaveBeenCalledTimes(number)
  - .toHaveBeenCalledWith(arg1, arg2, ...)
  - .toHaveBeenLastCalledWith(arg1, arg2, ...)
  - .toHaveBeenNthCalledWith(nthCall, arg1, arg2, ....)
  - .toHaveReturned()
  - .toHaveReturnedTimes(number)
  - .toHaveReturnedWith(value)
  - .toHaveLastReturnedWith(value)
  - .toHaveNthReturnedWith(nthCall, value)
  - .toHaveLength(number)
  - .toHaveProperty(keyPath, value?)
  - .toBeCloseTo(number, numDigits?)
  - .toBeDefined()
  - .toBeFalsy()
  - .toBeGreaterThan(number | bigint)
  - .toBeGreaterThanOrEqual(number | bigint)
  - .toBeLessThan(number | bigint)
  - .toBeLessThanOrEqual(number | bigint)
  - .toBeInstanceOf(Class)
  - .toBeNull()
  - .toBeTruthy()
  - .toBeUndefined()
  - .toBeNaN()
  - .toContain(item)
  - .toContainEqual(item)
  - .toEqual(value)
  - .toMatch(regexp | string)
  - .toMatchObject(object)
  - .toMatchSnapshot(propertyMatchers?, hint?)
  - .toMatchInlineSnapshot(propertyMatchers?, inlineSnapshot)
  - .toStrictEqual(value)
  - .toThrow(error?)
  - .toThrowErrorMatchingSnapshot(hint?)
  - .toThrowErrorMatchingInlineSnapshot(inlineSnapshot)
- Asymmetric Matchers
  - expect.anything()
  - expect.any(constructor)
  - expect.arrayContaining(array)
  - expect.not.arrayContaining(array)
  - expect.closeTo(number, numDigits?)
  - expect.objectContaining(object)
  - expect.not.objectContaining(object)
  - expect.stringContaining(string)
  - expect.not.stringContaining(string)
  - expect.stringMatching(string | regexp)
  - expect.not.stringMatching(string | regexp)
- Assertion Count
  - expect.assertions(number)
  - expect.hasAssertions()
- Extend Utilities
  - expect.addEqualityTesters(testers)
  - expect.addSnapshotSerializer(serializer)
  - expect.extend(matchers)

## Expect
### `expect(value)`
`expect` 함수는 값에 대해 테스트할 때마다 사용됩니다. 일반적으로 `expect`를 단독으로 호출하지는 않습니다. 대신 `expect`와 함께 "matcher" 함수를 사용하여 값에 대해 어떤 것을 어설션할지 지정합니다.

예를 들어, `'grapefruit'` 문자열을 반환해야 하는 `bestLaCroixFlavor()` 메서드가 있다고 가정해봅시다. 다음과 같이 테스트할 수 있습니다.

```ts
test('the best flavor is grapefruit', () => {
  expect(bestLaCroixFlavor()).toBe('grapefruit');
});
```

이 경우, `toBe`가 `matcher` 함수입니다. 다양한 `matcher` 함수가 있으며, 아래에서 자세히 설명하겠습니다.

`expect`에는 코드가 생성한 값을 전달하고, `matcher`에는 올바른 값을 인수로 전달해야 합니다. 이를 혼동하면 테스트는 여전히 작동하지만 실패한 테스트의 오류 메시지가 이상해질 수 있습니다.

## Modifiers
### `.not`
`.not`을 사용하면 어떤 것을 테스트하는 반대 케이스를 테스트할 수 있습니다. 예를 들어, 다음 코드는 "가장 좋은 La Croix 맛이 코코넛이 아님"을 테스트합니다.

```ts
test('the best flavor is not coconut', () => {
  expect(bestLaCroixFlavor()).not.toBe('coconut');
});
```

### `.resolves`
`.resolves`를 사용하면 이행된 `promise`의 값을 해제하여 다른 matcher를 체인으로 연결할 수 있습니다. `promise`가 거부된 경우 어설션이 실패합니다.

예를 들어, 다음 코드는 `promise`가 해결되고 결과 값이 'lemon'인지 테스트합니다.

```ts
test('resolves to lemon', () => {
  // return 문을 반드시 추가해야 합니다.
  return expect(Promise.resolve('lemon')).resolves.toBe('lemon');
});
```

> 참고: 여전히 promise를 테스트하므로 테스트는 비동기적입니다. 따라서 해제된 어설션을 반환하여 Jest가 기다리도록 해야 합니다.

또는 `.resolves`와 `async/await`를 조합하여 사용할 수 있습니다.

```ts
test('resolves to lemon', async () => {
  await expect(Promise.resolve('lemon')).resolves.toBe('lemon');
  await expect(Promise.resolve('lemon')).resolves.not.toBe('octopus');
});
```

### `.rejects`
`.rejects`를 사용하면 거부된 promise의 이유를 해제하여 다른 matcher를 체인으로 연결할 수 있습니다. promise가 이행된 경우 어설션이 실패합니다.

예를 들어, 다음 코드는 promise가 'octopus'라는 이유로 거부되는지 테스트합니다.

```ts
test('rejects to octopus', () => {
  // return 문을 반드시 추가해야 합니다.
  return expect(Promise.reject(new Error('octopus'))).rejects.toThrow(
    'octopus',
  );
});
```

> 참고: 여전히 promise를 테스트하므로 테스트는 비동기적입니다. 따라서 거부된 어설션을 반환하여 Jest가 기다리도록 해야 합니다. 또는 `.rejects`와 `async/await`를 조합하여 사용할 수 있습니다.

```ts
test('rejects to octopus', async () => {
  await expect(Promise.reject(new Error('octopus'))).rejects.toThrow('octopus');
});
```

## Matchers
### `.toBe(value)`
`.toBe`를 사용하여 원시 값(primitive values)을 비교하거나 객체 인스턴스의 참조 식별성(referential identity)을 확인할 수 있습니다. 값 비교에는 `===`의 엄격한 동등 연산자(strict equality operator)보다 더 나은 성능을 내는 `Object.is`가 사용됩니다.

예를 들어, 다음 코드는 `can` 객체의 몇 가지 속성을 검증합니다.

```ts
const can = {
  name: 'pamplemousse',
  ounces: 12,
};

describe('the can', () => {
  test('has 12 ounces', () => {
    expect(can.ounces).toBe(12);
  });

  test('has a sophisticated name', () => {
    expect(can.name).toBe('pamplemousse');
  });
});
```

부동 소수점 숫자와 함께 `.toBe`를 사용하지 마십시오. 예를 들어, 자바스크립트에서 반올림으로 인해 `0.2 + 0.1`이 `0.3`과 일치하지 않습니다. 부동 소수점 숫자가 있는 경우 `.toBeCloseTo`를 대신 사용해보세요.

`.toBe` matcher는 참조 식별성을 확인하지만, 어설션이 실패하는 경우 속성 간의 차이를 보고 싶지 않을 수도 있습니다. 특히 보고서가 큰 경우입니다. 이 경우 비교를 `expect` 함수 내부로 이동할 수 있습니다. 예를 들어, 요소가 동일한 인스턴스인지 확인하기 위해:

- `expect(received).toBe(expected)`을 `expect(Object.is(received, expected)).toBe(true)`로 다시 작성합니다.
- `expect(received).not.toBe(expected)`을 `expect(Object.is(received, expected)).toBe(false)`로 다시 작성합니다.

### `.toHaveBeenCalled()`
별칭: `.toBeCalled()`

`.toHaveBeenCalledWith`를 사용하여 특정 인수와 함께 모의 함수가 호출되었는지 확인할 수 있습니다. 인수는 `.toEqual`이 사용하는 동일성 알고리즘으로 확인됩니다.

예를 들어, 음료 함수를 적용하여 사용 가능한 음료 전체에 대해 실행하는 `drinkAll(drink, flavour)` 함수가 있다고 가정해봅시다. `'lemon'`에 대해 `drink` 함수가 호출되었는지 확인하려면 다음과 같이 테스트할 수 있습니다.

```ts
function drinkAll(callback, flavour) {
  if (flavour !== 'octopus') {
    callback(flavour);
  }
}

describe('drinkAll', () => {
  test('drinks something lemon-flavoured', () => {
    const drink = jest.fn();
    drinkAll(drink, 'lemon');
    expect(drink).toHaveBeenCalled();
  });

  test('does not drink something octopus-flavoured', () => {
    const drink = jest.fn();
    drinkAll(drink, 'octopus');
    expect(drink).not.toHaveBeenCalled();
  });
});
```

### `.toHaveBeenCalledTimes(number)`
별칭: `.toBeCalledTimes(number)`

`.toHaveBeenCalledTimes`를 사용하여 모의 함수가 정확히 주어진 횟수만큼 호출되었는지 확인할 수 있습니다.

예를 들어, `drinkEach(drink, Array<flavor>)` 함수가 주어진 음료에 대해 `drink` 함수를 적용하고, `drink` 함수가 몇 번 호출되었는지 확인하려면 다음과 같이 테스트할 수 있습니다.

```ts
test('drinkEach drinks each drink', () => {
  const drink = jest.fn();
  drinkEach(drink, ['lemon', 'octopus']);
  expect(drink).toHaveBeenCalledTimes(2);
});
```

### `.toHaveBeenCalledWith(arg1, arg2, ...)`
별칭: `.toBeCalledWith()`

`.toHaveBeenCalledWith`를 사용하여 모의 함수가 특정 인수와 함께 호출되었는지 확인할 수 있습니다. 인수는 `.toEqual`이 사용하는 동일성 알고리즘으로 확인됩니다.

예를 들어, 음료를 등록하는 `register` 함수가 있고, `applyToAll(f)` 함수가 등록된 음료에 함수 f를 적용해야 한다고 가정해봅시다. 이 작동하는지 확인하기 위해 다음과 같이 작성할 수 있습니다.

```ts
test('registration applies correctly to orange La Croix', () => {
  const beverage = new LaCroix('orange');
  register(beverage);
  const f = jest.fn();
  applyToAll(f);
  expect(f).toHaveBeenCalledWith(beverage);
});
```

### `.toHaveBeenLastCalledWith(arg1, arg2, ...)`
별칭: `.lastCalledWith(arg1, arg2, ...)`

모의 함수가 마지막 호출될 때 사용된 인수를 테스트하기 위해 `.toHaveBeenLastCalledWith`를 사용할 수 있습니다. 예를 들어, `applyToAllFlavors(f)` 함수가 다양한 맛에 함수 `f`를 적용하고, 호출할 때 마지막으로 작동하는 맛이 `'mango'`인지 확인하려면 다음과 같이 작성할 수 있습니다.

```ts
test('applying to all flavors does mango last', () => {
  const drink = jest.fn();
  applyToAllFlavors(drink);
  expect(drink).toHaveBeenLastCalledWith('mango');
});
```

### `.toHaveBeenNthCalledWith(nthCall, arg1, arg2, ....)`
별칭: `.nthCalledWith(nthCall, arg1, arg2, ...)`

모의 함수가 `n`번째 호출될 때 사용된 인수를 테스트하기 위해 `.toHaveBeenNthCalledWith`를 사용할 수 있습니다. 예를 들어, `drinkEach(drink, Array<flavor>)` 함수가 함수 `f`를 다양한 맛에 적용하고, 첫 번째로 작동하는 맛이 `'lemon'`이고 두 번째로 작동하는 맛이 `'octopus'`인지 확인하려면 다음과 같이 작성할 수 있습니다.

```ts
test('drinkEach drinks each drink', () => {
  const drink = jest.fn();
  drinkEach(drink, ['lemon', 'octopus']);
  expect(drink).toHaveBeenNthCalledWith(1, 'lemon');
  expect(drink).toHaveBeenNthCalledWith(2, 'octopus');
});
```

> 참고: n은 1부터 시작하는 양의 정수여야 합니다.

### `.toHaveReturned()`
별칭: `.toReturn()`

모의 함수가 최소한 한 번 이상 성공적으로 반환했음을 테스트하기 위해 `.toHaveReturned()`를 사용할 수 있습니다. 예를 들어, `true`를 반환하는 mock `drink` 함수가 있다면 다음과 같이 작성할 수 있습니다.

```ts
test('drinks returns', () => {
  const drink = jest.fn(() => true);

  drink();

  expect(drink).toHaveReturned();
});
```

### `.toHaveReturnedTimes(number)`
별칭: `.toReturnTimes(number)`

`.toHaveReturnedTimes`를 사용하여 모의 함수가 지정된 횟수만큼 성공적으로 반환되었음을 확인할 수 있습니다. 모의 함수 호출 중에 오류가 발생한 경우 해당 함수의 반환 횟수로 세지 않습니다.

예를 들어, `true`를 반환하는 mock `drink` 함수가 있다면 다음과 같이 작성할 수 있습니다.

```ts
test('drink returns twice', () => {
  const drink = jest.fn(() => true);

  drink();
  drink();

  expect(drink).toHaveReturnedTimes(2);
});
```

### `.toHaveReturnedWith(value)`
별칭: `.toReturnWith(value)`

`.toHaveReturnedWith`를 사용하여 모의 함수가 지정된 값을 반환했는지 확인할 수 있습니다.

예를 들어, 음료 이름을 반환하는 mock drink 함수가 있다면 다음과 같이 작성할 수 있습니다.

```ts
test('drink returns La Croix', () => {
  const beverage = {name: 'La Croix'};
  const drink = jest.fn(beverage => beverage.name);

  drink(beverage);

  expect(drink).toHaveReturnedWith('La Croix');
});
```

### `.toHaveLastReturnedWith(value)`
별칭: `.lastReturnedWith(value)`

`.toHaveLastReturnedWith`를 사용하여 모의 함수가 마지막으로 반환한 특정 값을 테스트할 수 있습니다. 모의 함수의 마지막 호출이 오류를 `throw`한 경우, 예상한 반환 값과 상관없이 이 `matcher`는 실패합니다.

예를 들어, 음료 이름을 반환하는 mock `drink` 함수가 있다면 다음과 같이 작성할 수 있습니다.

```ts
test('drink returns La Croix (Orange) last', () => {
  const beverage1 = {name: 'La Croix (Lemon)'};
  const beverage2 = {name: 'La Croix (Orange)'};
  const drink = jest.fn(beverage => beverage.name);

  drink(beverage1);
  drink(beverage2);

  expect(drink).toHaveLastReturnedWith('La Croix (Orange)');
});
```

### `.toHaveNthReturnedWith(nthCall, value)`
별칭: `.nthReturnedWith(nthCall, value)`

`.toHaveNthReturnedWith`를 사용하여 모의 함수가 `n`번째 호출에서 반환한 특정 값을 테스트할 수 있습니다. 모의 함수의 `n`번째 호출이 오류를 `throw`한 경우, 예상한 반환 값과 상관없이 이 matcher는 실패합니다.

예를 들어, 음료 이름을 반환하는 mock `drink` 함수가 있다면 다음과 같이 작성할 수 있습니다.

```ts
test('drink returns expected nth calls', () => {
  const beverage1 = {name: 'La Croix (Lemon)'};
  const beverage2 = {name: 'La Croix (Orange)'};
  const drink = jest.fn(beverage => beverage.name);

  drink(beverage1);
  drink(beverage2);

  expect(drink).toHaveNthReturnedWith(1, 'La Croix (Lemon)');
  expect(drink).toHaveNthReturnedWith(2, 'La Croix (Orange)');
});
```

> 참고: n은 1부터 시작하는 양의 정수여야 합니다.

### `.toHaveLength(number)`
`.toHaveLength`를 사용하여 객체가 `.length` 속성을 가지고 있고 해당 속성이 특정한 숫자 값을 갖도록 확인할 수 있습니다.

이는 특히 배열이나 문자열의 크기를 확인하는 데 유용합니다.

```ts
expect([1, 2, 3]).toHaveLength(3);
expect('abc').toHaveLength(3);
expect('').not.toHaveLength(5);
```

### `.toHaveProperty(keyPath, value?)`
`.toHaveProperty`를 사용하여 객체의 특정한 참조 `keyPath`에 속성이 존재하는지 확인할 수 있습니다. 객체의 깊은 참조 속성을 확인하기 위해 도트 표기법([dot notation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_accessors))이나 깊은 참조를 위한 키 경로 배열을 사용할 수 있습니다.

선택적으로 값 인수를 제공하여 수신한 속성 값과 비교할 수 있습니다. 객체 인스턴스의 모든 속성에 대해 재귀적으로(깊은 동등성, 즉 `toEqual` matcher와 동일) 확인됩니다.

다음 예제는 `houseForSale` 객체에 중첩된 속성을 테스트하기 위해 `.toHaveProperty`을 사용합니다.

```ts
// 테스트할 house 속성을 포함하는 객체
const houseForSale = {
  bath: true,
  bedrooms: 4,
  kitchen: {
    amenities: ['oven', 'stove', 'washer'],
    area: 20,
    wallColor: 'white',
    'nice.oven': true,
  },
  livingroom: {
    amenities: [
      {
        couch: [
          ['large', {dimensions: [20, 20]}],
          ['small', {dimensions: [10, 10]}],
        ],
      },
    ],
  },
  'ceiling.height': 2,
};

test('this house has my desired features', () => {
  // 예제 참조
  expect(houseForSale).toHaveProperty('bath');
  expect(houseForSale).toHaveProperty('bedrooms', 4);

  expect(houseForSale).not.toHaveProperty('pool');

  // 도트 표기법을 사용한 깊은 참조
  expect(houseForSale).toHaveProperty('kitchen.area', 20);
  expect(houseForSale).toHaveProperty('kitchen.amenities', [
    'oven',
    'stove',
    'washer',
  ]);

  expect(houseForSale).not.toHaveProperty('kitchen.open');

  // 키 경로 배열을 사용한 깊은 참조
  expect(houseForSale).toHaveProperty(['kitchen', 'area'], 20);
  expect(houseForSale).toHaveProperty(
    ['kitchen', 'amenities'],
    ['oven', 'stove', 'washer'],
  );
  expect(houseForSale).toHaveProperty(['kitchen', 'amenities', 0], 'oven');
  expect(houseForSale).toHaveProperty(
    'livingroom.amenities[0].couch[0][1].dimensions[0]',
    20,
  );
  expect(houseForSale).toHaveProperty(['kitchen', 'nice.oven']);
  expect(houseForSale).not.toHaveProperty(['kitchen', 'open']);

  // 키 자체에 점을 포함한 참조
  expect(houseForSale).toHaveProperty(['ceiling.height'], 'tall');
});
```

### `.toBeCloseTo(number, numDigits?)`
부동 소수점 숫자의 대략적인 동등성을 확인하기 위해 `toBeCloseTo`를 사용합니다.

선택적으로 `numDigits` 인수를 제공하여 소수점 이하의 숫자를 확인하는 데 사용할 수 있는 자릿수를 제한할 수 있습니다. 기본값인 `2`로 설정하면 테스트 기준은 `Math.abs(expected - received) < 0.005`입니다 (즉, `10 ** -2 / 2`).

직관적인 동등성 비교는 종종 실패합니다. 왜냐하면 JavaScript에서 10진수 값의 산술은 한정된 정밀도 이진(2진법) 표현에서 반올림 오차가 발생하기 때문입니다. 예를 들어, 다음 테스트는 실패합니다.

```ts
test('adding works sanely with decimals', () => {
  expect(0.2 + 0.1).toBe(0.3); // 실패!
});
```

이는 JavaScript에서 `0.2 + 0.1`이 실제로 `0.30000000000000004`임을 의미합니다.

예를 들어, 다음과 같이 정밀도 5자리로 테스트하면 테스트가 통과합니다.

```ts
test('adding works sanely with decimals', () => {
  expect(0.2 + 0.1).toBeCloseTo(0.3, 5);
});
```

왜냐하면 부동 소수점 오차는 `toBeCloseTo`가 해결하는 문제이며, 이 메처는 대량의 정수 값을 지원하지 않습니다.

### `.toBeDefined()`
`.toBeDefined()`을 사용하여 변수가 `undefined`가 아님을 확인할 수 있습니다. 예를 들어, `fetchNewFlavorIdea()` 함수가 무언가를 반환하는지 확인하려면 다음과 같이 작성할 수 있습니다.

```ts
test('there is a new flavor idea', () => {
  expect(fetchNewFlavorIdea()).toBeDefined();
});
```

`expect(fetchNewFlavorIdea()).not.toBe(undefined)`와 같이 작성할 수도 있지만, 코드에서 직접 `undefined`를 참조하는 것은 좋지 않은 관행입니다.

### `.toBeFalsy()`
`.toBeFalsy()`를 사용하여 값이 `false`인지 확인할 수 있습니다. 특정 값을 실제로 신경쓰지 않고 `boolean` 컨텍스트에서 값이 `false`인지 확인하려는 경우에 사용합니다. 예를 들어, `drinkSomeLaCroix()` 함수를 실행한 후 `getErrors()` 함수의 반환 값이 없는지 확인하려는 경우 다음과 같이 작성할 수 있습니다.

```ts
test('drinking La Croix does not lead to errors', () => {
  drinkSomeLaCroix();
  expect(getErrors()).toBeFalsy();
});
```
JavaScript에서는 `false`, `0`, `''`, `null`, `undefined`, `NaN`의 여섯 가지 `falsy`한 값이 있습니다. 그 이외의 값은 `truthy`합니다.

### `.toBeGreaterThan(number | bigint)`
`.toBeGreaterThan`을 사용하여 `received > expected`를 `number` 또는 `big integer` 값의 비교에 사용할 수 있습니다. 예를 들어, `ouncesPerCan()`이 `10`보다 큰 값인지 확인하는 테스트를 작성할 수 있습니다.

```ts
test('ounces per can is more than 10', () => {
  expect(ouncesPerCan()).toBeGreaterThan(10);
});
```

### `.toBeGreaterThanOrEqual(number | bigint)`
`.toBeGreaterThanOrEqual`을 사용하여 `received >= expected`를 `number` 또는 `big integer` 값의 비교에 사용할 수 있습니다. 예를 들어, `ouncesPerCan()`이 최소한 `12온스`인지 확인하는 테스트를 작성할 수 있습니다.

```ts
test('ounces per can is at least 12', () => {
  expect(ouncesPerCan()).toBeGreaterThanOrEqual(12);
});
```

### `.toBeLessThan(number | bigint)`
`.toBeLessThan`을 사용하여 `received < expected`를 `number` 또는 `big integer` 값의 비교에 사용할 수 있습니다. 예를 들어, `ouncesPerCan()`이 `20`보다 작은 값인지 확인하는 테스트를 작성할 수 있습니다.

```ts
test('ounces per can is less than 20', () => {
  expect(ouncesPerCan()).toBeLessThan(20);
});
```

### `.toBeLessThanOrEqual(number | bigint)`
`.toBeLessThanOrEqual`을 사용하여 `received <= expected`를 `number` 또는 `big integer` 값의 비교에 사용할 수 있습니다. 예를 들어, `ouncesPerCan()`이 최대 `12온스`인지 확인하는 테스트를 작성할 수 있습니다.

```ts
test('ounces per can is at most 12', () => {
  expect(ouncesPerCan()).toBeLessThanOrEqual(12);
});
```

### `.toBeInstanceOf(Class)`
`.toBeInstanceOf(Class)`를 사용하여 객체가 클래스의 인스턴스인지 확인할 수 있습니다. 이 matcher는 내부적으로 `instanceof`를 사용합니다.

```ts
class A {}

expect(new A()).toBeInstanceOf(A);
expect(() => {}).toBeInstanceOf(Function);
expect(new A()).toBeInstanceOf(Function); // 에러 발생
```

### `.toBeNull()`
`.toBeNull()`은 `.toBe(null)`과 동일하지만, 에러 메시지가 조금 더 깔끔합니다. 따라서 무언가가 `null`인지 확인하려면 `.toBeNull()`을 사용하세요.

```ts
function bloop() {
  return null;
}

test('bloop returns null', () => {
  expect(bloop()).toBeNull();
});
```

### `.toBeTruthy()`

`.toBeTruthy()`는 값이 무엇인지 상관하지 않고, 값이 `boolean` 컨텍스트에서 `true`인지 확인하고 싶을 때 사용합니다. 예를 들어, 다음과 같이 애플리케이션 코드가 있다고 가정해봅시다:

```ts
drinkSomeLaCroix();
if (thirstInfo()) {
  drinkMoreLaCroix();
}
```
`thirstInfo`가 반환하는 값 자체에는 관심이 없을 수 있습니다 - true나 복잡한 객체를 반환할 수 있으며, 코드는 여전히 작동할 것입니다. 따라서 La Croix를 마시면 `thirstInfo`가 truthy한지 테스트하려면 다음과 같이 작성할 수 있습니다:

```ts
test('La Croix 마시면 thirstInfo가 존재한다', () => {
  drinkSomeLaCroix();
  expect(thirstInfo()).toBeTruthy();
});
```
JavaScript에서는 `false`, `0`, `''`, `null`, `undefined`, `NaN`이 `falsy`한 값으로 간주됩니다. 나머지는 모두 `truthy`한 값입니다.

### `.toBeUndefined()`

`.toBeUndefined()`는 변수가 `undefined`인지 확인하기 위해 사용됩니다. 예를 들어, 'octopus' 플레이버에 대한 최고의 음료가 없으므로 `bestDrinkForFlavor(flavor)` 함수가 `undefined`를 반환하는지 확인하려는 경우 다음과 같이 작성할 수 있습니다:

```ts
test('octopus 플레이버에 대한 최고의 음료는 undefined이다', () => {
  expect(bestDrinkForFlavor('octopus')).toBeUndefined();
});
```
`expect(bestDrinkForFlavor('octopus')).toBe(undefined)` 로도 쓸 순 있습니다. 하지만, `undefined` 가 코드에 refering 되는걸 피하는 것이 더 좋은 습관입니다.
### `.toBeNaN()`
`expect(NaN).toBeNaN()`는 값이 `NaN`인지 확인할 때 사용합니다.

```ts
test('값이 NaN인 경우 통과', () => {
  expect(NaN).toBeNaN();
  expect(1).not.toBeNaN();
});
```

`.toContain(item)`은 배열에 항목이 있는지 확인하고 싶을 때 사용합니다. 이 매처는 배열 내의 항목을 `===`를 사용하여 엄격한 일치 검사를 수행합니다. `.toContain`은 또한 문자열이 다른 문자열의 부분 문자열인지 확인할 수도 있습니다.

예를 들어, `getAllFlavors()`가 플레이버 배열을 반환하고 'lime'이 그 안에 있는지 확인하려면 다음과 같이 작성할 수 있습니다:

```ts
test('플레이버 목록에 lime이 포함되어 있는지 확인', () => {
  expect(getAllFlavors()).toContain('lime');
});
```

이 매처는 문자열, 집합(set), 노드 리스트(node list) 및 HTML 컬렉션과 같은 다른 iterable도 허용합니다.

### `.toContainEqual(item)`
`.toContainEqual(item)`은 특정 구조와 값을 가진 항목이 배열에 포함되어 있는지 확인하고 싶을 때 사용합니다. 이 매처는 배열 내의 항목을 재귀적으로 비교하여 모든 필드의 동등성을 확인합니다. 객체의 동일성을 확인하는 것이 아니라 모든 필드의 동등성을 확인합니다.

```ts
describe('my beverage', () => {
  test('is delicious and not sour', () => {
    const myBeverage = {delicious: true, sour: false};
    expect(myBeverages()).toContainEqual(myBeverage);
  });
});
```

### `.toEqual(value)`

`.toEqual(value)`은 객체 인스턴스의 모든 속성을 재귀적으로 비교하여 비교합니다. 이는 `===` 일치 연산자보다 테스트에 더 적합합니다.

예를 들어, 다음 테스트 스위트에서 `.toEqual`과 `.toBe`는 다른 방식으로 동작하므로 모든 테스트가 통과합니다:

```ts
const can1 = {
  flavor: 'grapefruit',
  ounces: 12,
};
const can2 = {
  flavor: 'grapefruit',
  ounces: 12,
};

describe('my desk 위의 La Croix 캔들', () => {
  test('모든 속성이 동일합니다', () => {
    expect(can1).toEqual(can2);
  });
  test('정확히 같은 캔은 아닙니다', () => {
    expect(can1).not.toBe(can2);
  });
});
```

> 팁: `toEqual`은 `undefined` 속성, `undefined` 배열 항목, 배열 공간, 또는 객체 유형 불일치를 무시합니다. 이러한 사항을 고려하려면 `.toStrictEqual`을 대신 사용하십시오.

> 정보: `.toEqual`은 두 개의 오류에 대해 깊이 있는 동등성 검사를 수행하지 않습니다. 오류의 경우 `message` 속성만 동등성을 확인합니다. 오류에 대한 테스트는 `.toThrow` 매처를 사용하는 것이 좋습니다.

차이점을 확인할 때 속성이 왜 실패했는지 이해하는 데 도움이 되지 않는 경우, 특히 보고서가 큰 경우, 비교를 `expect` 함수 안으로 이동시킬 수도 있습니다. 예를 들어, 버퍼의 내용이 동일한지 확인하는 경우 `Buffer` 클래스의 `equals` 메서드를 사용하여 버퍼를 비교합니다:

- `expect(received).toEqual(expected)`를 `expect(received.equals(expected)).toBe(true)`로 다시 작성
- `expect(received).not.toEqual(expected)`를 `expect(received.equals(expected)).toBe(false)`로 다시 작성

### `.toMatch(regexp | string)`
`.toMatch(regexp | string)`은 문자열이 정규 표현식과 일치하는지 확인할 때 사용합니다.

예를 들어, `essayOnTheBestFlavor()`가 반환하는 것이 정확히 무엇인지 모를 수 있지만, 그것은 매우 긴 문자열이고 그 안에 `grapefruit`이라는 부분 문자열이 있어야 한다고 가정해봅시다. 이를 테스트할 수 있습니다:

```ts
describe('the best flavor에 대한 에세이', () => {
  test('grapefruit을 언급합니다', () => {
    expect(essayOnTheBestFlavor()).toMatch(/grapefruit/);
    expect(essayOnTheBestFlavor()).toMatch(new RegExp('grapefruit'));
  });
});
```

이 매처는 일치하는 문자열을 전달할 수도 있습니다:

```ts
describe('grapefruits는 건강합니다', () => {
  test('grapefruits는 과일입니다', () => {
    expect('grapefruits').toMatch('fruit');
  });
});
```
### `.toMatchObject(object)`
`.toMatchObject(object)`는 JavaScript 객체가 예상된 객체의 속성 하위 집합과 일치하는지 확인할 때 사용합니다. 수신된 객체에 예상된 객체에 있는 속성이 포함되어 있는 경우 일치합니다.

매처는 값을 또는 매처를 사용하여 속성과 일치합니다.

```ts
const houseForSale = {
  bath: true,
  bedrooms: 4,
  kitchen: {
    amenities: ['oven', 'stove', 'washer'],
    area: 20,
    wallColor: 'white',
  },
};
const desiredHouse = {
  bath: true,
  kitchen: {
    amenities: ['oven', 'stove', 'washer'],
    wallColor: expect.stringMatching(/white|yellow/),
  },
};

test('원하는 기능을 가진 집', () => {
  expect(houseForSale).toMatchObject(desiredHouse);
});
```
```ts
describe('배열에 적용된 toMatchObject', () => {
  test('요소의 수가 정확히 일치해야 함', () => {
    expect([{foo: 'bar'}, {baz: 1}]).toMatchObject([{foo: 'bar'}, {baz: 1}]);
  });

  test('.toMatchObject는 각 요소에 대해 호출되므로 수신 배열에 추가 객체 속성이 괜찮음', () => {
    expect([{foo: 'bar'}, {baz: 1, extra: 'quux'}]).toMatchObject([
      {foo: 'bar'},
      {baz: 1},
    ]);
  });
});
```
`.toMatchSnapshot(propertyMatchers?, hint?)`는 값이 가장 최근 스냅샷과 일치하는지 확인합니다. 자세한 내용은 [Snapshot Testing 가이드](https://jestjs.io/docs/snapshot-testing)를 참조하십시오.

옵션으로 `propertyMatchers` 객체 인수를 제공할 수 있으며, 이는 예상된 객체의 일부 속성에 대한 비대칭 매처를 값으로 가지며, 수신 값이 객체 인스턴스인 경우 사용됩니다. 객체의 나머지 속성에 대한 정확한 기준으로 스냅샷 테스트를 위해 이전보다 유연한 기준을 가지는 `toMatchObject`와 함께 사용됩니다.

옵션으로 힌트 문자열 인수를 제공할 수 있으며, Jest는 첫 번째 테스트 실행 시 (외부 `.snap` 파일 대신) 테스트 파일에 `inlineSnapshot` 문자열 인수를 추가합니다.

### `.toMatchInlineSnapshot(propertyMatchers?, inlineSnapshot)`
`.toMatchInlineSnapshot(propertyMatchers?, inlineSnapshot)`은 값을 가장 최근 스냅샷과 일치하는지 확인합니다.

Jest는 인라인 스냅샷 문자열 인수를 테스트 파일에 있는 매처에 추가합니다. 첫 번째 테스트 실행 시 (외부 `.snap` 파일 대신) `inlineSnapshot` 문자열 인수를 사용합니다.

자세한 내용은 [Inline Snapshots 섹션](https://jestjs.io/docs/snapshot-testing#inline-snapshots)을 확인하십시오.

### `.toStrictEqual(value)`
`.toStrictEqual(value)`은 객체의 구조와 유형이 완전히 일치하는지 테스트하기 위해 사용됩니다.

`.toEqual`과의 차이점:

- `undefined` 속성이 있는 키를 확인합니다. 예: `{a: undefined, b: 2}`는 `{b: 2}`와 일치하지 않습니다.
- `undefined` 항목을 고려합니다. 예: `[2]`는 `[2, undefined]`와 일치하지 않습니다.
- 배열의 희소성을 확인합니다. 예: `[, 1]`은 `[undefined, 1]`와 일치하지 않습니다.
- 객체 유형을 확인합니다. 예: `a`와 `b` 필드가 있는 클래스 인스턴스는 `a`와 `b` 필드가 있는 리터럴 객체와 일치하지 않습니다.

```ts
class LaCroix {
  constructor(flavor) {
    this.flavor = flavor;
  }
}

describe('my desk 위의 La Croix 캔들', () => {
  test('의미적으로 동일하지 않습니다', () => {
    expect(new LaCroix('lemon')).toEqual({flavor: 'lemon'});
    expect(new LaCroix('lemon')).not.toStrictEqual({flavor: 'lemon'});
  });
});
```

### `.toThrow(error?)`
`.toThrow(error?)`는 함수가 호출될 때 예외가 발생하는지 테스트하기 위해 사용됩니다. 예를 들어, `drinkFlavor('octopus')`가 발생시키는지 확인하려면 'octopus' 플레이버는 너무 싫어서 예외가 발생해야 하므로 다음과 같이 작성할 수 있습니다:

```ts
test('octopus 플레이버일 때 예외 발생', () => {
  expect(() => {
    drinkFlavor('octopus');
  }).toThrow();
});
```

> 팁: 코드를 함수로 감싸야만 오류가 catch되고 어설션에 실패하지 않습니다.

특정 오류가 발생하는지 확인하려면 선택적 인수를 제공할 수 있습니다:

- 정규식: 오류 메시지가 패턴과 일치함
- 문자열: 오류 메시지에 서브스트링이 포함됨
- 오류 객체: 오류 메시지가 객체의 message 속성과 동일함
- 오류 클래스: 오류 객체가 클래스의 인스턴스인 경우

예를 들어, drinkFlavor가 다음과 같이 작성되어 있는 경우:

```ts
function drinkFlavor(flavor) {
  if (flavor == 'octopus') {
    throw new DisgustingFlavorError('yuck, octopus flavor');
  }
  // 다른 작업 수행
}
```

다음과 같이 이 오류가 발생하는지 여러 가지 방법으로 테스트할 수 있습니다:

```ts
test('octopus 플레이버일 때 예외 발생', () => {
  function drinkOctopus() {
    drinkFlavor('octopus');
  }

  // 오류 메시지에 "yuck"이 포함되어 있는지 테스트: 다음은 동등합니다
  expect(drinkOctopus).toThrow(/yuck/);
  expect(drinkOctopus).toThrow('yuck');

  // 정확한 오류 메시지 테스트
  expect(drinkOctopus).toThrow(/^yuck, octopus flavor$/);
  expect(drinkOctopus).toThrow(new Error('yuck, octopus flavor'));

  // DisgustingFlavorError가 발생하는지 테스트
  expect(drinkOctopus).toThrow(DisgustingFlavorError);
});
```

### `.toThrowErrorMatchingSnapshot(hint?)`
`.toThrowErrorMatchingSnapshot(hint?)`는 함수가 호출될 때 예외가 최신 스냅샷과 일치하는지 테스트하기 위해 사용됩니다.

테스트 이름에 추가되는 번호 대신 짧은 설명적인 힌트가 스냅샷 이름을 구분하는 데 번호보다 유용할 수 있으므로 선택적인 힌트 문자열 인수를 제공할 수 있습니다. Jest는 해당 `.snap` 파일에서 스냅샷 이름별로 스냅샷을 정렬합니다.

### `.toThrowErrorMatchingInlineSnapshot(inlineSnapshot)`
`.toThrowErrorMatchingInlineSnapshot(inlineSnapshot)`은 함수가 호출될 때 예외가 최신 스냅샷과 일치하는지 테스트하기 위해 사용됩니다.

Jest는 인라인 스냅샷 문자열 인수를 테스트 파일에 있는 매처에 추가합니다. 테스트가 처음 실행될 때 (외부 .snap 파일 대신) 인라인 스냅샷 문자열 인수를 사용합니다.

자세한 내용은 Inline Snapshots 섹션을 확인하십시오.

## 비대칭 매처 (Asymmetric Matchers)
### `expect.anything()`
`expect.anything()`은 `null` 또는 `undefined`가 아닌 모든 것과 일치합니다. 리터럴 값 대신에 `toEqual` 또는 `toBeCalledWith` 안에서 사용할 수 있습니다. 예를 들어, `null`이 아닌 인수로 `onPress` 함수가 호출되는지 확인하려면 다음과 같이 작성할 수 있습니다:

```ts
test('map은 null이 아닌 인수로 호출됩니다', () => {
  const mock = jest.fn();
  [1].map(x => mock(x));
  expect(mock).toHaveBeenCalledWith(expect.anything());
});
```

### `expect.any(constructor)`
`expect.any(constructor)`은 주어진 생성자로 생성된 것 또는 주어진 타입의 원시 값과 일치합니다. 리터럴 값 대신에 `toEqual` 또는 `toBeCalledWith` 안에서 사용할 수 있습니다. 예를 들어, 콜백으로 클래스 인스턴스를 전달받는 getCat 함수가 주어진 경우:

```ts
class Cat {}
function getCat(fn) {
  return fn(new Cat());
}

test('randocall은 클래스 인스턴스와 함께 콜백을 호출합니다', () => {
  const mock = jest.fn();
  getCat(mock);
  expect(mock).toHaveBeenCalledWith(expect.any(Cat));
});

function randocall(fn) {
  return fn(Math.floor(Math.random() * 6 + 1));
}

test('randocall은 숫자와 함께 콜백을 호출합니다', () => {
  const mock = jest.fn();
  randocall(mock);
  expect(mock).toHaveBeenCalledWith(expect.any(Number));
});
```

### `expect.arrayContaining(array)`
`expect.arrayContaining(array)`는 예상된 배열의 모든 요소가 포함된 수신된 배열과 일치합니다. 즉, 예상된 배열은 수신된 배열의 하위 집합입니다. 따라서 예상된 배열의 요소가 포함된 수신된 배열과 일치합니다.

리터럴 값 대신에 사용할 수 있습니다:

- toEqual 또는 toBeCalledWith 안에서
- objectContaining 또는 toMatchObject 안에서 속성과 일치하는 요소를 확인하려는 경우

```ts
describe('arrayContaining', () => {
  const expected = ['Alice', 'Bob'];
  it('received가 추가 요소를 포함하면 일치합니다', () => {
    expect(['Alice', 'Bob', 'Eve']).toEqual(expect.arrayContaining(expected));
  });
  it('received가 예상 요소를 포함하지 않으면 일치하지 않습니다', () => {
    expect(['Bob', 'Eve']).not.toEqual(expect.arrayContaining(expected));
  });
});
```

```ts
describe('이해에 주의하세요! 주사위 굴리기 순서', () => {
  const expected = [1, 2, 3, 4, 5, 6];
  it('예상하지 않은 숫자 7이 포함되면 일치합니다', () => {
    expect([4, 1, 6, 7, 3, 5, 2, 5, 4, 6]).toEqual(
      expect.arrayContaining(expected),
    );
  });
  it('예상되는 숫자 2가 없으면 일치하지 않습니다', () => {
    expect([4, 1, 6, 7, 3, 5, 7, 5, 4, 6]).not.toEqual(
      expect.arrayContaining(expected),
    );
  });
});
```

### `expect.not.arrayContaining(array)`
`expect.not.arrayContaining(array)`는 예상된 배열의 모든 요소가 포함되지 않은 수신된 배열과 일치합니다. 즉, 예상된 배열은 수신된 배열의 하위 집합이 아닙니다.

`expect.arrayContaining`의 반대입니다.

```ts
describe('not.arrayContaining', () => {
  const expected = ['Samantha'];

  it('actual 배열이 예상된 요소를 포함하지 않으면 일치합니다', () => {
    expect(['Alice', 'Bob', 'Eve']).toEqual(
      expect.not.arrayContaining(expected),
    );
  });
});
```

### `expect.closeTo(number, numDigits?)`
`expect.closeTo(number, numDigits?)`는 객체 속성이나 배열 요소에서 부동 소수점 숫자를 비교할 때 유용합니다. 숫자를 비교해야 할 때는 `.toBeCloseTo` 대신 사용해야 합니다.

선택적인 `numDigits` 인수는 소수점 이하 자릿수를 확인하는 데 사용됩니다. 기본 값은 2이며 테스트 기준은 `Math.abs(expected - received) < 0.005` (즉, `10 ** -2 / 2`)입니다.

예를 들어, 다음과 같이 5자리 정밀도로 테스트를 통과합니다:

```ts
test('객체 속성에서 float 비교', () => {
  expect({
    title: '0.1 + 0.2',
    sum: 0.1 + 0.2,
  }).toEqual({
    title: '0.1 + 0.2',
    sum: expect.closeTo(0.3, 5),
  });
});
```

### `expect.objectContaining(object)`
`expect.objectContaining(object)`는 예상된 속성과 재귀적으로 일치하는 모든 수신된 객체와 일치합니다. 즉, 예상된 객체는 수신된 객체의 하위 집합입니다. 따라서 예상된 객체에 포함된 속성이 있는 수신된 객체와 일치합니다.

리터럴 값 대신에 사용할 수 있습니다:

예를 들어, `onPress` 함수가 이벤트 객체와 함께 호출되는지 확인하려면 이벤트가 `event.x`와 `event.y` 속성을 갖는지 확인하는 것으로 충분합니다. 다음과 같이 작성할 수 있습니다:

```ts
test('onPress가 올바른 것과 함께 호출됩니다', () => {
  const onPress = jest.fn();
  simulatePresses(onPress);
  expect(onPress).toHaveBeenCalledWith(
    expect.objectContaining({
      x: expect.any(Number),
      y: expect.any(Number),
    }),
  );
});
```

### `expect.not.objectContaining(object)`
`expect.not.objectContaining(object)`는 예상된 속성과 재귀적으로 일치하지 않는 모든 수신된 객체와 일치합니다. 즉, 예상된 객체는 수신된 객체의 하위 집합이 아닙니다. 따라서 예상된 객체에 포함되지 않은 속성이 있는 수신된 객체와 일치합니다.

`expect.objectContaining`의 반대입니다.

```ts
describe('not.objectContaining', () => {
  const expected = {foo: 'bar'};

  it('actual 객체가 예상된 키-값 쌍을 포함하지 않으면 일치합니다', () => {
    expect({bar: 'baz'}).toEqual(expect.not.objectContaining(expected));
  });
});
```

### `expect.stringContaining(string)`
`expect.stringContaining(string)`은 문자열이 정확히 일치하는 경우 수신된 값을 일치시킵니다.

### `expect.not.stringContaining(string)`
`expect.not.stringContaining(string)`은 문자열이 아닌 경우 또는 문자열이 예상된 문자열과 일치하지 않는 경우 수신된 값을 일치시킵니다.

`expect.stringContaining`의 반대입니다.

```ts
describe('not.stringContaining', () => {
  const expected = 'Hello world!';

  it('received 값이 예상된 부분 문자열을 포함하지 않으면 일치합니다', () => {
    expect('How are you?').toEqual(expect.not.stringContaining(expected));
  });
});
```

### `expect.stringMatching(string | regexp)`
`expect.stringMatching(string | regexp)`은 문자열 또는 정규식과 일치하는 경우 수신된 값을 일치시킵니다.

리터럴 값 대신에 사용할 수 있습니다:

- `toEqual` 또는 `toBeCalledWith` 안에서
- `arrayContaining` 안에서 요소와 일치하는 값을 찾기 위해
- `objectContaining` 또는 `toMatchObject` 안에서 속성과 일치하는 값을 찾기 위해
이 예제는 `expect.stringMatching` 내부에 `expect.arrayContaining`을 중첩시키는 방법과 여러 비대칭 매처를 중첩하는 방법을 보여줍니다.

```ts
describe('arrayContaining에서 stringMatching 사용', () => {
  const expected = [
    expect.stringMatching(/^Alic/),
    expect.stringMatching(/^[BR]ob/),
  ];
  it('received가 추가 요소를 포함하면 일치합니다', () => {
    expect(['Alicia', 'Roberto', 'Evelina']).toEqual(
      expect.arrayContaining(expected),
    );
  });
  it('received가 예상 요소를 포함하지 않으면 일치하지 않습니다', () => {
    expect(['Roberto', 'Evelina']).not.toEqual(
      expect.arrayContaining(expected),
    );
  });
});
```

### `expect.not.stringMatching(string | regexp)`
`expect.not.stringMatching(string | regexp)`은 문자열 또는 정규식과 일치하지 않는 경우 수신된 값을 일치시킵니다.

`expect.stringMatching`의 반대입니다.

```ts
describe('not.stringMatching', () => {
  const expected = /Hello world!/;

  it('received 값이 예상된 정규식과 일치하지 않으면 일치합니다', () => {
    expect('How are you?').toEqual(expect.not.stringMatching(expected));
  });
});
```

## Assertion Count

### `expect.assertions(number)`
`expect.assertions(number)`는 테스트 중에 특정 어설션이 호출되는 횟수를 확인합니다. 이는 비동기 코드를 테스트할 때 콜백 안에 있는 어설션이 실제로 호출되었는지 확인하는 데 유용합니다.

예를 들어, 알 수 없는 순서로 두 개의 콜백(`callback1` 및 `callback2`)를 받는 함수 `doAsync`가 있다고 가정해보겠습니다. 우리는 다음과 같이 테스트할 수 있습니다.

```ts
test('doAsync는 두 개의 콜백을 호출합니다', () => {
  expect.assertions(2);
  function callback1(data) {
    expect(data).toBeTruthy();
  }
  function callback2(data) {
    expect(data).toBeTruthy();
  }

  doAsync(callback1, callback2);
});
```

`expect.assertions(2)` 호출은 두 개의 콜백이 실제로 호출되는지 확인합니다.

### `expect.hasAssertions()`
`expect.hasAssertions()`는 테스트 중에 적어도 하나의 어설션이 호출되었는지 확인합니다. 이는 비동기 코드를 테스트할 때 콜백 안에 있는 어설션이 실제로 호출되었는지 확인하는 데 유용합니다.

예를 들어, `prepareState`라는 몇 개의 함수가 모두 상태(state)를 다루고 있습니다. `prepareState`는 콜백을 호출하여 상태 객체를 전달하고, `validateState`은 해당 상태 객체에서 실행되고, `waitOnState`은 `prepareState` 콜백이 모두 완료될 때까지 기다리는 프로미스를 반환합니다. 이를 다음과 같이 테스트할 수 있습니다.

```ts
test('prepareState는 유효한 상태를 준비합니다', () => {
  expect.hasAssertions();
  prepareState(state => {
    expect(validateState(state)).toBeTruthy();
  });
  return waitOnState();
});
```

`expect.hasAssertions()` 호출은 `prepareState` 콜백이 실제로 호출되는지 확인합니다.

## Extend Utilities

### `expect.addEqualityTesters(testers)`
`expect.addEqualityTesters`를 사용하여 두 개의 객체가 동일한지 테스트하는 사용자 지정 메서드를 추가할 수 있습니다. 예를 들어, 코드에서 부피를 나타내고 서로 다른 단위를 사용하여 동등한지 여부를 확인할 수 있는 볼륨(Volume) 클래스가 있다고 가정해봅시다. 볼륨(Volume) 클래스와 비교할 때 이 사용자 정의 동일성 메서드를 사용하도록 toEqual (및 기타 동일성 매처들)을 구성할 수 있습니다. 다음과 같이 사용자 정의 동일성 테스터를 추가하여 Volume 클래스를 비교할 때 사용자 정의 로직을 적용할 수 있습니다.

```ts
// Volume.ts
// 이 예제에서는 단순화를 위해 'L' 및 'mL' 단위만 지원합니다.
export class Volume {
  public amount: number;
  public unit: 'L' | 'mL';

  constructor(amount: number, unit: 'L' | 'mL') {
    this.amount = amount;
    this.unit = unit;
  }

  toString(): string {
    return `[Volume ${this.amount}${this.unit}]`;
  }

  equals(other: Volume): boolean {
    if (this.unit === other.unit) {
      return this.amount === other.amount;
    } else if (this.unit === 'L' && other.unit === 'mL') {
      return this.amount * 1000 === other.amount;
    } else {
      return this.amount === other.amount * 1000;
    }
  }
}
```

```ts
// areVolumesEqual.ts
import {expect} from '@jest/globals';
import {Volume} from './Volume.js';

function areVolumesEqual(a: unknown, b: unknown): boolean | undefined {
  const isAVolume = a instanceof Volume;
  const isBVolume = b instanceof Volume;

  if (isAVolume && isBVolume) {
    return a.equals(b);
  } else if (isAVolume !== isBVolume) {
    return false;
  } else {
    return undefined;
  }
}

expect.addEqualityTesters([areVolumesEqual]);
```

```ts
// __tests__/Volume.test.ts
import {expect, test} from '@jest/globals';
import {Volume} from '../Volume.js';
import '../areVolumesEqual.js';

test('are equal with different units', () => {
  expect(new Volume(1, 'L')).toEqual(new Volume(1000, 'mL'));
});
```

#### 사용자 지정 동일성 테스터 API (Custom equality tester API)
사용자 지정 테스터는 다음과 같은 3개의 인수를 사용하여 호출됩니다. 비교할 두 개의 객체와 사용자 정의 테스터 배열입니다.

이러한 도우미 함수와 속성은 사용자 정의 테스터 내에서 this를 통해 찾을 수 있습니다.

#### `this.equals(a, b, customTesters?)`

이는 두 객체가 동일한 값을 가지고 있는 경우 (재귀적으로) `true`를 반환하는 깊은 동일성 함수입니다. 깊은 동일성 확인에 사용할 사용자 정의 동일성 테스터 배열을 선택적으로 전달할 수 있습니다. 이 함수를 사용하는 경우에는 테스트러가 제공받은 사용자 정의 테스터들을 함께 전달하도록 하여, equals가 사용자 정의 테스터들을 적용하는 깊은 동일성 검사에도 활용할 수 있도록 해야 합니다. 자세한 내용은 아래의 재귀적 사용자 지정 동일성 테스터 예제를 참조하십시오.

#### 매처 vs 테스터 (Matchers vs Testers)
매처는 `expect`에서 사용 가능한 메서드입니다. 예를 들어 `expect().toEqual()`은 매처입니다. 테스터는 매처를 사용하여 동등성을 확인하는 데 사용되는 메서드입니다.

사용자 정의 매처는 테스트 작성자가 테스트에서 사용할 수 있는 사용자 정의 어설션을 제공하기 위해 사용됩니다. 예를 들어, `toBeWithinRange` 예제는 사용자 정의 매처의 좋은 예입니다. 때로는 테스트 작성자가 두 수가 정확히 같은지 단언하고 toBe를 사용해야 할 수 있습니다. 그러나 때로는 테스트 작성자가 테스트에 유연성을 허용하고 싶을 수도 있으며, 그럴 때 `toBeWithinRange`가 더 적절한 어설션이 될 수 있습니다.

사용자 정의 동일성 테스터는 모든 동일성 비교에 사용자 정의 동일성 논리를 적용하기 위해 Jest 매처를 전역적으로 확장하는 데 유용합니다. 테스트 작성자는 사용자 정의 동일성 테스터를 특정 어설션에 적용하도록 선택할 수 없으며 다른 어설션에는 적용하지 않도록 설정할 수 없습니다(원하는 동작을 위해서는 사용자 정의 매처를 사용해야 합니다). 예를 들어, 모든 매처에서 두 개의 Volume 객체가 동일한지 확인하는 방법을 정의하는 것은 좋은 사용자 정의 동일성 테스터의 예입니다.

#### 재귀적 사용자 정의 동일성 테스터(Recursive custom equality testers)
사용자 정의 동일성 테스터가 깊이 동일성을 확인하는 데 사용하는 테스트러의 속성인 `this.equals`를 사용해야 하는 경우, `this.equals` 메서드를 사용할 때 주어진 사용자 정의 테스터 배열을 전달해야 합니다. 이러한 이유로 Jest에서 내부적으로 사용하는 모든 깊은 동일성 비교에 사용자 지정 동일성 테스터를 적용할 수 있습니다.

예를 들어, `Book` 클래스에는 `Author` 클래스의 배열이 포함되어 있으며, 이 두 클래스 모두 사용자 정의 테스터를 가지고 있습니다. `Book` 사용자 정의 테스터는 `Author` 배열에 대해 깊은 동일성 확인을 수행하고, `Author`의 사용자 정의 동일성 테스터가 적용되도록 전달해야 합니다.

```ts
// customEqualityTesters.js
function areAuthorEqual(a, b) {
  const isAAuthor = a instanceof Author;
  const isBAuthor = b instanceof Author;

  if (isAAuthor && isBAuthor) {
    // Authors are equal if they have the same name
    return a.name === b.name;
  } else if (isAAuthor !== isBAuthor) {
    return false;
  } else {
    return undefined;
  }
}

function areBooksEqual(a, b, customTesters) {
  const isABook = a instanceof Book;
  const isBBook = b instanceof Book;

  if (isABook && isBBook) {
    // Books are the same if they have the same name and author array. We need
    // to pass customTesters to equals here so the Author custom tester will be
    // used when comparing Authors
    return (
      a.name === b.name && this.equals(a.authors, b.authors, customTesters)
    );
  } else if (isABook !== isBBook) {
    return false;
  } else {
    return undefined;
  }
}

expect.addEqualityTesters([areAuthorsEqual, areBooksEqual]);
```

### `expect.addSnapshotSerializer(serializer)`
`expect.addSnapshotSerializer`를 호출하여 애플리케이션별 데이터 구조를 포맷하는 모듈을 추가할 수 있습니다.

개별 테스트 파일의 경우 추가된 모듈은 `snapshotSerializers` 구성의 모듈보다 우선하고, 이는 기본 JavaScript 타입 및 React 요소에 대한 기본 스냅샷 직렬화기보다 우선합니다. 마지막으로 추가된 모듈이 먼저 테스트되게 됩니다.

```ts
import serializer from 'my-serializer-module';
expect.addSnapshotSerializer(serializer);

// 테스트 파일의 expect(value).toMatchSnapshot() 어설션에 영향을 줍니다.
```
스냅샷 직렬화기를 `snapshotSerializers` 구성에 추가하는 대신 개별 테스트 파일에서 추가하는 경우 다음과 같은 이점이 있습니다:

- 종속성을 암시적으로 추가하지 않고 명시적으로 만듭니다.
- create-react-app에서 eject 할 수 있는 구성 제한을 피합니다.

자세한 내용은 [Jest 구성](https://jestjs.io/docs/configuration#snapshotserializers-arraystring)을 참조하십시오.

### `expect.extend(matchers)`
`expect.extend`를 사용하여 Jest에 사용자 지정 매처를 추가할 수 있습니다. 예를 들어, 숫자 유틸리티 라이브러리를 테스트하고 있고 숫자가 특정 범위 내에 있는지 자주 단언하는 경우, `toBeWithinRange` 매처를 추상화할 수 있습니다.

```ts
// toBeWithinRange.ts
import {expect} from '@jest/globals';
import type {MatcherFunction} from 'expect';

const toBeWithinRange: MatcherFunction<[floor: unknown, ceiling: unknown]> =
  function (actual, floor, ceiling) {
    if (
      typeof actual !== 'number' ||
      typeof floor !== 'number' ||
      typeof ceiling !== 'number'
    ) {
      throw new Error('These must be of type number!');
    }

    const pass = actual >= floor && actual <= ceiling;
    if (pass) {
      return {
        message: () =>
          // `this` 컨텍스트는 올바른 타입을 가집니다.
          `expected ${this.utils.printReceived(
            actual,
          )} not to be within range ${this.utils.printExpected(
            `${floor} - ${ceiling}`,
          )}`,
        pass: true,
      };
    } else {
      return {
        message: () =>
          `expected ${this.utils.printReceived(
            actual,
          )} to be within range ${this.utils.printExpected(
            `${floor} - ${ceiling}`,
          )}`,
        pass: false,
      };
    }
  };

expect.extend({
  toBeWithinRange,
});

declare module 'expect' {
  interface AsymmetricMatchers {
    toBeWithinRange(floor: number, ceiling: number): void;
  }
  interface Matchers<R> {
    toBeWithinRange(floor: number, ceiling: number): R;
  }
}
```

```ts
// __tests__/ranges.test.ts
import {expect, test} from '@jest/globals';
import '../toBeWithinRange';

test('is within range', () => expect(100).toBeWithinRange(90, 110));

test('is NOT within range', () => expect(101).not.toBeWithinRange(0, 100));

test('asymmetric ranges', () => {
  expect({apples: 6, bananas: 3}).toEqual({
    apples: expect.toBeWithinRange(1, 10),
    bananas: expect.not.toBeWithinRange(11, 20),
  });
});
```

> 팁: 매처의 유형 선언은 `.d.ts` 파일에 있을 수도 있고 가져온 `.ts` 모듈(각각 JS 및 TS 예제 참조)에 있을 수도 있습니다. `.d.ts` 파일에 선언을 유지하는 경우 해당 프로그램에 포함되어 있고 빈 내보내기가 있는 유효한 모듈인지 확인하십시오.

> 팁: `toBeWithinRange` 모듈을 테스트 파일로 가져오는 대신 `setupFilesAfterEnv` 스크립트로 `expect.extend` 호출을 이동할 수 있습니다.

```ts
import {expect} from '@jest/globals';
// toBeWithinRange를 내보내기도 잊지 마세요.
import {toBeWithinRange} from './toBeWithinRange';

expect.extend({
  toBeWithinRange,
});
```

#### 비동기 매처
`expect.extend`는 비동기 매처도 지원합니다. 비동기 매처는 `Promise`를 반환하므로 반환된 값을 대기해야 합니다. 예제 매처를 사용하여 설명을 위해 `'toBeDivisibleByExternalValue'`라는 매처를 구현해 보겠습니다. 여기서는 외부 소스에서 나눌 수를 가져옵니다.

```ts
expect.extend({
  async toBeDivisibleByExternalValue(received) {
    const externalValue = await getExternalValueFromRemoteSource();
    const pass = received % externalValue == 0;
    if (pass) {
      return {
        message: () =>
          `expected ${received} not to be divisible by ${externalValue}`,
        pass: true,
      };
    } else {
      return {
        message: () =>
          `expected ${received} to be divisible by ${externalValue}`,
        pass: false,
      };
    }
  },
});

test('is divisible by external value', async () => {
  await expect(100).toBeDivisibleByExternalValue();
  await expect(101).not.toBeDivisibleByExternalValue();
});
```

#### 사용자 정의 매처 API (Custom Matchers API)
매처는 일치 여부를 나타내는 `pass` 및 실패 시 오류 메시지를 제공하는 `message` 함수가 있는 객체(또는 `Promise`)를 반환해야 합니다. 따라서 `pass`가 `false`인 경우 `message`는 `expect(x).yourMatcher()`이 실패할 경우의 오류 메시지를 반환해야 합니다. 그리고 `pass`가 `true`인 경우 `message`는 `expect(x).not.yourMatcher()`이 실패할 경우의 오류 메시지를 반환해야 합니다.

매처는 `expect(x)`에 전달된 인수 다음에 `.yourMatcher(y, z)`에 전달된 인수로 호출됩니다.

```ts
expect.extend({
  yourMatcher(x, y, z) {
    return {
      pass: true,
      message: () => '',
    };
  },
});
```

이러한 도우미 함수와 속성은 사용자 정의 매처 내에서 `this`에 있습니다:

#### `this.isNot`
매처가 부정된 `.not` 수정자와 함께 호출되었음을 나타내는 부울 값입니다. 명확하고 정확한 매처 힌트를 표시할 수 있도록 오류 메시지를 반환하는 데 사용할 수 있습니다(예제 코드 참조).

#### `this.promise`
부정된 프로미스 `.not` 수정자와 함께 매처가 호출되었음을 나타내는 문자열입니다. 다음과 같습니다:

- 프로미스 `.rejects` 수정자로 매처가 호출된 경우: `'rejects'`
- 프로미스 `.resolves` 수정자로 매처가 호출된 경우: `'resolves'`
- 프로미스 수정자가 없이 매처가 호출된 경우: `''`

#### `this.equals(a, b, customTesters?)`
객체 두 개가 동일한 값을 가지는지(깊이 확인) 확인하는 깊은 동등성 함수입니다. 옵션으로 깊은 동일성 확인에 적용할 사용자 정의 동등성 테스터 목록을 받습니다.

#### `this.expand`
매처가 `expand` 옵션으로 호출된 경우 `true`인 `boolean`입니다. Jest가 `--expand` 플래그와 함께 호출된 경우, `this.expand`을 사용하여 전체 차이 및 오류를 표시할지 여부를 결정할 수 있습니다.

#### `this.utils`
`this.utils`에는 몇 가지 유용한 도구가 포함되어 있으며, 주로 `jest-matcher-utils`에서 내보냅니다.

가장 유용한 도구는 `matcherHint`, `printExpected`, `printReceived`입니다. 예를 들어, `toBe` 매처의 구현을 살펴보세요.

```ts
const {diff} = require('jest-diff');
expect.extend({
  toBe(received, expected) {
    const options = {
      comment: 'Object.is equality',
      isNot: this.isNot,
      promise: this.promise,
    };

    const pass = Object.is(received, expected);

    const message = pass
      ? () =>
          this.utils.matcherHint('toBe', undefined, undefined, options) +
          '\n\n' +
          `Expected: not ${this.utils.printExpected(expected)}\n` +
          `Received: ${this.utils.printReceived(received)}`
      : () => {
          const diffString = diff(expected, received, {
            expand: this.expand,
          });
          return (
            this.utils.matcherHint('toBe', undefined, undefined, options) +
            '\n\n' +
            (diffString && diffString.includes('- Expect')
              ? `Difference:\n\n${diffString}`
              : `Expected: ${this.utils.printExpected(expected)}\n` +
                `Received: ${this.utils.printReceived(received)}`)
          );
        };

    return {actual: received, message, pass};
  },
});
```

이렇게 하면 다음과 같이 출력됩니다:

```ts
  expect(received).toBe(expected)

    Expected value to be (using Object.is):
      "banana"
    Received:
      "apple"
```

단언문이 실패할 때 오류 메시지는 사용자가 가능한 한 빨리 문제를 해결할 수 있도록 가능한 한 많은 신호를 제공해야 합니다. 사용자 지정 단언문의 개발자 경험을 향상시키기 위해 정확한 실패 메시지를 작성해야 합니다.

#### `this.customTesters`
매처가 `this.equals`를 사용하여 깊은 동일성 확인을 수행하는 경우 사용자가 addEqualityTesters API를 사용하여 제공한 사용자 정의 테스터를 `this.customTesters` 속성에서 사용할 수 있습니다. 내장 Jest 매처는 `this.equals`에 `this.customTesters`(외에도 기타 내장 테스터와 함께)를 전달하여 깊은 동일성 확인을 수행하며, 사용자 정의 매처도 동일한 방식으로 수행할 수 있습니다.

#### 사용자 정의 스냅샷 매처(Custom snapshot matchers)
사용자 정의 매처 내에서 스냅샷 테스트를 사용하려면 jest-snapshot을 가져오고 매처 내에서 사용할 수 있습니다.

여기에 길이에 따라 문자열을 자르는 스냅샷 직렬화기를 저장하는 `toMatchTrimmedSnapshot(length)` 매처의 예시입니다.

```ts
const {toMatchSnapshot} = require('jest-snapshot');

expect.extend({
  toMatchTrimmedSnapshot(received, length) {
    return toMatchSnapshot.call(
      this,
      received.substring(0, length),
      'toMatchTrimmedSnapshot',
    );
  },
});

it('stores only 10 characters', () => {
  expect('extra long string oh my gerd').toMatchTrimmedSnapshot(10);
});

/*
Stored snapshot will look like:

exports[`stores only 10 characters: toMatchTrimmedSnapshot 1`] = `"extra long"`;
*/
```

또한 사용자 정의 스냅샷 매처에 대한 인라인 스냅샷도 만들 수 있으며, 스냅샷은 올바른 사용자 정의 매처에 추가됩니다. 그러나 인라인 스냅샷은 첫 번째 인수나 첫 번째 인수가 속성 매처인 경우 두 번째 인수에 항상 추가하려고 시도하므로 사용자 정의 인수를 사용할 수 없습니다.

```ts
const {toMatchInlineSnapshot} = require('jest-snapshot');

expect.extend({
  toMatchTrimmedInlineSnapshot(received, ...rest) {
    return toMatchInlineSnapshot.call(this, received.substring(0, 10), ...rest);
  },
});

it('stores only 10 characters', () => {
  expect('extra long string oh my gerd').toMatchTrimmedInlineSnapshot();
  /*
  The snapshot will be added inline like
  expect('extra long string oh my gerd').toMatchTrimmedInlineSnapshot(
    `"extra long"`
  );
  */
});
```

#### 비동기
사용자 정의 인라인 스냅샷 매처가 비동기적인 `async-await`를 사용하는 경우 "Multiple inline snapshots for the same call are not supported"와 같은 오류가 발생할 수 있습니다. Jest는 스냅샷을 업데이트하기 위해 사용자 정의 인라인 스냅샷 매처가 사용된 위치를 찾을 수 있도록 추가적인 컨텍스트 정보가 필요합니다.

```ts
const {toMatchInlineSnapshot} = require('jest-snapshot');

expect.extend({
  async toMatchObservationInlineSnapshot(fn, ...rest) {
    // `await` 이전에 오류(및 스택 트레이스)가 생성되어야 합니다.
    this.error = new Error();

    // `observe`의 구현은 중요하지 않습니다.
    // 사용자 정의 스냅샷 매처가 비동기적인 경우에만 중요합니다.
    const observation = await observe(async () => {
      await fn();
    });

    return toMatchInlineSnapshot.call(this, recording, ...rest);
  },
});

it('observes something', async () => {
  await expect(async () => {
    return 'async action';
  }).toMatchTrimmedInlineSnapshot();
  /*
  The snapshot will be added inline like
  await expect(async () => {
    return 'async action';
  }).toMatchTrimmedInlineSnapshot(`"async action"`);
  */
});
```

#### 중단 (Bail out)
보통 jest는 테스트에서 예상한 모든 스냅샷을 일치시키려고 시도합니다.

이전 스냅샷이 실패한 경우 이후 스냅샷을 계속 일치시키는 것이 합리적이지 않은 경우가 있습니다. 예를 들어, 여러 전이 후 상태 기계의 스냅샷을 만들 때 하나의 전이가 잘못된 상태를 생성하는 경우 테스트를 중단하는 것이 좋습니다.

이 경우 첫 번째 불일치에서 멈추고 모든 불일치를 수집하지 않도록 스냅샷 테스트를 중단시키는 사용자 정의 스냅샷 매처를 구현할 수 있습니다.

```ts
const {toMatchInlineSnapshot} = require('jest-snapshot');

expect.extend({
  toMatchStateInlineSnapshot(...args) {
    this.dontThrow = () => {};

    return toMatchInlineSnapshot.call(this, ...args);
  },
});

let state = 'initial';

function transition() {
  // 구현에 오타가 있으면 테스트가 실패해야 합니다.
  if (state === 'INITIAL') {
    state = 'pending';
  } else if (state === 'pending') {
    state = 'done';
  }
}

it('transitions as expected', () => {
  expect(state).toMatchStateInlineSnapshot(`"initial"`);

  transition();
  // 이미 불일치가 발생했습니다. 테스트를 계속할 필요가 없습니다.
  expect(state).toMatchStateInlineSnapshot(`"loading"`);

  transition();
  expect(state).toMatchStateInlineSnapshot(`"done"`);
});
```