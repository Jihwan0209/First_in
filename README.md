<div align="center"><h1>🏭 FIRST-IN</h1><h3>식품 3PL 창고관리 시스템 (WMS)</h3><p>여러 화주의 식품을 맡아 보관하는 3PL 창고에서,<br/>소비기한(LOT) 기준으로 입고부터 출고까지 재고를 관리하는 서비스입니다.</p><p><b>국비 정규 프로젝트 1차 · 4인 팀 · 2026.09.15 ~ 2026.10.16</b></p></div>
<hr/>
<h2>📖 1. 프로젝트 소개</h2>
<h3>프로젝트 이름</h3><p><b>FIRST-IN</b> — 먼저 만료되는 재고가 먼저 나가는 창고관리 시스템</p>
<h3>한 줄 설명</h3><p><b>"소비기한이 빠른 LOT부터 꺼내고, 다른 화주 재고는 섞이지 않게 막는 식품 WMS"</b></p>
<h3>개발 목적 / 배경</h3>
<ul><li>🥫 식품 창고는 <b>소비기한 관리</b>가 핵심 — 임박 재고를 놓치면 그대로 폐기 손실</li><li>🏢 3PL 창고는 여러 화주의 재고를 한곳에 보관 → <b>다른 화주 재고 오출고</b> 위험</li><li>📋 입고 · 출고를 <b>같은 문서 구조</b>로 관리하고, 상태 흐름으로 작업 단계를 추적</li><li>📱 작업자는 모바일로 <b>칸 · LOT QR을 스캔</b>하며 피킹 → 오피킹 방지</li></ul>
<hr/>
<h2>👥 2. 팀원 / 역할</h2>
<table><tr><th>팀원</th><th>담당 영역</th><th>주요 작업</th><th>브랜치</th></tr><tr><td align="center">신승민</td><td>👑 팀장 · 📄 입출고 문서</td><td>입출고 문서 · 공통 흐름 설계</td><td><img src="https://img.shields.io/badge/feature%2Fdocument-6E40C9?style=flat-square&logo=git&logoColor=white" alt="feature/document"/><br/><img src="https://img.shields.io/badge/reference%2Fwms--flow-6E40C9?style=flat-square&logo=git&logoColor=white" alt="reference/wms-flow"/></td></tr><tr><td align="center">조현우</td><td>📥 입고</td><td>입고 예정 · 검수 · 적재</td><td><img src="https://img.shields.io/badge/feature%2Finbound-1F3F7A?style=flat-square&logo=git&logoColor=white" alt="feature/inbound"/></td></tr><tr><td align="center"><b>김지환</b></td><td><b>📤 출고</b></td><td><b>FEFO 할당 · 동시성 제어 · QR 피킹 · 출고 확정</b></td><td><img src="https://img.shields.io/badge/feature%2Foutbound-0075FF?style=flat-square&logo=git&logoColor=white" alt="feature/outbound"/></td></tr><tr><td align="center">권유린</td><td>🗂 기준정보</td><td>화주 · 상품 · LOT · 로케이션</td><td><img src="https://img.shields.io/badge/feature%2Fmaster--data-2DA44E?style=flat-square&logo=git&logoColor=white" alt="feature/master-data"/></td></tr></table>
<h3>🌿 브랜치 규칙</h3>
<ul><li>도메인별로 <code>feature/도메인</code> 브랜치를 나눠 작업하고, <b>PR로 main에 병합</b></li><li>main에 병합되면 GitHub Actions가 <b>커밋 규칙 · 빌드 · 테스트 → 자동 배포</b></li><li><code>reference/wms-flow</code> : 전체 업무 흐름 기준을 정리한 참고용 브랜치</li></ul>
<hr/>
<h2>🛠 3. 기술 스택</h2>
<h3>🖥 Backend</h3><p><img src="https://img.shields.io/badge/Java_17-007396?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java_17"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring_Boot"/> <img src="https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="Spring_Security"/> <img src="https://img.shields.io/badge/JPA%2FHibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white" alt="JPA%2FHibernate"/> <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/></p>
<h3>🗄 Database</h3><p><img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/> <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" alt="Flyway"/></p>
<h3>💻 Frontend</h3><p><img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/></p>
<h3>☁️ Deploy</h3><p><img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub_Actions"/></p>
<h3>🧪 Test · Collaboration</h3><p><img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white" alt="k6"/> <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" alt="Jira"/> <img src="https://img.shields.io/badge/ERDCloud-4A90E2?style=for-the-badge&logo=databricks&logoColor=white" alt="ERDCloud"/></p>
<hr/>
<h2>✨ 4. 주요 기능 (내 담당 · 출고)</h2>
<h3>📦 출고 상태 흐름</h3>
<table><tr><th>단계</th><th>상태</th><th>처리</th></tr><tr><td>1</td><td>출고 예정</td><td>출고 문서 접수, 화주 · 상태 · 요청일로 조회</td></tr><tr><td>2</td><td><b>할당 (ALLOCATED)</b></td><td>FEFO 알고리즘으로 LOT · 칸 추천 → 재고 선점</td></tr><tr><td>3</td><td><b>피킹 (PICKING)</b></td><td>피킹리스트 생성 · 작업자 배정 · QR 스캔</td></tr><tr><td>4</td><td><b>출고 확정 (SHIPPED)</b></td><td>재고 차감, 담당자 · 피킹 번호 기록</td></tr><tr><td>-</td><td>취소</td><td>접수 · 할당 상태에서만 취소, 선점 재고 해제</td></tr></table>
<h3>🔢 FEFO 할당 알고리즘</h3>
<ul><li><b>소비기한이 빠른 LOT부터</b> 필요 수량만큼 할당, 한 LOT으로 모자라면 다음 LOT으로 나눠 채움</li><li>기준 7개를 한 번에 정렬하던 구조 → <b>우선순위 큐 2단계</b>로 리팩터링</li><li>① LOT 큐: 소비기한 → LOT 가용 합계 → 첫 적재일 &nbsp;/&nbsp; ② 칸 큐: 가용 많은 칸 → 적재일</li><li>필요 수량을 채우면 바로 멈춤 → "LOT을 고르고, 그 안에서 칸을 고른다"는 업무 순서가 코드에 그대로 드러남</li><li>할당 시 <b>다른 화주(tenant) 재고는 후보에서 제외</b></li></ul>
<h3>🔒 동시 할당 정합성 (조건부 UPDATE)</h3>
<ul><li>같은 재고에 할당 요청이 동시에 들어오면 서로의 변경을 덮어써 <b>과할당 · 데드락</b> 발생</li><li>synchronized · 비관적 락 · 조건부 UPDATE를 실험 브랜치로 비교 측정 → <b>조건부 UPDATE 채택</b></li><li>검사와 변경을 <code>UPDATE ... WHERE 가용 >= 요청</code> 한 문장으로 → 바뀐 행 0이면 409 + 롤백</li><li>재고 ID 오름차순으로 갱신해 <b>잠금 순서 통일 → 데드락 제거</b></li></ul>
<table><tr><th>지표</th><th>Before</th><th>After</th></tr><tr><td>동시 할당 시 과할당</td><td>3건</td><td><b>0건</b></td></tr><tr><td>데드락으로 인한 500 실패율</td><td>58%</td><td><b>0%</b></td></tr><tr><td>P95 응답 시간 (k6)</td><td>151ms</td><td><b>116ms</b></td></tr></table>
<h3>📱 QR 피킹 API</h3>
<ul><li>출고 문서 1개 = 피킹리스트 1개, 로케이션 순으로 정렬해 생성</li><li>작업자 배정 (배정 이력은 감사 로그로 추적)</li><li>칸 → LOT → 수량 순서로 스캔 확인 → 오피킹 방지</li></ul>
<hr/>
<h2>🏗 5. 서비스 아키텍처</h2>
<p align="center"><img src="docs/images/firstin-architecture.png" width="100%" alt="FIRST-IN Architecture"/></p>
<h3>🔹 아키텍처 구성</h3>
<table><tr><th>계층</th><th>구성 요소</th><th>역할</th></tr><tr><td><b>Client</b></td><td>React</td><td>관리자 PC 화면(입출고 · 재고 관리), 작업자 모바일 QR 피킹 화면</td></tr><tr><td><b>Server</b></td><td>Spring Boot · JPA · Spring Security(JWT)</td><td>입고 / 출고 / 기준정보 / 문서 도메인별 REST API, 감사 로그 · 권한 검사</td></tr><tr><td><b>Data</b></td><td>MySQL · Flyway</td><td>재고(LOT × 칸) · 입출고 문서 저장, 스키마 버전 관리</td></tr><tr><td><b>Deploy</b></td><td>GitHub Actions · Docker · AWS</td><td>main 병합 시 빌드 · 테스트 후 자동 배포</td></tr><tr><td><b>Test</b></td><td>k6</td><td>동시 할당 · API 응답 시간 부하 테스트</td></tr></table>
<h3>🔹 데이터 흐름</h3>
<pre>관리자(PC) · 작업자(모바일) → React → (REST + JWT 쿠키) → Spring Boot (wms-core)<br/>                                                       ↓<br/>                                JWT 인증 → 감사 로그 → 권한 검사<br/>                                                       ↓<br/>             입고: 입고 예정 → 검수 → 적재 (+재고)<br/>             출고: FEFO 할당 (+선점) → 피킹 → 출고 확정 (−재고 −선점)<br/>                                                       ↓ JPA<br/>                               MySQL (stock · document · lot)</pre>
<h3>🔹 DB 설계 (ERD)</h3>
<table><tr><th>구분</th><th>테이블</th></tr><tr><td>기준정보</td><td>partner · tenant · product · lot · location</td></tr><tr><td>입출고 문서</td><td>document · document_item · document_item_detail</td></tr><tr><td>피킹</td><td>picking_list · picking_list_item</td></tr><tr><td>재고</td><td>stock · stock_disposal</td></tr><tr><td>계정</td><td>user_account</td></tr></table>
<p>· 재고(stock)는 <b>LOT × 칸</b> 단위, 가용 = 실물 − 선점 &nbsp;·&nbsp; 모든 문서 · 재고에 화주(tenant) FK → 화주별 분리</p>
<hr/>
<h2>🎬 6. 시연 영상</h2>
<p>(시연 영상 링크 기입)</p>
<hr/>
<h2>🔗 7. 참고 링크</h2>
<table><tr><th>구분</th><th>링크</th></tr><tr><td>🌐 배포 사이트</td><td><a href="https://firstin-wms.com">firstin-wms.com</a></td></tr><tr><td>🍃 원본 저장소 (팀)</td><td><a href="https://github.com/SeungMinShin01/WMS">SeungMinShin01/WMS</a></td></tr><tr><td>🗄 ERD</td><td><a href="https://www.erdcloud.com/d/eQyf9aqgeA5589WNX">ERDCloud 바로가기</a></td></tr><tr><td>⚙️ 백엔드 코드</td><td><a href="wms-core">wms-core</a></td></tr><tr><td>💻 프론트엔드 코드</td><td><a href="frontend">frontend</a></td></tr></table>
<br/><div align="center"><b>🏭 FIRST-IN — 먼저 들어온 기한이, 먼저 나간다 🏭</b></div>
