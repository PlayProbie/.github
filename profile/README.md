# PLAY PROBIE

<div align="center">

> **게임 테스터의 진짜 속마음을 이끌어내는 플레이 테스트 솔루션**


<h3>Frontend</h3>
<p>
  <img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="react">
  <img src="https://img.shields.io/badge/typescript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="typescript">
  <img src="https://img.shields.io/badge/vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="vite">
  <img src="https://img.shields.io/badge/tailwindcss-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="tailwindcss">
</p>

<h3>Backend</h3>
<p>
  <img src="https://img.shields.io/badge/java-007396?style=for-the-badge&logo=java&logoColor=white" alt="java">
  <img src="https://img.shields.io/badge/springboot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="springboot">
  <img src="https://img.shields.io/badge/springsecurity-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white" alt="springsecurity">
  <img src="https://img.shields.io/badge/mariadb-003545?style=for-the-badge&logo=mariadb&logoColor=white" alt="mariadb">
  <img src="https://img.shields.io/badge/shedlock-000000?style=for-the-badge&logo=lock&logoColor=white" alt="shedlock">
</p>

<h3>AI & Data</h3>
<p>
  <img src="https://img.shields.io/badge/python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="python">
  <img src="https://img.shields.io/badge/fastapi-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="fastapi">
  <img src="https://img.shields.io/badge/langgraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="langgraph">
  <img src="https://img.shields.io/badge/scikitlearn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikitlearn">
  <img src="https://img.shields.io/badge/chromadb-FF0000?style=for-the-badge&logo=database&logoColor=white" alt="chromadb">
</p>

<h3>Infrastructure</h3>
<p>
  <img src="https://img.shields.io/badge/docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="docker">
  <img src="https://img.shields.io/badge/aws-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="aws">
  <img src="https://img.shields.io/badge/githubactions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="githubactions">
</p>

</div>

## 🧭 목차

- [서비스 소개](#-서비스-소개)
- [핵심 기능](#-핵심-기능)
- [기술적 챌린지](#-기술적-챌린지)
- [아키텍처](#-아키텍처)

---

## 📖 서비스 소개

[![PlayProbie Presentation](https://img.youtube.com/vi/JSlvAlyyR48/maxresdefault.jpg)](https://youtu.be/JSlvAlyyR48)


- **올인원 솔루션**: 플레이 테스트의 설계, 진행, 결과 분석까지 하나로 통합
- **AI 심층 인터뷰**: 유저의 생생한 피드백과 핵심 인사이트 제공을 위한 AI 기반
  인터뷰

### 서비스 활용 흐름

```mermaid
flowchart LR
    subgraph DEV["🎮 게임 개발사"]
        A[로그인] --> B[워크스페이스/게임 선택]
        B --> C[설문 생성]
        C --> D[빌드 업로드]
        D --> E[프로비저닝]
        E --> F[플레이 링크 공유]
    end

    subgraph TESTER["🕹️ 테스터"]
        G[링크 접속] --> H[접속 대기]
        H --> I[게임 플레이]
        I --> J[설문 페이지 이동]
        J --> K[AI 인터뷰 진행]
        K --> L[설문 완료]
    end

    subgraph ANALYSIS["📊 분석"]
        M[실시간 결과 확인] --> N[AI 분석 인사이트]
        N --> O[설문 종료]
    end

    F -.->|디스코드 공유| G
    L -.->|데이터 수집| M
```

**1️⃣ 게임 개발사 – 테스트 준비**

1. 로그인 후 워크스페이스 및 게임 선택
2. AI 기반으로 맞춤형 설문 생성
3. 게임 빌드 파일(exe) 업로드 및 클라우드 프로비저닝
4. 생성된 게임 플레이 링크를 커뮤니티에 공유

**2️⃣ 테스터 – 플레이 및 설문**

1. 공유된 링크 접속 (접속 대기열 지원)
2. 브라우저에서 **다운로드 없이** 클라우드 게임 스트리밍 플레이
3. 플레이 종료 후 설문 페이지 이동
4. **AI 인터뷰** 기반 심층 설문 진행

**3️⃣ 게임 개발사 – 분석 및 종료**

1. 실시간 대시보드에서 설문 결과 확인
2. 클러스터링된 피드백과 감정 분석 인사이트 활용

---

## ✨ 핵심 기능

### 1. AI 최적 맞춤 질문 생성

> **RAG 기반 게임 맞춤형 질문 생성**

<img src="../assets/generate_question.png" alt="AI 질문 생성" width="48%">

- 테스터가 입력한 게임 정보로부터 핵심 메카닉 자동 추출
- 유저 입력 정보와 설문 목적 기반 질문 DB 검색 및 RAG 활용

### 2. 게임 빌드 파일 업로드 및 프로비저닝

<p align="left">
  <img src="../assets/upload_build.png" alt="빌드 파일 업로드" width="45%" style="vertical-align: middle;" />
  <img src="../assets/provisioning.png" alt="프로비저닝" width="45%" style="vertical-align: middle;" />
</p>

- 게임 빌드 파일(.exe) 업로드만으로 자동 클라우드 프로비저닝

### 3. 시공간 제약 없는 클라우드 게임 스트리밍

> **URL 하나로 OS, 사양 무관 브라우저 플레이**

<img src="../assets/game_streaming.png" alt="클라우드 스트리밍" width="48%">

- WebRTC 기반 저지연 게임 스트리밍
- 플레이 영상 자동 녹화 및 세그먼트 분할 저장 (영상-입력 로그 동기화)

### 4. 실시간 반응하는 AI 인터뷰

> **LangGraph 기반 심층 인터뷰**

<p align="left">
  <img src="../assets/replay_1.png" alt="AI 인터뷰 1" width="45%" style="vertical-align: middle;" />
  <img src="../assets/replay_2.png" alt="AI 인터뷰 2" width="45%" style="vertical-align: middle;" />
</p>

- 상태 머신 구조로 맥락에 맞는 유연한 대화 유도
- DICE 기반 프로빙으로 답변의 깊이 측정 및 추가 질문

### 5. 인사이트 대시보드

<p align="left">
  <img src="../assets/analysis_1.png" alt="인사이트 대시보드 1" width="45%" style="vertical-align: middle;" />
  <img src="../assets/analysis_2.png" alt="인사이트 대시보드 2" width="45%" style="vertical-align: middle;" />
</p>

- **HDBSCAN 클러스터링**: 유사 맥락 피드백 분류
- **다각도 분석**: 키워드 추출(c-TF-IDF), 감정 분석(GEQ), LLM 요약

---

## 🔧 기술적 챌린지

| 챌린지 주제                           | 문제 (Problem)                                              | 해결 (Solution)                                                                                                  | 효과 (Effect)                                                                      |
| :------------------------------------ | :---------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| **스트리밍 방해 없는<br>영상 업로드** | 게임 플레이 중 업로드 트래픽 간섭으로<br>스트리밍 품질 저하 | • RTCStats 불안정 시 업로드 제한 (128kbps)<br>• Service/Shared Worker + IndexedDB/OPFS<br>활용 백그라운드 업로드 | • WebRTC 품질 유지<br>(jitter 10~15ms, 60FPS)<br>• 탭 종료 후에도 데이터 유실 방지 |
| **영상 클립 생성 및<br>재생 최적화**  | 인터뷰 재생 시<br>클립 로딩 4초 이상 소요                   | • 1080p → 360p 다운스케일 + MediaRecorder<br>• OPFS 저장 청크를 Blob URL로 프리로딩                              | • 로딩 시간 단축<br>(4초 → 0.5초)                                                  |
| **RAG 질문 생성<br>정밀화**           | 단순 벡터 검색으로<br>의미 중복 질문 반복                   | • 유사도(40%) + 목적(30%) + 채택률(30%)<br>• MMR 알고리즘으로 중복 필터링                                        | • 목적 적합성 30% 증가<br>• 상위 10개 질문 내 중복 0건                             |
| **밀도 기반<br>클러스터링 관리**      | K-Means의 강제 할당 및<br>클러스터 수 지정 필요             | • HDBSCAN 도입으로<br>클러스터 수 자동 결정 및 노이즈 분리                                                       | • 데이터 분포 정밀 포착<br>• 소수 의견도 인사이트화                                |
| **클러스터링<br>연산 가속**           | 고차원(1024) 임베딩 연산으로<br>서버 부하 및 변별력 저하    | • UMAP으로 차원 축소 (1024 → 5차원)                                                                              | • 연산량 약 1/200 감소<br>• 변별력 상승                                            |

---

## 🏗 아키텍처

![PlayProbie Architecture](../assets/architecture.png)

---
## 🖼️ 포스터
![PlayProbie Poster 1](../assets/poster01.jpg)
![PlayProbie Poster 2](../assets/poster02.jpg)

---

## 📚 팀원

<table>
  <tr>
    <td align="center"><b>Team Leader</b></td>
    <td align="center"><b>Developer</b></td>
    <td align="center"><b>Developer</b></td>
    <td align="center"><b>Developer</b></td>
    <td align="center"><b>Developer</b></td>
</tr>
  <tr>
    <td>
        <a href="https://github.com/tjvm0877">
            <img src="https://avatars.githubusercontent.com/u/28504937?v=4" width="100px" style="border-radius: 50%;" />
        </a>
    </td>
    <td>
        <a href="https://github.com/developerQuo">
            <img src="https://avatars.githubusercontent.com/u/54692541?v=4" width="100px" style="border-radius: 50%;" />
        </a>
    </td>
    <td>
        <a href="https://github.com/HelloNobb">
            <img src="https://avatars.githubusercontent.com/u/162043184?v=4" width="100px" style="border-radius: 50%;" />
        </a>
    </td>
    <td>
        <a href="https://github.com/Entr0py127">
            <img src="https://avatars.githubusercontent.com/u/228763620?v=4" width="100px" style="border-radius: 50%;" />
        </a>
    </td>
    <td>
        <a href="https://github.com/GyeomFka">
            <img src="https://avatars.githubusercontent.com/u/74572506?v=4" width="100px" style="border-radius: 50%;" />
        </a>
    </td>
  </tr>

  <tr> 
    <td align="center"><a href="https://github.com/tjvm0877">김재현</a></td>
    <td align="center"><a href="https://github.com/developerQuo">김창민</a></td>
    <td align="center"><a href="https://github.com/HelloNobb">김현지</a></td>
    <td align="center"><a href="https://github.com/Entr0py127">김정우</a></td>
    <td align="center"><a href="https://github.com/GyeomFka">김용환</a></td>
  </tr>
</table>