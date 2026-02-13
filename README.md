# Model Visualizer Skills

Django 및 FastAPI/SQLAlchemy 프로젝트의 모델 관계를 인터랙티브 ER 다이어그램으로 시각화하는 Claude Code 스킬 모음입니다.

## 스킬 목록

| 스킬                             | 대상 프레임워크                 | 출력 파일             |
| -------------------------------- | ------------------------------- | --------------------- |
| `django-model-visualizer.skill`  | Django                          | `django-models.html`  |
| `fastapi-model-visualizer.skill` | FastAPI / SQLAlchemy / SQLModel | `fastapi-models.html` |

---

## django-model-visualizer

### 목적

Django 프로젝트의 `models.py` 파일들을 Python AST로 정적 분석하여 모델 간 관계(ForeignKey, OneToOneField, ManyToManyField)를 인터랙티브 ER 다이어그램 HTML로 생성합니다. 프로젝트를 실행하지 않고도 모델 구조를 시각적으로 파악할 수 있습니다.

### 지원하는 모델 패턴

- `models.Model`을 상속하는 클래스
- `AbstractUser`, `AbstractBaseUser` 상속 클래스
- Django 기본 필드 타입 (CharField, IntegerField, DateTimeField 등 30+ 종류)

### 지원하는 관계 타입

| 관계            | 연결선 색상 |
| --------------- | ----------- |
| ForeignKey      | 주황        |
| OneToOneField   | 보라        |
| ManyToManyField | 초록        |

### 시각화 기능

- **모델 카드**: 각 모델의 필드와 타입을 카드 형태로 표시
- **Force-directed 레이아웃**: 물리 시뮬레이션 기반 자동 배치, 드래그로 위치 조정
- **줌/팬**: 마우스 휠로 확대/축소, 드래그로 이동
- **모델 검색**: 사이드바에서 모델 이름 검색 및 포커스
- **툴팁**: 마우스 오버 시 파일 경로, on_delete 등 상세 정보 표시

### 사용법

#### Claude Code 스킬로 사용

`.skill` 파일을 Claude Code 스킬 디렉토리에 설치하면 자동으로 트리거됩니다.

**트리거 키워드**: "모델 관계 시각화", "ER 다이어그램", "Django 모델 구조"

#### 직접 실행

```bash
python ~/.claude/skills/django-model-visualizer/scripts/visualize.py <프로젝트_경로>
```

```bash
# 현재 디렉토리의 Django 프로젝트 시각화
python ~/.claude/skills/django-model-visualizer/scripts/visualize.py .
```

실행하면 `django-models.html` 파일이 생성되고 기본 브라우저에서 자동으로 열립니다.

---

## fastapi-model-visualizer

### 목적

FastAPI/SQLAlchemy 프로젝트의 Python 파일들을 AST로 정적 분석하여 모델 간 관계를 인터랙티브 ER 다이어그램 HTML로 생성합니다. Django 버전과 달리 SQLAlchemy의 다양한 모델 정의 패턴을 지원합니다.

### 지원하는 모델 패턴

| 패턴                       | 예시                                     |
| -------------------------- | ---------------------------------------- |
| SQLAlchemy DeclarativeBase | `Base = declarative_base()` 상속 클래스  |
| SQLModel                   | `SQLModel` 상속 클래스                   |
| Mapped 어노테이션          | `name: Mapped[str] = mapped_column(...)` |
| Classic Column             | `name = Column(String, ...)`             |

### 지원하는 관계 타입

| 관계       | 연결선 색상 | 감지 방식                     |
| ---------- | ----------- | ----------------------------- |
| ForeignKey | 주황        | `ForeignKey()` 컬럼           |
| OneToOne   | 보라        | `relationship(uselist=False)` |
| ManyToMany | 초록        | `secondary` 테이블 참조       |

### 시각화 기능

- **모델 카드**: 각 모델의 필드, 타입, 테이블명을 카드 형태로 표시
- **Sugiyama 레이아웃**: 레이어 기반 계층적 자동 배치, 드래그로 위치 조정
- **줌/팬**: 마우스 휠로 확대/축소, 드래그로 이동
- **모델 검색**: 사이드바에서 모델 이름 검색 및 포커스
- **엣지 하이라이팅**: 엣지/노드 호버 시 관련 연결 강조, 비관련 요소 dim 처리
- **툴팁**: 마우스 오버 시 파일 경로, 테이블명, 관계 상세 정보 표시

### 사용법

#### Claude Code 스킬로 사용

`.skill` 파일을 Claude Code 스킬 디렉토리에 설치하면 자동으로 트리거됩니다.

**트리거 키워드**: "모델 관계 시각화", "ER 다이어그램", "FastAPI 모델 구조", "SQLAlchemy 모델"

#### 직접 실행

```bash
python ~/.claude/skills/fastapi-model-visualizer/scripts/visualize.py <프로젝트_경로>
```

```bash
# 현재 디렉토리의 FastAPI 프로젝트 시각화
python ~/.claude/skills/fastapi-model-visualizer/scripts/visualize.py .
```

실행하면 `fastapi-models.html` 파일이 생성되고 기본 브라우저에서 자동으로 열립니다.

---

## 두 스킬의 비교

| 항목              | Django                               | FastAPI                              |
| ----------------- | ------------------------------------ | ------------------------------------ |
| 분석 대상         | `models.py` 파일                     | 모든 `.py` 파일                      |
| 모델 감지         | `models.Model` 상속                  | DeclarativeBase / SQLModel 상속      |
| 레이아웃 알고리즘 | Force-directed (물리 시뮬레이션)     | Sugiyama (계층적 레이어)             |
| 엣지 하이라이팅   | -                                    | 호버 시 관련 연결 강조               |
| 출력 파일         | `django-models.html`                 | `fastapi-models.html`                |
| 외부 의존성       | 없음 (Python 표준 라이브러리만 사용) | 없음 (Python 표준 라이브러리만 사용) |

## 기술 스택

- **분석 엔진**: Python `ast` 모듈 (정적 분석, 프로젝트 실행 불필요)
- **시각화**: D3.js 기반 인터랙티브 HTML (단일 파일, 외부 의존성 없음)
- **스킬 포맷**: `.skill` (ZIP 아카이브: `SKILL.md` + `scripts/visualize.py`)

## 스킬 파일 구조

`.skill` 파일은 **ZIP 아카이브**입니다 (확장자만 `.skill`). 내부 구조:

```
<스킬명>.skill (ZIP)
└── <스킬명>/
    ├── SKILL.md          # 메타데이터 (이름, 설명, 트리거 키워드)
    └── scripts/
        └── visualize.py  # 실행 스크립트
```

## 설치

`.skill` 파일을 `~/.claude/skills/` 디렉토리에 **압축 해제**하여 설치합니다:

```bash
# Django 스킬 설치
unzip django-model-visualizer.skill -d ~/.claude/skills/

# FastAPI 스킬 설치
unzip fastapi-model-visualizer.skill -d ~/.claude/skills/
```

설치 후 디렉토리 구조:

```
~/.claude/skills/
├── django-model-visualizer/
│   ├── SKILL.md
│   └── scripts/visualize.py
└── fastapi-model-visualizer/
    ├── SKILL.md
    └── scripts/visualize.py
```

또는 Claude Code에서 `/install-skill` 명령으로 설치할 수 있습니다.

## 요구사항

- Python 3.10+
- Claude Code (스킬 자동 트리거 사용 시)
