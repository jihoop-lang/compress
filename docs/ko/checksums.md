# CRC-32와 Adler-32

[compress를 추가](start.md)한 뒤 진입 파일에 다음 코드를 저장하세요. `jbuild run`을 실행합니다. 둘 다 일치하면 출력 없이 종료 코드 0으로 끝납니다.

```jihoop
import compress

fn main() -> i64 {
    let data = "hello"
    if compress.crc32(data, 5) != 0x3610a686 { return 1 }
    if compress.adler32(data, 5) != 0x062c0215 { return 2 }
    0
}
```

## 어떤 바이트를 셀까요?

두 함수는 지정한 길이만큼 읽습니다. 예제에서 문자열 끝 표시는 제외합니다. 줄바꿈을 추가하면 체크섬이 달라집니다. 길이가 0이면 CRC-32는 0, Adler-32는 1입니다.

## 압축 해제 시점

[형식별 디코더](formats.md)는 압축을 푼 결과로 체크섬을 확인합니다. gzip 멤버가 여러 개라면 각 멤버의 결과로 따로 검사합니다.
