<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=200&section=header&text=Gyeongdong%20Yang&fontSize=48&fontColor=ffffff&fontAlignY=36&desc=AI%20Research%20Engineer%20%C2%B7%20Research%20to%20Product&descSize=16&descAlignY=56&animation=fadeIn"/>
</p>

<p align="center">
  <a href="https://mzui3.notion.site/AI-555b32aeb4c24c189c211ddb6d7ffc1c?source=copy_link"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=notion&logoColor=white"/></a>
  <a href="https://mzui3.github.io"><img src="https://img.shields.io/badge/Tech_Blog-2C5364?style=for-the-badge&logo=jekyll&logoColor=white"/></a>
  <a href="mailto:mzui2033@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

<h3 align="center">연구로 문제를 정의하고, 산업 데이터로 검증하고, 동작하는 서비스로 만듭니다.</h3>

---

## Summary

<table>
  <tr><th width="200">분야</th><th width="430">역량</th><th width="370">근거</th></tr>
  <tr><td><b>AI&nbsp;R&D</b></td><td>경량 모델 구조 설계부터 실험·논문화까지 연구 전 과정 수행</td><td>ExMobileViT (1저자)<br/>ResidualViT (공동 1저자)</td></tr>
  <tr><td><b>On-Device&nbsp;AI</b></td><td>메모리가 작은 MCU에 맞춘 모델 설계와 C 포팅</td><td>TinyML Design Contest 세계 11위<br/>STM32 (RAM 16KB) · Latency 12.76ms · Flash 26.63KB<br/>압축 기법 48종 CPU 실측 (Multi-Tool4Compression)</td></tr>
  <tr><td><b>AIX</b></td><td>반도체 현업 데이터에서 문제를 정의하고 AI로 분석·자동화</td><td>SK Hynix 산학과제<br/>K-CHIPS 데이터셋 구축 (공동 1저자 · 특허 등록)</td></tr>
  <tr><td><b>AI&nbsp;Service</b></td><td>모델을 실제 장치와 서비스로 구현하고 배포</td><td>캐리커처 로봇 (최우수상 · 특허 출원)<br/>Multi-Agent 리뷰 분석 · Patent Lab RAG<br/>AWS EKS 배포 도서 관리 서비스 (팀)</td></tr>
  <tr><td><b>Robotics&nbsp;·&nbsp;RL</b></td><td>로봇 시뮬레이션에서 정책과 플래너를 학습하고 closed-loop로 검증</td><td>MuJoCo 학습형 궤적 플래너 (성공률 99.7%)<br/>vla-lite (SmolVLA 지연 분석 · 진행 중)</td></tr>
</table>

---

## Experience

<table>
  <tr><th width="150">기간</th><th width="170">과제</th><th width="680">내용</th></tr>
  <tr><td align="center">2023.08</td><td><b>슈퍼노바</b><br/>로봇 제조사 · 현장실습</td><td>HUENIT 4축 Manipulator 조립, 카메라·NPU AI 모듈의 인식 결과에 따른 로봇 동작 설계·검증<br/><b>연계</b> 같은 Manipulator로 캐리커처 로봇 제작 (최우수상)</td></tr>
  <tr><td align="center">2023.07&nbsp;–&nbsp;2025.02</td><td><b>K-CHIPS</b><br/>정부과제</td><td>반도체 테스트 AI 데이터셋 수집·정제·라벨링, 데이터 플랫폼 구축 지원<br/>ISCAS'85 회로 11종 × 불량 분포 10종, 웨이퍼 110장(회로 110K개) 규모 테스트 데이터셋 구축 및 공개<br/><b>성과</b> 데이터 품질 관리 체계 구축 · 공동 1저자 논문 · 특허 등록 (10-2937390)</td></tr>
  <tr><td align="center">2022.12&nbsp;–&nbsp;2024.11</td><td><b>SK&nbsp;Hynix</b><br/>산학과제 · 참여연구원</td><td>웨이퍼 테스트 데이터 기반 불량 패턴 Anomaly Detection 과제<br/><b>담당</b> 대규모 IC 테스트 데이터 분석, 불량 패턴·이상치 탐지(Anomaly Detection) 모델 개발 참여<br/><b>비고</b> 데이터·결과는 보안 협약으로 비공개</td></tr>
  <tr><td align="center">2022.07&nbsp;–&nbsp;2025.02</td><td><b>AI&nbsp;Research&nbsp;Lab</b><br/>학부연구생 → 연구원</td><td>경량 ViT 구조 개선 및 모델 압축, 재현 가능한 실험 파이프라인 구축<br/><b>성과</b> 파라미터 5% 증가로 정확도 최대 0.68%p 향상 (ExMobileViT) · 논문 2편</td></tr>
</table>

---

## Featured Projects

<table>
  <tr><th width="200">프로젝트</th><th width="800">내용</th></tr>
  <tr><td><b><a href="https://mzui3.notion.site/TinyML-Design-Contest-ICCAD-2023-1c7ccb42fc1c452281959d52db412a87">TinyML&nbsp;Design&nbsp;Contest</a></b><br/>2023</td><td>STM32 (RAM 16KB · Flash 64KB)에서 심실 부정맥을 탐지하는 1D CNN · 세계 11위<br/><b>담당</b> 1D CNN 설계, Knowledge Distillation, C 포팅<br/><b>Stack</b> PyTorch, C, STM32 · <a href="https://github.com/MZUI3/iccad2023-tinyml-ecg-anomaly-detection">Code</a></td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/AI-37c7f0db48dc803d8221c436ff755bbd">캐리커처&nbsp;로봇</a></b><br/>2023</td><td>사진 한 장으로 Manipulator가 캐리커처를 그리는 End-to-End 시스템<br/><b>담당</b> Face Detection, StyleGAN, Edge Detection<br/><b>Stack</b> GAN, Segmentation, G-Code</td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/Multi-Agent-Review-Analysis-System-b6b4d72aa03549f082811effa7d6427b">Multi-Agent&nbsp;리뷰&nbsp;분석</a></b><br/>2026</td><td>상품 리뷰를 속성별로 분석(ABSA)하는 Supervisor 패턴 Multi-Agent 시스템 (9인 팀)<br/><b>담당</b> Agent State·Supervisor 라우팅 설계, Multi-Agent 구조 구현<br/><b>Stack</b> LangGraph, OpenAI API, LangSmith, Streamlit</td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/37d7f0db48dc80079c09fef33e9992c0">도서&nbsp;관리&nbsp;시스템</a></b><br/>2026</td><td>AWS EKS 기반으로 배포한 Spring Boot 웹 서비스 (팀 프로젝트)<br/><b>담당</b> Spring Security·JWT 연동, CORS, 전역 예외 처리 · EKS CI/CD·HPA 환경 개발 참여<br/><b>Stack</b> Spring Boot, React, Docker, EKS</td></tr>
</table>

## More Projects

<table>
  <tr><th width="200">프로젝트</th><th width="800">내용</th></tr>
  <tr><td><b><a href="https://mzui3.notion.site/4217f0db48dc81b08054c32560574fc3">Patent&nbsp;Lab</a></b><br/>2026</td><td>아이디어를 구성요소로 나눠 한국 특허 10,284건의 청구항과 대비하는 선행기술 조사 RAG<br/><b>결과</b> 판정 근거를 원문 구절로 코드 검증 · Recall@20 88% · 인젝션 공격 성공 8/12 → 0/12<br/><b>Stack</b> LangGraph, Chroma, bge-m3, Gemini, Streamlit · <a href="https://github.com/MZUI3/patent-lab">Code</a></td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/4217f0db48dc81b5bb26f734f60eb313">R&amp;D&nbsp;공고&nbsp;플래너</a></b><br/>2026</td><td>정부 R&amp;D 공고의 자격을 공고 원문 구절로 검증하고 준비 일정을 영업일로 역산하는 LangGraph Agent<br/><b>결과</b> 거짓 적격 판정률 3.74% → 1.87% · pytest 111개<br/><b>Stack</b> LangGraph, FastAPI, SQLite, Vue 3</td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/4217f0db48dc81c2a120f8ee4a2ccdf5">Multi-Tool4Compression</a></b><br/>2026</td><td>Pruning·Quantization 48종을 같은 조건으로 적용해 정확도·용량·MACs·CPU 지연을 실측하는 툴킷<br/><b>결과</b> ResNet18 지연 4.99ms → 0.60ms (8.3배, 정확도 −1.4%p) · 함수형 라이브러리 compresskit<br/><b>Stack</b> PyTorch, ONNX Runtime · <a href="https://github.com/MZUI3/Multi-Tool4Compression">Code</a>&nbsp;·&nbsp;<a href="https://github.com/MZUI3/compresskit">compresskit</a></td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/4217f0db48dc8189b736f52e645dc46f">MuJoCo&nbsp;Manipulator</a></b><br/>2026</td><td>직접 모델링한 4자유도 로봇팔의 RL 과제 11종 벤치마크와 자기지도 학습 충돌 회피 궤적 플래너<br/><b>결과</b> 장애물 회피 성공률 99.7% · 궤적 최적화(7,253ms)보다 약 70배 빠른 101ms<br/><b>Stack</b> MuJoCo, Gymnasium, Stable-Baselines3, PyTorch · <a href="https://github.com/MZUI3/mujoco-manipulator-learning">Code</a></td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/4217f0db48dc8110abd3d46c316afa82">vla-lite</a></b><br/>2026&nbsp;–&nbsp;진행&nbsp;중</td><td>SmolVLA를 LIBERO에서 closed-loop로 평가해 성공률과 제어 주기를 함께 지키는 경량화를 찾는 연구<br/><b>결과</b> denoise 10회 → 1회로 추론 199ms → 65ms, 성공률 82.0% → 80.5%(200회, 유의한 차이 없음) · 4비트 양자화는 언어 모델에서만 36.0%로 급락<br/><b>Stack</b> LeRobot, LIBERO, MuJoCo, PyTorch · <a href="https://github.com/MZUI3/vla-lite">Code</a></td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/4217f0db48dc81fbafcbe16608450b5a">북문&nbsp;너머</a></b><br/>2026</td><td>LLM은 발화 분류와 대사만 맡고, 관계·소문·표결·결말은 코드 규칙이 정하는 NPC 관계 시스템과 웹 게임<br/><b>결과</b> 조작 시도 발화는 변화량 0 · 무인 시뮬레이션으로 규칙 쏠림을 찾아 수정 · 테스트 207개<br/><b>Stack</b> TypeScript, Phaser 3</td></tr>
  <tr><td><b><a href="https://mzui3.notion.site/4217f0db48dc81c9bac8e885e1206f04">Multi-Tool4Vision&nbsp;·&nbsp;RL</a></b><br/>2026</td><td>이미지 분류 모델 136개 학습 허브와, 외부 RL 라이브러리 없이 구현한 강화학습 알고리즘 60종<br/><b>Stack</b> PyTorch · <a href="https://github.com/MZUI3/Multi-Tool4Vision">Vision</a>&nbsp;·&nbsp;<a href="https://github.com/MZUI3/Multi-Tool4RL">RL</a></td></tr>
</table>

[프로젝트 전체 보기 →](https://mzui3.notion.site/Projects-3727f0db48dc807eae9cea3edd34f881)

---

## Publications

<table>
  <tr><th width="90">연도</th><th width="770">논문</th><th width="140">링크</th></tr>
  <tr><td align="center">2024</td><td>Test Pattern Prioritization and Outlier Detection for Large-Scale IC Datasets<br/>KTC 2024 (한국테스트학술대회) · 공동 1저자 · K-CHIPS 과제</td><td align="center"><a href="https://github.com/BMUZI3/Synthetic-Dataset-for-Adaptive-Testing">Code</a></td></tr>
  <tr><td align="center">2023</td><td>ExMobileViT: Lightweight Classifier Extension for Mobile Vision Transformer<br/>arXiv preprint · 1저자</td><td align="center"><a href="https://arxiv.org/abs/2309.01310">Paper</a>&nbsp;·&nbsp;<a href="https://github.com/BMUZI3/ExMobileVIT">Code</a></td></tr>
  <tr><td align="center">2023</td><td>ResidualViT: Better general-purpose Vision Transformer combined with CNN<br/>CKAIA 2023 (한국인공지능학회 하계학술대회) Poster · 공동 1저자</td><td align="center"><a href="https://mzui3.notion.site/ResidualViT-Better-general-purpose-Vision-Transformer-combined-with-CNN-3997f0db48dc80e6bb52ce1269641a7a">Notion</a></td></tr>
</table>

※ 논문 코드는 연구용 GitHub 계정(BMUZI3)에 있습니다.

[논문 상세 보기 →](https://mzui3.notion.site/Paper-3817f0db48dc807986e7defe64f95607)

---

## Patents

<table>
  <tr><th width="90">구분</th><th width="670">명칭</th><th width="240">번호</th></tr>
  <tr><td align="center">등록</td><td>집적회로에 대한 테스트 결과 데이터를 생성하는 방법, 장치 및 시스템 (공동 발명자)</td><td align="center">10-2937390 (2026.03)</td></tr>
  <tr><td align="center">출원</td><td>생성형 인공지능을 이용한 캐리커쳐 드로잉 제어 방법 및 장치</td><td align="center">10-2024-0061006 (심사 중)</td></tr>
</table>

---

## Awards

<table>
  <tr><th width="90">연도</th><th width="120">결과</th><th width="790">대회</th></tr>
  <tr><td align="center">2023</td><td align="center"><b>세계&nbsp;11위</b></td><td>TinyML Design Contest (ACM/IEEE ICCAD 국제 대회)<br/>STM32 MCU용 심실 부정맥 탐지 모델 · F-beta 0.947</td></tr>
  <tr><td align="center">2023</td><td align="center"><b>최우수상</b></td><td>다이나믹 공학 페스티벌<br/>생성형 AI 기반 캐리커처 로봇</td></tr>
  <tr><td align="center">2023</td><td align="center"><b>종합&nbsp;8위</b></td><td><a href="https://mzui3.notion.site/GPT-2023-b485a842e8cf4d6f82601a8a44924b3c">노트북으로 GPT 맛보기 대회</a> · 한국어 문서 생성 요약 부문 (마인즈앤컴퍼니 · 4인 팀)<br/>KoGPT LoRA·T5 등 요약 모델을 비교해 T5로 제출 · 종합 8위 (요약 성능 점수만으로는 5위)</td></tr>
</table>

---

## Tech Stack

<table>
  <tr><th width="200">분야</th><th width="800">기술</th></tr>
  <tr><td><b>AI&nbsp;·&nbsp;ML</b></td><td>PyTorch, TensorFlow, Hugging Face, scikit-learn, ONNX Runtime, Pruning, Quantization, Knowledge Distillation</td></tr>
  <tr><td><b>LLM&nbsp;·&nbsp;Agent</b></td><td>LangGraph, LangChain, OpenAI API, RAG, Chroma</td></tr>
  <tr><td><b>Robotics&nbsp;·&nbsp;RL</b></td><td>MuJoCo, Gymnasium, Stable-Baselines3</td></tr>
  <tr><td><b>Embedded&nbsp;·&nbsp;HW</b></td><td>STM32 (C), Jetson Nano, Raspberry Pi, FPGA (Vivado)</td></tr>
  <tr><td><b>Backend&nbsp;·&nbsp;Frontend</b></td><td>FastAPI, Spring Boot, React, Vue 3</td></tr>
  <tr><td><b>Infra</b></td><td>Docker, Kubernetes (EKS), AWS</td></tr>
  <tr><td><b>Language</b></td><td>Python, Java, C, Verilog</td></tr>
</table>

---

## Education

<table>
  <tr><th width="180">기간</th><th width="400">과정</th><th width="420">비고</th></tr>
  <tr><td align="center">2026.07&nbsp;–&nbsp;현재</td><td><b>SSAFY 16기</b></td><td>서울 캠퍼스</td></tr>
  <tr><td align="center">2026.03&nbsp;–&nbsp;2026.07</td><td><b>KT AIVLE School 9기</b></td><td>AI 트랙</td></tr>
  <tr><td align="center">2018.03&nbsp;–&nbsp;2024.02</td><td><b>단국대학교 전자전기공학부</b></td><td>학사 졸업</td></tr>
</table>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,100:0F2027&height=100&section=footer"/>
</p>

