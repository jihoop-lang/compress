# compress 0.1.2

[사용 설명서](https://jihoop-lang.github.io/compress/ko/) · [English](README.md) · [공개 API](mod.jhp) · [테스트 계획](tests/main.jhp)

시스템 라이브러리 없이 Jihoop으로 DEFLATE, zlib, gzip의 압축을 풉니다.
CRC-32와 Adler-32 체크섬도 계산합니다.

[Jihoop main 브랜치](https://github.com/jihoop-lang/jihoop/tree/main)에서
빌드한 컴파일러를 사용하세요. 카탈로그와 프로젝트 작업은 `v0.19.0` 태그
이후에 추가됐습니다. `jihoop tool search compress`와 `jihoop ci --list`로 확인하세요.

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

도구 관리 명령이 내장된 컴파일러로 이 라이브러리의 예제를 설치할 수도 있습니다.

```sh
jihoop install . --entry examples/checksum.jhp --offline
jihoop tool run checksum -- "한글"
jihoop tool remove checksum
```

## 프로젝트에 추가하기

`project.jhp` 옆에서 `jihoop add compress`를 실행하면 `main`의 커밋을 고정합니다.
전체 명령은 `jihoop add compress git https://github.com/jihoop-lang/compress.git branch main`입니다.
0.1.2 버전을 선택하려면 다음 명령을 사용하세요.

```sh
jihoop add compress git https://github.com/jihoop-lang/compress.git tag v0.1.2
```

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
이어 붙인 각 멤버를 검증합니다. 현재는 압축 해제만 지원합니다.

읽을 수 있는 바이트 범위에 `compress.crc32(data, size)` 또는
`compress.adler32(data, size)`를 사용하세요. DEFLATE와 image의 VP8L 디코더는
[compress.prefix](prefix.jhp)의 비트 입력과 정규 허프먼 테이블을 공유합니다.
0으로 초기화한 Reader에 data와 size를 지정하고 0~32비트를 읽은 뒤 failed를
확인하세요. Tree를 쓰는 동안 심벌 버퍼를 유지하고 build의 성공 여부를
확인하세요. 빈 트리와 1비트 트리는 각 형식의 규칙에 따라 검사해야 합니다.

## 변경 사항 확인

리눅스 x86-64와 AArch64, Apple Silicon을 쓰는 macOS, Windows x64에서
이 저장소에서 `jihoop run examples/hello.jhp`를 실행하면 `hello`가 출력됩니다. WASI Preview 1
대상으로도 빌드할 수 있습니다. 입력이 메모리에 있으므로 미리 열어 둔
디렉터리가 필요하지 않습니다.

프로젝트 명령이 내장된 Jihoop 컴파일러로 [빌드 작업](build.jhp),
[테스트](tests/main.jhp), [CI 작업](ci.jhp)을 실행하세요.
아래 명령은 이 저장소에서 모두 오프라인으로 실행할 수 있습니다.

```sh
jihoop build --offline
jihoop build checksum --offline
jihoop ci check --offline --target wasm32
jihoop test --list
jihoop test --show inflate/blocks
jihoop test --offline examples/hello checksum/text
jihoop test --offline -O3 inflate/invalid wrappers/zlib prefix/codes
jihoop test --offline -O3 targets/cross
```

[선택 검사](tests/optional.jhp)인 `targets/cross`는 두 예제를 다섯 대상용으로 빌드하고
`std.testing.expect_image`로 각 실행 파일의 형식을 검사합니다.
`jihoop ci --offline`은 라이브러리를 검사하고 기본 예제를 빌드한 뒤
기본 그룹을 `-O0`과 `-O3`으로 실행하고 마지막에 `targets/cross`를
`-O3`으로 실행합니다. 작업 공간 루트에서는
`jihoop -C compress test --list`로 목록을 확인하세요.

[워크플로](.github/workflows/test.yml)는 동봉한 시드로 컴파일러를 빌드한 뒤 [ci.jhp](ci.jhp)를 실행합니다.
