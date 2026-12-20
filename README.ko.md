# GooseDB

**GooseDB** 는 PostgreSQL 프로토콜로 접속하는 분석용 데이터베이스 서버입니다.
서버 하나로 SQL 분석, 벡터 검색, 다른 데이터베이스 조회, AI 에이전트용 MCP 접속을 제공합니다.

공식 홈페이지: **[goosedb.ai](https://goosedb.ai/index.ko.html)** · [English](README.md)

> **현재 상태: 아직 공개 다운로드가 없습니다.**
> 첫 공개 바이너리는 2027년 2월 중순에 [Releases](../../releases) 로 배포할 예정입니다.
> 그때까지 이 저장소에는 문서와 이슈 트래커만 있습니다. 소스 코드는 앞으로도 포함하지 않습니다.

## 에디션(예정)

플랫폼마다 바이너리는 하나입니다. 라이선스 키가 없으면 GooseDB Free, 있으면 GooseDB Enterprise 로 동작합니다.

| | GooseDB Free | GooseDB Enterprise |
|---|---|---|
| 기능 | 전부 | 전부 |
| 상업적 운영 | 가능 | 가능 |
| 인스턴스당 세션 | 일반 10 + 관리자·MCP 2 | 계약한 만큼 |
| 기술 지원 | 없음 | 있음 |
| 라이선스 키 | 필요 없음 | 필요 |

## GooseDB Free 조건(예정)

GooseDB 는 상용 소프트웨어입니다. GooseDB Free 는 아래 범위에서 무료지만 오픈소스가 아니며 소스 코드는 공개하지 않습니다.

- 상업적 운영과 판매용 제품 내장을 포함해 용도 제한 없이 무료입니다.
- 모든 기능을 쓸 수 있습니다. 기간·데이터 크기·회사 규모 제한이 없고, 가입이나 라이선스 키도 필요 없습니다.
- 인스턴스마다 일반 세션 10개와 관리자·MCP 세션 2개까지 접속할 수 있습니다. 상한은 소프트웨어가 지키며, 연결 풀 사용은 허용합니다.
- 수정하지 않은 바이너리는 고지 문서와 함께 재배포할 수 있습니다.
- GooseDB 자체를 호스팅 데이터베이스로 제공하거나 단독 데이터베이스로 재판매하려면 별도 계약이 필요합니다.

**이 내용은 계획의 요약이며 라이선스가 아닙니다.** 첫 릴리스 전까지 바뀔 수 있습니다.
첫 공개 릴리스에 포함되는 `LICENSE` 파일만 효력이 있습니다.

## 문서

문서는 영어로 제공합니다. [docs/overview.md](docs/overview.md) 부터 보세요.

## 문의

- 질문과 버그 신고: [Issues](../../issues) (한국어 가능)
- 보안 신고: 공개 이슈 대신 [SECURITY.md](SECURITY.md) 참고
- 라이선스와 OEM: [goosedb.ai](https://goosedb.ai/index.ko.html)

Copyright © Orascope Co., Ltd. All rights reserved.
