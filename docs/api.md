# API 

აპლიკაცია იყენებს FastAPI სერვისს მოცემულ აიპიზე - `http://127.0.0.1:8000`. აპლიკაცია სპეციალურად არის გაკეთებული მოწყვლადად და განკუთვნილია ლაბორატორიის ფარგლებში გამოსაყენებლად ტესტირებისთვის. დოკუმენტები ინახება `/docs`-ში და ხელმისაწვდომია აპლიკაციის მუშაობისას.

## აუტენტიფიკაცია

`POST /login` აბრუნებს JWT-ს (HS256, ვალიდურია 24 საათის განმავლობაში). გააგზავნეთ ყველგან გარდა `/health`:

```
Authorization: Bearer <access_token>
```

თუ ტოკენი არის ვადა გასული ან არასწორი აპლიკაცია აბრუნებს `401`-ს.

მომხმარებლები არიან alice, bob, carol, dave, erin, admin. პაროლი არის 'user' + '-pass', მაგალითად პაროლი მომხარებელი alice-სთვის არის alice-pass

## ენდფოინთები

| მეთოდი | Path | ავტორიზაცია | მფლობელობის შემოწმება | წარმატება | შეცდომები |
| --- | --- | --- | --- | --- | --- |
| POST | `/login` | არა | არ ეხება | 200 | 401 |
| GET | `/me` | კი | არ ეხება | 200 | 401 |
| GET | `/health` | არა | არ ეხება | 200 | არ აქვს |
| GET | `/invoices` | კი | მხოლოდ საკუთარი ინვოისები | 200 | 401 |
| GET | `/invoices/{id}` | კი | არ არის | 200 | 401, 404 |
| PUT | `/invoices/{id}` | კი | არის (ადმინისტრატორს შეუძლია) | 200 | 401, 403, 404 |
| GET | `/orders` | კი | მხოლოდ საკუთარი შეკვეთები | 200 | 401 |
| GET | `/orders/{id}` | კი | არ არის | 200 | 401, 404 |
| PUT | `/orders/{id}` | კი | არ არის | 200 | 401, 404 |
| GET | `/documents` | კი | მხოლოდ საკუთარი დოკუმენტები | 200 | 401 |
| GET | `/documents/{uuid}` | კი | არ არის | 200 | 401, 404 |
| DELETE | `/documents/{uuid}` | კი | არ არის | 204 | 401, 404 |

იმ endpoint-ებს, რომლებსაც მფლობელობის შემოწმება არ აქვთ, აქვთ  BOLA მოწყვლადობა, რომლის აღმოჩენისთვისაც დეტექტორებია შექმნილი. ინვოისებისა და შეკვეთების ID არის მიმდევრობითი მთელი რიცხვი, დოკუმენტების ID კი UUID. ინვოისები და შეკვეთები დანომრილია ყველა მომხმარებელზე ერთად, ამიტომ alice-ს ეკუთვნის ID 1, 6, 11 და ასე შემდეგ.


## მოთხოვნისა და პასუხის სხეული:

`POST /login`

```json
{"username": "alice", "password": "alice-pass"}
```

პასუხი:

```json
{"access_token": "<jwt>", "token_type": "bearer"}
```

`GET /me`

```json
{"id": 1, "username": "alice", "role": "user"}
```

ინვოისი:

```json
{"id": 1, "owner_id": 1, "amount_cents": 1000, "description": "Invoice 1 of alice", "created_at": "2026-01-01T10:00:00"}
```

`PUT /invoices/{id}` იღებს `{"description": "new text"}`-ს.

შეკვეთა:

```json
{"id": 1, "owner_id": 1, "item": "item-1", "quantity": 1, "status": "shipped", "created_at": "2026-01-01T10:00:00"}
```

`PUT /orders/{id}` იღებს `{"status": "shipped"}`-ს.

დოკუმენტი:

```json
{"id": "<uuid>", "owner_id": 1, "title": "Doc 1 of alice", "content": "Fake confidential content", "created_at": "2026-01-01T10:00:00"}
```

შეცდომის პასუხი: `{"detail": "Not found"}`.

## მაგალითი

```powershell
$t = (Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/login `
  -ContentType application/json `
  -Body '{"username":"alice","password":"alice-pass"}').access_token

Invoke-RestMethod -Uri http://127.0.0.1:8000/invoices/2 -Headers @{Authorization="Bearer $t"}
```

ინვოისი 2 bob-ს ეკუთვნის, მაგრამ აპლიკაცია მას alice-ს უბრუნებს. ეს არის მოწყვლადობა.

## მოთხოვნების ლოგი

ყოველი მოთხოვნა ემატება `logs/app.jsonl` ფაილს, თითო JSON ობიექტი თითო ხაზზე:

| ველი | მნიშვნელობა |
| --- | --- |
| `timestamp` | მოთხოვნის დრო, ან `X-Sim-Time` header-ის მნიშვნელობა სიმულირებულ გაშვებებში |
| `request_id` | `X-Request-ID` header-ის მნიშვნელობა, თუ გაიგზავნა, წინააღმდეგ შემთხვევაში გენერირდება |
| `user_id` | იღება ტოკენიდან, null არის თუ ტოკენი არ არის ან არასწორია |
| `method`, `path` | როგორც მოთხოვნაშია |
| `object_type`, `object_id` | იღება path-იდან (invoice, order, document), სხვა შემთხვევაში null |
| `status_code` | პასუხის სტატუსი |
| `source_ip` | `X-Lab-Source-IP` header-ის მნიშვნელობა, თუ გაიგზავნა, წინააღმდეგ შემთხვევაში კლიენტის მისამართი |
| `duration_ms` | დამუშავების დრო |

X-Sim-Time და X-Lab-Source-IP header-ების საშუალებით ტრაფიკის გენერატორი სიმულირებულ საათს და რამდენიმე წყარო მისამართი იყენებს.
