<img src="./profile.svg" width="100%" alt="Kyuna Park · @qnada0118" />

<br>

사용자가 화면에서 버튼을 누른 순간부터 서버에 데이터가 저장되기까지, 그 흐름을 직접 설계하고 구현하는 걸 좋아합니다.  
React와 Spring Boot를 중심으로 웹 서비스를 만들고, AI로 기록을 정리하고 필요한 정보를 찾는 기능에도 관심이 있습니다.

<br>

## 🪻 Selected Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Goorm-Team02/Flowdeck-BE">FlowDeck ↗</a></h3>
      <p><strong>팀장 · 백엔드 · 인프라</strong></p>
      <p>실시간 공동 편집과 버전 관리를 위한 웹 IDE</p>
      <hr>
      <strong>실시간 협업과 서버 구성</strong>
      <ul>
        <li>WebSocket·STOMP 기반 채팅 및 파일 변경 알림</li>
        <li>개발·운영 환경별 Docker Compose 설정 분리</li>
      </ul>
      <strong>배포 자동화</strong>
      <ul>
        <li>코드 푸시 시 GitHub Actions로 프론트엔드·백엔드 배포 자동 실행</li>
        <li>백엔드 · 환경별 Docker Compose 파일로 EC2에서 컨테이너 빌드 및 재배포</li>
        <li>프론트엔드 · SSH 포트 외부 개방 없이 AWS SSM으로 EC2 빌드 실행 및 Nginx 설정 검증·적용</li>
      </ul>
      <hr>
      <p><code>Java</code> <code>Spring Boot</code> <code>Docker</code><br>&nbsp;</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/goorm-mog/mog-frontend">MOG ↗</a></h3>
      <p><strong>UI/UX 기획 · 프론트엔드 개발</strong></p>
      <p>일정 조율부터 비용 정산까지 돕는 모임 서비스</p>
      <hr>
      <strong>모임 기록·정산 UX 설계</strong>
      <ul>
        <li>장소별 참여자 기록부터 비용 정산까지 사용자 흐름 설계</li>
        <li>화면별 와이어프레임 제작 및 React 구현</li>
      </ul>
      <strong>영수증 입력과 모그카드 공유</strong>
      <ul>
        <li>영수증 OCR로 메뉴·금액 입력 자동화</li>
        <li>모임 기록을 한 장에 담는 영수증형 카드 디자인</li>
        <li>Canvas로 PNG 생성 후 Web Share API 연동 및 미지원 환경에 미리보기 제공</li>
      </ul>
      <hr>
      <p><code>React</code> <code>TypeScript</code> <code>OCR</code><br>&nbsp;</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/qnada0118/GenFinance">GenFinance ↗</a></h3>
      <p><strong>AI 에이전트 · 데이터 연동</strong></p>
      <p>기업 자료와 시장 데이터를 활용한 주식 리서치 AI</p>
      <hr>
      <strong>금융 데이터 검증</strong>
      <ul>
        <li>보고서 발행 후 달라진 수치 확인을 위해 금융 API 별도 연동</li>
        <li>기업 개요·손익계산서별 FMP 호출 경로 단위 테스트</li>
      </ul>
      <strong>질문 유형별 조회 경로</strong>
      <ul>
        <li>기업 보고서 · Bedrock 지식 기반에서 질문과 관련된 문단 검색</li>
        <li>최신 뉴스 · Tavily API로 기업별 기사와 시장 동향 검색</li>
        <li>재무 지표 · FMP API로 종목별 주가와 재무제표 조회</li>
      </ul>
      <hr>
      <p><code>Python</code> <code>Bedrock</code> <code>Strands Agents</code><br>&nbsp;</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/qnada0118/Notelier">Notelier ↗</a></h3>
      <p><strong>개인 프로젝트 · iOS 단독 개발</strong></p>
      <p>강의 노트를 요약하고 퀴즈로 복습하는 iOS 앱</p>
      <hr>
      <strong>노트 작성과 복습 화면 설계</strong>
      <ul>
        <li>UIKit으로 과목별 노트 목록과 상세 화면 구현</li>
        <li>작성한 노트에서 바로 복습을 시작하도록 요약·퀴즈 기능 연결</li>
      </ul>
      <strong>AI 연동과 대화 기록 관리</strong>
      <ul>
        <li>선택한 노트 본문을 OpenAI API에 전달해 요약과 퀴즈 생성</li>
        <li>이전 대화 복원을 위해 채팅 세션을 JSON으로 변환해 UserDefaults에 저장</li>
        <li>API 키 커밋 방지를 위해 로컬 설정 파일로 분리</li>
      </ul>
      <hr>
      <p><code>Swift</code> <code>UIKit</code> <code>OpenAI API</code><br>&nbsp;</p>
    </td>
  </tr>
</table>

<br>

## 🧩 Tech Stack

**Frontend**  
`TypeScript` `React` `Tailwind CSS`

**Backend**  
`Java` `Spring Boot` `Spring Data JPA`

**Data & Infra**  
`PostgreSQL` `Redis` `AWS` `Docker` `GitHub Actions`
