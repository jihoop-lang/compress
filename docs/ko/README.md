# compress

출력 버퍼의 크기를 직접 정하고 DEFLATE와 zlib을 인코딩하거나 디코딩해 보세요. gzip도 풀 수 있습니다.

- [압축 풀기](start.md)
- [예제 보기](#예제)

## 가이드

- [형식별 함수 선택](formats.md) ![](@/jihoop/folder.svg) 입력 형식에 따라 함수를 정하고 뒤에 남는 바이트와 이어진 멤버를 처리합니다.
- [출력 크기 제한](buffers.md) ![](@/jihoop/chip.svg) 압축할 때 필요한 공간을 계산하고 압축 해제 중 공간이 부족하면 어떻게 처리할지 알아봅니다.
- [체크섬](checksums.md) ![](@/jihoop/review.svg) 지정한 바이트 범위의 CRC-32와 Adler-32를 계산합니다.

## 예제

같은 입력으로 압축 해제 성공과 버퍼 부족을 비교하고, 출력한 다섯 글자의 체크섬을 구합니다.

### hello 복원

```jihoop
var buf = zeroed([5]u8)
let src = "\xcb\x48\xcd\xc9\xc9\x07\x00"
let n = compress.inflate(src, 7, &buf[0], 5)
```

5를 반환합니다. 앞의 5바이트가 결과입니다. [시작하기 →](start.md)

### 한 바이트 부족

```jihoop
var buf = zeroed([4]u8)
let n = compress.inflate(src, 7, &buf[0], 4)
if n < 0 { return 1 }
```

같은 입력을 사용합니다. −1이 반환되면 버퍼 내용을 버립니다. [출력 크기 제한 →](buffers.md)

### 5바이트 검사

```jihoop
let data = "hello"
let crc = compress.crc32(data, 5)
let sum = compress.adler32(data, 5)
```

차례로 `0x3610a686`과 `0x062c0215`가 나옵니다. [체크섬 →](checksums.md)

## 참고 자료

- [문제 해결](troubleshooting.md) 형식 불일치와 예상하지 못한 추가 데이터를 확인합니다.
- [image](https://jihoop-lang.github.io/image/ko/) PNG에서 zlib을 사용하는 예를 살펴봅니다.
- [GitHub ↗](https://github.com/jihoop-lang/compress) compress 소스 코드와 예제, 테스트 계획을 살펴보세요.
