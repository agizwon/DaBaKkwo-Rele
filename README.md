# MyPcTools : DaBaKkwo (다 바꿔)

PDF · 그림 · 스캔 · 사진을 **한글(HWPX · HWP) · 워드(DOCX) · 엑셀(XLSX) · 파워포인트(PPTX) · 글자 찾기 PDF** 로 바꾸고, 한글 · 워드 · 파워포인트 · 엑셀 문서끼리도 서로 바꾸는 Windows 프로그램입니다. MyPcTools 시리즈 2호.

📖 **설명서 (Manual)** : <https://agizwon.github.io/DaBaKkwo-Rele/>

## 버전 목록 (Versions)

버전을 누르면 그 판의 **내려받기 표**와 바뀐 점이 나옵니다. · Click a version to open its **download table** and changelog.

| 버전 (Version) | 날짜 (Date) | |
|---|---|---|
| [**0.1.6**](https://github.com/agizwon/DaBaKkwo-Rele/releases/tag/v0.1.6) | 2026-12-24 | **Latest** |
| [0.1.1](https://github.com/agizwon/DaBaKkwo-Rele/releases/tag/v0.1.1) | 2026-12-21 | |

---

## 안내

- 사용 환경 : Windows 10 · 11 (64비트)
- 받는 파일 : 포터블 ZIP(`DaBaKkwo_v…_win64.zip`) — 설치 없이 원하는 곳에 풀어 `DaBaKkwo.exe` 를 실행합니다. 처음 실행이 안 되면 같은 폴더의 `vc_redist.x64.exe` 를 한 번 설치해 주세요.
- 받을 때 막히면 : 로그인은 필요 없습니다. 코드 서명이 없어 브라우저가 경고를 띄우면 다운로드 목록에서 **유지 → 그래도 계속**(Edge) 또는 **계속**(Chrome)을 누르고, 실행할 때 "Windows의 PC 보호"가 나오면 **추가 정보 → 실행**을 누릅니다.
- 할 수 있는 것
  - PDF(글이 든 PDF · 스캔한 PDF) · 그림 파일(PNG · JPG · BMP · TIFF) · 사진을 한글 문서 · 워드 · 엑셀(표마다 시트, 칸 그대로) · 파워포인트(쪽마다 슬라이드) · 글자 찾기 PDF(그림 모습은 그대로, 찾기 · 복사가 되는 글자 층)로 바꿉니다.
  - **문서끼리 서로 바꾸기**(0.1.5) — 한글(HWP · HWPX) · 워드 · 파워포인트 · 엑셀 문서도 넣어 서로 바꿉니다. 그 프로그램이 PC 에 있어야 하며, HWP ↔ HWPX 는 한글이 바로 저장합니다(그 밖은 원본 프로그램이 그린 모습에서 다시 짜므로 스타일 · 각주 같은 문서 구조는 모양으로만 옮겨집니다).
  - 그림 속 글자를 PaddleOCR 한국어 모델로 읽습니다(프로그램에 들어 있음 — 인터넷을 쓰지 않음). 글자 인식은 틀릴 수 있으니 **검토 화면**(0.1.4 — 그림 · PDF 를 고르면 왼쪽 원본 · 오른쪽 인식한 글을 함께 보며 고침)에서 확인하고 고치세요. 고친 곳은 기억해 두었다가 다음 문서에서 같은 실수를 한 곳을 자동으로 고칩니다.
  - 변환할 때 나란히 보기 — 왼쪽에 원본, 오른쪽에 새로 만든 문서를 놓고 견줍니다.
  - HWP(옛 형식) 저장 · 한글로 미리 보기는 PC 에 한글 프로그램이 있어야 합니다. 나란히 보기의 오른쪽 그림은 그 형식의 프로그램(한글 · 워드 · 파워포인트 · 엑셀)이 있어야 그려집니다. 파일 만들기는 그 프로그램이 없어도 됩니다.
- 설명서 : 프로그램의 [도움말] 또는 F1 — 풀어 둔 폴더의 `help\index.html` 과 같습니다(화면 그림 포함). **웹에서 바로 보기 : <https://agizwon.github.io/DaBaKkwo-Rele/>**
- 인터넷 : 이 프로그램은 인터넷에 연결하지 않습니다.
- 버그 신고 · 개선 요청 : GitHub 계정이 있으면 이 저장소의 [Issues](../../issues/new/choose) 에 적어 주세요. 개인 정보나 회사 자료가 든 파일 · 화면은 올리지 마세요 — 누구나 볼 수 있습니다.
- 버전 : `주.부.수` (예: 0.1.1)

---

## English

DaBaKkwo ("change everything" in Korean) converts PDF, images, scans and photos into **Hangul (HWPX · HWP), Word (DOCX), Excel (XLSX), PowerPoint (PPTX) or searchable PDF** on Windows, and converts Hangul, Word, PowerPoint and Excel documents into each other (0.1.5 — the program for the source document must be installed). It is the second tool in the MyPcTools series.

- Download : click a version in the list at the top of this page.
- Requirements : 64-bit Windows 10 or 11
- File : portable ZIP (`DaBaKkwo_v…_win64.zip`) — unzip anywhere and run `DaBaKkwo.exe`, no install. If it does not start, run `vc_redist.x64.exe` in the same folder once.
- If the download is blocked : no sign-in is needed. The program is not code-signed yet, so when the browser warns, choose **Keep → Keep anyway** (Edge) or **Keep** (Chrome) in the downloads list, and **More info → Run anyway** when "Windows protected your PC" appears.
- What it does : converts text PDFs, scanned PDFs, image files (PNG · JPG · BMP · TIFF) and photos into Hangul documents, Word, Excel (one sheet per table, cell by cell), PowerPoint (one slide per page) or searchable PDF. Text in images is read with the built-in PaddleOCR Korean model (no internet). Recognition can be wrong — check and fix it in the Fix screen. Saving as HWP needs the Hangul program on the PC.
- Manual : Help or F1 inside the program (`help\index.html` in the unzipped folder, Korean with English terms and screenshots). **Read it on the web : <https://agizwon.github.io/DaBaKkwo-Rele/>**
- Internet : the program does not connect to the internet.
- Bug reports and requests : with a GitHub account, write in this repository's [Issues](../../issues/new/choose). Please do not post personal or company information — this page is public.
- Version : `major.minor.patch` (for example 0.1.1)
