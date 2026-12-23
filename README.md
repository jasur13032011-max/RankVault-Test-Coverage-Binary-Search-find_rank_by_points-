# RankVault-Test-Coverage-Binary-Search-find_rank_by_points-
**RankVault** loyihasida ballar bo‘yicha kamayish tartibida saralangan ro‘yxatdan `O(log n)` tezlikda o‘rin (`1`-indeksli rank) topuvchi `find_rank_by_points()` funksiyasini binary search (`low <= high`) bilan yozish, uni `GET /rank/<user_id>` endpoint’iga ulash va `pytest-cov` bilan chekka holatlarni tekshirish tartibi.

---

### 1. `app/ranking.py` — `find_rank_by_points()` (`O(log n)`)

Ro‘yxat `points` bo‘yicha **kamayish tartibida** (`[900, 700, 500, 200]`) saralangan deb olinadi. `low <= high` sharti bilan binary search bajarilib, topilsa `mid + 1` (`1`-dan boshlanadigan o‘rin), topilmasa `None` qaytariladi.

```python
# app/ranking.py
from collections.abc import Sequence


def find_rank_by_points(sorted_points: Sequence[int], target_points: int) -> int | None:
    """Return 1-based rank for target_points in a descending-sorted points sequence in O(log n)."""
    low = 0
    high = len(sorted_points) - 1

    while low <= high:
        mid = low + (high - low) // 2
        mid_points = sorted_points[mid]

        if mid_points == target_points:
            return mid + 1
        if mid_points < target_points:
            high = mid - 1
        else:
            low = mid + 1

    return None

```

---

### 2. `GET /rank/<user_id>` — `find_rank_by_points()` orqali o‘rinni aniqlash

Chiziqli (`O(n)`) qidiruv o‘rniga ballar ro‘yxati kamayish tartibida olinadi va `find_rank_by_points()` chaqiriladi:

```python
# app/routes.py
from flask import Blueprint, jsonify
from .models import Score, db
from .ranking import find_rank_by_points

scores_bp = Blueprint("scores", __name__)


@scores_bp.get("/rank/<int:user_id>")
def get_rank_by_user_id(user_id: int):
    target_score = db.session.get(Score, user_id)
    if target_score is None:
        return jsonify({"error": "user not found"}), 404

    ordered_scores = Score.query.order_by(Score.points.desc(), Score.id.asc()).all()
    sorted_points = [item.points for item in ordered_scores]

    rank = find_rank_by_points(sorted_points, target_score.points)
    if rank is None:
        return jsonify({"error": "rank not found"}), 404

    return jsonify(
        {
            "user_id": target_score.id,
            "player": target_score.player,
            "points": target_score.points,
            "rank": rank,
        }
    ), 200

```

> Eslatma: `requirements.txt` fayliga `pytest-cov` paketini ham qo‘shib qo‘ying (`pytest-cov==6.0.0`).

---

### 3. `tests/test_ranking.py` — Chekka holatlar bo‘yicha alohida testlar

Faqat coverage foiziga tayanmasdan, bo‘sh ro‘yxat, bitta elementli ro‘yxat (topilgan va topilmagan), o‘rtadagi element hamda `GET /rank/<user_id>` uchun alohida testlar:

```python
# tests/test_ranking.py
from app.ranking import find_rank_by_points


def test_find_rank_by_points_empty_list():
    assert find_rank_by_points([], 100) is None


def test_find_rank_by_points_single_element_found():
    assert find_rank_by_points([250], 250) == 1


def test_find_rank_by_points_single_element_not_found():
    assert find_rank_by_points([250], 999) is None


def test_find_rank_by_points_middle_element():
    points = [900, 700, 500, 300, 100]
    assert find_rank_by_points(points, 500) == 3


def test_get_rank_by_user_id_endpoint(client):
    client.post("/scores", json={"player": "ali", "points": 800})
    malika = client.post("/scores", json={"player": "malika", "points": 500}).get_json()
    client.post("/scores", json={"player": "jasur", "points": 200})

    res = client.get(f"/rank/{malika['id']}")
    assert res.status_code == 200
    assert res.get_json() == {
        "user_id": malika["id"],
        "player": "malika",
        "points": 500,
        "rank": 2,
    }


def test_get_rank_by_user_id_not_found_returns_404(client):
    res = client.get("/rank/999999")
    assert res.status_code == 404
    assert res.get_json() == {"error": "user not found"}

```

---

### 4. Coverage hisobotini olish

```bash
pytest --cov=app --cov-report=term-missing

```

`--cov-report=term-missing` har bir fayldagi foiz bilan birga o‘tilmagan satr raqamlarini ham ko‘rsatadi — bu `low <= high` shartining ikkala tarmog‘i (`mid_points < target_points` va `mid_points > target_points`) ham haqiqatda ishlaganini tekshirishga yordam beradi.
**RankVault** `find_rank_by_points()` funksiyasini `sorted_points` (ballar kamayish tartibida) ro‘yxatida bir xil ballar takrorlanganda **eng birinchi (`eng yuqori` / eng kichik indeksli)** o‘rinni (`1`-indeksli `rank`) topadigan qilib o‘zgartirish tartibi.

---

### 1. `app/ranking.py` — Eng birinchi mos keluvchi pozitsiyani topuvchi Binary Search

`mid_points == target_points` topilganda darhol qaytish o‘rniga, `best_index = mid` deb saqlanadi va chaproqda (`high = mid - 1`) yana `target_points` bormi-yo‘qligi tekshiriladi. Shunda `O(log n)` murakkablik saqlangan holda eng chapdagi (`eng birinchi`) kirish topiladi:

```python
# app/ranking.py
from collections.abc import Sequence


def find_rank_by_points(sorted_points: Sequence[int], target_points: int) -> int | None:
    """Return the highest (first/1-based) rank for target_points in descending-sorted points."""
    low = 0
    high = len(sorted_points) - 1
    best_index: int | None = None

    while low <= high:
        mid = low + (high - low) // 2
        mid_points = sorted_points[mid]

        if mid_points == target_points:
            best_index = mid
            high = mid - 1
        elif mid_points < target_points:
            high = mid - 1
        else:
            low = mid + 1

    return best_index + 1 if best_index is not None else None

```

---

### 2. `tests/test_ranking.py` — Takroriy ballar uchun testlar

Bir xil ballar ketma-ket kelganda eng birinchi (`1`-indeksli) o‘rin qaytishini va barcha elementlar bir xil ballga ega bo‘lganda `1` qaytishini tekshiruvchi testlar:

```python
# tests/test_ranking.py (davomi)
from app.ranking import find_rank_by_points


def test_find_rank_by_points_duplicate_scores_returns_first_rank():
    # [900(r1), 500(r2), 500(r3), 500(r4), 200(r5)]
    points = [900, 500, 500, 500, 200]
    assert find_rank_by_points(points, 500) == 2


def test_find_rank_by_points_all_equal_returns_rank_one():
    points = [400, 400, 400, 400]
    assert find_rank_by_points(points, 400) == 1

```

---

### 3. Test va coverage tekshiruvi

```bash
pytest --cov=app --cov-report=term-missing -v

```
**RankVault** `GET /rank/<int:user_id>` endpoint’ini avvalgi `find_rank_by_points()` (bir xil ballarda eng birinchi / eng yuqori o‘rinni topuvchi binary search) bilan to‘liq bog‘lash va takroriy ballar holatini testlash tartibi.

---

### 1. `app/routes.py` — `GET /rank/<int:user_id>` endpoint’i

Endpoint ballarni kamayish tartibida (`Score.points.desc(), Score.id.asc()`) oladi va `find_rank_by_points()` orqali foydalanuvchi ballining **eng birinchi (`1`-indeksli)** o‘rnini qaytaradi:

```python
# app/routes.py
from flask import Blueprint, jsonify
from .models import Score, db
from .ranking import find_rank_by_points

scores_bp = Blueprint("scores", __name__)


@scores_bp.get("/rank/<int:user_id>")
def get_rank_by_user_id(user_id: int):
    target_score = db.session.get(Score, user_id)
    if target_score is None:
        return jsonify({"error": "user not found"}), 404

    ordered_scores = Score.query.order_by(Score.points.desc(), Score.id.asc()).all()
    sorted_points = [item.points for item in ordered_scores]

    rank = find_rank_by_points(sorted_points, target_score.points)
    if rank is None:
        return jsonify({"error": "rank not found"}), 404

    return jsonify(
        {
            "user_id": target_score.id,
            "player": target_score.player,
            "points": target_score.points,
            "rank": rank,
        }
    ), 200

```

---

### 2. `tests/test_ranking.py` — Takroriy ballar bo‘yicha endpoint testi

Ikki foydalanuvchi bir xil ballga (`500`) ega bo‘lganda `GET /rank/<user_id>` ikkalasi uchun ham eng birinchi (`rank=2`) o‘rinni qaytarishini tekshiruvchi test:

```python
# tests/test_ranking.py (davomi)


def test_get_rank_by_user_id_with_tied_points_returns_highest_rank(client):
    client.post("/scores", json={"player": "sardor", "points": 900})
    first_tied = client.post("/scores", json={"player": "ali", "points": 500}).get_json()
    second_tied = client.post("/scores", json={"player": "malika", "points": 500}).get_json()
    client.post("/scores", json={"player": "jasur", "points": 200})

    res_first = client.get(f"/rank/{first_tied['id']}")
    res_second = client.get(f"/rank/{second_tied['id']}")

    assert res_first.status_code == 200
    assert res_second.status_code == 200
    assert res_first.get_json()["rank"] == 2
    assert res_second.get_json()["rank"] == 2

```

---

### 3. Test va coverage tekshiruvi

```bash
pytest --cov=app --cov-report=term-missing -v

```
**RankVault** loyihasida `pytest.ini` fayli orqali har `pytest` ishga tushganda kod qoplamasi (`coverage`) kamida **90%** bo‘lishini majburiy tekshirish (`--cov-fail-under=90`) tartibi.

---

### 1. `pytest.ini` sozlamasi

`addopts` qatoriga `--cov=app`, `--cov-report=term-missing` va `--cov-fail-under=90` parametrlarini qo‘shing:

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_functions = test_*
addopts = -v --cov=app --cov-report=term-missing --cov-fail-under=90

```

* `--cov=app` — `app/` katalogidagi kod qoplamasini o‘lchaydi.
* `--cov-report=term-missing` — terminalda qoplama foizini va tekshirilmagan satr raqamlarini ko‘rsatadi.
* `--cov-fail-under=90` — umumiy qoplama `90%` dan past bo‘lsa, `pytest` ni xatolik (`exit code 1`) bilan yakunlaydi.

---

### 2. Ishga tushirish va tekshirish

Endi shunchaki `pytest` deb yozishning o‘zi ham qoplama hisobotini chiqaradi va `90%` chegarani tekshiradi:

```bash
pytest

```

Agar qoplama `90%` dan kam bo‘lsa, yakunda quyidagiga o‘xshash xabar chiqadi va test jarayoni muvaffaqiyatsiz tugaydi:

```text
FAIL Required test coverage of 90% not reached. Total coverage: 84.50%

```

---

### 3. Qo‘shimcha: `.coveragerc` orqali keraksiz fayllarni istisno qilish (ixtiyoriy)

Agar `app/__init__.py` kabi kichik fayllar hisob-kitobni chalg‘itmasligini istasangiz, ildizda `.coveragerc` fayli yaratish mumkin:

```ini
[run]
source = app
omit =
    app/__init__.py

[report]
fail_under = 90
show_missing = True

```
**RankVault** loyihasi uchun GitHub Actions CI workflow (`.github/workflows/ci.yml`) faylida PostgreSQL servisini ko‘tarish, bog‘liqliklarni o‘rnatish hamda `pytest` va `--cov-fail-under=90` bilan testlarni avtomatik tekshirish tartibi.

---

### 1. `.github/workflows/ci.yml` konfiguratsiyasi

Har `push` va `pull_request` da `postgres:16` servisi ishga tushadi, tayyor bo‘lishi (`pg_isready`) kutiladi va test bazasi (`rankvault_test`) bilan `pytest --cov=app --cov-report=term-missing --cov-fail-under=90` ishga tushadi:

```yaml
name: RankVault CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:
  test:
    runs-on: ubuntu-latest

    env:
      FLASK_ENV: testing
      DATABASE_URL: postgresql+psycopg://rankvault:rankvault@localhost:5432/rankvault
      TEST_DATABASE_URL: postgresql+psycopg://rankvault:rankvault@localhost:5432/rankvault_test

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: rankvault
          POSTGRES_PASSWORD: rankvault
          POSTGRES_DB: rankvault
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Create test database
        env:
          PGPASSWORD: rankvault
        run: |
          psql -h localhost -p 5432 -U rankvault -d postgres \
            -c "CREATE DATABASE rankvault_test;"

      - name: Run pytest with coverage threshold
        run: |
          pytest --cov=app --cov-report=term-missing --cov-fail-under=90

```

---

### 2. Muhim tafsilotlar

* **`services.postgres` healthcheck:** `pg_isready` testlar boshlanishidan oldin PostgreSQL porti (`5432`) qabul qilishga tayyorligini kafolatlaydi.
* **Alohida `rankvault_test` bazasi:** `CREATE DATABASE rankvault_test;` bosqichi `TEST_DATABASE_URL` uchun alohida test bazasini yaratadi, shunda `clean_tables` fixture testlar orasida jadvalni tozalaganda asosiy baza bilan aralashmaydi.
* **`--cov-fail-under=90`:** Umumiy qoplama `90%` dan past bo‘lsa, GitHub Actions job `exit code 1` bilan to‘xtaydi va PR/commit tekshiruvida qizil belgi ko‘rsatadi.
* ****RankVault** GitHub Actions CI workflow (`.github/workflows/ci.yml`) fayliga `pytest` va `--cov-fail-under=90` oldidan kod sifatini tekshiruvchi **linter** (`ruff`) bosqichini qo‘shish tartibi.

---

### 1. `requirements-dev.txt` (yoki `requirements.txt`) ga `ruff` qo‘shing

```text
ruff>=0.8.0
pytest
pytest-cov

```

---

### 2. `.github/workflows/ci.yml` ga Lint bosqichini qo‘shing

`Install dependencies` dan so‘ng `Run linter (ruff)` bosqichini kiriting. Kod uslubi yoki import/foydalanilmagan o‘zgaruvchi xatolari bo‘lsa, testlar boshlanmasdanoq CI darhol to‘xtaydi:

```yaml
name: RankVault CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:
  test:
    runs-on: ubuntu-latest

    env:
      FLASK_ENV: testing
      DATABASE_URL: postgresql+psycopg://rankvault:rankvault@localhost:5432/rankvault
      TEST_DATABASE_URL: postgresql+psycopg://rankvault:rankvault@localhost:5432/rankvault_test

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: rankvault
          POSTGRES_PASSWORD: rankvault
          POSTGRES_DB: rankvault
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run linter (ruff)
        run: |
          ruff check .
          ruff format --check .

      - name: Create test database
        env:
          PGPASSWORD: rankvault
        run: |
          psql -h localhost -p 5432 -U rankvault -d postgres \
            -c "CREATE DATABASE rankvault_test;"

      - name: Run pytest with coverage threshold
        run: |
          pytest --cov=app --cov-report=term-missing --cov-fail-under=90

```

---

### 3. Qo‘shimcha: `pyproject.toml` da `ruff` qoidalarini belgilash

Loyiha ildizida `pyproject.toml` orqali tekshiriladigan qator uzunligi va qoidalarni aniq ko‘rsatish mumkin:

```toml
[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP"]

```**RankVault** GitHub Actions CI workflow (`.github/workflows/ci.yml`) fayliga `test` (linter + PostgreSQL + `pytest --cov-fail-under=90`) muvaffaqiyatli o‘tgandan keyin Docker image’ni build qilib tekshiruvchi `docker-build` job’ini qo‘shish tartibi.

---

### 1. `.github/workflows/ci.yml` ga `docker-build` job’ini qo‘shing

`test` job’i yakunlangach (`needs: test`), `docker/setup-buildx-action` va `docker/build-push-action` (push qilmasdan, faqat build tekshiruvi bilan `push: false` va GitHub Actions build cache bilan) Docker image’ni yig‘ib sinaydi:

```yaml
name: RankVault CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:
  test:
    runs-on: ubuntu-latest

    env:
      FLASK_ENV: testing
      DATABASE_URL: postgresql+psycopg://rankvault:rankvault@localhost:5432/rankvault
      TEST_DATABASE_URL: postgresql+psycopg://rankvault:rankvault@localhost:5432/rankvault_test

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: rankvault
          POSTGRES_PASSWORD: rankvault
          POSTGRES_DB: rankvault
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run linter (ruff)
        run: |
          ruff check .
          ruff format --check .

      - name: Create test database
        env:
          PGPASSWORD: rankvault
        run: |
          psql -h localhost -p 5432 -U rankvault -d postgres \
            -c "CREATE DATABASE rankvault_test;"

      - name: Run pytest with coverage threshold
        run: |
          pytest --cov=app --cov-report=term-missing --cov-fail-under=90

  docker-build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          tags: rankvault:ci-${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

```

---

### 2. Nima uchun bu yondashuv qulay?

* **`needs: test`:** Avval linter va test/coverage tekshiruvlari o‘tadi; xato bo‘lsa, Docker build uchun resurs sarflanmaydi.
* **`push: false`:** Har bir commit yoki PR’da registry’ga ortiqcha image yuklamasdan, `Dockerfile` yig‘ilishini (`build`) to‘liq tekshiradi.
* **`cache-from` / `cache-to: type=gha`:** GitHub Actions keshidan foydalanib, keyingi build’larni tezlashtiradi.**RankVault** GitHub Actions CI workflow (`.github/workflows/ci.yml`) faylida `docker-build` bosqichida image yuklangach (`load: true`), konteynerni vaqtinchalik ishga tushirib `/health` endpoint’iga so‘rov yuborish va test yakunida konteynerni avtomatik tozalash (`if: always()`) tartibi.

---

### 1. `.github/workflows/ci.yml` — Image yuklash va `/health` smoke-test bosqichi

`docker-build` job’ida `load: true` qo‘shiladi, so‘ng konteyner `5000` (yoki `8000`) portda ko‘tarilib `/health` javobi `200` ekanligi tekshiriladi. `if: always()` esa tekshiruv muvaffaqiyatli yoki xato bo‘lishidan qat’i nazar konteynerni to‘xtatib o‘chiradi va loglarni ko‘rsatadi:

```yaml
  docker-build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build and load Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          load: true
          tags: rankvault:ci-${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Start container and verify /health endpoint
        env:
          IMAGE_TAG: rankvault:ci-${{ github.sha }}
          DATABASE_URL: sqlite:////tmp/rankvault_smoke.db
          FLASK_ENV: production
        run: |
          docker run -d --name rankvault-smoke \
            -p 8000:8000 \
            -e DATABASE_URL="$DATABASE_URL" \
            -e FLASK_ENV="$FLASK_ENV" \
            "$IMAGE_TAG"

          for i in $(seq 1 30); do
            if curl -fsS http://127.0.0.1:8000/health >/dev/null; then
              echo "/health endpoint responded with 200 OK"
              curl -fsS http://127.0.0.1:8000/health
              exit 0
            fi
            sleep 1
          done

          echo "Timed out waiting for /health endpoint"
          exit 1

      - name: Show container logs and clean up
        if: always()
        run: |
          docker logs rankvault-smoke || true
          docker rm -f rankvault-smoke || true

```

---

### 2. Muhim tafsilotlar

* **`load: true`:** Build qilingan image’ni lokal Docker daemon’ga yuklaydi, aks holda `docker run` uni topa olmaydi.
* **Retry loop (`seq 1 30`):** Gunicorn / Flask start olguncha `30` soniyagacha kutib, `/health` tayyor bo‘lishi bilan darhol davom etadi.
* **Xavfsiz tozalash (`if: always()`):** `/health` tekshiruvi yiqilsa ham `docker logs` chiqadi va `rankvault-smoke` konteyneri o‘chiriladi.**RankVault** Flask ilovasiga PostgreSQL/SQLAlchemy bazasiga ulanishni haqiqatda tekshiruvchi `GET /health` endpoint’ini qo‘shish va uni `pytest` bilan sinash tartibi. Baza ishlayotgan bo‘lsa `200 OK` (`{"status": "ok", "database": "connected"}`), ulanishda xato bo‘lsa esa `503 Service Unavailable` (`{"status": "error", "database": "disconnected"}`) qaytariladi.

---

### 1. `GET /health` endpoint’ini qo‘shish (`app/routes.py`)

SQLAlchemy orqali oddiy `SELECT 1` so‘rovini (`db.session.execute(text("SELECT 1"))`) yuborib, baza javob berayotganini tasdiqlang:

```python
# app/routes.py
from flask import Blueprint, jsonify
from sqlalchemy import text
from sqlalchemy.exc import SQLAlchemyError
from .models import db

health_bp = Blueprint("health", __name__)


@health_bp.get("/health")
def healthcheck():
    try:
        db.session.execute(text("SELECT 1"))
    except SQLAlchemyError:
        db.session.rollback()
        return jsonify({"status": "error", "database": "disconnected"}), 503

    return jsonify({"status": "ok", "database": "connected"}), 200

```

Ilovani yaratish funksiyasida (`app/__init__.py`) `health_bp` ni ro‘yxatdan o‘tkazing:

```python
# app/__init__.py (create_app ichida)
from .routes import health_bp, scores_bp

app.register_blueprint(health_bp)
app.register_blueprint(scores_bp)

```

---

### 2. `pytest` testlarini yozish (`tests/test_health.py`)

Baza ishlayotgan holat (`200 OK`) va baza ulanishida xato yuz bergan holat (`503 Service Unavailable`, `monkeypatch` orqali `db.session.execute` xato chiqarganda) uchun alohida testlar:

```python
# tests/test_health.py
from sqlalchemy.exc import OperationalError
from app.models import db


def test_health_returns_200_when_db_connected(client):
    res = client.get("/health")

    assert res.status_code == 200
    assert res.get_json() == {
        "status": "ok",
        "database": "connected",
    }


def test_health_returns_503_when_db_disconnected(client, monkeypatch):
    def _failing_execute(*args, **kwargs):
        raise OperationalError("SELECT 1", {}, Exception("connection refused"))

    monkeypatch.setattr(db.session, "execute", _failing_execute)

    res = client.get("/health")

    assert res.status_code == 503
    assert res.get_json() == {
        "status": "error",
        "database": "disconnected",
    }

```

---

### 3. Testlarni ishga tushirish

```bash
pytest tests/test_health.py

```**RankVault** Flask API ilovasini **Gunicorn** WSGI serveri, **non-root foydalanuvchi** (`rankvault`) va **multi-stage** build bilan production’ga tayyor `Dockerfile` ko‘rinishida yig‘ish tartibi.

---

### 1. `Dockerfile` (Multi-stage + non-root + Gunicorn)

Birinchi bosqich (`builder`) virtual muhitda bog‘liqliklarni o‘rnatadi, ikkinchi bosqich (`runtime`) esa faqat kerakli fayllarni va `non-root` foydalanuvchini ishlatadi:

```dockerfile
FROM python:3.12-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /build

COPY requirements.txt .
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --upgrade pip \
    && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt gunicorn


FROM python:3.12-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH" \
    FLASK_ENV=production \
    PORT=8000 \
    GUNICORN_WORKERS=2 \
    GUNICORN_THREADS=4 \
    GUNICORN_TIMEOUT=30

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --system --gid 10001 rankvault \
    && useradd --system --uid 10001 --gid 10001 --home-dir /app --shell /usr/sbin/nologin rankvault

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=rankvault:rankvault app ./app

USER rankvault

EXPOSE 8000

HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -fsS "http://127.0.0.1:${PORT}/health" >/dev/null || exit 1

CMD ["sh", "-c", "exec gunicorn --bind 0.0.0.0:${PORT} --workers ${GUNICORN_WORKERS} --threads ${GUNICORN_THREADS} --timeout ${GUNICORN_TIMEOUT} --access-logfile - --error-logfile - 'app:create_app()'"]

```

---

### 2. `.dockerignore` fayli

Build kontekstiga testlar, Git tarixi va kesh fayllari kirmasligi uchun loyiha ildiziga `.dockerignore` qo‘shing:

```gitignore
.git
.github
.pytest_cache
.coverage
__pycache__/
*.pyc
*.pyo
*.db
*.sqlite3
tests/
venv/
.venv/
.env*

```

---

### 3. Muhim production tafsilotlari

* **Non-root foydalanuvchi (`uid 10001`):** Konteyner ichidagi jarayon `rankvault` foydalanuvchisi bilan ishlaydi; bu konteyner buzilgan taqdirda host tizimiga `root` huquqi bilan chiqish xavfini kamaytiradi.
* **Gunicorn (`app:create_app()`):** Flask’ning `app.run()` development serveri o‘rniga production WSGI server ishlaydi; `exec` orqali `SIGTERM` signallari to‘g‘ridan-to‘g‘ri Gunicorn master jarayoniga yetib boradi.
* **Worker soni:** `GUNICORN_WORKERS` ni `(2 * CPU_cores) + 1` qoidasiga moslab, masalan `2` yoki `4` qilib sozlash tavsiya etiladi.
* **RankVault** loyihasi uchun **PostgreSQL 16** (`db`), **Gunicorn** asosidagi Flask API (`api`) hamda ixtiyoriy test bazasi (`rankvault_test`) initsializatsiyasini birlashtirgan `docker-compose.yml` konfiguratsiyasi.

---

### 1. `docker-compose.yml` konfiguratsiyasi

`db` servisi `healthcheck` (`pg_isready`) orqali tayyor bo‘lgach, `api` servisi `depends_on` sharti bilan ishga tushadi. Ma’lumotlar doimiy saqlanishi uchun `pgdata` named volume ishlatiladi:

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: rankvault-db
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-rankvault}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-rankvault_secret}
      POSTGRES_DB: ${POSTGRES_DB:-rankvault}
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./docker/init-test-db.sql:/docker-entrypoint-initdb.d/init-test-db.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-rankvault} -d $${POSTGRES_DB:-rankvault}"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 5s
    restart: unless-stopped

  api:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: rankvault-api
    environment:
      FLASK_ENV: production
      PORT: "8000"
      GUNICORN_WORKERS: ${GUNICORN_WORKERS:-2}
      GUNICORN_THREADS: ${GUNICORN_THREADS:-4}
      GUNICORN_TIMEOUT: ${GUNICORN_TIMEOUT:-30}
      DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-rankvault}:${POSTGRES_PASSWORD:-rankvault_secret}@db:5432/${POSTGRES_DB:-rankvault}
      TEST_DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-rankvault}:${POSTGRES_PASSWORD:-rankvault_secret}@db:5432/${POSTGRES_TEST_DB:-rankvault_test}
    ports:
      - "${API_PORT:-8000}:8000"
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

volumes:
  pgdata:

```

---

### 2. Test bazasini avtomatik yaratish (`docker/init-test-db.sql`)

Konteyner birinchi marta ishga tushganda `rankvault_test` bazasini avtomatik yaratish uchun `docker/init-test-db.sql` faylini qo‘shing:

```sql
CREATE DATABASE rankvault_test;

```

---

### 3. Ishga tushirish va tekshirish buyruqlari

```bash
# Servislarni fon rejimida build qilib ko'tarish
docker compose up -d --build

# Holat va healthcheck natijasini ko'rish
docker compose ps

# API /health endpoint'ini tekshirish
curl -fsS http://127.0.0.1:8000/health

# To'xtatish va o'chirish
docker compose down

```**RankVault** loyihasida jadvallar tuzilmasini versiyalab boshqarish uchun `db.create_all()` o‘rniga **Flask-Migrate (Alembic)** sozlash tartibi.

---

### 1. Bog‘liqlikni qo‘shish (`requirements.txt`)

`requirements.txt` fayliga `Flask-Migrate` paketini qo‘shing va o‘rnating:

```text
Flask-Migrate>=4.0.7

```

```bash
pip install Flask-Migrate

```

---

### 2. `Migrate` obyektini ilovaga ulash (`app/__init__.py`)

`app/__init__.py` faylida `Migrate` ni `db` bilan bog‘lang (modellar import qilinganiga ishonch hosil qiling, aks holda Alembic o‘zgarishlarni aniqlay olmaydi):

```python
# app/__init__.py
import os
from flask import Flask
from flask_migrate import Migrate
from .models import Score, db  # noqa: F401
from .routes import health_bp, scores_bp

migrate = Migrate()


def create_app(test_config: dict | None = None) -> Flask:
    app = Flask(__name__)

    default_db_url = os.getenv(
        "DATABASE_URL",
        "postgresql+psycopg://rankvault:rankvault@localhost:5432/rankvault",
    )
    app.config.from_mapping(
        SQLALCHEMY_DATABASE_URI=default_db_url,
        SQLALCHEMY_TRACK_MODIFICATIONS=False,
    )

    if test_config is not None:
        app.config.update(test_config)

    db.init_app(app)
    migrate.init_app(app, db)

    app.register_blueprint(health_bp)
    app.register_blueprint(scores_bp)

    return app

```

---

### 3. Migratsiyalarni ishga tushirish va dastlabki skriptni yaratish

Terminalda `FLASK_APP` o‘zgaruvchisini belgilab, `migrations/` katalogini yarating va `scores` jadvali uchun birinchi migratsiyani generatsiya qiling:

```bash
export FLASK_APP="app:create_app()"

# 1. migrations/ papkasini yaratish (bir marta bajariladi)
flask db init

# 2. Modellardagi o'zgarishlardan migratsiya faylini yaratish
flask db migrate -m "create scores table"

# 3. Bazaga migratsiyani qo'llash
flask db upgrade

```

> Muhim: `flask db migrate` yaratgan `migrations/versions/<rev>_create_scores_table.py` faylini albatta ko‘zdan kechiring va `git` ga qo‘shing (`git add migrations/`).

---

### 4. Testlar (`pytest`) va Docker bilan moslashtirish

* **Pytest (`tests/conftest.py`):** Testlar boshlanishida jadvallarni `upgrade()` orqali ko‘tarish `schema` ning production migratsiyalari bilan 100% mos bo‘lishini ta’minlaydi:

```python
# tests/conftest.py
import pytest
from flask_migrate import upgrade
from app import create_app
from app.models import db


@pytest.fixture(scope="session")
def app():
    app = create_app(
        {
            "TESTING": True,
            "SQLALCHEMY_DATABASE_URI": "postgresql+psycopg://rankvault:rankvault@localhost:5432/rankvault_test",
        }
    )
    with app.app_context():
        upgrade()
    yield app

```

* **Dockerfile / Compose:** `Dockerfile` ga `COPY --chown=rankvault:rankvault migrations ./migrations` qatorini qo‘shing va konteyner startidan oldin `flask --app 'app:create_app()' db upgrade` buyrug‘ini bajaring.**RankVault** `Dockerfile` va `docker-compose.yml` fayllariga `migrations/` katalogini nusxalash hamda Gunicorn ishga tushishidan oldin `flask --app 'app:create_app()' db upgrade` ni avtomatik bajarish tartibi.

---

### 1. `Dockerfile` — `migrations/` nusxalash va startda `db upgrade`

`COPY --chown=rankvault:rankvault migrations ./migrations` qatorini qo‘shing va `CMD` ichida avval `flask --app 'app:create_app()' db upgrade` bajarilib, keyin `exec gunicorn ...` ishga tushadigan qilib sozlang:

```dockerfile
FROM python:3.12-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /build

COPY requirements.txt .
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --upgrade pip \
    && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt gunicorn


FROM python:3.12-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH" \
    FLASK_ENV=production \
    FLASK_APP="app:create_app()" \
    PORT=8000 \
    GUNICORN_WORKERS=2 \
    GUNICORN_THREADS=4 \
    GUNICORN_TIMEOUT=30

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --system --gid 10001 rankvault \
    && useradd --system --uid 10001 --gid 10001 --home-dir /app --shell /usr/sbin/nologin rankvault

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=rankvault:rankvault app ./app
COPY --chown=rankvault:rankvault migrations ./migrations

USER rankvault

EXPOSE 8000

HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -fsS "http://127.0.0.1:${PORT}/health" >/dev/null || exit 1

CMD ["sh", "-c", "flask --app 'app:create_app()' db upgrade && exec gunicorn --bind 0.0.0.0:${PORT} --workers ${GUNICORN_WORKERS} --threads ${GUNICORN_THREADS} --timeout ${GUNICORN_TIMEOUT} --access-logfile - --error-logfile - 'app:create_app()'"]

```

---

### 2. `docker-compose.yml` — `api` konteyneri startida migratsiyani ta’minlash

`db` `service_healthy` bo‘lgach, `api` ishga tushadi; `FLASK_APP` muhit o‘zgaruvchisi beriladi va `command` orqali ham `flask db upgrade && gunicorn ...` aniq ko‘rsatiladi (bitta `api` konteynerida `db upgrade` ishlatish migratsiya poygasining oldini oladi):

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: rankvault-db
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-rankvault}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-rankvault_secret}
      POSTGRES_DB: ${POSTGRES_DB:-rankvault}
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./docker/init-test-db.sql:/docker-entrypoint-initdb.d/init-test-db.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-rankvault} -d $${POSTGRES_DB:-rankvault}"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 5s
    restart: unless-stopped

  api:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: rankvault-api
    environment:
      FLASK_ENV: production
      FLASK_APP: "app:create_app()"
      PORT: "8000"
      GUNICORN_WORKERS: ${GUNICORN_WORKERS:-2}
      GUNICORN_THREADS: ${GUNICORN_THREADS:-4}
      GUNICORN_TIMEOUT: ${GUNICORN_TIMEOUT:-30}
      DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-rankvault}:${POSTGRES_PASSWORD:-rankvault_secret}@db:5432/${POSTGRES_DB:-rankvault}
      TEST_DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-rankvault}:${POSTGRES_PASSWORD:-rankvault_secret}@db:5432/${POSTGRES_TEST_DB:-rankvault_test}
    ports:
      - "${API_PORT:-8000}:8000"
    depends_on:
      db:
        condition: service_healthy
    command: >
      sh -c "flask --app 'app:create_app()' db upgrade &&
      exec gunicorn --bind 0.0.0.0:8000
      --workers ${GUNICORN_WORKERS:-2}
      --threads ${GUNICORN_THREADS:-4}
      --timeout ${GUNICORN_TIMEOUT:-30}
      --access-logfile -
      --error-logfile -
      'app:create_app()'"
    restart: unless-stopped

volumes:
  pgdata:

```

---

### 3. Tekshirish buyruqlari

```bash
docker compose up -d --build
docker compose logs api | grep -E "Running upgrade|Listening at"
curl -fsS http://127.0.0.1:8000/health

```**RankVault** `Score` modeliga `created_at` vaqt tamg‘asi ustunini qo‘shish, Alembic (`Flask-Migrate`) orqali yangi migratsiya yaratish, uni qo‘llash (`upgrade`) va orqaga qaytarish (`downgrade`) ni tekshirish tartibi.

---

### 1. `Score` modeliga `created_at` ustunini qo‘shish (`app/models.py`)

UTC vaqt mintaqasida avtomatik to‘ldiriladigan (`server_default=db.func.now()`) `created_at` ustunini qo‘shing. `server_default` ishlatish mavjud yoki yangi yozuvlarda bazaning o‘zi `timestamp` qiymatini yozishini ta’minlaydi:

```python
# app/models.py
from sqlalchemy import DateTime, Integer, String, func
from . import db


class Score(db.Model):
    __tablename__ = "scores"

    id = db.Column(Integer, primary_key=True)
    player = db.Column(String(80), unique=True, nullable=False)
    points = db.Column(Integer, nullable=False, default=0)
    created_at = db.Column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )

```

---

### 2. Yangi Alembic migratsiya yaratish va qo‘llash (`upgrade`)

Model o‘zgargach, yangi reviziya faylini yarating va bazani oxirgi holatga ko‘taring:

```bash
export FLASK_APP="app:create_app()"

# 1. Yangi migratsiya skriptini generatsiya qilish
flask db migrate -m "add created_at to scores"

# 2. Yaratilgan migratsiya faylini ko'zdan kechirish
ls -la migrations/versions/

# 3. Migratsiyani bazaga qo'llash
flask db upgrade

```

Reviziya tarixini va joriy holatni tekshirish:

```bash
flask db current
flask db history

```

---

### 3. Rollback (`downgrade`) ni tekshirish

`downgrade` bitta bosqich orqaga qaytib (`-1`), `created_at` ustunini olib tashlaydi. Keyin qayta `upgrade` qilib, forward + backward migratsiya ikkala yo‘nalishda ham xatosiz ishlashini tekshiring:

```bash
# 1. Oxirgi migratsiyani orqaga qaytarish (rollback)
flask db downgrade -1

# 2. Joriy reviziya oldingi holatga qaytganini tekshirish
flask db current

# 3. Bazada created_at ustuni o'chirilganini tasdiqlash (PostgreSQL)
psql "$DATABASE_URL" -c "\d scores"

# 4. Qayta upgrade qilib holatni tiklash
flask db upgrade
flask db current

```

> Eslatma: Production bazada `downgrade` qilishdan oldin ustunda saqlangan `created_at` ma’lumotlari o‘chib ketishini hisobga oling va zarur bo‘lsa avval backup oling.**RankVault** score serializer (`serialize_score`) va endpoint testlariga `created_at` (ISO 8601 formatda) maydonini qo‘shish tartibi.

---

### 1. Serializer funksiyasida `created_at` ni qaytarish (`app/routes.py` yoki `app/serializers.py`)

`created_at` `datetime` obyektini `isoformat()` orqali JSON’ga mos satr ko‘rinishiga o‘tkazing (`None` bo‘lsa ham xavfsiz ishlashi uchun tekshiring):

```python
# app/serializers.py
def serialize_score(score) -> dict:
    return {
        "id": score.id,
        "player": score.player,
        "points": score.points,
        "created_at": score.created_at.isoformat() if score.created_at else None,
    }

```

Endpoint’larda (`POST /scores`, `GET /scores`, `PUT /scores/<id>`, `PATCH /scores/<id>`) `serialize_score(score)` ishlatilsa, `created_at` barcha score javoblarida avtomatik paydo bo‘ladi:

```python
# app/routes.py (misol)
from .serializers import serialize_score


@scores_bp.post("/scores")
def create_or_update_score():
    # ... upsert va commit ...
    return jsonify(serialize_score(score)), 201

```

---

### 2. Endpoint testlariga `created_at` tekshiruvini qo‘shish (`tests/test_scores.py`)

`created_at` qiymati testlar orasida dinamik generatsiya qilinishini hisobga olib, aniq vaqt o‘rniga uning mavjudligi va ISO 8601 formatda parse qilinishini (`datetime.fromisoformat(...)`) tekshiring:

```python
# tests/test_scores.py
from datetime import datetime


def test_create_score_includes_created_at(client):
    res = client.post("/scores", json={"player": "ali", "points": 500})

    assert res.status_code == 201
    data = res.get_json()
    assert data["player"] == "ali"
    assert data["points"] == 500
    assert "created_at" in data
    assert isinstance(data["created_at"], str)

    parsed = datetime.fromisoformat(data["created_at"])
    assert parsed is not None


def test_list_scores_includes_created_at_for_each_item(client):
    client.post("/scores", json={"player": "ali", "points": 500})
    client.post("/scores", json={"player": "malika", "points": 700})

    res = client.get("/scores")
    assert res.status_code == 200

    items = res.get_json()
    assert len(items) == 2
    for item in items:
        assert "created_at" in item
        datetime.fromisoformat(item["created_at"])


def test_patch_score_preserves_and_returns_created_at(client):
    created = client.post("/scores", json={"player": "jasur", "points": 300}).get_json()

    res = client.patch(f"/scores/{created['id']}", json={"points": 450})
    assert res.status_code == 200

    updated = res.get_json()
    assert updated["points"] == 450
    assert updated["created_at"] == created["created_at"]

```

---

### 3. Testlarni ishga tushirish

```bash
pytest tests/test_scores.py

```**
**RankVault** loyihasida `docker compose run` orqali alohida `rankvault_test` bazasiga ulanib `pytest` (va `pytest-cov` / `ruff`) ishga tushirish buyruqlari hamda kerakli sozlamalar tartibi.

---

### 1. Test muhiti sozlamalari (`tests/conftest.py` va `docker-compose.yml`)

`TEST_DATABASE_URL` orqali test bazasi (`rankvault_test`) aniq ko‘rsatiladi, shunda testlar asosiy `rankvault` bazasiga tegmaydi:

```python
# tests/conftest.py
import os
import pytest
from flask_migrate import upgrade
from app import create_app
from app.models import db


@pytest.fixture(scope="session")
def app():
    test_db_url = os.getenv(
        "TEST_DATABASE_URL",
        "postgresql+psycopg://rankvault:rankvault_secret@db:5432/rankvault_test",
    )
    app = create_app(
        {
            "TESTING": True,
            "SQLALCHEMY_DATABASE_URI": test_db_url,
        }
    )
    with app.app_context():
        upgrade()
    yield app

```

`docker-compose.yml` da `api` servisi `TEST_DATABASE_URL` o‘zgaruvchisiga ega bo‘lishi kerak:

```yaml
    environment:
      FLASK_ENV: testing
      FLASK_APP: "app:create_app()"
      DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-rankvault}:${POSTGRES_PASSWORD:-rankvault_secret}@db:5432/${POSTGRES_DB:-rankvault}
      TEST_DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-rankvault}:${POSTGRES_PASSWORD:-rankvault_secret}@db:5432/${POSTGRES_TEST_DB:-rankvault_test}

```

---

### 2. `docker compose run` orqali `pytest` ishga tushirish buyrug‘i

`--rm` test tugagach vaqtinchalik konteynerni o‘chiradi, `--no-deps` esa `db` servisi `service_healthy` holatiga kelganidan so‘ng ortiqcha servislarni qayta ishga tushirmaydi:

```bash
# 1. PostgreSQL (db) servisini tayyor holatda ko'tarish
docker compose up -d --wait db

# 2. rankvault_test bazasida pytest ni ishga tushirish
docker compose run --rm --no-deps \
  -e FLASK_ENV=testing \
  -e SQLALCHEMY_DATABASE_URI="postgresql+psycopg://rankvault:rankvault_secret@db:5432/rankvault_test" \
  api pytest

```

Agar `pytest` va `pytest-cov` faqat `requirements-dev.txt` da bo‘lsa va image’da o‘rnatilmagan bo‘lsa, `requirements-dev.txt` ni alohida `test` servisi yoki `Dockerfile` target’i (`test`) orqali kiritish qulay.

---

### 3. Alohida `test` servisi bilan soddalashtirilgan usul (`docker-compose.yml`)

Har safar `-e` bayroqlarini yozmaslik uchun `docker-compose.yml` ga `profiles: ["test"]` bilan `test` servisini qo‘shish mumkin:

```yaml
  test:
    build:
      context: .
      dockerfile: Dockerfile
    profiles: ["test"]
    environment:
      FLASK_ENV: testing
      FLASK_APP: "app:create_app()"
      DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-rankvault}:${POSTGRES_PASSWORD:-rankvault_secret}@db:5432/${POSTGRES_TEST_DB:-rankvault_test}
      TEST_DATABASE_URL: postgresql+psycopg://${POSTGRES_USER:-rankvault}:${POSTGRES_PASSWORD:-rankvault_secret}@db:5432/${POSTGRES_TEST_DB:-rankvault_test}
    depends_on:
      db:
        condition: service_healthy
    command: ["pytest"]

```

Ishga tushirish:

```bash
docker compose run --rm test

```**RankVault** `Dockerfile` faylini uch bosqichga (`builder`, `runtime`, `test`) bo‘lish va `pytest`, `pytest-cov`, `ruff` kabi ishlab chiqish/test vositalarini faqat `test` bosqichiga o‘rnatish tartibi.

---

### 1. Uch bosqichli `Dockerfile` (`builder`, `runtime`, `test`)

* **`builder`:** faqat production bog‘liqliklarini (`requirements.txt` + `gunicorn`) alohida virtual muhitga (`/opt/venv`) o‘rnatadi.
* **`runtime`:** eng kichik production image; `pytest` yoki `ruff` kiritilmaydi, `non-root` (`rankvault`) foydalanuvchi va Gunicorn bilan ishlaydi.
* **`test`:** `runtime` ustiga quriladi, test/lint vositalarini (`requirements-dev.txt` yoki `pytest pytest-cov ruff`) o‘rnatadi va `tests/` katalogini qo‘shadi.

```dockerfile
FROM python:3.12-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /build

COPY requirements.txt .
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --upgrade pip \
    && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt gunicorn


FROM python:3.12-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH" \
    FLASK_ENV=production \
    FLASK_APP="app:create_app()" \
    PORT=8000 \
    GUNICORN_WORKERS=2 \
    GUNICORN_THREADS=4 \
    GUNICORN_TIMEOUT=30

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd --system --gid 10001 rankvault \
    && useradd --system --uid 10001 --gid 10001 --home-dir /app --shell /usr/sbin/nologin rankvault

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=rankvault:rankvault app ./app
COPY --chown=rankvault:rankvault migrations ./migrations

USER rankvault

EXPOSE 8000

HEALTHCHECK --interval=15s --timeout=5s --start-period=10s --retries=3 \
    CMD curl -fsS "http://127.0.0.1:${PORT}/health" >/dev/null || exit 1

CMD ["sh", "-c", "flask --app 'app:create_app()' db upgrade && exec gunicorn --bind 0.0.0.0:${PORT} --workers ${GUNICORN_WORKERS} --threads ${GUNICORN_THREADS} --timeout ${GUNICORN_TIMEOUT} --access-logfile - --error-logfile - 'app:create_app()'"]


FROM runtime AS test

USER root

COPY requirements-dev.txt ./requirements-dev.txt
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements-dev.txt \
    && rm -f ./requirements-dev.txt

COPY --chown=rankvault:rankvault tests ./tests
COPY --chown=rankvault:rankvault pytest.ini pyproject.toml ./

USER rankvault

CMD ["pytest"]

```

---

### 2. `requirements-dev.txt` namunasi

```text
pytest
pytest-cov
ruff

```

---

### 3. `runtime` va `test` bosqichlarini alohida build qilish

```bash
# 1. Production (runtime) image — ichida pytest va ruff yo'q
docker build --target runtime -t rankvault:prod .

# 2. Test image — pytest va ruff o'rnatilgan
docker build --target test -t rankvault:test .

# 3. runtime image'da ruff bor-yo'qligini tekshirish (xato qaytarishi kerak)
docker run --rm rankvault:prod ruff --version

# 4. test image'da linter va pytest ishga tushirish
docker run --rm rankvault:test ruff check .
docker run --rm rankvault:test pytest

```Bu fikr-mulohaza juda aniq: barcha kod va test fayllarini `README.md` ichida emas, balki haqiqiy katalog va fayl yo‘llariga (`app/ranking.py`, `app/routes.py`, `tests/test_ranking.py` va boshqalar) ajratib, repository’ga `commit` va `push` qilish kerak.

Quyida **RankVault** repository’siga to‘g‘ridan-to‘g‘ri joylashtirish uchun tayyor fayllar tuzilmasi va mazmuni keltirilgan.

---

### 1. Tavsiya etiladigan repository tuzilmasi

```text
rankvault/
├── app/
│   ├── __init__.py
│   ├── models.py
│   ├── ranking.py
│   └── routes.py
├── tests/
│   ├── conftest.py
│   └── test_ranking.py
├── pytest.ini
├── requirements.txt
└── README.md

```

---

### 2. Asosiy kod fayllari

#### `app/ranking.py`

Kamayish tartibida saralangan ballar ro‘yxatidan `O(log n)` binary search orqali eng birinchi (`1`-indeksli) o‘rinni topuvchi funksiya:

```python
from collections.abc import Sequence


def find_rank_by_points(sorted_points: Sequence[int], target_points: int) -> int | None:
    """Return the highest (first, 1-based) rank for target_points in descending points."""
    low = 0
    high = len(sorted_points) - 1
    best_index: int | None = None

    while low <= high:
        mid = low + (high - low) // 2
        mid_points = sorted_points[mid]

        if mid_points == target_points:
            best_index = mid
            high = mid - 1
        elif mid_points < target_points:
            high = mid - 1
        else:
            low = mid + 1

    return best_index + 1 if best_index is not None else None

```

#### `app/routes.py`

`find_rank_by_points()` dan foydalanuvchi `GET /rank/<int:user_id>` endpoint’i:

```python
from flask import Blueprint, jsonify
from .models import Score, db
from .ranking import find_rank_by_points

scores_bp = Blueprint("scores", __name__)


@scores_bp.get("/rank/<int:user_id>")
def get_rank_by_user_id(user_id: int):
    target_score = db.session.get(Score, user_id)
    if target_score is None:
        return jsonify({"error": "user not found"}), 404

    ordered_scores = Score.query.order_by(Score.points.desc(), Score.id.asc()).all()
    sorted_points = [item.points for item in ordered_scores]

    rank = find_rank_by_points(sorted_points, target_score.points)
    if rank is None:
        return jsonify({"error": "rank not found"}), 404

    return (
        jsonify(
            {
                "user_id": target_score.id,
                "player": target_score.player,
                "points": target_score.points,
                "rank": rank,
            }
        ),
        200,
    )

```

---

### 3. Test fayllari va `pytest` sozlamasi

#### `tests/test_ranking.py`

Bo‘sh ro‘yxat, bitta elementli ro‘yxat (topilgan va topilmagan), o‘rtadagi element, takroriy ballar va `GET /rank/<user_id>` endpoint’i uchun alohida testlar:

```python
from app.ranking import find_rank_by_points


def test_find_rank_by_points_empty_list():
    assert find_rank_by_points([], 100) is None


def test_find_rank_by_points_single_element_found():
    assert find_rank_by_points([250], 250) == 1


def test_find_rank_by_points_single_element_not_found():
    assert find_rank_by_points([250], 999) is None


def test_find_rank_by_points_middle_element():
    points = [900, 700, 500, 300, 100]
    assert find_rank_by_points(points, 500) == 3


def test_find_rank_by_points_duplicate_scores_returns_first_rank():
    points = [900, 500, 500, 500, 200]
    assert find_rank_by_points(points, 500) == 2


def test_get_rank_by_user_id_endpoint(client):
    client.post("/scores", json={"player": "ali", "points": 800})
    malika = client.post("/scores", json={"player": "malika", "points": 500}).get_json()
    client.post("/scores", json={"player": "jasur", "points": 200})

    res = client.get(f"/rank/{malika['id']}")
    assert res.status_code == 200
    assert res.get_json() == {
        "user_id": malika["id"],
        "player": "malika",
        "points": 500,
        "rank": 2,
    }


def test_get_rank_by_user_id_tied_points_returns_highest_rank(client):
    client.post("/scores", json={"player": "sardor", "points": 900})
    first_tied = client.post("/scores", json={"player": "ali", "points": 500}).get_json()
    second_tied = client.post("/scores", json={"player": "malika", "points": 500}).get_json()

    res_first = client.get(f"/rank/{first_tied['id']}")
    res_second = client.get(f"/rank/{second_tied['id']}")

    assert res_first.status_code == 200
    assert res_second.status_code == 200
    assert res_first.get_json()["rank"] == 2
    assert res_second.get_json()["rank"] == 2


def test_get_rank_by_user_id_not_found_returns_404(client):
    res = client.get("/rank/999999")
    assert res.status_code == 404
    assert res.get_json() == {"error": "user not found"}

```

#### `pytest.ini`

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_functions = test_*
addopts = -v --cov=app --cov-report=term-missing --cov-fail-under=90

```

---

### 4. Repository’ga joylash va tekshirish buyruqlari

```bash
git status
pytest --cov=app --cov-report=term-missing
git add app/ tests/ pytest.ini
git commit -m "feat: add binary search ranking, /rank endpoint, and unit tests"
git push

```**RankVault** loyihasining to‘liq repository tuzilmasi va har bir fayl/katalogning asosiy vazifasi.

---

### 1. Repository fayllar ro‘yxati

```text
rankvault/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   ├── __init__.py
│   ├── models.py
│   ├── ranking.py
│   ├── routes.py
│   └── serializers.py
├── docker/
│   └── init-test-db.sql
├── migrations/
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
├── tests/
│   ├── conftest.py
│   ├── test_health.py
│   ├── test_leaderboard.py
│   ├── test_ranking.py
│   └── test_scores.py
├── .dockerignore
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
├── pytest.ini
├── README.md
├── requirements-dev.txt
└── requirements.txt

```

---

### 2. Fayllarning qisqa vazifalari

| Fayl yoki katalog | Vazifasi |
| --- | --- |
| `.github/workflows/ci.yml` | GitHub Actions CI: `ruff` linter, `rankvault_test` bazasida `pytest --cov-fail-under=90`, Docker build va `/health` smoke-test. |
| `app/__init__.py` | Flask ilovasini yaratadi (`create_app`), SQLAlchemy va Flask-Migrate ni ulaydi, blueprint’larni ro‘yxatga oladi. |
| `app/models.py` | SQLAlchemy `Score` modelini (`id`, `player`, `points`, `created_at`) belgilaydi. |
| `app/ranking.py` | Saralangan ballardan `O(log n)` binary search (`find_rank_by_points`) va dense rank / qo‘shni o‘rinlar logikasini bajaradi. |
| `app/routes.py` | REST endpoint’larni (`POST /scores`, `GET /scores`, `PUT /scores/<id>`, `PATCH /scores/<id>`, `GET /leaderboard`, `GET /leaderboard/<player>`, `GET /rank/<user_id>`, `GET /health`) taqdim etadi. |
| `app/serializers.py` | `Score` obyektlarini JSON’ga (jumladan `created_at` ISO 8601 formatda) o‘tkazadi. |
| `migrations/` | Alembic (`Flask-Migrate`) skriptlari va baza sxemasi versiyalari (`versions/`). |
| `docker/init-test-db.sql` | PostgreSQL birinchi ishga tushganda `rankvault_test` bazasini avtomatik yaratadi. |
| `tests/conftest.py` | Test ilovasi, `upgrade()` migratsiyasi, `client` va testlar orasida jadvallarni tozalovchi `clean_tables` fixture’larni beradi. |
| `tests/test_health.py` | `GET /health` uchun `200 OK` va baza uzilganda `503 Service Unavailable` testlari. |
| `tests/test_scores.py` | CRUD, atomic upsert, pagination (`limit`, `offset`), `409 Conflict` va `created_at` testlari. |
| `tests/test_leaderboard.py` | Reyting jadvali (`?limit=N`), dense rank va qo‘shnilar (`above`, `below`, `?window=N`) testlari. |
| `tests/test_ranking.py` | `find_rank_by_points()` chekka holatlari, takroriy ballar tie-breaking va `GET /rank/<user_id>` testlari. |
| `Dockerfile` | `builder`, `runtime` (non-root `rankvault`, Gunicorn, `db upgrade`) va `test` bosqichli Docker image. |
| `docker-compose.yml` | PostgreSQL 16 (`db`), Flask/Gunicorn (`api`) va test muhitini birlashtiradi. |
| `requirements.txt` & `requirements-dev.txt` | Asosiy (`Flask`, `Flask-SQLAlchemy`, `Flask-Migrate`, `psycopg`, `gunicorn`) va dev/test (`pytest`, `pytest-cov`, `ruff`) paketlar. |
| `pyproject.toml` & `pytest.ini` | `ruff` qoidalari va `pytest` qoplama (`--cov-fail-under=90`) sozlamalari. |
| `.dockerignore` & `.gitignore` | Docker build va Git’ga kirmasligi kerak bo‘lgan fayl/kesh naqshlari. |
| `README.md` | Loyiha tavsifi, ishga tushirish va endpoint’lar bo‘yicha qisqa hujjat. |
