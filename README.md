# bola-detect

IDOR/BOLA შეტევების აღმოჩენა API-ს ლოგებში. პროექტი ადარებს ორ მიდგომას: ქცევით ანალიზს (დეტექციის წესები B1-B5) და ავტორიზაციაზე დაფუძნებულ დეტექციას (დეტექციის წესი A1).

> აპლიკაცია განზრახ არის მოწყვლადი. მონაცემები ხელოვნურია.

## რა არის რეპოზიტორიაში

- `app` - FastAPI აპლიკაცია PostgreSQL-ით: ინვოისები, შეკვეთები, დოკუმენტები.
- `traffic` - Locust-ის სკრიპტი, რომელიც მომხმარებლებისა და თავდამსხმელების ტრაფიკს ქმნის.
- `detector` - B1-B5 და A1 წესები. დეტექტორი ადარებს ლოგს წესს და დამთხვევის შემთხვევაში იწევა alert-ი.
- `dashboard` - Streamlit-ის გვერდი alert-ების სანახავად.
- `evaluation` - სკრიპტები, რომლებიც წესებს შენახულ მონაცემებზე ამოწმებს და მეტრიკებს ითვლის.
- `datasets` - სამი ჩაწერილი გაშვება: `dev`, `test` და `test2`.

## სწრაფი დაწყება

```powershell
git clone https://github.com/dachishekriladze/bola-detect.git
cd bola-detect
Copy-Item .env.example .env
docker compose up -d --build
```

სხვა ნაბიჯები (Python ინსტრუმენტები, ტესტები, დემო) აღწერილია [install.md](docs/install.md)-ში.

## ეკრანის სურათები

ცოცხალი დემო:

![Live dashboard](docs/img/dashboard-live.png)

ჩაწერილი გაშვების გამეორება:

![Replay dashboard](docs/img/dashboard-replay.png)

## დოკუმენტაცია

- [არქიტექტურა](docs/architecture.ka.md)
- [API](docs/api.md)
- [ინსტალაცია](docs/install.md)

## შედეგები

ხელოვნურ სატესტო მონაცემებზე A1-მა ყველა შეტევა აღმოაჩინა (80-დან 80 და 79-დან 79) False Positive-ების გარეშე, როდესაც მფლობელობის მონაცემები სრული იყო. ქცევით ანალიზზე დაფუძნებულმა წესებმა უარესი შედეგი დადო. ყველაზე კარგი შედეგი მანდედან აჩვენა B3-მა, რომელმაც test ნაკრებზე 68-დან 43 აღმოაჩინა, B4 კი დღეში დაახლოებით 14 False Positive alert-ს იძლეოდა.

A1 მფლობელობის მონაცემებზეა დამოკიდებული. თუ მფლობელების 5% არასწორია, FP alert-ების რაოდენობა დღეში დაახლოებით 158-მდე იზრდება.

## გამოყენებული ბიბლიოთეკები

FastAPI, uvicorn, SQLAlchemy, psycopg, PyJWT, Locust, requests, pytest, Streamlit, pandas, PostgreSQL და Docker. ყველა მათგანი ღია კოდისაა და თავის ლიცენზიას იყენებს.

## ლიცენზია

MIT. იხილეთ [LICENSE](LICENSE).
