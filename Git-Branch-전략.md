<h2>1. 브랜치 전략</h2>
<h3>1-1. 전체 브랜치</h3>

main | 배포용
-- | --
dev | 통합 개발 브랜치
feature/ | 기능 단위 별 작업 브랜치
hotfix/ | 비상
chore/ | 설정 관련 브랜치


<h3>3-4. 리뷰 승인 기준</h3>
<p>Approve</p>
<ul>
<li>PR 설명과 실제 코드가 일치</li>
<li>콘솔 에러 / 빌드 에러 없음</li>
<li>규칙 위반 없음</li>
<li>작은 개선사항만 존재하거나 이미 반영됨</li>
</ul>
<p>Request changes</p>
<ul>
<li>기능이 의도대로 동작하지 않음</li>
<li>코드 구조나 로직이 불안정</li>
<li>eslint/prettier/type-check 위반 있음</li>
<li>문서/이슈 연결 누락</li>
</ul>
<p>Comment only</p>
<ul>
<li>기능엔 문제 없지만, 개선 의견 전달</li>
</ul>
<h3>3-5. 머지 규칙</h3>
<ul>
<li>
<p>feat → dev 스쿼시 머지</p>
<ul>
<li>최소 하면 승인 → 본인이 PR 닫고, feature 브랜치 삭제</li>
<li>커밋메시지</li>
</ul>
<pre><code>feat: 이슈 제목과 동일하게
</code></pre>
</li>
<li>
<p>dev → main 일반 머지 (팀장님)</p>
<ul>
<li>매주 금요일 3시</li>
<li>PR: 릴리즈 버전 명시, 전원 승인 조건</li>
</ul>
</li>
</ul>
<h2>4. Issue 연동 규칙</h2>
<blockquote>
<p>모든 이슈가 생성되어 있기 때문에 PR 올릴 때 반드시 해당 이슈번호로 연결할 것</p>
</blockquote>
<p>✅ PR에 이슈 연결 방법</p>
<ol>
<li>PR 본문에 명시</li>
</ol>
<pre><code>## 관련 이슈
- Closes #17
</code></pre>
