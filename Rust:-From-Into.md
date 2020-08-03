형을 바꾸는 일반적인 방법으로 제공되는 것이 From과 Into다.

우선 From은 새로운 형을 정의할 때 기존의 다른 형들을 정의하는 형으로 바꿀 수 있도록 해 준다.

```rust
use std::convert::From;

#[derive(Debug)]
struct Me {
    value: i32
}

impl From<i32> for Me {
    fn from(value: i32) -> Self {
        Self { value }
    }
}

fn main() {
    println!("{:?}", Me::from(10));
}
```
[Run](https://play.rust-lang.org/?version=stable&mode=debug&edition=2018&gist=c6fb6aa54569ce769beb8412e3b4ef93)

정말이지 쓸데 없어 보이는 예제지만 뭐 이런 식이다.

결과는 `Me { value: 10 }`

반대로 새 형을 다른 형으로 바꾸고 싶으면

```rust
#![allow(unused)]
use std::convert::From;

#[derive(Debug)]
struct Me {
    value: i32
}

impl From<Me> for String {
    fn from(me: Me) -> String {
        format!("value: {}", me.value)
    }
}

fn main() {
    println!("{}", String::from(Me { value: 10 }));
}
```
[Run](https://play.rust-lang.org/?version=stable&mode=debug&edition=2018&gist=bc9282f168364708d61559155268a11e)

결과는 `value: 10`

그럼 Into는 뭔가?

1.41 이전 버전은 목표형이 현재 crate이 아니면 From을 정의할 수 없었다고 한다.
그래서 `impl From<Me> for String` 이렇게 할 수는 없고,
Me가 Into를 정의하는 것으로 해야 한다.
이 예제를 만드는 시점에 Rust는 안정 버전이 이미 1.45.1이기 때문에 안되는 것을 볼 수가 없다.
그렇지만 문서는 이런 경우에는 Into로 하라고 하고 있다.

```rust
use std::convert::Into;

#[derive(Debug)]
struct Me {
    value: i32
}

impl Into<String> for Me {
    fn into(self) -> String {
        format!("value: {}", self.value)
    }
}

fn main() {
    let s: String = (Me { value: 10 }).into();
    println!("{}", s);
}
```