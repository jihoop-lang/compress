# compress 0.2.0

[사용 설명서](https://jihoop-lang.github.io/compress/ko/) · [English](README.md) · [공개 API](mod.jhp) · [테스트 계획](tests/main.jhp)

시스템 라이브러리 없이 Jihoop으로 원시 DEFLATE와 zlib을 인코딩하고
디코딩합니다. gzip의 압축도 풀 수 있습니다.
CRC-32와 Adler-32 체크섬도 계산합니다.

[Jihoop 0.30.0](https://jihoop-lang.github.io/jihoop/#install) 이상을 사용하세요.
`jihoop tool search compress`로 카탈로그를 검색하고 `jihoop ci --list`로
이 프로젝트의 CI 작업을 확인하세요.

## 내 문장의 체크섬 구하기

이 저장소에서 `jihoop run examples/checksum.jhp -- hello`를 실행하세요.
[예제](examples/checksum.jhp)가 바이트 수와 체크섬 두 개를 출력합니다.

```text
Bytes 5
CRC-32 0x3610a686
Adler-32 0x062c0215
```

`hello`를 `Hello`로 바꾸고 두 줄의 16진수 값이 어떻게 달라지는지 비교해 보세요.
공백이 있는 문장은 따옴표로 감싸세요. UTF-8에서 `"한글"`은 6바이트입니다.

예제를 명령으로 설치할 수도 있습니다.

```sh
jihoop install . --entry examples/checksum.jhp --offline
jihoop tool run checksum -- "한글"
jihoop tool remove checksum
```

## 프로젝트에 추가하기

`project.jhp` 옆에서 `jihoop add compress`를 실행하면 `main`의 커밋을 고정합니다.
전체 명령은 `jihoop add compress git https://github.com/jihoop-lang/compress.git branch main`입니다.
컴파일 시점에 범위를 검사하는 같은 리비전으로 빌드할 수 있도록
`project.jhp`와 `jihoop.lock`을 함께 커밋하세요.

## 스트림 풀기

로컬 소스를 쓰려면 이웃 프로젝트에서 `jihoop add compress path ../compress`를 실행하세요.
입력과 출력 버퍼는 겹치지 않아야 합니다.

```jihoop
import compress
import std.io { write_all }

fn main() -> i64 {
    var buf = zeroed([5]u8)
    let src = "\xcb\x48\xcd\xc9\xc9\x07\x00"
    let n = compress.inflate(src, 7, &buf[0], 5)
    if n != 5 || !write_all(1, &buf[0], n) { return 1 }
    0
}
```

`inflate`, `zlib`, `gzip`은 입력 포인터와 바이트 길이, 출력 포인터와 용량을
순서대로 받습니다. 성공하면 출력 바이트 수를 반환합니다. 형식이나 체크섬이
잘못됐거나 공간이 부족하면 −1을 반환하므로 일부만 기록된 출력은 버리세요.
호출자가 메모리 한도를 정합니다. DEFLATE와 zlib은 뒤에 다른 데이터가 없는
스트림 하나만 받습니다. 사전 지정 딕셔너리는 지원하지 않습니다. gzip은
이어 붙인 각 멤버를 검증합니다.

## 스트림 만들기

`deflate_bound(size)` 또는 `zlib_bound(size)`로 스트림 전체를 담을 공간을
계산하세요. 입력 크기가 음수이거나 계산 결과가 `i64` 범위를 넘으면 −1을
반환합니다. 입력이 5바이트이면 `zlib_bound(5)`는 16입니다.

```jihoop
var encoded = zeroed([16]u8)
let n = compress.zlib_encode("hello", 5, &encoded[0], encoded.len)
```

`deflate`는 원시 DEFLATE를 기록하고 `zlib_encode`는 zlib 헤더와 Adler-32를
추가합니다. 두 함수 모두 앞쪽 32 KiB 범위에서 LZ77로 반복 구간을 찾고 고정
허프먼 코드로 압축합니다. 비압축 블록의 크기가 더 작거나 같으면 비압축 블록을
씁니다. 인코더는 8 KiB 크기의 지역 테이블을 사용하며 힙 메모리를 할당하지 않습니다.

호출자가 준비한 입력과 출력은 겹치지 않아야 하며 입력 크기가 0일 때만 입력
포인터로 `null`을 쓸 수 있습니다. 성공하면 앞쪽 `n`바이트만 사용하세요. 위 예제의
결과는 13바이트입니다. 실제 출력이 들어갈 수 있으면 상한보다 작은 버퍼도 쓸 수
있습니다. 공간 부족 등으로 −1을 반환하면 일부만 기록된 출력은 버리세요.
`jihoop run --offline examples/roundtrip.jhp`로 24바이트 버퍼에
[28바이트 문장을 압축한 뒤 복원](examples/roundtrip.jhp)해 보세요.

## 체크섬과 접두 코드

읽을 수 있는 바이트 범위에 `compress.crc32(data, size)` 또는
`compress.adler32(data, size)`를 사용하세요. DEFLATE와 image의 VP8L 디코더는
[compress.prefix](prefix.jhp)의 비트 입력과 정규 허프먼 테이블을 공유합니다.
0으로 초기화한 Reader에 data와 size를 지정하고 0~32비트를 읽은 뒤 failed를
확인하세요. Tree를 쓰는 동안 심벌 버퍼를 유지하고 build의 성공 여부를
확인하세요. 빈 트리와 1비트 트리는 각 형식의 규칙에 따라 검사해야 합니다.

## 범위가 검사되는 체크섬

[mod.jhp](mod.jhp)는 검사된 `nibble` 연산을 가져와 컴파일할 때 CRC 표의
16개 항목을 모두 계산합니다. 짧은 입력과 긴 입력 모두 이 표를 이용합니다.

[checksum.jihoop](checksum.jihoop)에 버퍼나 버퍼의 일부 구간을 읽기 전용으로
전달합니다. 두 함수의 시그니처는 `(buf : &Bytes) : u32 ! State`이고 인자로
`&data`를 넘깁니다. 함수 안에서 쓰기, 입출력, 메모리 할당을 시도하면
컴파일러가 오류를 냅니다. 입출력은 [명령](examples/checksum.jihoop)이 처리합니다.

zlib 디코더, 인코더와 검사 모드 명령은 Adler-32 반복문 하나를 공유합니다.
시스템 함수는 호출자의 버퍼를 슬라이스로 넘깁니다. 검사된 반복문은
64 KiB 단위로 창을 빌려 복사 없이 읽습니다. 두 누적값에 `u64`를 사용해
각 구간 끝에서만 65521로 나눈 나머지를 구합니다. [범위 테스트](tests/checksum.jhp)는
각 구간의 경계 전후에서 바이트마다 나머지를 구한 기준값과 결과를 대조합니다.

```sh
jihoop build checked_checksum --offline
out/checked-checksum "hello world"
jihoop test --offline -O3 checked checksum/adler_ranges
```

[구간 테스트](tests/window.jihoop)는 두 번째 바이트부터 시작하는 이진
데이터를 복사 없이 검사합니다. `nibbleMatches`는 모든 32비트 입력에서
CRC를 네 비트씩 갱신한 결과가 한 비트씩 네 번 갱신한 결과와 같음을
증명합니다. 빌드한 뒤 아래 명령으로 이 명제를 별도로 검증할 수 있습니다.

```sh
jihoop check --offline --cubical-proof out/crc.jcube checksum.jihoop
jihoop check --offline --cubical-goals out/crc.jgoals checksum.jihoop
jproof out/crc.jcube out/crc.jgoals
```

### Adler-32 성능 측정

[벤치마크](bench/adler.jhp)는 `4e6bfe3`의 포인터 반복문, `201bcb8`의
[검사된 반복문](bench/adler_prior.jihoop), 현재 공개 함수를 같은 컴파일러로
빌드합니다. 세 구현이 같은 8 MiB를 읽고 매번 같은 결과를 내는지 확인합니다.
준비 실행을 제외하고 순서를 바꿔 가며 21회 측정합니다. 출력값은 나노초 단위
중앙값과 마지막 체크섬 `198488852`입니다.

```sh
jihoop build --offline -O3 bench/adler.jhp -o out/adler
out/adler
```

AMD EPYC 9V74를 쓰는 공유 Linux x86-64 환경에서 Jihoop `9b08cdcd`로
빌드한 뒤 `taskset -c 1 out/adler`를 세 번 실행해 얻은 중앙값의 범위입니다.

| 반복문 | 8 MiB당 중앙값 |
| --- | --- |
| 포인터 | 9.40–12.92 ms |
| 검사 모드, 4 KiB | 29.86–31.35 ms |
| 검사 모드, 64 KiB | 9.22–10.79 ms |

기존 포인터 구현과 현재 구현의 범위는 겹칩니다. CPU 부하와 입력 크기에 따라
결과가 달라집니다. 이 측정은 같은 컴파일러로 알고리즘의 차이를 비교합니다.

## 변경 사항 확인

리눅스 x86-64와 AArch64, Apple Silicon을 쓰는 macOS, Windows x64에서
이 저장소에서 `jihoop run examples/hello.jhp`를 실행하면 `hello`가 출력됩니다. WASI Preview 1
대상으로도 빌드할 수 있습니다. 입력이 메모리에 있으므로 미리 열어 둔
디렉터리가 필요하지 않습니다.

Jihoop으로 [빌드 작업](build.jhp), [테스트](tests/main.jhp),
[CI 작업](ci.jhp)을 실행하세요.
아래 명령은 이 저장소에서 모두 오프라인으로 실행할 수 있습니다.

```sh
jihoop build --offline
jihoop build checksum --offline
jihoop build roundtrip --offline
jihoop ci check --offline --target wasm32
jihoop test --list
jihoop test --show inflate/blocks
jihoop test --offline examples/hello checksum/text
jihoop test --offline encode examples/roundtrip
jihoop test --offline -O3 inflate/invalid wrappers/zlib prefix/codes
jihoop test --offline -O3 targets/cross
```

[선택 검사](tests/optional.jhp)인 `targets/cross`는 세 예제를 다섯 대상용으로 빌드하고
`std.testing.expect_image`로 각 실행 파일의 형식을 검사합니다.
`jihoop ci --offline`은 라이브러리를 검사하고 기본 예제를 빌드한 뒤
기본 그룹을 `-O0`과 `-O3`으로 실행하고 마지막에 `targets/cross`를
`-O3`으로 실행합니다. 작업 공간 루트에서는
`jihoop -C compress test --list`로 목록을 확인하세요.

[워크플로](.github/workflows/test.yml)는 동봉한 시드로 컴파일러를 빌드한 뒤 [ci.jhp](ci.jhp)를 실행합니다.
