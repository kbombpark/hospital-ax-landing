# 1stCRM 랜딩 페이지 (디자이너용 안내)

## 보기
- 랜딩: https://kbombpark.github.io/hospital-ax-landing/
- 요금 안내: https://kbombpark.github.io/hospital-ax-landing/pricing.html

## 고치기 (설치할 것 없음, 브라우저에서 바로)
1. 이 저장소 화면에서 키보드 **`.`(마침표)**를 누르면 웹 편집기가 열립니다.
2. `index.html`(랜딩) 또는 `pricing.html`(요금 안내)을 열어 고칩니다.
3. 왼쪽 소스 컨트롤 아이콘 → 메시지 한 줄 적고 **Commit & Push**.
4. 1~2분 뒤 위 링크에 반영됩니다. (바로 안 보이면 Shift+새로고침)

간단한 수정은 파일을 열고 오른쪽 위 연필 아이콘으로 고친 뒤 **Commit changes**를 눌러도 됩니다.

## 이미지 넣기
- 저장소 화면 **Add file → Upload files**로 `img` 폴더에 올립니다.
- 점선 상자에 "IMG"로 표시된 `<div class="ph">…</div>`를 `<img src="img/파일이름.png" alt="설명">`으로 바꿉니다.

## 어디를 고치나
- 색·글꼴: 파일 맨 위 `:root { … }`의 변수(`--blue`, `--navy`, `--ink` 등). 다크 모드 값이 바로 아래에 따로 있습니다.
- 레이아웃: 같은 파일 `<style>` 안.

## 손대지 않는 것
- 문구·가격·주의 문구(VAT 별도, 계약서를 따름 등). 바꾸고 싶으면 담당자에게 알려 주세요.
- 맨 위 `noindex` 줄(지우면 검색에 노출됨).
- `<script>` 부분, `data-`로 시작하는 속성과 `id`(요금 계산·분납 팝업이 씀).
- `evidence.html`.
