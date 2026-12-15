# ინსტალაციის სახელმძღვანელო

შემოწმებულია Windows 10-ზე, PowerShell-ში. აპლიკაცია განზრახ მოწყვლადია და განკუთვნილია მხოლოდ უსაფრთხოების ტესტებისთვის.

## წინაპირობები

| ინსტრუმენტი | გამოყენებული ვერსია |
| --- | --- |
| Windows PowerShell | 5.1 ან უფრო ახალი |
| Docker Desktop (Docker Engine) | 26.0.0 |
| Python | 3.13.2 |
| Git | ნებისმიერი ახალი ვერსია |

Docker-ის შიგნით აპლიკაცია მუშაობს Python 3.12-ზე და PostgreSQL 16-ზე. მათი ცალკე დაყენება არ არის საჭირო.

host პაკეტები (`requirements-dev.txt`): locust 2.47.0, requests 2.34.2, pytest 9.2.0, streamlit 1.67.0, pandas 3.1.1.

აპლიკაციის პაკეტები (`app/requirements.txt`, ისინი image-შია დაყენებული): fastapi 0.162.0, uvicorn 0.54.0, SQLAlchemy 2.1.8, psycopg 3.3.8, PyJWT 2.15.1.

## 1. კოდის გადმოწერა

```powershell
git clone https://github.com/dachishekriladze/bola-detect.git
cd bola-detect
```

## 2. `.env` ფაილის შექმნა

```powershell
Copy-Item .env.example .env
```

`.env` ფაილის გასაღებები:

| გასაღები | მნიშვნელობა |
| --- | --- |
| `POSTGRES_USER` | ბაზის მომხმარებელი |
| `POSTGRES_PASSWORD` | ბაზის პაროლი, მხოლოდ ლაბორატორიისთვის |
| `POSTGRES_DB` | ბაზის სახელი |
| `JWT_SECRET` | ტოკენების ხელმოწერის გასაღები, მხოლოდ ლაბორატორიისთვის |


## 3. აპლიკაციისა და ბაზის გაშვება

ჯერ იშვება Docker-ი, შემდეგ:

```powershell
docker compose up -d --build
```

პირველ გაშვებას შეიძლება ერთი წუთი დასჭირდეს, სანამ image აიგება და საწყისი მონაცემები ჩაიტვირთება. შემოწმება:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
```

პასუხი უნდა იყოს `status: ok`. API დოკუმენტაცია ხელმისაწვდომი არის http://127.0.0.1:8000/docs მისამართზე.

## 4. Python-ის ინსტრუმენტების დაყენება

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
```

თუ PowerShell activate სკრიპტს ბლოკავს, საჭიროა `Set-ExecutionPolicy -Scope Process RemoteSigned`-ს გაშვება და შემდეგ ახლიდან ცდა.

## 5. ტესტების გაშვება

```powershell
pytest
```

ყველა 55 ტესტი უნდა იყოს გავლილი. Docker საჭირო არ არის.

## 6. დემო

სკრიპტი ლაბორატორიას არესეტებს, მფლობელობის მონაცემებს აექსპორტებს და ორ ფანჯარას ხსნის: ერთში დეტექტორია, მეორეში დაშბორდი.

```powershell
.\scripts\start_demo.ps1
```

დაშბორდი არის http://localhost:8501 მისამართზე. სანამ აპლიკაცია ტრაფიკს არ მიიღებს, ცარიელი იქნება. ტრაფიკი იქმნება მესამე ტერმინალში:

```powershell
python scripts\demo_attack.py normal --ownership datasets\demo\ownership.json
python scripts\demo_attack.py sequential --user alice --count 60 --ownership datasets\demo\ownership.json
python scripts\demo_attack.py uuid --user bob --count 30 --ownership datasets\demo\ownership.json
```

alert-ები რამოდენიმე წამში გამოჩნდება.

`start_demo.ps1` იძახებს `reset_lab.ps1`-ს, რომელიც შლის ბაზის volume-ს და მოთხოვნების ლოგს.

## 7. ჩაწერილი მონაცემების გამეორება

რეპოზიტორიაში სამი წინასწარ ჩაწერილი დატასეტია: `dev`, `test` და `test2`. რომელიმეს დაშბორდზე სანახავად:

```powershell
python -m detector.live --ownership datasets\test\ownership.json --source datasets\test\app.jsonl --replay --delay 0.01 --reset
streamlit run dashboard\app.py
```

## 8. შეფასების გამეორება

```powershell
python -m evaluation.run_detector datasets\dev
python -m evaluation.run_degradation datasets\test
```

პირველი ბრძანება dev ნაკრებზე წესების სხვადასხვა პარამეტრს ადარებს. მეორე გვიჩვენებს, როგორ იქცევა A1, როცა მფლობელობის მონაცემები არასრულია ან არასწორია.

`evaluation/final_run.py` გაყინულ (frozen) კონფიგურაციას ტესტ ნაკრებზე ატარებს. იმავე ნაკრებზე მეორედ გაშვებაზე უარს ამბობს, ამიტომ ტესტის შედეგები ერთჯერადი გაშვების შედეგად რჩება. შენახული შედეგები არის `evaluation/results/`-ში.

## დეტექტორის პარამეტრები

| პარამეტრი | ნაგულისხმევი | მნიშვნელობა |
| --- | --- | --- |
| `--ownership` | სავალდებულოა | ლაბორატორიის მფლობელობის ექსპორტი |
| `--source` | `logs/app.jsonl` | წასაკითხი მოთხოვნების ლოგი |
| `--config` | `evaluation/frozen_config.json` | წესების პარამეტრები |
| `--alerts-out` | `logs/alerts.jsonl` | alert-ების ფაილი |
| `--replay` | გამორთული | მთელი ფაილის დროის მიხედვით დალაგებით წაკითხვა |
| `--delay` | 0 | წამები მოვლენებს შორის გამეორებისას |
| `--from-start` | გამორთული | უკვე არსებული ხაზების დამუშავებაც |
| `--reset` | გამორთული | alert-ების ფაილის წინასწარ დაცარიელება |

## გაჩერება და გასუფთავება

```powershell
docker compose down       # გაჩერება, მონაცემები რჩება
docker compose down -v    # გაჩერება და ბაზის volume-ის წაშლა
```

## პრობლემების გადაჭრა

| პრობლემა | მიზეზი და გამოსწორება |
| --- | --- |
| `error during connect ... docker_engine` | Docker Desktop არ არის გაშვებული. გაუშვით და თავიდან სცადეთ. |
| აპლიკაციის კონტეინერი განუწყვეტლივ თავიდან იწყება | აპლიკაცია PostgreSQL-ზე ადრე გაეშვა. ერთ წუთში თავისით უნდა აღდგეს. თუ არ აღდგა, გაუშვით `docker compose up -d`. |
| აპლიკაციის ლოგში წერია `failed to resolve host 'db'` | `db` კონტეინერი არ არსებობს. გაუშვით `docker compose up -d`, რომ თავიდან შეიქმნას. |
| `failed to read .env: key cannot contain a space` | `.env` ფაილში ზედმეტი ხაზია. ფაილში მხოლოდ `KEY=value` ხაზები უნდა იყოს. |
| დაშბორდზე წერია "No alerts yet" | ჯერ დეტექტორი გაუშვით, შემდეგ `demo_attack.py`-ით ტრაფიკი შექმენით. |
| `demo_attack.py: error: the following arguments are required: mode` | სკრიპტის სახელის შემდეგ დაამატეთ `normal`, `sequential` ან `uuid`. |
| `Cannot read ownership file ...` | `--ownership`-ის შემდეგ მითითებული გზა არასწორია. ფაილი შექმენით ბრძანებით `python scripts\export_ownership.py datasets\demo\ownership.json`. |
| პორტი 8000, 5432 ან 8501 დაკავებულია | გააჩერეთ პროგრამა, რომელიც მას იყენებს, ან შეცვალეთ პორტი `docker-compose.yml`-ში. |
