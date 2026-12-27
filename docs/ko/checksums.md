# CRC-32와 Adler-32

## 두 입력 비교하기

compress 저장소에서 인자를 하나씩 넘겨 예제를 실행하세요.

```sh
jihoop run examples/checksum.jhp -- hello
jihoop run examples/checksum.jhp -- "한글"
```

첫 명령은 5바이트를 읽습니다. 두 번째 명령은 UTF-8로 쓴 두 글자
`한글`의 6바이트를 읽고 다음 값을 출력합니다.

```text
Bytes 6
CRC-32 0x90b9ad65
Adler-32 0x0f9b0441
```

## 알고 있는 값과 비교하기

[compress를 추가](start.md)한 뒤 진입 파일에 다음 코드를 저장하세요. `jihoop run`을 실행합니다. 둘 다 일치하면 출력 없이 종료 코드 0으로 끝납니다.

```jihoop
import compress
import std.bytes { length }

fn main() -> i64 {
    let data = "hello"
    let bytes = length(data)
    if compress.crc32(data, bytes) != 0x3610a686 { return 1 }
    if compress.adler32(data, bytes) != 0x062c0215 { return 2 }
    0
}
```

## 어떤 바이트를 셀까요?

두 함수는 지정한 바이트 수만큼 읽습니다. `length`는 처음 만나는 0 바이트에서 멈춥니다. 이진 데이터는 중간의 0 바이트도 포함한 실제 크기를 넘기세요. 줄바꿈을 추가하면 체크섬이 달라집니다. 길이가 0이면 CRC-32는 0, Adler-32는 1입니다.

## 압축 해제 시점

[형식별 디코더](formats.md)는 압축을 푼 결과로 체크섬을 확인합니다. gzip 멤버가 여러 개라면 각 멤버의 결과로 따로 검사합니다.
