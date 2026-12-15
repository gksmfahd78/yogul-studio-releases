# 요굴스튜디오

게임을 플레이하면서 방송하고 녹화한 뒤 클립을 편집하는 Windows 앱입니다.

[Windows x64 설치 파일 다운로드](https://github.com/gksmfahd78/yogul-studio-releases/releases/latest/download/setup.exe) · [릴리스 내역](https://github.com/gksmfahd78/yogul-studio-releases/releases) · [요굴](https://yogul.kr/)

## 설치와 시작

1. Windows 11 x64에서 `setup.exe`를 실행합니다. 필수 실행 라이브러리는 설치 파일에 포함됩니다. WebView2가 없으면 Microsoft 설치 도우미를 실행합니다.
2. 인터넷에 연결한 상태에서 요굴 계정으로 로그인합니다. 계정이 없으면 [요굴](https://yogul.kr/)에서 가입하세요.
3. 첫 로그인 후 앱이 공식 모델 저장소에서 약 2.01 GB를 자동으로 내려받습니다. **나중에 받기**를 누르면 다운로드를 미룹니다. 준비되지 않은 AI 기능은 사용할 수 없습니다.
4. 장면에 소스를 추가하고 **전환**을 누릅니다. 오른쪽 방송·녹화 화면을 확인한 후 녹화를 시작하세요.

## 모델과 업데이트

- 문구 생성과 표시한 구간의 분석에 [Qwen3-VL 2B](https://huggingface.co/Qwen/Qwen3-VL-2B-Instruct-GGUF), 음성 인식에 [Whisper Small](https://huggingface.co/csukuangfj/sherpa-onnx-whisper-small) 및 [Silero VAD](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models), 음성 분리에 [Spleeter](https://huggingface.co/csukuangfj/sherpa-onnx-spleeter-2stems)를 사용합니다.
- 모델 추론은 PC에서 처리합니다. 생성된 문구와 편집 결과를 확인하고 사용하세요. 방송 문구에서 OpenAI를 직접 선택할 때는 별도 API 키가 필요합니다.
- 앱은 실행 시와 사용 중에 최신 버전과 로그인 상태를 확인합니다. 필수 업데이트를 거부하거나 버전 확인에 실패하면 사용할 수 없습니다. 설치 시 Windows 승인이 필요할 수 있습니다.
- 이 저장소는 Windows 배포 전용입니다. 업데이트 프로그램이 서명된 버전 정보와 설치 파일의 SHA-256을 확인합니다. 이 서명은 Windows 게시자 인증서와 별개입니다.
