---

## 사전 요구사항

1. **Python 3.8 이상 설치**
2. **가상환경 설정 권장**

    ```bash
    python -m venv .venv
    source .venv/bin/activate    # macOS/Linux
    .venv\\Scripts\\activate       # Windows
    
    ```


---

## 설치 방법

1. GitHub 저장소를 클론

    ```bash
    git clone https://github.com/사용자명/resume-auto-generator.git
    cd resume-auto-generator
    ```

2. 가상환경 활성화 및 의존성 설치

    ```bash
    
    python -m venv .veurce .venv/bin/activate    # macOS/Linux
    .venv\Scripts\activate       # Windows
    
    pip install --upgrade pip
    pip install -r requirements.txt
    ```


---

## 설정

1. **환경 변수 설정 (선택 사항)**
    - PDF 엔진 경로, 템플릿 디렉토리 경로 등을 `.env` 파일에 정의하세요.
    - 예시 (`.env`):

        ```
        GEMINI_API_KEY="YOUR_API_KEY"
        ```

---

## 사용 방법

### 서버 실행 방법 (FastAPI)

1. 서버 실행

    ```bash
    uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
    ```

2. 브라우저에서 접속

    ```bash
    http://localhost:8000/docs
    ```

   또는

    ```
    http://localhost:8000/redoc
    ```


---

## 샘플 입력 및 출력

- **JSON 예시 (`data/profile.json`)**

    ```json
    {
      "personal_info": {
        "name": "김예찬",
        "email": "yechan.kim@example.com",
        "phone": "+82-10-1234-5678",
        "address": "서울시 관악구"
      },
      "education": [
        {
          "institution": "중앙대학교",
          "degree": "학사",
          "major": "소프트웨어학부",
          "start_date": "2019-03",
          "end_date": "2023-02"
        },
        {
          "institution": "Ohio State University",
          "degree": "학사",
          "major": "Landscape Architecture",
          "start_date": "2018-08",
          "end_date": "2022-05"
        }
      ],
      "experience": [
        {
          "company": "ABC Tech",
          "position": "소프트웨어 엔지니어 인턴",
          "start_date": "2024-07",
          "end_date": "2024-08",
          "details": [
            "FastAPI 기반 RESTful API 개발",
            "Docker를 활용한 컨테이너 배포",
            "CI/CD 파이프라인 설정 및 관리"
          ]
        }
      ],
      "skills": ["Python", "FastAPI", "Docker", "Git", "HTML/CSS"],
      "projects": [
        {
          "title": "Resume Auto-Generator",
          "description": "구조화된 데이터를 기반으로 이력서를 자동 생성하는 툴 개발",
          "technologies": ["FastAPI", "Jinja2"]
        }
      ]
    }
    
    ```


---

## 프로젝트 구조

```
resume-auto-generator/
├── app/
│   ├── main.py              # FastAPI 엔트리포인트
│   ├── schemas.py           # Pydantic 모델 정의 (입력 데이터 구조)
│   ├── generator.py         # 템플릿 렌더링 및 PDF/HTML 변환 로직
│   └── utils.py             # 공통 유틸리티 함수 모음
├── cli/
│   ├── __init__.py
│   └── commands.py          # Typer를 이용한 CLI 명령어 정의
├── templates/
│   ├── default/             # 기본 템플릿 폴더
│   │   ├── resume.html.jinja
│   │   └── styles.css
│   └── custom/              # 사용자 정의 템플릿 예시
│       ├── resume.html.jinja
│       └── styles.css
├── data/                    # 샘플 입력 파일 (JSON/YAML)
│   ├── profile.json
│   └── profile.yaml
├── output/                  # 생성된 이력서 결과물 저장 디렉토리
├── requirements.txt         # Python 패키지 의존성 목록
├── README.md                # 이 문서
└── .env.example             # 환경 변수 예시 파일

```
