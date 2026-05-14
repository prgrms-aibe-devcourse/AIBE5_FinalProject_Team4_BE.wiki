<h1 align="center">🦖 Team 우주최강 공룡 Workspace</h1>
<p align="center">
  이곳은 팀 프로젝트를 위한 모든 <strong>세팅 가이드와 협업 약속</strong>이 모여있는 공간입니다. <br />
  원활한 프로젝트 진행을 위해 반드시 숙지해 주세요!
</p>

<h2> 📌 목차 </h2>
<ul>
  <li><a href="#1-getting-started">⚙️ 1. Getting Started (환경 세팅)</a></li>
  <li><a href="#2-branch-strategy">🌳 2. Branch Strategy (브랜치 전략)</a></li>
  <li><a href="#3-team-convention">✅ 3. Team Convention (협업 규칙)</a></li>
</ul>


<h2 id="1-getting-started"> ⚙️ 1. Getting Started </h2>
<h3>📋 사전 준비사항(예시)</h3>
<ul>
  <li><strong>Language:</strong> Java 17</li>
  <li><strong>Framework:</strong> Spring Boot 3.x</li>
  <li><strong>Infrastructure:</strong> Docker (환경 협의 후 가이드 추가 예정)</li>
</ul>

<h3>📋 저장소 클론 및 시작하기</h3>
<pre style="background-color: #f6f8fa; border-radius: 6px; padding: 16px;">
<code># 저장소 복제
git clone https://github.com/prgrms-aibe-devcourse/AIBE5_Project2_Team8.git
</pre>

<h3>📋 개발 브랜치로 이동 </h3>
<pre style="background-color: #f6f8fa; border-radius: 6px; padding: 16px;">
<code># 저장소 이동
cd AIBE5_Project2_Team8 
</code>
<code># 브랜치를 develop 으로 변경
git checkout develop
</code></pre>

<h2 id="2-branch-strategy"> 🌳 2. Branch Strategy </h2>
<p>우리 프로젝트는 <strong>Git Flow</strong> 전략을 기반으로 운영하며, <br/>
모든 작업은 이슈 단위로 브랜치를 작성합니다.</p>
 <h3>🔍 브랜치 상세 역할</h3>
 <ul>
    <li><strong>main / develop</strong> : 배포 및 개발 통합을 위한 메인 브랜치</li>
    <li><strong>feat / refactor</strong> : 신규 기능 및 코드 개선을 위한 보조 브랜치</li>
    <li><strong>release / hotfix</strong> : QA 및 긴급 버그 수정을 위한 브랜치</li>
 </ul>

<h3>🛠️ 브랜치 생성 프로세스</h3>
<ol>
  <li><strong>GitHub Issues</strong>에서 작업할 이슈를 생성합니다.</li>
  <li><code>develop</code> 브랜치에서 <code>feat/#이슈번호</code> 형식으로 브랜치를 생성합니다.</li>
  <li>로컬 환경으로 <code>git pull</code> 후 작업을 시작합니다.</li>
</ol>


<h2 id="3-team-convention"> ✅ 3. Team Convention </h2>
<h3>📝 데일리 규칙</h3>
<p>원활한 협업과 충돌 방지를 위해 매일 다음 과정을 준수합니다.</p>
<ol>
    <li>
        <strong>로컬 develop 최신화:</strong> 작업 시작 전, <code>develop</code> 브랜치에서 최신 코드를 가져옵니다.
        <br /><code>git checkout develop && git pull origin develop</code>
    </li>
    <li>
        <strong>내 브랜치에 반영(Sync):</strong> 작업 중인 브랜치로 돌아가 <code>develop</code>의 내용을 병합합니다.
        <br /><code>git checkout feat/#번호 && git merge develop</code>
        <br /><small>* 이 과정을 통해 충돌을 미리 방지하고 다른 팀원의 코드를 반영할 수 있습니다.</small>
    </li>
    <li>
        <strong>진척 공유:</strong> 작업을 시작할 때 해당 Issue의 상태를 <code>In Progress</code>로 변경합니다.
    </li>
    <li>
        <strong>작업 종료 후 Push:</strong> 하루 작업을 마치면 반드시 원격 저장소에 <code>push</code>합니다.
    </li>
</ol>

<h3>🤝 병합 규칙 (Merge Rules)</h3>
<ul>
  <li>모든 브랜치는 작업 완료 후 <strong>반드시 PR을 통해</strong> <code>develop</code> 브랜치로 병합합니다. (직접 Merge 금지)</li>
  <li>PR 제목 양식: <code>Feat/#이슈번호-기능설명</code></li>
  <li><strong>최소 1인 이상의 승인(Approve)</strong>이 있어야 병합 가능합니다.</li>
</ul>

<h3>✍️ 커밋 규칙 (Commit Message)</h3>
<ul>
  <li>메시지는 <strong>한글</strong> 사용 권장, 목적을 명확히 작성합니다.</li>
  <li>형식: <code>type: 설명</code> (예: <code>feat: 로그인 API 연동</code>)</li>
</ul>