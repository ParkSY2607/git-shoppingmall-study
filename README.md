# 🛒 Git 협업 실습: 쇼핑몰 웹사이트 구축 프로젝트
> **Git과 GitHub을 활용한 협업 프로세스 학습을 위한 프로젝트입니다....**

![Git Banner](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Banner](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Java Banner](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

---

## 📌 1. 프로젝트 개요
본 프로젝트는 Git의 핵심 명령어와 GitHub의 협업 도구(Issue, Milestone, Pull Request)를 익히기 위해 진행되는 **가상 쇼핑몰 구축 프로젝트**입니다.

### 🎯 학습 목표
- [x] Git 브랜치 전략(Branching Strategy) 이해
- [x] 충돌(Conflict) 발생 및 해결 과정 체험
- [x] GitHub 이슈 및 마일스톤을 통한 일정 관리
- [x] 버전 관리(Tagging) 및 문서화(Wiki) 실습

---

## 👥 2. 팀원 및 역할 분담
| 이름 | 역할 | 담당 기능 | 상태 |
| :--- | :--- | :--- | :---: |
| **Developer 1** | Frontend | 메인, 회원가입, 구매후기 페이지 | ✅ 완료 |
| **Developer 2** | Frontend | 상품소개, 결제, 배송안내 페이지 | ✅ 완료 |

---

## 🛠 3. 개발 환경 및 기술 스택
- **OS**: Windows 10 / macOS
- **IDE**: Eclipse 4.5 Mars / IntelliJ IDEA
- **Version Control**: Git 2.x
- **Platform**: GitHub

---

## 🚀 4. 주요 작업 흐름 (Workflow)

### 🔄 협업 프로세스
1. **Issue 생성**: 구현할 기능을 이슈로 등록
2. **Branch 생성**: `git checkout -b feature/기능명`
3. **작업 및 커밋**: `git commit -m "feat: 기능 구현 (#이슈번호)"`
4. **Push 및 PR**: 원격 저장소에 푸시 후 Pull Request 생성
5. **Merge**: 코드 리뷰 후 `master` 브랜치에 병합

### 💻 핵심 명령어 메모
bash
# 브랜치 생성 및 이동
git checkout -b developer1

# 변경 사항 저장
git add .
git commit -m "feat: 메인 페이지 추가"

# 원격 저장소 반영
git push origin developer1

---

## ⚠️ 5. 트러블 슈팅 (Trouble Shooting)
> **충돌(Conflict) 발생 시 해결 방법**

1. 충돌이 발생한 파일을 연다.
2. 아래의 마커를 확인하여 코드를 수정한다.
   - `<<<<<<< HEAD` : 현재 브랜치의 변경 사항
   - `=======` : 구분선
   - `>>>>>>> branch-name` : 합치려는 브랜치의 변경 사항
3. 수정 후 `git add` $\rightarrow$ `git commit` 순으로 진행한다.

---

## 📅 6. 프로젝트 일정 (Milestone)
- **Milestone 1**: 쇼핑몰 기본 뼈대 구축 $\rightarrow$ `2023-10-27`까지
- **Milestone 2**: 상세 기능 구현 및 테스트 $\rightarrow$ `2023-11-05`까지

---

## 📜 License
This project is for educational purposes.

