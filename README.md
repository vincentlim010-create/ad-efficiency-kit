# ad-efficiency-kit

**Open toolkit for small e-commerce sellers to audit ad conversion tracking and compare Meta & Google Ads efficiency.**
Starting with the Korean commerce stack: Cafe24 + Naver Pay.

> Status: 🚧 Early stage — planning and initial development. Contributions and feedback are welcome.

[한국어 설명은 아래에 있습니다 ↓](#한국어)

---

## Why

Agencies have internal scripts to check whether ad tracking is set up correctly and where ad money is being wasted. Small sellers usually don't.

A real example that started this project: a store's Google Ads account was recording **only Naver Pay purchases** and silently missing every card checkout. The same week, Meta reported 60 purchases while Google reported 1, so Google's automated bidding was optimizing on almost no data. Problems like this are common and easy to miss.

## Planned features

1. **Conversion tracking health check**
   Detect common misconfigurations in Cafe24 + Google Ads / Meta Pixel setups (e.g. Naver Pay vs. card checkout purchases not both being tracked, duplicated or inactive purchase actions).
2. **Cross-channel report**
   Pull Meta Ads and Google Ads data and normalize it into one view: spend, purchases, CPA, ROAS, frequency.
3. **Ad account diagnostic rules**
   Flag budget-limited campaigns, creative fatigue and low-performing ads, with recommended next actions.
4. **Korean & English documentation**
   So other small sellers and marketers can use and extend it.

## Roadmap

- [ ] Define a common data schema for Meta / Google ad reports
- [ ] CSV-based importer (no API keys required to start)
- [ ] Conversion tracking checklist for Cafe24 + Naver Pay
- [ ] Diagnostic rules v1 (CPA / ROAS / frequency / budget limits)
- [ ] API connectors for Meta Marketing API and Google Ads API

## Contributing

Issues and pull requests are welcome, especially from marketers and sellers who have run into tracking or attribution problems.

---

## 한국어

**소규모 쇼핑몰 운영자를 위한 광고 효율 점검 오픈소스 도구**입니다. 카페24 + 네이버페이 환경부터 시작합니다.

### 왜 만드나요
대행사는 광고 추적이 제대로 되는지, 어디서 광고비가 새는지 확인하는 내부 도구가 있지만 작은 쇼핑몰은 그런 도구가 없습니다.
실제 사례로, Google Ads가 **네이버페이 구매만 집계**하고 일반 카드 결제는 전혀 잡지 못해서 같은 주에 Meta는 구매 60건, Google은 1건으로 나온 경우가 있었습니다.

### 계획 중인 기능
1. **구매 추적 점검** — 카페24 + Google Ads / Meta 픽셀 설정 오류 찾기
2. **채널 통합 리포트** — Meta와 Google 광고 성과(광고비, 구매, CPA, ROAS, 빈도)를 한 화면에
3. **광고 계정 진단 규칙** — 예산 제약, 소재 피로도, 성과 낮은 광고 표시 및 다음 액션 제안
4. **한/영 문서**

이슈와 PR 모두 환영합니다.
