# BT4 - Phan tich lua chon REST cho Microservices hay SOAP cho Legacy

## 1. Boi canh quyet dinh

Cong ty tai chinh dang van hanh song song hai nhom he thong:

- Legacy core banking: xu ly giao dich tai chinh cot loi, yeu cau bao mat cao, do tin cay cao, tinh toan ven du lieu va kha nang ho tro giao dich phan tan.
- Microservices moi: phuc vu ung dung mobile/web, can phat trien nhanh, mo rong linh hoat, hieu suat cao va de tich hop voi nhieu client hien dai.

Khuyen nghi tong quat:

- Legacy core banking: uu tien SOAP cho cac tich hop giao dich nghiep vu cot loi.
- Microservices moi: uu tien REST cho cac API phuc vu mobile/web va cac service hien dai.

## 2. SOAP cho legacy core banking

### Ly do lua chon

SOAP phu hop hon voi legacy core banking vi no co he sinh thai tieu chuan doanh nghiep ro rang:

- `WS-Security`: ho tro ky so, ma hoa message, xac thuc o cap message.
- `WS-ReliableMessaging`: ho tro truyen thong diep tin cay hon trong cac tich hop phuc tap.
- `WS-AtomicTransaction`: phu hop voi cac bai toan giao dich phan tan can tinh nhat quan cao.
- WSDL: hop dong dich vu chat che, giup cac he thong enterprise tich hop theo contract ro rang.

### Hieu suat

SOAP thuong nang hon REST vi dung XML va envelope co cau truc bat buoc. Viec parse XML cung ton tai nhieu overhead hon JSON.

Tuy nhien, voi core banking, uu tien lon nhat khong phai la nhe nhat hay nhanh nhat, ma la do tin cay, tinh chuan hoa va kha nang kiem soat giao dich. Overhead cua SOAP co the chap nhan duoc cho cac giao dich tai chinh quan trong.

### Bao mat

SOAP manh trong moi truong enterprise vi WS-Security bao ve message doc lap voi kenh truyen. Thong diep van co the duoc ky va ma hoa khi di qua nhieu trung gian.

Dieu nay phu hop voi legacy banking, noi yeu cau audit, non-repudiation, compliance va bao mat cap message thuong nghiem ngat hon API thong thuong.

### Do phuc tap

SOAP phuc tap hon REST. Developer can quan ly WSDL, schema XML, envelope, namespace va cac chuan WS-*.

Nhung trong he thong legacy, su phuc tap nay doi lai hop dong dich vu chat che, tinh on dinh va kha nang kiem soat tot hon. Day la trade-off hop ly voi giao dich ngan hang cot loi.

### Kha nang tich hop

Nhieu nen tang enterprise cu nhu ESB, core banking, ERP, mainframe gateway da ho tro SOAP tot. SOAP cung khong bi rang buoc chi voi HTTP ma co the chay tren nhieu giao thuc nhu HTTP, SMTP hoac messaging middleware tuy he thong.

## 3. REST cho microservices moi

### Ly do lua chon

REST phu hop hon voi microservices vi no don gian, stateless, de cache, de scale ngang va than thien voi client mobile/web.

REST tan dung tot cac chuan HTTP:

- Method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`
- Status code: `200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `500`
- Header: `Accept`, `Content-Type`, `Authorization`
- Cache: `ETag`, `Cache-Control`

### Hieu suat

REST thuong nhe hon SOAP, dac biet khi dung JSON. Payload gon hon XML, parse nhanh hon va phu hop voi JavaScript/mobile client.

Voi ung dung mobile/web co luu luong cao, REST giup giam chi phi bang thong, giam latency va de scale hon.

### Bao mat

REST thuong su dung HTTPS ket hop voi token-based authentication nhu OAuth 2.0, OpenID Connect va JWT.

Cach nay phu hop voi microservices hien dai vi de tich hop voi API Gateway, Identity Provider, mobile app va SPA. Tuy nhien, neu can bao mat cap message qua nhieu trung gian phuc tap, REST can thiet ke them co che ky request/message rieng.

### Do phuc tap

REST don gian hon SOAP. Developer co the thiet ke API nhanh, test bang Postman/curl, doc bang OpenAPI/Swagger va tich hop voi nhieu ngon ngu lap trinh.

Do phuc tap thap hon giup microservices phat trien va trien khai nhanh hon.

### Kha nang phat trien

REST rat phu hop voi CI/CD va kien truc microservices. Moi service co the expose resource rieng, version API theo `/api/v1`, scale doc lap va thay doi nhanh hon so voi hop dong SOAP nang tinh schema.

### Kha nang tich hop

REST de tich hop voi web, mobile, frontend, partner API va cloud service. JSON la dinh dang pho bien, de doc, de debug va duoc ho tro rong rai.

## 4. So sanh nhanh SOAP va REST trong ngu canh cong ty

| Tieu chi | SOAP | REST |
| --- | --- | --- |
| Dinh dang du lieu | Chu yeu XML | Thuong la JSON, cung co the XML |
| Giao thuc truyen tai | HTTP, SMTP, FTP, messaging | Chu yeu HTTP/HTTPS |
| Tinh trang thai | Co the stateful hoac stateless | Stateless theo nguyen tac REST |
| Bao mat | WS-Security, ky/ma hoa message | HTTPS, OAuth2, JWT, API Gateway |
| Hop dong dich vu | WSDL rat chat che | OpenAPI/Swagger, linh hoat hon |
| Hieu suat | Nang hon do XML/envelope | Nhe hon, phu hop mobile/web |
| Do phuc tap | Cao | Thap den trung binh |
| Phu hop nhat | Enterprise legacy, giao dich nghiem ngat | Microservices, web/mobile API |

## 5. Khuyen nghi kien truc

### Legacy core banking

Nen dung SOAP cho cac luong giao dich cot loi nhu chuyen tien, doi soat, thanh toan lien ngan hang, dong bo he thong enterprise va cac tich hop can compliance cao.

Ly do:

- Can hop dong dich vu chat che bang WSDL.
- Can bao mat cap message voi WS-Security.
- Can kha nang ho tro transaction/reliability theo cac chuan WS-*.
- Phu hop voi nen tang enterprise va legacy san co.

### Microservices moi

Nen dung REST cho cac API phuc vu mobile app, web app, dashboard, tim kiem san pham/dich vu, profile nguoi dung, thong bao va cac service can scale nhanh.

Ly do:

- Payload JSON nhe, hieu suat tot.
- Stateless, de scale ngang.
- De phat trien nhanh va tich hop voi CI/CD.
- Than thien voi frontend/mobile va API Gateway.

### Chien luoc ket hop

Khong nen ep toan bo cong ty chi dung mot giao thuc. Nen dung mo hinh hybrid:

- Ben trong/legacy critical integration: SOAP.
- Ben ngoai hoac lop API hien dai: REST.
- Dung API Gateway hoac integration layer de REST clients goi vao cac capability legacy thong qua adapter SOAP.

Cach nay bao ve he thong core banking on dinh, dong thoi van cho phep nhom san pham so phat trien nhanh.

## 6. Glossary

- SOAP: Simple Object Access Protocol, giao thuc Web Service dua tren XML, co cau truc message chat che va he tieu chuan WS-* cho bao mat, reliability va transaction.
- REST: Representational State Transfer, phong cach kien truc su dung tai nguyen, HTTP method va stateless communication de xay dung API don gian, de mo rong.
- WSDL: Web Services Description Language, file mo ta contract cua SOAP service, gom operation, message, data type va endpoint.
- XML: Extensible Markup Language, dinh dang du lieu co cau truc, nghiem ngat, pho bien trong enterprise va SOAP.
- JSON: JavaScript Object Notation, dinh dang du lieu gon nhe, de doc, pho bien voi web/mobile va REST API.
- WS-Security: Bo tieu chuan bao mat cho SOAP, ho tro ky so, ma hoa va token bao mat o cap message.
- Idempotent: Tinh chat request duoc goi lap lai nhieu lan nhung trang thai cuoi cung khong thay doi them sau lan dau.
- Stateless: Server khong luu trang thai phien cua client giua cac request; moi request can chua du thong tin de xu ly.
- Content Negotiation: Co che client dung header nhu `Accept` de yeu cau dinh dang phan hoi, vi du JSON hoac XML.
- API Gateway: Lop trung gian quan ly routing, authentication, rate limit, logging va chuyen doi giua cac API/service.
