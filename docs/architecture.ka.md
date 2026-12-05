# არქიტექტურა

[English version](architecture.md)

bola-detect არის ლაბორატორია, რომელიც ადარებს BOLA/IDOR შეტევების ორ დეტექციის მეთოდს API-ს მოთხოვნების ლოგების გამოყენებით. ტრაფიკის გენერაციით იქმნება ხელოვნური ტრაფიკი მოწყვლადობებით, დეტექტორი კითხულობს ამ ტრაფიკის ლოგებს და დამთხვევის შემთხვევაში იქმნება alert, რომელიც შემდეგ დაშბორდზე ჩნდება.

## კომპონენტები

აპლიკაცია არის FastAPI სერვისი PostgreSQL-ის ბაზით. ის ინახავს ინვოისებს, შეკვეთებსა და დოკუმენტებს ხუთი მომხმარებლისა და ერთი ადმინისტრატორისთვის. ზოგი endpoint-ი ამოწმებს მფლობელობას, უმეტესობა კი განზრახ არ ამოწმებს. middleware ყოველ მოთხოვნაზე წერს ერთ JSON ხაზს `logs/app.jsonl` ფაილში.

ტრაფიკი მოდის Locust-იდან (ჩვეულებრივი მომხმარებლები და ოთხი ტიპის თავდამსხმელი) ან `scripts/demo_attack.py`-დან.

დეტექტორი კითხულობს ლოგს და იყენებს ორი ტიპის წესებს. B1-B5 წესები მხოლოდ ლოგებს კითხულობენ. A1 დამატებით იყენებს ინფორმაციას მფლობელობაზე (`ownership.json`), რომელსაც ქმნის `scripts/export_ownership.py`. წესების პარამეტრები მოდის `evaluation/frozen_config.json`-დან. alert-ები იწერება `logs/alerts.jsonl`-ში, Streamlit-ის დაშბორდი კი ამ ფაილს კითხულობს და გამოაქვს ინტერფეისზე.

`evaluation/`-ის სკრიპტები იმავე წესებს ატარებს შენახულ მონაცემთა ნაკრებებზე (datasets) და ითვლის მეტრიკებს.

```mermaid
flowchart LR
    subgraph Docker["Docker Compose"]
        APP["FastAPI app"]
        DB[("PostgreSQL 16")]
        APP -->|SQL| DB
    end
    TRAFFIC["Locust users and attackers"] -->|HTTP| APP
    DEMO["demo_attack.py"] -->|HTTP| APP
    APP -->|JSON lines| LOG["logs/app.jsonl"]
    DB -->|psql export| OWN["ownership.json"]
    LOG --> DET["Detector: B1 to B5 and A1"]
    OWN --> DET
    CFG["frozen_config.json"] --> DET
    DET --> ALERTS["logs/alerts.jsonl"]
    ALERTS --> DASH["Streamlit dashboard"]
    LOG -.->|recorded runs| DATA["datasets: app.jsonl, labels.csv, ownership.json"]
    DATA --> EVAL["evaluation scripts"]
    EVAL --> RES["results JSON"]
```

## განთავსება (Deployment)

Docker Compose უშვებს ორ კონტეინერს: ბაზას და აპლიკაციას. ორივე პორტი მიბმულია 127.0.0.1-ზე. ბაზა მონაცემებს ინახავს დასახელებულ volume-ში. აპლიკაცია ლოგს წერს კომპიუტერის `logs` ფოლდერში bind mount-ის საშუალებით.

დეტექტორი, დაშბორდი, Locust და სკრიპტები მუშაობს Python-ის ვირტუალურ გარემოში.

```mermaid
flowchart TB
    subgraph Host["Windows host, Python 3.13 venv"]
        DET["python -m detector.live"]
        DASH["streamlit run dashboard/app.py, port 8501"]
        SCRIPTS["Locust and scripts"]
    end
    subgraph Desktop["Docker Desktop"]
        APP["app container, 127.0.0.1:8000"]
        DB["db container, 127.0.0.1:5432, volume pgdata"]
    end
    SCRIPTS -->|HTTP| APP
    APP --> DB
    APP -->|bind mount ./logs| LOGS["logs folder on the host"]
    DET -->|reads log, writes alerts| LOGS
    DASH -->|reads alerts| LOGS
```

## შეტევის ერთი მოთხოვნა

თავდამსხმელი ვალიდური ტოკენით ითხოვს ინვოისს, რომელიც სხვა მომხმარებელს ეკუთვნის. ამ endpoint-ს მფლობელობის შემოწმება არ აქვს, ამიტომ აპლიკაცია პასუხობს 200-ით. middleware ამ მოთხოვნას ლოგავს.

დეტექტორი კითხულობს ახალ ხაზს და გადის წესებზე. A1 ობიექტის მფლობელს, რომელიც მფლობელობის ექსპორტიდან მოდის, ადარებს მოთხოვნის გამგზავნელ მომხმარებელს. Alert-ი და მის საფუძვლად მდებარე მოთხოვნები ემატება `logs/alerts.jsonl`-ს. დაშბორდი ამ ფაილს ორ წამში ერთხელ კითხულობს.

```mermaid
sequenceDiagram
    participant A as Attacker (demo_attack.py)
    participant API as FastAPI app
    participant DB as PostgreSQL
    participant L as logs/app.jsonl
    participant D as Detector
    participant F as logs/alerts.jsonl
    participant S as Dashboard
    A->>API: GET /invoices/17 with token
    API->>DB: read invoice 17
    DB-->>API: invoice owned by another user
    API-->>A: 200, no ownership check
    API->>L: append request record
    D->>L: read the new line
    D->>D: run B1 to B5, compare owner for A1
    D->>F: append alert with evidence
    S->>F: poll every 2 seconds
    S-->>S: show alert and evidence
```

## დიზაინის გადაწყვეტილებები

- დეტექცია მხოლოდ ლოგებზე მუშაობს. ყველა API უკვე წერს ლოგს, ამიტომ აპლიკაციის შეცვლა საჭირო არ არის.
- A1 კითხულობს ბაზიდან გაკეთებულ მფლობელობის ფაილს. დეტექტორი თვითონ არასდროს მიმართავს აპლიკაციის ბაზას.
- ground truth გამოყოფილია დეტექტორის შესასვლელი მონაცემებისგან. `LogEvent`-ს ლეიბლის ველები არ აქვს, ლეიბლები ცალკე `labels.csv`-შია.
- ლაბორატორია იყენებს სიმულირებულ საათს (`X-Sim-Time` header), ამიტომ რამდენიმე დღის ტრაფიკი წუთებში სრულდება.
- ყოველი წესი არის პატარა კლასი `process(event)` მეთოდით, რომელიც აბრუნებს გაფრთხილებებს. `detector/factory.py` აგებს წესებს კონფიგურაციის ფაილიდან, engine კი მხოლოდ გადის მათზე.
- ორივე პორტი მიბმულია localhost-ზე, რადგან აპლიკაცია განზრახ დაუცველია და სხვა კომპიუტერებიდან ხელმისაწვდომი არ უნდა იყოს.

## ტექნოლოგიები

| ნაწილი | ტექნოლოგია |
| --- | --- |
| API | FastAPI, uvicorn, SQLAlchemy, psycopg, PyJWT |
| ბაზა | PostgreSQL 16 |
| კონტეინერები | Docker Compose, აპლიკაციისთვის Python 3.12-ის image |
| ტრაფიკი და შეტევები | Locust, requests |
| დეტექტორი და შეფასება | Python 3.13 მასპინძელ კომპიუტერზე |
| დაშბორდი | Streamlit |
| ტესტები | pytest |