# ViewCore (공개판)

[English](README.md)

ViewCore는 Windows용 DICOM 영상 뷰어입니다. 2D X-ray, CT/MR 넘겨 보기와 시네, 3면 MPR, PACS 조회·받기, 다른 소프트웨어가 만든 결과(DICOM SEG·SR) 표시가 들어 있습니다.

> **진단용 아님.** ViewCore는 의료기기가 아니며 어느 나라의 인허가도 받지 않았습니다. 환자의 진단이나 치료에 쓰지 마십시오. 공개판은 영상, 내보낸 그림, 인쇄물에 이 표시를 늘 보입니다.

이 저장소는 ViewCore를 소개하는 곳이고, 공개판 설치 파일을 올리면 이곳의 Releases에 둡니다. 소스 코드는 여기에 없습니다([소스 코드](#소스-코드) 참고).

![ViewCore 시연: X-ray, 측정, CT 넘겨 보기, 3면 MPR, 분할 겹쳐 보기](img/demo.ko.gif)

약 94초, 소리 없음. 한국어 화면을 개발 PC에서 녹화했고 장면 사이는 이어 붙였습니다.

![ViewCore로 연 흉부 X-ray](img/xray.png)

![3면 MPR](img/mpr.png)

![다른 소프트웨어가 만든 분할을 CT 위에 겹친 화면](img/results-overlay.png)

셋째 그림의 색 도형은 시험용으로 만든 합성 분할(구와 상자)입니다. 의학적 의미가 없습니다. 화면 그림은 영어 화면으로 찍었고, 한국어·중국어 간체 화면도 있습니다.

## 내려받기

<!-- 공개판을 올리기 전까지 두는 줄. 올리면 이 줄을 지웁니다. -->
**아직 올린 파일이 없습니다.** 아래는 올린 뒤에 해당하는 안내입니다.

[Releases](../../releases)에서 설치 파일이나 ZIP을 받으십시오.

- Windows 10 22H2 이상, 64비트.
- 파일에 **코드 서명이 없습니다.** 내려받을 때 브라우저가, 처음 실행할 때 Windows SmartScreen이 경고를 띄웁니다. 실행하기 전에 파일의 SHA-256을 릴리스의 `SHA256SUMS.txt`와 견주십시오.

  ```powershell
  Get-FileHash .\ViewCore-public-0.1.0-setup.exe -Algorithm SHA256
  ```

- 설치 프로그램은 모든 사용자용(관리자)이나 나만 쓰는 설치(관리자 권한 불필요)를 고를 수 있습니다. ZIP은 설치 없이 실행됩니다.
- 제거하면 프로그램 파일만 지웁니다. 영상 저장소, 주석, 설정은 `%LOCALAPPDATA%\ViewCore`에 남습니다.

## 공개판은

- 무료이고 사용 기한이 없습니다. 라이선스 파일도 등록도 필요 없습니다.
- 기능은 표준판과 같습니다.
- 배포자에게 아무것도 보내지 않습니다(영상, 환자 정보, 사용 기록). 네트워크를 쓰는 것은 직접 등록한 PACS와의 DICOM 통신뿐입니다.
- 이용 조건은 설치 폴더의 `TERMS.ko.txt`에 있고 설치할 때 보입니다.

## 하는 일

- **표시**: W/L과 사전 설정, 확대·이동·회전·반전, 돋보기, 선명화, 1×1·1×2·2×2 배치, 검사 비교와 동기화.
- **측정과 주석**: 거리, 각도, Cobb 각, 심흉비, ROI, 화소 값, 길이 보정, 화살표 글. DICOM GSPS로 저장합니다.
- **CT/MR**: 넘겨 보기, 시네, 3면 MPR(참조선, 십자 도구, 두께 평균·MIP·MinIP).
- **파일**: 폴더, CD(DICOMDIR), ZIP, 로컬 검사 저장소, 태그 보기, PNG·JPEG 내보내기, 인쇄.
- **PACS**: C-ECHO, C-FIND, C-MOVE, C-GET, C-STORE(받기와 보내기).
- **다른 소프트웨어의 결과**: DICOM SEG 겹쳐 보기, DICOM SR(TID 1500) 측정값 목록. 보여 주기만 하고 검증하거나 분석하지 않습니다.
- **형식**: 비압축, JPEG 무손실, JPEG-LS, JPEG 2000, JPEG 기본·확장, RLE. 화면 언어는 영어·한국어·중국어 간체.
- **다른 프로그램에서 부르기**: `ViewCore.exe <경로>`, `ViewCore.exe --study-uid <UID>`, `viewcore://open?requestType=STUDY&studyUID=<UID>`.

## 측정값

개발 PC(Ryzen AI 5 330, 32GB, Windows 11)와 그 PC의 Hyper-V 가상 머신(Windows 10 22H2, 메모리 8GB 고정, 가상 CPU 4개, 소프트웨어 렌더링)에서 쟀습니다. **실물 저사양 PC에서 잰 값은 없습니다.**

| 항목 | 값 | 잰 곳과 횟수 |
| --- | --- | --- |
| X-ray W/L 끌기의 화면 간격 p95 | 17.1~26.2ms | 개발 PC, 24회 |
| CT 500장 넘겨 보기의 화면 간격 p95 | 30.3~30.5ms | 8GB VM, 합성 CT(512×512, 16비트), 9회 |
| 그 CT를 보는 동안 최대 프로세스 메모리 | 348~355MB | 8GB VM, 9회 |
| 3면 MPR 넘기기의 화면 간격 p95 | 30.2~30.5ms | 8GB VM, 같은 CT, 3회 |
| X-ray 검사 50건(150장, 751MB)을 차례로 열 때 최대 프로세스 메모리 | 574~582MB | 8GB VM, 9회 |

디코딩한 화소는 자동 시험에서 DCMTK의 결과와 견줍니다(회색 23건의 해시가 같음, 컬러 JPEG 10개는 모든 화소가 같음).

## 구조

```mermaid
flowchart TD
    App["ViewCore.App<br/>화면(Avalonia 12, .NET 10), 렌더 작업 스레드,<br/>측정·주석, 로컬 저장소, PACS"]
    Dicom["ViewCore.Dicom<br/>파일 읽기, 볼륨 기하, GSPS, SEG·SR<br/>(fo-dicom)"]
    Imaging["ViewCore.Imaging<br/>화소 메모리와 예산, 표시 변환, MPR 단면 추출"]
    Codecs["ViewCore.Codecs<br/>프레임 디코드(RLE는 C#)"]
    Native["네이티브 코덱 (C/C++)<br/>CharLS, OpenJPEG, libjpeg-turbo"]
    App --> Dicom
    App --> Imaging
    App --> Codecs
    Imaging --> Codecs
    Codecs --> Native
```

- 화면과 영상 코어 모두 C#입니다. 네이티브 코드는 영상 코덱뿐이고 C 런타임은 정적으로 링크합니다.
- 화소는 .NET 관리 힙에 올리지 않고 네이티브 메모리에 둡니다. 영상 메모리 예산(설치 메모리에 따라 1024~4096MB)을 넘으면 보고 있지 않은 영상부터 내립니다.
- 그리는 일은 앱이 소유한 작업 스레드가 하고, 뷰포트마다 최신 요청 하나만 처리합니다. 그리는 경로의 메모리 할당 0바이트를 측정 항목으로 둡니다.
- 하드웨어 그래픽 어댑터가 없으면 소프트웨어 렌더링으로 바뀝니다.
- 자동 시험은 단위 시험 843개(840개 통과, 3개는 실제 PACS가 있어야 도는 수동 시험이라 건너뜀)와 창을 띄우지 않고 화면을 누르는 시험 2개이고, 올릴 때마다 CI에서 돕니다(2026-12-10 기준).

## 하지 않는 것

볼륨 렌더링, 비스듬한 단면·곡면 MPR, DICOMweb, DICOM TLS, 워크리스트, 모니터 보정, 자체 영상 분석은 없습니다. IHE 프로파일 충족을 말하지 않습니다. 실제 병원 네트워크와 상용 PACS를 상대로는 시험하지 않았습니다.

## 만든 사람

ViewCore는 개인 개발자 한 사람이 만듭니다.

연락: 이 저장소의 [Issues](../../issues)에 글을 남겨 주십시오.

## 소스 코드

ViewCore는 판매하려고 만드는 제품이라 소스 코드를 공개하지 않습니다. 코드를 보고 싶으시면 연락해 주십시오. 화면을 함께 보며 설명해 드릴 수 있습니다.

## 이 페이지의 영상

X-ray와 CT 영상은 The Cancer Imaging Archive(TCIA)의 COVID-19-AR 모음(<https://doi.org/10.7937/tcia.2020.py71-5978>)에서 가져왔고 [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)에 따라 씁니다. 영상에 보이는 식별자는 그 모음의 비식별 처리된 식별자입니다. 화면 그림과 시연 영상은 영상에 뷰어의 창과 오버레이가 더해진 것입니다. 시연 영상의 분할도 시험용 합성 도형입니다.

타사 소프트웨어 고지는 설치 폴더의 `THIRD-PARTY-NOTICES.txt`에 있습니다.
