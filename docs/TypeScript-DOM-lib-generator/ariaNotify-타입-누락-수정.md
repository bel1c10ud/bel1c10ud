# `ariaNotify()` 타입 누락 수정

## 배경

캐러셀의 스크린 리더 안내를 개선하던 중, 표준 Web API인 `Document.ariaNotify()`와 `Element.ariaNotify()`의 타입이 TypeScript DOM 타입에 없다는 것을 발견했습니다.

## 원인 분석

TypeScript DOM 타입은 Web IDL과 MDN 호환성 데이터(BCD)를 바탕으로 생성되며, 주요 브라우저 엔진 2개 이상이 지원하면 포함됩니다. 조사 시점에 `ariaNotify()`는 Chrome과 Edge 141+, Firefox 150+, Safari 27+로 이미 이 조건을 충족하고 있었습니다.

생성 파이프라인을 추적해 보니, 2026년 3월(`PR #2458`) Firefox만 지원하던 시점에 추가된 `inputfiles/patches/aria.kdl`의 `ARIANotifyMixin` 수동 제거 패치가 그대로 남아 있었습니다. 이 때문에 약 56~202일간 타입이 생성에서 빠져 있었습니다.

## 해결과 결과

TypeScript Playground 재현 코드와 BCD 지원 근거를 정리해 [이슈 #2580](https://github.com/microsoft/TypeScript-DOM-lib-generator/issues/2580)을 제보하고, `aria.kdl` 수동 제외 규칙을 삭제하고 DOM 베이스라인을 재생성하는 [PR #2581](https://github.com/microsoft/TypeScript-DOM-lib-generator/pull/2581)을 제출해 병합되었습니다.

`@types/web@0.0.362`부터 `Document`와 `Element`에 `ariaNotify()` 타입이 추가되었고, 향후 TypeScript 정식 릴리즈에 반영될 예정입니다.
