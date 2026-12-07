# ProgrammingQC
Python notebook files used in "Learning Quantum Computing through Programming"

<img width="398" height="548" alt="Screenshot 2025-12-06 at 7 14 16 PM" src="https://github.com/user-attachments/assets/294e5edc-7932-4f26-8843-7dcf08147597" />

## 노트북 실행하기

### Google Colab에서 실행

아래 표나 각 노트북 맨 위의 **Open in Colab** 버튼을 누르면 Colab에서 바로 열립니다.
노트북의 첫 코드 셀이 Colab 환경을 감지해 필요한 패키지(`qiskit`, `qiskit-ibm-runtime`, `qiskit-aer`, `pylatexenc`, `matplotlib`)를 설치합니다.

| 노트북 | 내용 | Colab |
|---|---|---|
| [ch2.ipynb](ch2.ipynb) | 2장 프로그램으로 양자 회로 표현하기 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch2.ipynb) |
| [ch4_1deutsch.ipynb](ch4_1deutsch.ipynb) | 4.1 도이치 알고리즘 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch4_1deutsch.ipynb) |
| [ch4_2deutsch_jozsa.ipynb](ch4_2deutsch_jozsa.ipynb) | 4.3 도이치-조사 알고리즘 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch4_2deutsch_jozsa.ipynb) |
| [ch4_3bernstein_vaziran.ipynb](ch4_3bernstein_vaziran.ipynb) | 4.4 번스타인-바지라니 알고리즘 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch4_3bernstein_vaziran.ipynb) |
| [ch5_1grover.ipynb](ch5_1grover.ipynb) | 5장 그로버 알고리즘 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch5_1grover.ipynb) |
| [ch5_2lights.ipynb](ch5_2lights.ipynb) | 5장 불켜기 게임 (부록 A 포함) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch5_2lights.ipynb) |
| [ch6_1simon.ipynb](ch6_1simon.ipynb) | 6.1 사이먼 알고리즘 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch6_1simon.ipynb) |
| [ch6_2qft.ipynb](ch6_2qft.ipynb) | 6.2 양자 푸리에 변환 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch6_2qft.ipynb) |
| [ch6_3qpe.ipynb](ch6_3qpe.ipynb) | 6.3 양자 위상 추정 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch6_3qpe.ipynb) |
| [ch6_4shor.ipynb](ch6_4shor.ipynb) | 6.4 쇼어 알고리즘 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch6_4shor.ipynb) |
| [ch7_qec.ipynb](ch7_qec.ipynb) | 7장 양자 오류 정정 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ssuai/ProgrammingQC/blob/main/ch7_qec.ipynb) |

### 로컬에서 실행

로컬 환경에서는 첫 셀이 아무것도 설치하지 않으므로, 패키지를 미리 설치해야 합니다.

```bash
pip install qiskit qiskit-ibm-runtime qiskit-aer pylatexenc matplotlib jupyter
```

### 알려진 문제

Colab의 설치 셀은 버전을 고정하지 않으므로 항상 최신 Qiskit이 설치됩니다. 그래서 다음 부분은 동작이 다를 수 있습니다.

- **`ch2.ipynb`의 실제 IBM Quantum 하드웨어 셀**: 예전 IBM Quantum(`channel="ibm_quantum"`)은 종료되어, 최신 `qiskit-ibm-runtime`은 `"ibm_quantum_platform"` 채널만 받습니다. 노트북은 이 채널로 수정되어 있습니다.
  - 실행하려면 [IBM Quantum Platform](https://quantum.cloud.ibm.com)에서 API key를 발급받아 Colab Secret `IBM_QUANTUM_TOKEN`에 저장하세요(로컬에서는 같은 이름의 환경 변수). 설정 방법은 노트북의 해당 셀 바로 앞에 있습니다.
  - 교재에 나온 Job ID(`service.job('cvk9...')`)는 예전 플랫폼에서 만든 작업이라 새 플랫폼에서는 조회되지 않을 수 있습니다. 직접 실행한 작업의 Job ID로 바꿔 쓰세요.
  - 시뮬레이터(`qiskit-aer`) 셀은 계정 없이 실행됩니다. 실제 장비처럼 잡음이 섞인 결과는 `AerSimulator.from_backend(FakeSherbrooke())` 잡음 시뮬레이션 셀로 확인할 수 있습니다.
- **`python-dateutil` 충돌 경고**: Qiskit 설치 시 `python-dateutil`이 3.x로 올라가면 Colab에 기본 설치된 패키지(`google-cloud-bigquery`, `bigframes`, `holidays` 등)와 충돌한다는 pip 경고가 나옵니다. 그래서 설치 셀에서 `"python-dateutil<3"`으로 버전을 제한합니다.
- **`ch6_2qft.ipynb`, `ch6_3qpe.ipynb`, `ch6_4shor.ipynb`**: `qiskit.circuit.library.QFT` 클래스를 사용합니다. 최신 Qiskit에서는 지원 중단(deprecation) 경고가 표시될 수 있습니다.
