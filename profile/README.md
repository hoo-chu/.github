<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/skip-logo-dark.svg" />
    <img src="./assets/skip-logo-light.svg" width="200" alt="SK!P" />
  </picture>
</p>

<div align="center">
  <h3>제안서에 담은 약속, 발표에서도 전달됐을까?</h3>
  <p>SK!P은 제안요청서와 실제 발언을 대조하고, 말과 움직임을 함께 분석하는 AI 발표 리허설 플랫폼이다.</p>
  <sub>SKALA Final Project</sub>
</div>

<br />

<video src="https://github.com/user-attachments/assets/ecaaa507-48f8-46d0-9f3b-6822ae12f814" controls muted width="100%"></video>

<h2>제안 발표를 연습하는 이유</h2>

<p>PM이 제안서에서 확인한 내용도 발표자가 시간에 쫓기면 빠뜨릴 수 있다. 한 회차를 돌아볼 때 팀에는 세 가지 질문이 남는다.</p>
<ul>
  <li>고객이 요청한 상담 대기 시간 단축 방안을 실제로 어디까지 설명했나?</li>
  <li>핵심 문장을 말할 때 청중을 보고 있었나?</li>
  <li>지난 회차에서 받은 피드백이 이번 발표에 반영됐나?</li>
</ul>
<p>PM은 요구사항에 연결된 자료와 발언을 대조하고, 발표자는 같은 회차의 음성·동작 피드백을 보고 다음 연습에서 바꿀 구간을 고른다.</p>

<h2>SK!P의 여섯 가지 기능</h2>

<table>
  <tr>
    <td width="50%" valign="top"><strong>RFP 요구사항 검증</strong><br />RFP 항목별로 제안 자료와 전사본을 펼쳐 보고, 설명한 내용과 보강할 근거를 찾는다.</td>
    <td width="50%" valign="top"><strong>실시간 코칭</strong><br />발표 중 시선과 자세에 대한 코칭을 받는다. 외부 화상회의에서는 작은 코칭 창을 띄운다.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>발표 스타일 분석</strong><br />말의 속도와 쉼, 억양과 강약을 살펴보고 반복되는 발화 습관을 확인한다.</td>
    <td width="50%" valign="top"><strong>회차별 리포트</strong><br />음성과 동작 피드백을 시간대별로 살펴보고, 발표 내용에 맞는 예상 질문을 확인한다.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><strong>전문가 검토</strong><br />원하는 회차에 검토를 요청하고, 전문가가 남긴 전달력·요구사항 평가를 다음 연습에 반영한다.</td>
    <td width="50%" valign="top"><strong>리허설 비교</strong><br />이전 회차와 이번 회차의 항목별 변화를 나란히 보며, 고치려던 습관이 달라졌는지 확인한다.</td>
  </tr>
</table>

<h2>한눈에 보는 리허설 흐름</h2>

```mermaid
flowchart LR
    prep["자료 등록"] --> live["실시간 리허설"]
    prep --> upload["영상 업로드"]
    live --> report["회차별 리포트"]
    upload --> report
    report --> retry["재연습 · 회차 비교"]
    report -.-> expert["전문가 검토"]
```

<p>같은 발표에 새 회차를 추가하면 수정 전후의 결과를 비교할 수 있다. 전문가 검토는 의견을 받고 싶은 회차에서 요청한다.</p>

<h2>무엇을 분석하나</h2>

<ul>
  <li><strong>내용</strong> · RFP 요구사항, 제안 자료 속 근거, 발표에서 언급한 내용</li>
  <li><strong>음성</strong> · 말하기 속도, 쉼, 억양과 강약, 간투사</li>
  <li><strong>비언어 표현</strong> · 시선 분포, 표정, 자세와 손동작</li>
</ul>
<blockquote><p><strong>결과 해석</strong><br />요구사항의 ‘언급’은 전사본에 관련 발언이 있다는 뜻이다. 답변의 충분성은 해당 발언과 제안 자료를 함께 보고 판단한다.</p></blockquote>

<h2>첫 리허설 시작하기</h2>

<table>
  <tr>
    <td width="50%" valign="top"><strong>지금 발표를 연습한다면</strong><br />RFP와 발표 자료를 등록하고 카메라·마이크를 점검한다. 녹화를 시작하면 발표하면서 코칭을 확인할 수 있다.</td>
    <td width="50%" valign="top"><strong>이미 연습한 영상이 있다면</strong><br />해당 발표에 영상을 새 회차로 업로드한다. 분석이 끝나면 리포트에서 요구사항별 언급 근거와 전달 방식 피드백을 확인한다.</td>
  </tr>
</table>

<h2>서비스 구조와 저장소</h2>

```mermaid
flowchart LR
    web["브라우저"] --> vision["MediaPipe"]
    web <-->|WebSocket| api["Spring API"]
    api <--> live["ai-live"]
    queue["DB 작업 큐"] --> worker["분석 워커"]
    s3["S3 영상"] --> worker
    worker --> ai["리포트 분석"]
    ai <--> gpu["GPU 전사"]
    ai <--> llm["OpenAI API"]
```
<h2>SKIP을 만든사람들</h2>
<table align="center">
  <tr>
    <td colspan="2" width="33%" align="center" valign="top">
      <a href="https://github.com/stellacustodis"><img src="https://github.com/stellacustodis.png?size=160" width="72" height="72" alt="이지석 GitHub 프로필 사진" /></a><br />
      <strong>이지석</strong><br /><sub>AI</sub><br /><br />
      <a href="https://github.com/stellacustodis"><sub>@stellacustodis</sub></a>
    </td>
    <td colspan="2" width="33%" align="center" valign="top">
      <a href="https://github.com/gncnWkd"><img src="https://github.com/gncnWkd.png?size=160" width="72" height="72" alt="전현찬 GitHub 프로필 사진" /></a><br />
      <strong>전현찬</strong><br /><sub>BE</sub><br /><br />
      <a href="https://github.com/gncnWkd"><sub>@gncnWkd</sub></a>
    </td>
    <td colspan="2" width="33%" align="center" valign="top">
      <a href="https://github.com/Seonjeongg"><img src="https://github.com/Seonjeongg.png?size=160" width="72" height="72" alt="김선정 GitHub 프로필 사진" /></a><br />
      <strong>김선정</strong><br /><sub>INFRA</sub><br /><br />
      <a href="https://github.com/Seonjeongg"><sub>@Seonjeongg</sub></a>
    </td>
  </tr>
  <tr>
    <td colspan="3" width="50%" align="center" valign="top">
      <a href="https://github.com/GwangWon91"><img src="https://github.com/GwangWon91.png?size=160" width="72" height="72" alt="최광원 GitHub 프로필 사진" /></a><br />
      <strong>최광원</strong><br /><sub>PM</sub><br /><br />
      <a href="https://github.com/GwangWon91"><sub>@GwangWon91</sub></a>
    </td>
    <td colspan="3" width="50%" align="center" valign="top">
      <a href="https://github.com/Baek-sohyeon"><img src="https://github.com/Baek-sohyeon.png?size=160" width="72" height="72" alt="백소현 GitHub 프로필 사진" /></a><br />
      <strong>백소현</strong><br /><sub>프로덕트</sub><br /><br />
      <a href="https://github.com/Baek-sohyeon"><sub>@Baek-sohyeon</sub></a>
    </td>
  </tr>
</table>

<hr />

<div align="center"><sub>SK!P · AI 제안 발표 리허설 플랫폼<br />SKALA Final Project · 2026</sub></div>
