<html><head></head><body><h1>🧪 DDALKKAK API 테스트 스위트 심층 가이드</h1>
<blockquote>
<p><strong>목적</strong><br>
– 배포 이전에 핵심 로직을 자동 검증<br>
– Gemini API·웹 크롤링처럼 <strong>외부 의존</strong>을 안전하게 격리<br>
– CI 파이프라인에서 <strong>15 초 이내</strong>에 성공/실패를 피드백</p>
</blockquote>
<hr>
<h2>1. 디렉토리·파일 구성</h2>
<pre><code class="language-text">tests/
├─ test_api.py          # FastAPI 엔드포인트 검증
├─ test_gemini.py       # Gemini 통합·프롬프트 로직
└─ test_utils_fetch.py  # fetch_page_text 캐시·분기
</code></pre>
<blockquote>
<p><strong>Tip</strong>  <code inline="">pytest</code>는 <code inline="">tests/</code> 하위의 <code inline="">test_*.py</code> 파일을 자동 탐색한다.<br>
당분간 파일이 늘면 <strong>기능별 서브폴더</strong>를 추가해도 구조가 깔끔하다 (<code inline="">tests/api/</code>, <code inline="">tests/utils/</code> 등).</p>
</blockquote>
<hr>
<h2>2. 공통 전제</h2>

항목 | 설명
-- | --
테스트 러너 | pytest -q --disable-warnings
HTTP 모킹 | TestClient (fastapi.testclient)
외부 호출 스텁 | monkeypatch.setattr
캐시 초기화 | fetch_page_text.cache_clear()
스키마 대체 | SimpleNamespace · _DummyOut
커버리지(선택) | coverage run -m pytest && coverage report -m

<h2>3. API 엔드포인트 테스트 (<code>tests/test_api.py</code>)</h2>
<h3>3-1. 루트 <code>GET /</code></h3>
<pre><code class="language-python">resp = client.get(&quot;/&quot;)
assert resp.status_code == 200
assert resp.json() == {&quot;message&quot;: &quot;welcome to DDALKKAK API&quot;}

</code></pre>
<h3>3-2. <code>/api/resume</code></h3>
<p>Gemini 호출을 <strong>람다 스텁</strong>으로 대체.</p>
<pre><code class="language-python">monkeypatch.setattr(service, &quot;generate_profile&quot;, lambda: _stub_output)
resp = client.get(&quot;/api/resume&quot;)
assert resp.json()[&quot;profileInfo&quot;][&quot;name&quot;] == &quot;홍길동&quot;

</code></pre>
<h3>3-3. <code>/api/profile</code> 및 <code>/api/profile/{section}</code></h3>

시나리오 | 핵심 포인트 | 기대 결과
-- | -- | --
전체 GET | projects·skills 키 존재 확인 | 200
잘못된 section GET | 한글 오류 메시지 | 404


<hr>
<h2>4. Gemini 통합 테스트 (<code>tests/test_gemini.py</code>)</h2>
<h3>4-1. 프롬프트 빌더 <code>build_resume_prompt</code></h3>
<ul>
<li>각 URL마다 <code>fetch_page_text</code> 가 <strong>두 번 호출</strong>되는지 확인</li>
<li>반환 문자열에 <strong>URL</strong> 과 “dummy page text” 포함</li>
</ul>
<h3>4-2. 프로필 생성 <code>generate_profile_from_input</code></h3>
<ol>
<li>Gemini API ⇒ <code>_fake_generate_content</code> 스텁</li>
<li><code>fetch_page_text</code> ⇒ 람다로 고정 문자열</li>
<li>출력 스키마 ⇒ <code>_DummyOut</code></li>
</ol>
<pre><code class="language-python">result = gemini_test.generate_profile_from_input(dummy_input)
assert result.skills == [&quot;Python 상&quot;]

</code></pre>
<!-- notionvc: 0c1cb65f-5bf7-46d6-8d3f-67deb585e056 -->

<hr>
<h2>5. 크롤링 유틸 테스트 (<code>tests/test_utils_fetch.py</code>)</h2>

테스트 함수 | 의도 | 검증 포인트
-- | -- | --
test_static_branch | 정적 파싱만으로 충분 | _dynamic_fetch 미호출
test_dynamic_fallback | 짧을 때 동적 파싱 분기 | _dynamic_fetch 1 회 호출
test_lru_cache | 동일 URL 캐싱 | cache_info().hits == 1


<hr>
<h2>6. 실행 예시</h2>
<pre><code class="language-bash">pytest -q
.....................   # 15 passing
<img width="1150" alt="스크린샷 2025-06-14 19 52 52" src="https://github.com/user-attachments/assets/3d3a707a-9e20-41fc-ad59-8b034fe33f9b" />

</code></pre>
<blockquote>
<p>커버리지</p>
<pre><code class="language-bash">coverage run -m pytest
coverage report -m

</code></pre>
</blockquote>
<!-- notionvc: 09483bab-75c3-434e-be43-2417cd60e596 -->

<h2>7. 향후 확장 아이디어</h2>

영역 | 제안
-- | --
DB 레이어 | in-memory SQLite로 CRUD 테스트
부하 테스트 | pytest-bench — fetch 100 URL 평균 ms 측정
스냅샷 테스트 | pytest-snapshot — 엔드포인트 JSON 구조 고정 검사
Mutation Test | mutmut — 로직 취약점 자동 탐색


<!-- notionvc: 31a1b05a-cce6-41f4-aaba-5e2d62835716 -->