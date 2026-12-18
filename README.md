# model-picker

과제와 환경 제약(GPU/CPU, 언어, 도메인)을 주면 공식 문서, 모델 카드, 논문만 근거로 모델 후보를 비교하고 하나를 추천하는 Claude Code 서브에이전트.

- 칸마다 근거 링크와 날짜/버전을 단다.
- 못 찾은 항목은 "미확인", 1년 넘은 자료는 "오래됨"으로 표시한다.
- 도구는 WebSearch, WebFetch, Read만 쓴다. 파일은 바꾸지 않는다.

## 설치
```
/plugin marketplace add Hira7388/model-picker
/plugin install model-picker@model-picker-marketplace
/reload-plugins
```
수동 설치: `agents/model-picker.md`를 `~/.claude/agents/`에 복사한 뒤 Claude Code를 다시 시작한다.

## 사용 예시
```
model-picker 에이전트로 영수증 사진에서 한국어 글자 추출 모델 비교해줘. CPU만 있어
```
