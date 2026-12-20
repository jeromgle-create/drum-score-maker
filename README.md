# 드럼 악보 메이커

드럼이 들어간 음악 파일을 브라우저 안에서 분석해 오선지 드럼 악보를 만드는 웹 앱입니다.

**실행: https://jeromgle-create.github.io/drum-score-maker/**

- MP3·WAV·M4A·OGG·FLAC 파일(최대 12분)을 끌어다 놓으면 템포와 드럼 타격을 찾아 악보를 그립니다.
- 마디를 눌러 고치고, 원곡과 겹쳐 들으며 확인할 수 있습니다.
- A4 PDF 다운로드, 인쇄, MIDI 내보내기를 지원합니다.
- 음악 파일은 서버로 전송되지 않고 사용자의 브라우저 안에서만 처리됩니다.

자동 채보 결과는 초안입니다. 4/4 박자와 16분음표 격자를 기준으로 하며, 셋잇단음표와 스윙은 지원하지 않습니다.

## 딥러닝 버전 (Windows)

PC에 설치해서 쓰는 버전입니다. 학습된 모델(ADTOF, Beat This!)로 드럼 타격과 박자를 찾고, 악보 화면은 웹 버전과 같습니다.

**[drum-score-maker-ai.zip 내려받기](https://github.com/jeromgle-create/drum-score-maker/releases/latest/download/drum-score-maker-ai.zip)** · [릴리스 설명](https://github.com/jeromgle-create/drum-score-maker/releases/latest)

1. [Python 3.12](https://www.python.org/downloads/)를 설치하고 ZIP 압축을 완전히 풉니다.
2. `setup.bat`을 한 번 실행합니다. 인터넷 연결과 약 1.5GB의 여유 공간이 필요합니다.
3. 음악 파일을 `run.bat` 위에 끌어다 놓습니다.

합성 드럼 음원으로만 시험했으며, 실제 노래에서의 정확도는 아직 확인하지 않았습니다.

## 라이선스

이 저장소의 코드는 [MIT](LICENSE) 라이선스입니다. 딥러닝 버전이 설치할 때 내려받는 모델에는 적용되지 않습니다. [Beat This!](https://github.com/CPJKU/beat_this)는 MIT이고, [ADTOF-pytorch](https://github.com/xavriley/ADTOF-pytorch)는 라이선스가 명시되어 있지 않습니다.
