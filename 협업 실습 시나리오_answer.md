### [실습] 쇼핑몰 웹사이트 협업 프로젝트

#### 1. 저장소 생성 및 첫 Commit (공통)
# 프로젝트 폴더 생성 및 이동
mkdir shoppingmall
cd shoppingmall

# Git 초기화 및 기본 파일 생성
git init
echo "# Shopping Mall Project" > README.md
git add README.md
git commit -m "Initial commit: README.md 추가"

# 원격 저장소 연결 (실제 URL로 변경 필요)
# git remote add origin https://github.com/team/shoppingmall.git
# git push -u origin master

#### Milestone 생성**: 큰 목표 설정
    *   `Milestone 1`: 쇼핑몰 기본 뼈대 구축 (기한: 이번 주 금요일까지)
*   **Issue 등록**: 세부 할 일 목록 작성 (Milestone 1에 할당)
    *   `Issue #1`: 메인 페이지 구현 (담당: Dev1)
    *   `Issue #2`: 회원가입 페이지 구현 (담당: Dev1)
    *   `Issue #3`: 상품 소개 페이지 구현 (담당: Dev2)
    *   `Issue #4`: 결제 시스템 구현 (담당: Dev2)

#### 2. Developer 1 작업 (메인, 회원가입, 구매후기)
# 브랜치 생성 및 이동
git checkout -b developer1

# 메인 페이지 생성 (충돌 유도를 위해 내용 작성)
echo "Main Page - Welcome to our Shop (Dev1)" > main.html
git add main.html
git commit -m "feat: 메인 페이지 추가 (#1)"

# 회원가입 페이지 생성
echo "Signup Page" > signup.html
git add signup.html
git commit -m "feat: 회원 가입 페이지 추가"

# 구매후기 페이지 생성
echo "Review Page" > review.html
git add review.html
git commit -m "feat: 구매후기 페이지 추가"

# 원격 저장소에 푸시
# git push origin developer1


#### 3. Developer 2 작업 (상품소개, 결제, 배송안내)
# master 브랜치로 돌아가서 새 브랜치 생성
git checkout master
git checkout -b developer2

# 메인 페이지 수정 (충돌 유도: Dev1과 같은 파일을 수정)
echo "Main Page - Welcome to our Shop (Dev2)" > main.html
git add main.html
git commit -m "feat: 메인 페이지 수정"

# 상품 소개 페이지 생성
echo "Product Page" > product.html
git add product.html
git commit -m "feat: 상품 소개 페이지 추가"

# 결제 페이지 생성
echo "Payment Page" > payment.html
git add payment.html
git commit -m "feat: 결제 페이지 추가"

# 배송안내 페이지 생성
echo "Delivery Page" > delivery.html
git add delivery.html
git commit -m "feat: 배송안내 페이지 추가"

# 원격 저장소에 푸시y
# git push origin developer2


#### 4. Master로 Merge 및 Conflict 해결 (하이라이트)
# master 브랜치로 이동
git checkout master

# Developer 1 작업 내용 병합 (충돌 없음)
git merge developer1

# Developer 2 작업 내용 병합 (main.html에서 충돌 발생!)
git merge developer2
# 결과: CONFLICT (content): Merge conflict in main.html

# [충돌 해결 과정]
# 1. main.html 파일을 열어 내용을 확인하고 아래와 같이 수정 (수동 편집)
# <---- HEAD (Dev1 내용)
# ====> (Dev2 내용)
# 위 마커를 지우고 "Main Page - Final Version"으로 수정 후 저장

# 2. 해결 완료 후 스테이징 및 커밋
git add main.html
git commit -m "Merge branch 'developer2' - conflict 해결"

# 원격 저장소에 최종 반영
# git push origin master


#### 5. Tag 생성 및 마무리
# 버전 태그 생성
git tag -a v0.1.0 -m "shoppingmall v0.1.0 release"

# 태그 확인
git tag

# 태그 푸시
# git push origin v0.1.0
