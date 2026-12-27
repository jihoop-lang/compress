# 7바이트 스트림 풀기

Git과 [Jihoop main 브랜치](https://github.com/jihoop-lang/jihoop/tree/main)에서
빌드한 컴파일러를 준비하세요. 내장 카탈로그는 `v0.19.0` 이후에 추가됐습니다.
새 프로젝트의 `project.jhp`이 있는 디렉터리에서 다음 명령을 실행하세요.

```sh
jihoop tool search compress
jihoop add compress
```

이 명령은 `main`의 커밋을 고정합니다. 태그를 선택하려면
`jihoop add compress git https://github.com/jihoop-lang/compress.git tag v0.1.2`를 사용하세요.
아래 코드를 진입 파일에 저장하세요.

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

`jihoop run`을 실행하면 압축된 7바이트가 줄바꿈 없이 `hello`로 풀립니다. 마지막 인수를 4로 바꾸면 실패 경로를 확인할 수 있습니다. 입력과 출력 버퍼는 분리하세요.

[문제 해결](troubleshooting.md)
