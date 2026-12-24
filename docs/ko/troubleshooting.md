# 문제 해결

## inflate가 −1을 반환할 때

부분 출력을 버리고 버퍼 용량과 실제 입력 길이를 확인하세요. zlib 헤더가 있으면 `compress.zlib`, gzip 멤버에는 `compress.gzip`을 씁니다. 체크섬이 틀려도 실패합니다.

## 파일에 스트림이 여러 개 있을 때

`gzip`은 연속된 멤버를 각각 검증합니다. DEFLATE와 zlib은 한 번에 스트림 하나만 전달하고 뒤에 붙은 바이트는 제외하세요. 미리 지정한 사전은 지원하지 않습니다.

[7바이트 스트림 풀기](start.md) · [참고 문서](https://github.com/jihoop-lang/compress/blob/main/README.ko.md)
