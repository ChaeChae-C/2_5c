# 인공지능 업스킬링 5주차 실습 가이드
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>교육 자료 · 5회차</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Nanum+Gothic:wght@400;700;800&family=Nanum+Gothic+Coding:wght@400;700&display=swap">
<style>
:root{
  --ground:#ffffff;
  --surface:#f6f8fb;
  --surface-2:#eceff4;
  --line:#dde1e8;
  --ink:#141c28;
  --ink-soft:#5c6675;
  --accent:#1b3252;
  --accent-deep:#0e1f38;
  --accent-soft:#e5eaf2;
  --mark-ink:#8a5206;
  --mark-bg:#fdf1dd;
  --mark-line:#e8c691;
  --ok:#1a6b48;
  --radius:14px;
  --step:1;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --ground:#12161d;--surface:#1a2029;--surface-2:#222a35;--line:#333d4b;
    --ink:#e8ecf2;--ink-soft:#a3aec0;--accent:#3d6aa3;--accent-deep:#5c8bc4;
    --accent-soft:#232f42;--mark-ink:#f2c684;--mark-bg:#3a2c14;--mark-line:#6b5124;--ok:#5cbd91;
  }
}
*{box-sizing:border-box}
body{
  margin:0;background:var(--ground);color:var(--ink);
  font-family:"Pretendard Variable","Pretendard","Nanum Gothic","Apple SD Gothic Neo","Malgun Gothic",sans-serif;
  font-size:calc(17px * var(--step));line-height:1.75;-webkit-text-size-adjust:100%;
}
.wrap{max-width:840px;margin:0 auto;padding:0 20px 80px}
.masthead{padding:44px 0 26px;border-bottom:2px solid var(--line)}
.eyebrow{font-size:.82em;font-weight:700;letter-spacing:.14em;color:var(--accent);margin:0 0 10px}
h1{font-size:2.1em;font-weight:800;line-height:1.25;margin:0 0 12px;letter-spacing:-.01em}
.lede{margin:0;color:var(--ink-soft);font-size:1.02em}
.lede strong{color:var(--ink)}
.toolbar{position:sticky;top:0;z-index:20;background:var(--ground);border-bottom:1px solid var(--line);padding:10px 0;margin-bottom:8px}
.toolbar-inner{max-width:840px;margin:0 auto;padding:0 20px;display:flex;flex-wrap:nowrap;gap:10px;align-items:center}
.jump{display:flex;gap:6px;flex-wrap:nowrap;flex:1 1 0;min-width:0;overflow-x:auto;scrollbar-width:none}
.jump::-webkit-scrollbar{display:none}
.jump a{flex:0 0 auto;padding:7px 13px;border-radius:999px;background:var(--surface);color:var(--ink-soft);text-decoration:none;font-size:.86em;font-weight:700;border:1px solid transparent;white-space:nowrap}
.jump a:hover,.jump a:focus-visible{background:var(--accent-soft);color:var(--accent-deep);border-color:var(--accent)}
.sizer{display:flex;align-items:center;gap:7px;flex:0 0 auto}
.sizer span{font-size:.82em;color:var(--ink-soft);font-weight:700}
.sizer button{width:38px;height:38px;border-radius:9px;border:1px solid var(--line);background:var(--surface);color:var(--ink);font-family:inherit;font-weight:800;cursor:pointer;font-size:1em;line-height:1}
section{margin-top:52px;scroll-margin-top:76px}
.sec-head{display:flex;align-items:baseline;gap:12px;margin-bottom:6px}
.sec-num{font-family:"Nanum Gothic Coding",monospace;font-size:1.5em;font-weight:700;color:var(--accent)}
h2{font-size:1.5em;font-weight:800;margin:0;letter-spacing:-.01em}
.sec-note{margin:0 0 22px;color:var(--ink-soft)}
.sub{font-size:1.18em;font-weight:800;margin:34px 0 12px;color:var(--accent-deep)}
.card{background:var(--surface);border:1px solid var(--line);border-radius:var(--radius);padding:22px 22px 20px;margin-bottom:18px}
.card h3{font-size:1.14em;font-weight:800;margin:0 0 8px}
.card p{margin:0 0 14px;color:var(--ink-soft)}
.card strong{color:var(--ink)}
pre{
  margin:0 0 14px;background:#1a2029 !important;color:#e8ecf2 !important;
  border:1px solid #333d4b;border-radius:10px;padding:18px;
  font-family:"Nanum Gothic Coding","D2Coding",monospace;font-size:.98em;line-height:1.85;
  white-space:pre-wrap;word-break:break-word;overflow-x:auto;
}
pre.long{max-height:22em;overflow-y:auto}
.ph{color:var(--mark-ink);font-weight:700;background:var(--mark-bg);box-shadow:inset 0 0 0 1px var(--mark-line);border-radius:4px;padding:1px 4px}
pre .ph{color:#f2c684;background:#3a2c14;box-shadow:inset 0 0 0 1px #6b5124}
button.copy{display:flex;align-items:center;justify-content:center;gap:9px;width:100%;min-height:58px;border:none;border-radius:10px;background:var(--accent);color:#fff;font-family:inherit;font-size:1.05em;font-weight:800;cursor:pointer}
button.copy:hover{background:var(--accent-deep)}
button.copy.done{background:var(--ok)}
button.copy .ico{font-family:"Nanum Gothic Coding",monospace;font-weight:700}
.chips{display:grid;gap:10px}
@media(min-width:620px){.chips{grid-template-columns:1fr 1fr}}
.chips.one{grid-template-columns:1fr}
button.chip{display:flex;align-items:center;justify-content:space-between;gap:10px;min-height:56px;padding:12px 16px;border:1px solid var(--line);border-radius:10px;background:var(--ground);color:var(--ink);font-family:"Nanum Gothic Coding",monospace;font-size:.96em;font-weight:700;text-align:left;cursor:pointer}
button.chip:hover{border-color:var(--accent);background:var(--accent-soft)}
button.chip.done{background:var(--ok);color:#fff;border-color:var(--ok)}
button.chip .tag{font-family:inherit;font-size:.82em;font-weight:700;opacity:.65;flex:0 0 auto}
.note{display:flex;gap:11px;background:var(--surface-2);border-radius:10px;padding:13px 15px;font-size:.94em;color:var(--ink-soft);margin-top:14px}
.note b{flex:0 0 auto;font-weight:800;color:var(--accent-deep)}
.note p{margin:0;color:inherit}
ol.steps{margin:0;padding:0;list-style:none;counter-reset:s}
ol.steps li{counter-increment:s;display:flex;gap:14px;align-items:flex-start;padding:11px 0;border-bottom:1px solid var(--line)}
ol.steps li:last-child{border-bottom:none}
ol.steps li::before{content:counter(s);flex:0 0 auto;width:30px;height:30px;border-radius:50%;background:var(--accent);color:#fff;font-family:"Nanum Gothic Coding",monospace;font-weight:700;display:flex;align-items:center;justify-content:center;font-size:.9em;margin-top:2px}
ol.steps b{font-weight:800}
.mlabel{display:block;font-weight:800;font-size:.9em;color:var(--accent-deep);margin:0 0 6px}
details.more{margin-top:16px;background:var(--ground);border:1px solid var(--line);border-radius:10px;overflow:hidden}
details.more summary{padding:15px 18px;font-weight:800;cursor:pointer;list-style:none;display:flex;justify-content:space-between;align-items:center}
details.more summary::-webkit-details-marker{display:none}
details.more summary::after{content:'＋';font-weight:800;color:var(--accent)}
details.more[open] summary{border-bottom:1px solid var(--line)}
details.more[open] summary::after{content:'－'}
.more-body{padding:16px 18px 18px}
.banner{display:flex;flex-wrap:wrap;gap:8px 16px;align-items:center;background:var(--surface-2);border-radius:var(--radius);padding:16px 20px;margin-top:24px}
.banner .label{font-weight:800;font-size:.9em;color:var(--accent-deep)}
.banner .addr{font-family:"Nanum Gothic Coding",monospace;font-weight:700;font-size:1.08em}
.tbl{width:100%;border-collapse:collapse;font-size:.95em;background:var(--ground);border-radius:10px;overflow:hidden}
.tbl th,.tbl td{border-bottom:1px solid var(--line);padding:10px 12px;text-align:left;vertical-align:top}
.tbl th{background:var(--accent-soft);color:var(--accent-deep);font-weight:800}
.tbl tr:last-child td{border-bottom:none}
.tbl td:first-child{font-weight:800;white-space:nowrap}
.tbl-wrap{overflow-x:auto;border:1px solid var(--line);border-radius:10px}
.qr-row{display:flex;flex-wrap:wrap;gap:10px}
.qr-row input{flex:1 1 240px;min-height:52px;padding:12px;border:1px solid var(--line);border-radius:10px;background:var(--ground);color:var(--ink);font-family:inherit;font-size:1em}
.qr-row button{min-height:52px;padding:0 20px;border:none;border-radius:10px;background:var(--accent);color:#fff;font-family:inherit;font-weight:800;font-size:1em;cursor:pointer}
#qrcode{margin-top:18px}
#qrcode img,#qrcode canvas{background:#fff;padding:10px;border-radius:8px}
footer{margin-top:60px;padding-top:22px;border-top:1px solid var(--line);color:var(--ink-soft);font-size:.9em}
@media (prefers-reduced-motion: no-preference){
  button.copy,button.chip{transition:background .15s ease,border-color .15s ease}
}
.answer{display:flex;gap:11px;background:var(--mark-bg);border:1px solid var(--mark-line);border-radius:10px;padding:13px 15px;font-size:.94em;margin-top:14px}
.answer b{flex:0 0 auto;font-weight:800;color:var(--mark-ink)}
.answer p{margin:0;color:var(--ink)}
.answer strong{color:var(--mark-ink)}
.linkbtn{display:flex;align-items:center;justify-content:center;min-height:58px;border-radius:10px;margin:0 0 18px;background:var(--accent);color:#fff;font-weight:800;font-size:1.05em;text-decoration:none;text-align:center;padding:8px 14px}
.linkbtn:hover{background:var(--accent-deep)}
</style>
</head>
<body>
<div class="toolbar">
  <div class="toolbar-inner">
    <nav class="jump" aria-label="바로가기">
      <a href="#s0">0 시작하기</a>
      <a href="#s1">1 AI 교육</a>
      <a href="#s2">2 Claude 준비</a>
      <a href="#p1">실습 1 새로 쓰기</a>
      <a href="#p2">실습 2 고쳐 쓰기</a>
      <a href="#s3">3 Gemini Notebook</a>
    </nav>
    <div class="sizer">
      <span>글자</span>
      <button type="button" id="smaller" aria-label="글자 작게">－</button>
      <button type="button" id="bigger" aria-label="글자 크게">＋</button>
    </div>
  </div>
</div>
<div class="wrap">
<header class="masthead">
  <p class="eyebrow">교육 프로그램 · 5회차</p>
  <h1>AI와 일상, AI와 업무</h1>
  <p class="lede">오늘 쓸 프롬프트가 순서대로 담겨 있습니다. <strong>복사하기 버튼</strong>을 누르면 문장이 복사됩니다. 오늘 실습은 <strong>그대로 붙여 넣으면</strong> 되고, <span class="ph">[노란 칸]</span>은 집에서 해 보는 과제에만 있습니다.</p>
</header>

<!-- ───────────── 0. 시작하기 ───────────── -->
<section id="s0">
  <div class="sec-head"><span class="sec-num">0</span><h2>시작하기</h2></div>
  <p class="sec-note">프롬프트 쓰는 방법과 오늘 수업의 순서입니다.</p>
  <div class="card">
    <h3>프롬프트 쓰는 순서</h3>
    <ol class="steps">
      <li><span><b>복사하기</b> 버튼을 누릅니다.</span></li>
      <li><span>AI 대화창(Claude)을 누르고 <b>Ctrl + V</b>로 붙여넣습니다.</span></li>
      <li><span><b>[노란 칸]</b>이 있으면 안의 글자를 지우고 내 내용을 씁니다. 대괄호 기호도 함께 지웁니다.</span></li>
      <li><span><b>엔터</b>를 누르고 AI의 답을 기다립니다.</span></li>
    </ol>
    <div class="note"><b>TIP</b><p>타자가 힘들 때는 대화창의 마이크 모양 버튼을 눌러 말로 입력해 보세요.</p></div>
  </div>
  <div class="card">
    <h3>오늘의 순서</h3>
    <p>4~6주차는 <strong>내 일에 적용하기</strong>입니다. 자료 정리 · 문서 작성 · 데이터 분석 · 마무리 프로젝트. 오늘은 다섯 번째 시간입니다.</p>
    <ol class="steps">
      <li><span><b>모두를 위한 AI 교육</b> — AI 교육과 AI 역량</span></li>
      <li><span><b>AI로 긴 글쓰기</b> — Claude로 새로 쓰고, 고쳐 쓰기</span></li>
      <li><span><b>나만의 맞춤 AI 만들기</b> — 내 자료와 대화하는 Gemini Notebook</span></li>
    </ol>
    <details class="more">
      <summary>지난 4주, 이것을 배웠습니다</summary>
      <div class="more-body">
        <div class="tbl-wrap">
          <table class="tbl">
            <tr><th>주차</th><th>핵심</th><th>해 본 것</th></tr>
            <tr><td>1주 · 글과 그림</td><td>조건을 적으면 결과가 달라집니다</td><td>역할·맥락·형식·예시 · 나만의 캐릭터 · 소개 영상(Vrew)</td></tr>
            <tr><td>2주 · AI 비서</td><td>한 번 알려 주면 기억합니다</td><td>사진 보여 주고 묻기 · 요리 비서(스킬) · AI 에이전트</td></tr>
            <tr><td>3주 · 노래와 앱</td><td>말로 주고받으며 고쳐 갑니다</td><td>응원가(수노) · 디지털 명함 · 말로 만든 앱(Canvas)</td></tr>
            <tr><td>4주 · 요약과 짧은 글</td><td>내 방식대로 답하게 만듭니다</td><td>AI 환경 세팅 · 요약·번역 · 논문 읽기 · 모임 안내 · 연말 카드</td></tr>
          </table>
        </div>
      </div>
    </details>
  </div>
</section>

<!-- ───────────── 1. AI 교육 ───────────── -->
<section id="s1">
  <div class="sec-head"><span class="sec-num">1</span><h2>모두를 위한 AI 교육</h2></div>
  <p class="sec-note">오늘 배운 용어와, 세계가 말하는 AI 역량을 한눈에 정리했습니다.</p>
  <div class="card">
    <h3>꼭 알아 둘 용어</h3>
    <div class="tbl-wrap">
      <table class="tbl">
        <tr><th>용어</th><th>뜻</th></tr>
        <tr><td>인공지능 (AI)</td><td>사람처럼 생각하고 판단하고 문제를 해결하도록 만든 컴퓨터 기술 전체. 예) 내비게이션 최단 경로 안내</td></tr>
        <tr><td>머신러닝</td><td>사람이 규칙을 일일이 알려 주지 않아도, 데이터를 보고 스스로 규칙을 찾아내는 AI. 예) 스팸 메일 걸러내기</td></tr>
        <tr><td>딥러닝</td><td>뇌 신경망을 본뜬 여러 층의 구조로 더 복잡한 것까지 배우는 머신러닝. 예) 얼굴 인식, 번역기, ChatGPT</td></tr>
        <tr><td>피지컬 AI</td><td>현실을 보고 판단해서 직접 움직이는 AI. 예) 로봇청소기, 자율주행차, 서빙 로봇</td></tr>
        <tr><td>멀티모달</td><td>글, 사진, 목소리, 영상을 한꺼번에 알아듣는 AI. 예) 꽃 사진을 찍고 말로 "이게 무슨 꽃이에요?"</td></tr>
      </table>
    </div>
  </div>
  <div class="card">
    <h3>세계가 말하는 AI 역량</h3>
    <div class="tbl-wrap">
      <table class="tbl">
        <tr><th>이름</th><th>만든 곳 · 대상</th></tr>
        <tr><td>학생을 위한 AI 역량 프레임워크 (2024)</td><td>유네스코 · 학생</td></tr>
        <tr><td>DigComp 3.0</td><td>유럽연합 · 아이부터 어른까지 모든 시민</td></tr>
        <tr><td>AI 리터러시 프레임워크 (2026)</td><td>OECD·EU 집행위원회 · 2029년 PISA 'AI 리터러시' 평가의 바탕</td></tr>
      </table>
    </div>
    <div class="note"><b>기억하기</b><p>AI를 쓰는 사람을 넘어, AI를 이해하고 따져 보는 책임 있는 시민이 되는 것이 목표입니다.</p></div>
  </div>
</section>

<!-- ───────────── 2. Claude 준비 ───────────── -->
<section id="s2">
  <div class="sec-head"><span class="sec-num">2</span><h2>AI로 긴 글쓰기 · Claude 준비</h2></div>
  <p class="sec-note">내 이야기를 재료로, AI와 주고받으며 한 편의 글을 완성합니다. 먼저 Claude와 글쓰기 작업실을 준비합니다.</p>

  <div class="card">
    <h3>AI로 글을 쓸 때 기억할 네 가지</h3>
    <ol class="steps">
      <li><span><b>재료는 내가 준다</b> — 사실, 기억, 감정은 AI가 모릅니다.</span></li>
      <li><span><b>단계별로 쓴다</b> — 글감 → 초안 → 퇴고 → 완성</span></li>
      <li><span><b>고칠 곳을 짚어 말한다</b> — '좋게 해줘' 대신 '두 번째 문단만 더 짧게'</span></li>
      <li><span><b>확인은 내가 한다</b> — 장소, 날짜, 숫자는 마지막에 직접 확인합니다.</span></li>
    </ol>
  </div>

  <h3 class="sub">Claude 시작하기</h3>
  <div class="card">
    <ol class="steps">
      <li><span>인터넷 주소창에 <b>claude.ai</b>를 입력합니다.</span></li>
      <li><span><b>Google로 계속하기</b>를 누르고, 수업 준비 때 로그인한 구글 계정을 고릅니다.</span></li>
      <li><span><b>이름을 입력</b>하고 약관에 동의하면 무료로 시작합니다.</span></li>
    </ol>
    <div class="note"><b>TIP</b><p>휴대전화 인증 화면이 나오면 문자로 받은 번호를 입력합니다.</p></div>
  </div>

  <h3 class="sub">사용량 아끼는 네 가지 습관</h3>
  <div class="card">
    <p>무료 계정은 <strong>5시간마다 쓸 수 있는 양</strong>이 정해져 있고, 시간이 지나면 다시 채워집니다. 질문할 때마다 앞의 대화를 처음부터 다시 읽기 때문에, 대화가 길수록 사용량이 빨리 줄어듭니다.</p>
    <div class="tbl-wrap">
      <table class="tbl">
        <tr><th>이렇게 하면</th><th>이렇게 바꾸면</th></tr>
        <tr><td>질문을 하나씩 주고받기</td><td>질문 3개를 한 번에 받고, 번호대로 한꺼번에 답하기</td></tr>
        <tr><td>"전체를 다시 써줘"</td><td>"두 번째 문단만 고쳐줘. 나머지는 그대로 둬."</td></tr>
        <tr><td>한 대화에서 글 여러 편 쓰기</td><td>글 한 편이 끝나면 새 대화 시작하기</td></tr>
        <tr><td>매번 내 소개와 말투 설명하기</td><td>프로젝트 지침에 한 번만 적어 두기</td></tr>
      </table>
    </div>
  </div>

  <h3 class="sub">프로젝트로 글쓰기 작업실 만들기</h3>
  <div class="card">
    <ol class="steps">
      <li><span>왼쪽 메뉴에서 <b>프로젝트</b>를 누릅니다.</span></li>
      <li><span><b>새 프로젝트</b>를 만들고 이름을 <b>나의 글쓰기 작업실</b>로 적습니다.</span></li>
      <li><span><b>지침</b> 칸에 아래 내용을 붙여넣고 저장합니다.</span></li>
      <li><span>프로젝트 안에서 <b>새 대화</b>를 엽니다.</span></li>
    </ol>
    <div class="note"><b>TIP</b><p>무료 계정은 프로젝트를 5개까지 만들 수 있습니다. 이 프로젝트에서 연 대화는 모두 같은 지침을 따릅니다.</p></div>
  </div>
  <div class="card">
    <h3>프로젝트 지침</h3>
    <pre data-copy>나는 50대고, 가족 단톡방이랑 동호회 카페에 글을 올려.
말투는 편안한 존댓말로, 어려운 말은 쉽게 바꿔줘.
내가 말하지 않은 사실은 지어내지 마.
고칠 때는 아티팩트 글을 고치고, 바뀐 곳을 짧게 알려줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="note"><b>기억하기</b><p>지침과 자료는 대화할 때마다 함께 읽히므로 짧을수록 좋습니다. 자료는 실습 2에서 올립니다.</p></div>
  </div>
</section>

<!-- ───────────── 실습 1. 새로 쓰기 ───────────── -->
<section id="p1">
  <div class="sec-head"><span class="sec-num">실습 1</span><h2>새로 쓰기 · 여행 이야기</h2></div>
  <p class="sec-note">메모 → 초안 → 퇴고 → 완성, 네 단계로 동호회 카페에 올릴 여행 글을 씁니다. 각 단계에서 글쓰기 원칙을 하나씩 씁니다.</p>

  <h3 class="sub">① 글감 모으기 · 메모를 먼저 주기</h3>
  <div class="card">
    <pre data-copy>대전 1박 2일 여행 이야기를 동호회 카페에 올리려고 해.
아래는 내 메모야.
- 남편이랑 둘이 KTX 타고 감
- 성심당 튀김소보로 사느라 30분 줄 섬. 그래도 맛있었음
- 한밭수목원을 천천히 걸음. 단풍이 한창
- 칼국수가 제일 기억남. 국물이 진하고 김치가 맛있음
- 다음엔 친구들이랑 빵지순례 코스로 다시 오고 싶음
글에 더 필요한 내용이 있으면 질문 3개만 한 번에 해줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="note"><b>TIP</b><p>Claude가 질문 3개를 하면 짧게 답합니다. 번호를 붙여 한꺼번에 답하면 됩니다.</p></div>
    <span class="mlabel" style="margin-top:16px">답하기 어려우면</span>
    <div class="chips one">
      <button class="chip" type="button" data-copy="질문은 넘어가고 메모만으로 써줘.">질문은 넘어가고 메모만으로 써줘.<span class="tag">복사</span></button>
    </div>
  </div>

  <h3 class="sub">② 초안 · 아티팩트로 받기</h3>
  <div class="card">
    <h3>개요 먼저</h3>
    <pre data-copy>메모와 답으로 글의 개요를 소제목 3개로 먼저 보여줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
  </div>
  <div class="card">
    <h3>초안 요청</h3>
    <pre data-copy>좋아, 이 개요대로 카페에 올릴 글을 써줘.
분량은 500자 이내, 내가 말한 내용만 써줘. 글은 아티팩트로 보여줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="note"><b>TIP</b><p>초안이 채팅 오른쪽 창(아티팩트)에 따로 열립니다. 말투는 지침에 이미 있어서 따로 적지 않아도 됩니다.</p></div>
    <span class="mlabel" style="margin-top:16px">오른쪽 창이 열리지 않으면</span>
    <div class="chips one">
      <button class="chip" type="button" data-copy="아티팩트로 보여줘.">아티팩트로 보여줘.<span class="tag">복사</span></button>
    </div>
  </div>

  <h3 class="sub">③ 퇴고 · 고칠 곳만 짚어서 말하기</h3>
  <div class="card">
    <h3>부분 고치기</h3>
    <pre data-copy>두 번째 소제목 부분만 세 문장으로 짧게, 그때 기분이 드러나게 다시 써줘. 나머지는 그대로 둬.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
  </div>
  <div class="card">
    <h3>말투 고치기</h3>
    <pre data-copy>'~했습니다'가 반복되는 문장만 자연스럽게 바꿔줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="note"><b>되돌리기</b><p>고친 글이 마음에 들지 않으면, 아티팩트 창 위쪽의 버전 선택에서 고치기 전 글을 다시 볼 수 있습니다.</p></div>
  </div>

  <h3 class="sub">④ 완성 · 확인하고, 복사하고, 나누기</h3>
  <div class="card">
    <h3>사실 확인</h3>
    <pre data-copy>글에 나온 장소 이름, 날짜, 숫자 중 내가 직접 확인할 것을 뽑아줘.
그리고 내가 말하지 않았는데 들어간 내용이 있으면 알려줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="answer"><b>확인 포인트</b><p>메모에 없던 내용이 글에 들어갔다면 AI가 <strong>지어낸 것</strong>입니다. 빼 달라고 하거나 직접 지웁니다.</p></div>
  </div>
  <div class="card">
    <h3>복사하고 나누기</h3>
    <ol class="steps">
      <li><span>아티팩트 창의 <b>복사</b> 버튼을 누르고, 단톡방이나 카페에 붙여 넣습니다.</span></li>
      <li><span><b>공유(게시)</b>로 링크를 만들면, Claude 계정이 없는 사람도 링크만으로 글을 볼 수 있습니다.</span></li>
    </ol>
    <div class="note"><b>기억하기</b><p>링크는 받은 사람 누구나 볼 수 있습니다. 가족 이야기나 사는 곳이 들어 있는지 확인하고 나누세요.</p></div>
  </div>

  <h3 class="sub">긴 대화는 요약해서 새 대화로</h3>
  <div class="card">
    <p>답이 느려질 때, 정한 내용을 잊을 때, 사용량 안내가 뜰 때 씁니다.</p>
    <pre data-copy>새 대화에서 이어 쓰려고 해. 지금까지 정한 주제, 개요, 말투, 고친 점을 10줄로 정리해줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="note"><b>TIP</b><p>같은 프로젝트에서 새 대화를 열고 요약을 붙여 넣은 뒤 이어서 작업합니다. 지침은 그대로 따라옵니다.</p></div>
  </div>
</section>

<!-- ───────────── 실습 2. 고쳐 쓰기 ───────────── -->
<section id="p2">
  <div class="sec-head"><span class="sec-num">실습 2</span><h2>고쳐 쓰기 · 숨은 실수 찾기</h2></div>
  <p class="sec-note">이미 쓴 글을 규칙에 맞게 고칩니다. 사실은 내가 정하고, 문장은 AI가 다듬습니다.</p>

  <h3 class="sub">준비 · 카페 글쓰기 규칙 올리기</h3>
  <div class="card">
    <ol class="steps">
      <li><span><b>나의 글쓰기 작업실</b> 프로젝트 화면으로 갑니다.</span></li>
      <li><span>프로젝트 자료의 <b>＋</b> 버튼에서 <b>텍스트 붙여 넣기</b>를 고릅니다.</span></li>
      <li><span>아래 규칙을 복사해 붙여 넣고 <b>저장</b>합니다.</span></li>
    </ol>
  </div>
  <div class="card">
    <h3>카페 글쓰기 규칙</h3>
    <pre data-copy>[우리 동호회 카페 글쓰기 규칙]
- 존댓말로 쓰고, 한 문장은 짧게 씁니다.
- 제목에 날짜와 행사 이름을 넣습니다. (예: [12/6] 우쿨렐레 발표회 후기)
- 본문은 500자 이내로 씁니다.
- 마지막 줄에 다음 모임 안내를 한 줄 넣습니다.
- 다른 회원의 실명은 쓰지 않습니다.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
  </div>

  <h3 class="sub">고칠 초고</h3>
  <div class="card">
    <p><strong>프로젝트 안에서 새 대화</strong>를 열고, 아래 내용을 붙여 넣어 보냅니다. 맨 윗줄에 <strong>1단계 진단</strong> 요청이 함께 들어 있습니다. 글에는 실수가 여러 개 숨어 있습니다.</p>
    <pre data-copy class="long">아래 글에서 고칠 점을 3가지만 짚어줘. 아직 고치지는 마.

우쿨렐레 발표회 후기

지난 토요일 문화센터에서 우쿨렐레 반 발표회가 있었습니다. 석 달 동안 연습한 곡을 처음으로 사람들 앞에서 연주했습니다. 무대에 올라가니까 너무 떨렸고 손이 떨려서 첫 소절을 틀렸는데 선생님이 웃으면서 고개를 끄덕여 주셔서 다시 마음을 잡고 끝까지 연주할 수 있었고 끝나고 나니 박수가 나와서 기분이 좋았습니다. 연습은 매주 화요일에 했습니다. 처음에는 코드 잡는 것도 어려웠습니다. 몇일 동안 손가락이 아팠습니다.
발표회는 일요일 오후 2시에 시작했는데 우리 반은 세 번째 순서였습니다. 다른 반 기타 연주도 멋있었습니다. 끝나고 다같이 근처 카페에서 케이크를 먹었습니다.
다음 학기에는 노래도 같이 해볼 생각입니다. 그럼 이만 줄이겠습니다.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
  </div>

  <h3 class="sub">고쳐 쓰기 4단계</h3>
  <div class="card">
    <h3>1단계 진단 · 먼저 무엇이 문제인지 듣기</h3>
    <p>초고와 함께 이미 보냈습니다. Claude가 짚어 준 3가지를 읽어 봅니다.</p>
    <div class="note"><b>왜 함께 보내나요?</b><p>글만 먼저 보내면 Claude가 바로 고쳐 버릴 수 있습니다. "아직 고치지는 마"를 함께 보내야 문제부터 듣게 됩니다.</p></div>
  </div>
  <div class="card">
    <h3>2단계 사실 확인 · 맞는 사실은 내가 정하기</h3>
    <pre data-copy>날짜나 시간이 서로 안 맞는 곳을 알려줘. 고치지는 마.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <span class="mlabel" style="margin-top:16px">Claude가 찾아 주면, 이어서 보내기</span>
    <pre data-copy>발표회는 12월 6일 일요일이었어.
다음 연습은 12월 8일 화요일 오전 10시, 문화센터 3층이야.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="note"><b>기억하기</b><p>토요일인지 일요일인지는 AI가 모릅니다. 내가 정해서 알려 줘야 4단계에서 규칙대로 고칠 수 있습니다.</p></div>
  </div>
  <div class="card">
    <h3>3단계 부분 고치기 · 첫 단어로 짚기</h3>
    <pre data-copy>'무대에 올라가니까'로 시작하는 문장만 짧은 문장 세 개로 나눠줘.
내 말투는 그대로 둬.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
  </div>
  <div class="card">
    <h3>4단계 규칙 맞추기 · 무엇이 왜 바뀌었는지 보기</h3>
    <pre data-copy>카페 글쓰기 규칙에 맞게 고치고, 맞춤법과 글의 순서도 바로잡아줘.
고친 글 전체는 아티팩트로, 고친 곳은 '원래 → 고친 후 → 이유' 표로 보여줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="answer"><b>확인 포인트</b><p>제목에 <strong>[12/6]</strong>이 들어갔는지, 마지막 줄에 <strong>다음 연습 안내</strong>가 있는지, 본문이 500자 이내인지 확인해 보세요.</p></div>
  </div>
  <details class="more">
    <summary>초고에 숨은 실수 7가지 (정답 보기)</summary>
    <div class="more-body">
      <ol class="steps">
        <li><span><b>날짜가 안 맞음</b> — '지난 토요일'과 '일요일 오후 2시'</span></li>
        <li><span><b>맞춤법</b> — '몇일' → '며칠'</span></li>
        <li><span><b>띄어쓰기</b> — '다같이' → '다 같이'</span></li>
        <li><span><b>너무 긴 문장</b> — '무대에 올라가니까'로 시작하는 문장</span></li>
        <li><span><b>같은 끝맺음 반복</b> — '~습니다'로 끝나는 문장이 계속 이어짐</span></li>
        <li><span><b>순서가 뒤섞임</b> — 발표회 이야기 중간에 연습 이야기가 끼어 있음</span></li>
        <li><span><b>어울리지 않는 마무리</b> — 카페 글에 '그럼 이만 줄이겠습니다'</span></li>
      </ol>
    </div>
  </details>

  <h3 class="sub">집에서 · 내 글로 해 보기</h3>
  <div class="card">
    <h3>내 말투 올리기</h3>
    <ol class="steps">
      <li><span>카톡으로 보낸 긴 메시지 2~3개를 복사합니다.</span></li>
      <li><span>프로젝트 자료의 <b>＋</b> 버튼으로 붙여 넣습니다. 그다음부터는 내 말투로 써 줍니다.</span></li>
      <li><span>내가 쓴 글을 붙여 넣고 <b>고쳐 쓰기 4단계</b>(진단 → 사실 확인 → 부분 고치기 → 규칙 맞추기)를 그대로 해 봅니다.</span></li>
    </ol>
    <div class="note"><b>기억하기</b><p>메시지 속 다른 사람 이름, 전화번호, 주소는 지우고 올립니다.</p></div>
  </div>
  <details class="more">
    <summary>같은 방법으로 이런 글도 써 보세요 (선택)</summary>
    <div class="more-body">
      <p style="margin:0 0 14px;color:var(--ink-soft)">오늘 배운 순서 그대로, <strong>주제와 메모만</strong> 바꾸면 됩니다. <span class="ph">[노란 칸]</span>에 내 이야기를 씁니다.</p>
      <div class="card">
        <h3>내 인생 첫 직장 이야기</h3>
        <pre data-copy>내 첫 직장 이야기를 글로 쓰고 싶어. 아래 내 메모를 보고 질문 3개만 한 번에 해줘.
- [처음 출근한 날 기억나는 것]
- [기억에 남는 동료나 일]</pre>
        <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
      </div>
      <div class="card">
        <h3>내가 아끼는 단골집 소개</h3>
        <pre data-copy>[20년 다닌 단골 칼국수집]을 소개하고 싶어. 아래 내 메모를 보고 질문 3개만 한 번에 해줘.
- [언제부터 다녔는지]
- [꼭 먹는 메뉴와 그 맛]</pre>
        <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
      </div>
      <div class="card">
        <h3>올해 배운 취미 도전기</h3>
        <pre data-copy>올해 처음 배운 [우쿨렐레] 이야기를 쓰려고 해. 아래 내 메모를 보고 질문 3개만 한 번에 해줘.
- [처음 시작한 계기]
- [어려웠던 점과 뿌듯했던 순간]</pre>
        <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
      </div>
      <div class="card">
        <h3>동호회 모임 후기</h3>
        <pre data-copy>지난 주말 [등산 모임] 후기를 쓰고 싶어. 아래 내 메모를 보고 질문 3개만 한 번에 해줘.
- [어디에 갔는지]
- [기억에 남는 장면]</pre>
        <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
      </div>
    </div>
  </details>
</section>

<!-- ───────────── 3. Gemini Notebook ───────────── -->
<section id="s3">
  <div class="sec-head"><span class="sec-num">3</span><h2>나만의 맞춤 AI 만들기</h2></div>
  <p class="sec-note">내가 올린 자료를 바탕으로 답하는 Gemini Notebook을 써 봅니다.</p>
  <div class="card">
    <h3>RAG(검색 증강 생성)란?</h3>
    <p>AI가 답하기 전에 <strong>내가 올린 자료에서 먼저 찾아보고</strong>, 그 내용을 바탕으로 답하는 기술입니다. 답의 근거가 된 부분을 함께 확인할 수 있고, 자료에 없는 내용을 지어내는 실수를 줄일 수 있습니다.</p>
  </div>

  <h3 class="sub">실습 노트북 열기</h3>
  <div class="card">
    <ol class="steps">
      <li><span>크롬에서 구글 계정으로 로그인했는지 확인합니다.</span></li>
      <li><span>아래 <b>실습 노트북 열기</b> 버튼을 누릅니다.</span></li>
      <li><span>실습 노트북의 <b>사본</b>을 만들어 내 노트북으로 엽니다.</span></li>
      <li><span>왼쪽 <b>출처</b>에 공인중개사 기출문제와 강의 영상이 들어 있는지 확인합니다.</span></li>
    </ol>
  </div>
  <a class="linkbtn" href="https://notebook.google.com/notebook/55ca40b6-75f4-4516-92ee-d9316f27f600" target="_blank" rel="noopener">실습 노트북 열기 (공인중개사 기출문제 · 강의 영상)</a>

  <h3 class="sub">자료에게 물어보기</h3>
  <div class="card">
    <pre data-copy>부동산학개론의 중요 내용을 요약해줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
    <div class="answer"><b>확인 포인트</b><p>답 옆의 <strong>숫자 표시</strong>를 누르면 근거가 된 자료 부분이 열립니다. 정말 자료에 그렇게 나와 있는지 확인해 보세요.</p></div>
  </div>

  <h3 class="sub">스튜디오 기능 써 보기</h3>
  <div class="card">
    <p>화면 오른쪽 <strong>스튜디오</strong>에서 버튼 하나로, 올린 자료를 오디오 · 퀴즈 · 플래시카드 등으로 바꿔 줍니다. 만들기 전에 <strong>맞춤설정</strong>을 누르면 아래 요청 사항을 적을 수 있습니다.</p>
    <div class="note"><b>TIP</b><p>오디오 개요는 만드는 데 몇 분 걸립니다. 가장 먼저 눌러 두고, 기다리는 동안 퀴즈를 만듭니다.</p></div>
  </div>
  <div class="card">
    <h3>오디오 개요</h3>
    <pre data-copy>수험생이 이해하기 쉽게, 부동산학개론 핵심 개념을 생활 속 예를 들어 설명해줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
  </div>
  <div class="card">
    <h3>퀴즈</h3>
    <pre data-copy>올린 기출문제에서 자주 나온 개념으로 객관식 10문제를 만들어줘.
정답과 근거도 함께 알려줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
  </div>
  <div class="card">
    <h3>플래시카드</h3>
    <pre data-copy>시험 직전에 볼 수 있게, 꼭 외워야 할 용어 20개로 만들어줘.</pre>
    <button class="copy" type="button"><span class="ico">⧉</span>복사하기</button>
  </div>

  <details class="more">
    <summary>이런 노트북을 만들어 보세요 (선택)</summary>
    <div class="more-body">
      <div class="tbl-wrap">
        <table class="tbl">
          <tr><th>노트북</th><th>넣을 자료</th></tr>
          <tr><td>자격증 시험 공부</td><td>기출문제, 교재 요약, 무료 강의 영상</td></tr>
          <tr><td>동네 문화강좌 정리</td><td>구청·도서관·복지관 강좌 안내문</td></tr>
          <tr><td>여행 계획 세우기</td><td>가이드북, 블로그 글, 유튜브 링크</td></tr>
          <tr><td>텃밭 공부</td><td>농업기술센터 교육 자료, 재배 방법 영상</td></tr>
        </table>
      </div>
      <span class="mlabel" style="margin-top:16px">이렇게 물어보기</span>
      <div class="chips">
        <button class="chip" type="button" data-copy="자주 틀리는 개념 5개를 쉬운 예로 설명해줘.">자주 틀리는 개념 5개를 쉬운 예로 설명해줘.<span class="tag">복사</span></button>
        <button class="chip" type="button" data-copy="평일 오전에 들을 수 있는 강좌를 표로 정리해줘.">평일 오전에 들을 수 있는 강좌를 표로 정리해줘.<span class="tag">복사</span></button>
        <button class="chip" type="button" data-copy="친구 셋이랑 갈 2박 3일 맛집 코스 짜줘.">친구 셋이랑 갈 2박 3일 맛집 코스 짜줘.<span class="tag">복사</span></button>
        <button class="chip" type="button" data-copy="5월에 심기 좋은 채소와 키우는 방법을 정리해줘.">5월에 심기 좋은 채소와 키우는 방법을 정리해줘.<span class="tag">복사</span></button>
      </div>
      <div class="note"><b>기억하기</b><p>건강검진 결과, 연금 안내문, 보험 약관처럼 내 신상이 담긴 자료는 올리지 않습니다.</p></div>
    </div>
  </details>
</section>

<div class="banner">
  <span class="label">결과물 올리는 곳</span>
  <span class="addr">bit.ly/업스킬링</span>
</div>
<div class="banner" style="margin-top:12px">
  <span class="label">다음 주에는</span>
  <span>데이터 분석 · AI와 윤리 · 종합 실습</span>
</div>
<div class="card" style="margin-top:24px">
  <h3>QR코드 만들기</h3>
  <p>내 글의 아티팩트 공유 링크나 노트북 주소를 넣으면 QR코드가 만들어집니다.</p>
  <div class="qr-row">
    <input type="text" id="qr-link" placeholder="https://example.com" aria-label="QR코드로 만들 주소">
    <button type="button" id="qr-make">QR코드 만들기</button>
  </div>
  <div id="qrcode"></div>
</div>
<footer>
  <p><b>마치기 전에 꼭</b> — 공용 컴퓨터라 로그아웃을 안 하시면 다음 사람이 내 계정을 볼 수 있습니다. <b>두 곳 모두</b> 로그아웃하세요.<br>① Claude: 왼쪽 아래 내 이름 → '로그아웃' ② 구글: 오른쪽 위 내 사진 → '로그아웃'</p>
  <p>감사합니다. 문의: cwh525@uos.ac.kr</p>
</footer>
</div>
<script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
<script>
(function(){
  /* [대괄호] 부분 노란색 표시 (복사되는 문장은 그대로) */
  var KEEP=['[우리 동호회 카페 글쓰기 규칙]','[12/6]'];
  document.querySelectorAll('pre[data-copy]').forEach(function(pre){
    var raw = pre.textContent;
    pre.setAttribute('data-copy', raw);
    var html = raw
      .replace(/&/g,'&amp;')
      .replace(/</g,'&lt;')
      .replace(/>/g,'&gt;')
      .replace(/\[[^\]\n]*\]/g,function(m){
        if(KEEP.indexOf(m)>-1) return m;
        return '<span class="ph">' + m + '</span>';
      });
    pre.innerHTML = html;
  });
  /* 복사 기능 */
  function legacy(text){
    var ta = document.createElement('textarea');
    ta.value = text;
    ta.setAttribute('readonly','');
    ta.style.position = 'fixed';
    ta.style.top = '0';
    ta.style.opacity = '0';
    document.body.appendChild(ta);
    ta.select();
    var ok = false;
    try{ok=document.execCommand('copy')}catch(e){ok=false}
    document.body.removeChild(ta);
    return ok;
  }
  function copyText(text){
    if(navigator.clipboard && window.isSecureContext){
      return navigator.clipboard.writeText(text).then(
        function(){return true},
        function(){return legacy(text)}
      );
    }
    return Promise.resolve(legacy(text));
  }
  function flash(btn,label){
    var original=btn.dataset.label||btn.innerHTML;
    btn.dataset.label=original;
    btn.classList.add('done');
    btn.innerHTML=label;
    clearTimeout(btn._t);
    btn._t=setTimeout(function(){
      btn.classList.remove('done');
      btn.innerHTML=btn.dataset.label;
    },1800);
  }
  document.querySelectorAll('button.copy').forEach(function(btn){
    btn.addEventListener('click',function(){
      var pre=btn.parentElement.querySelector('pre[data-copy]');
      if(!pre) return;
      copyText(pre.getAttribute('data-copy')).then(function(ok){
        flash(btn,ok?'복사됐습니다':'복사가 안 됩니다');
      });
    });
  });
  document.querySelectorAll('button.chip').forEach(function(btn){
    btn.addEventListener('click',function(){
      copyText(btn.getAttribute('data-copy')).then(function(ok){
        flash(btn,ok?'복사됐습니다':'복사가 안 됩니다');
      });
    });
  });
  /* 글자 크기 */
  var STEPS=[1,1.15,1.32,1.5];
  var idx=0;
  try{
    var saved=localStorage.getItem('uskill-size');
    if(saved!==null) idx=Math.min(STEPS.length-1,Math.max(0,parseInt(saved,10)||0));
  }catch(e){}
  function apply(){
    document.documentElement.style.setProperty('--step',STEPS[idx]);
    try{localStorage.setItem('uskill-size',String(idx))}catch(e){}
  }
  apply();
  document.getElementById('bigger').addEventListener('click',function(){
    if(idx<STEPS.length-1){idx++;apply()}
  });
  document.getElementById('smaller').addEventListener('click',function(){
    if(idx>0){idx--;apply()}
  });
  /* QR코드 */
  document.getElementById('qr-make').addEventListener('click',function(){
    var link=document.getElementById('qr-link').value.trim();
    var box=document.getElementById('qrcode');
    if(!link){alert('링크를 입력해주세요.');return;}
    box.innerHTML='';
    if(typeof QRCode==='undefined'){box.textContent='QR코드 도구를 불러오지 못했습니다.';return;}
    new QRCode(box,{text:link,width:200,height:200});
  });
})();
</script>
</body>
</html>
