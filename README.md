# 직장 내 괴롭힘·성희롱 외부조사 사이트

노무법인 햇살 김혜진 노무사 조사 안내 사이트. 넷리파이(Netlify)가 이 저장소의 main 브랜치를 자동으로 배포합니다.

## 파일
- index.html, style.css, logo.png, profile.jpg: 첫 화면
- thanks.html: 문의 보낸 뒤 보이는 화면
- privacy.html: 개인정보 처리방침
- columns/index.html: 칼럼 목록 / columns/_template.html: 칼럼 글 틀(검색 제외)

## 칼럼 올리는 순서
1. 노무사님이 제목과 본문을 보냄
2. _template.html을 복사해 columns/YYYY-MM-DD-주제.html 로 만들고 {{ }} 자리를 채움
3. columns/index.html 목록 맨 위에 링크 추가
4. 칼럼이 3편 이상이 되면 첫 화면에 칼럼 칸과 메뉴를 다시 넣음
5. main에 올리면 1~2분 뒤 사이트에 반영됨

## 문의 양식
Web3Forms로 전송(넷리파이 무료 요금제는 문의 알림 메일이 안 됨). access_key는 index.html 문의 양식 안에 있음. 받는 메일 주소는 web3forms.com 대시보드에서 변경.

## 공개 전 확인
- 기본 비용(현재 300만원~), 개인정보 보관 기간(상담 종료 후 1년), 처리방침 시행일
- 도메인 sunnyjosa.com 연결됨(가비아). 칼럼 추가 시 sitemap.xml에도 주소 추가. 구글 서치콘솔·네이버 서치어드바이저 등록
