# Prezentare generală a protocolului MIA POS eComm

Acest document descrie în detaliu modul de funcționare a protocolului **MIA POS eComm** și pașii necesari pentru integrarea acestuia în sistemele comercianților.

---

## Documentație suplimentară

- [Documentația API (descărcați și deschideți în browser)](../mia-ecomm-api.html): descrie versiunea din decembrie 2026; codul de eroare `"4"` apare doar începând cu această versiune
- [Ghid de verificare a semnăturii](./signature-verification.md)
- [Plata pe pagina magazinului, fără redirecționare (versiune preliminară)](./embedded-checkout.md)

---

## Fluxul plății

### **1. Configurarea inițială**

Pentru a începe integrarea cu MIA POS eComm, comerciantul trebuie să configureze următorii parametri în sistemul său:

- **merchantId**: ID-ul comerciantului (unic pentru fiecare comerciant).
- **secretKey**: Cheia secretă pentru autentificare.
- **terminalId**: ID-ul terminalului utilizat pentru procesarea plăților.
- **language**: Limba interfeței de plată (de exemplu: `ro`, `en`, `ru`).
- **paymentType**: Tipul plății (`qr` pentru QR code sau `rtp` pentru Request to Pay).
- **ecommBaseUrl**: URL-ul de bază pentru API-ul MIA POS (ex. `https://ecomm-test.miapos.md`).

---

### **2. Colectarea informațiilor despre comandă**

Înainte de inițierea procesului de plată, comerciantul trebuie să colecteze următoarele informații despre comandă:

- **orderId**: Identificatorul comenzii dvs. (generat de comerciant). Păstrați-l unic la dvs.: MIA POS nu verifică dacă este unic, iar un `POST /ecomm/api/v1/pay` repetat cu același `orderId` creează o altă plată. Nu folosiți `;` în el (vezi [Ghidul de verificare a semnăturii](./signature-verification.md), secțiunea 3): începând cu versiunea din decembrie 2026, o solicitare cu `;` în `orderId` este refuzată cu `400` (`errorCode` `"1"`).
- **amount**: Suma plății (în format decimal, ex. `100.00`).
- **currency**: Moneda plății: codul alfabetic ISO 4217 cu majuscule (ex. `MDL`). Începând cu versiunea din decembrie 2026, orice altă valoare, inclusiv codul numeric `498` sau `mdl` cu minuscule, este refuzată cu `400` (`errorCode` `"1"`).
- **payDescription**: Descrierea plății (ex. `Plata pentru comanda #123`).
- **clientName**: (Opțional) Numele clientului.
- **clientPhone**: (Opțional) Numărul de telefon al clientului.
- **clientEmail**: (Opțional) Adresa de email a clientului.

---

### **3. Inițierea plății**

Atunci când clientul apasă pe butonul „Plătește cu MIA” în magazinul online, se execută următorii pași prin intermediul backend-ului comerciantului:

#### **3.1. Obținerea token-ului de acces**

Dacă comerciantul nu are un `refreshToken`, trebuie să obțină un `accessToken` și un `refreshToken` utilizând următorul endpoint:

- **Tip:** `POST`
- **Endpoint:** `/ecomm/api/v1/token`

**Limita de solicitări.** Solicitările către `POST /ecomm/api/v1/token` sunt limitate pe adresa IP a clientului (adresa serverului dumneavoastră, de la care MIA POS primește solicitarea). Limitele implicite, într-o fereastră de 60 de secunde: 300 de solicitări de token și 20 de autentificări refuzate (`merchantId` necunoscut sau `secretKey` greșit); banca poate stabili alte valori. După ce limita de autentificări refuzate este atinsă, orice solicitare de token de la acea adresă este refuzată până la sfârșitul ferestrei, inclusiv cele cu date corecte.

La depășirea limitei, endpoint-ul răspunde cu `429 Too Many Requests`, antetul `Retry-After` (numărul de secunde de așteptat) și corpul obișnuit de eroare:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 42
Cache-Control: no-store
Content-Type: application/json

{
  "errorCode": "3",
  "errorMessage": "Too many token requests, try again later"
}
```

Ce trebuie să facă integrarea:

- La `429`, așteptați numărul de secunde indicat în `Retry-After`, apoi repetați solicitarea.
- Nu repetați în buclă `merchantId` / `secretKey` refuzate: un răspuns `400` sau `401` nu se schimbă la repetare, verificați datele de acces (pentru un `400` cu `errorCode` `"4"`, vedeți mai jos).
- Păstrați `accessToken` primit până la expirare (`accessTokenExpiresIn`, în secunde) și reînnoiți-l prin `refreshToken` (secțiunea 3.2). Nu solicitați o nouă pereche de token-uri pentru fiecare operațiune.

**Comerciant neactivat de bancă.** Banca poate înregistra un comerciant care nu este încă activat. Un astfel de comerciant nu poate accepta plăți până când banca nu îl activează. Până atunci, solicitările `POST /ecomm/api/v1/token`, `POST /ecomm/api/v1/pay` și `POST /ecomm/api/v1/request-to-pay/direct` sunt refuzate cu `400 Bad Request` și codul de eroare `"4"`:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "errorCode": "4",
  "errorMessage": "Merchant is not activated"
}
```

> Codul `"4"` se returnează începând cu versiunea din decembrie 2026. Instalările cu o versiune mai veche nu îl returnează.

- `/ecomm/api/v1/token` răspunde astfel doar după ce `merchantId` și `secretKey` au fost acceptate; token-urile nu se emit. Cu un `secretKey` greșit, răspunsul este `401`, ca pentru orice comerciant. Acest refuz nu se numără la limita de autentificări refuzate, ci doar la limita de solicitări de token.
- `/ecomm/api/v1/pay` și `/ecomm/api/v1/request-to-pay/direct` nu creează nicio plată, iar clientului nu i se trimite nicio cerere de plată.

Ce trebuie să facă integrarea:

- Deosebiți acest răspuns de alte răspunsuri `400` după `errorCode` `"4"`, nu după textul din `errorMessage`.
- Nu repetați solicitarea în buclă: răspunsul nu se schimbă până când banca nu activează comerciantul. Datele de acces nu sunt cauza; comerciantul trebuie să se adreseze băncii sale.
- Refuzul încetează odată ce banca activează comerciantul.

#### **3.2. Reîmprospătarea token-ului**

Dacă comerciantul are un `refreshToken`, poate obține un nou `accessToken` folosind următorul endpoint:

- **Tip:** `POST`
- **Endpoint:** `/ecomm/api/v1/token/refresh`

#### **3.3. Înregistrarea plății**

După obținerea `accessToken`, comerciantul trebuie să înregistreze plata utilizând următorul endpoint:

- **Tip:** `POST`
- **Endpoint:** `/ecomm/api/v1/pay`

Clientul este redirecționat la URL-ul `checkoutPage` pentru finalizarea plății.

**Câmp opțional — `directRedirect`** (`boolean`, implicit: `false`, doar QR):

Când este setat la `true`, pagina de checkout redirecționează automat utilizatorii mobili către aplicația bancară pentru finalizarea plății QR, fără a fi necesară apăsarea manuală a unui buton. Pagina continuă să verifice statusul plății în fundal și redirecționează către `successUrl`/`failUrl` la finalizare.

---

### **4. Gestionarea rezultatelor plății**

#### **4.1. Plata nereușită**

Dacă plata eșuează, clientul este redirecționat către `failUrl`. În acest caz, comerciantul poate verifica statusul plății folosind următorul endpoint:

- **Tip:** `GET`
- **Endpoint:** `/ecomm/api/v1/payment/{paymentId}`

#### **4.2. Plata reușită**

Dacă plata este finalizată cu succes, clientul este redirecționat către `successUrl`. Comerciantul trebuie să verifice statusul plății folosind același endpoint:

- **Tip:** `GET`
- **Endpoint:** `/ecomm/api/v1/payment/{paymentId}`

---

### **5. Callback-uri securizate**

Sistemul MIA POS trimite rezultatele tranzacțiilor către `callbackUrl` sub forma unui request `POST`. Comerciantul trebuie să verifice semnătura utilizând cheia publică obținută de la:

- **Tip:** `GET`
- **Endpoint:** `/ecomm/api/v1/public-key`
- **Antet:** `Authorization: Bearer <accessToken>`

Callback-ul se trimite doar cu un status final: `SUCCESS`, `EXPIRED` sau `FAILED`. O semnătură validă nu înseamnă încă că plata este a dvs.: acceptați doar câmpurile din ghid, verificați `status`, `paymentId`, `amount`, `currency` și `terminalId` față de comanda dvs. și confirmați statusul cu `GET /ecomm/api/v1/payment/{paymentId}` înainte de a livra marfa.

Consultați [Ghidul de verificare a semnăturii](./signature-verification.md) pentru detalii.

**Livrare și reîncercări.** Dați ca `callbackUrl` adresa HTTPS finală și nu vă bazați pe redirecționări. Răspundeți cu orice cod `2xx` după ce ați acceptat callback-ul. Dacă serverul dvs. răspunde cu alt cod, nu răspunde în 60 de secunde sau nu poate fi accesat, MIA POS trimite callback-ul din nou după 30 s, 2 min, 10 min, 30 min, 2 h, 6 h, 12 h și 24 h: până la 9 încercări în aproximativ 45 de ore. Fiecare încercare are același corp și aceeași semnătură, așa că același `paymentId` cu același `status` poate sosi de mai multe ori: procesați-l o singură dată și răspundeți `2xx` la reîncercări. Callback-urile pot veni și în altă ordine: `SUCCESS` este final, deci nu mutați niciodată o comandă din `SUCCESS` din cauza unui callback `EXPIRED` sau `FAILED` venit mai târziu; dacă un callback aduce alt status decât cel procesat înainte, confirmați-l cu `GET /ecomm/api/v1/payment/{paymentId}` înainte de a acționa. Dacă toate cele 9 încercări eșuează, callback-ul nu mai este trimis; verificați rezultatul prin `GET /ecomm/api/v1/payment/{paymentId}`.

**Adrese permise.** Începând cu versiunea din decembrie 2026, `callbackUrl` trebuie să fie o adresă publică din internet: nu o adresă dintr-un interval privat, intern, local, de serviciu sau rezervat (de exemplu `localhost`, `10.x.x.x`, `172.16.x.x`–`172.31.x.x`, `192.168.x.x`) și nici un nume care se rezolvă într-o astfel de adresă. Dacă această verificare este activată la banca dvs., MIA POS nu trimite callback-uri către astfel de adrese; dacă serverul dvs. răspunde cu o redirecționare, adresa ei este verificată la fel. Un callback refuzat de verificare se socotește încercare eșuată: după reîncercările obișnuite nu mai este trimis, așa că verificați rezultatul prin `GET /ecomm/api/v1/payment/{paymentId}`. Callback-ul pleacă de la MIA POS către adresa dvs. direct, nu printr-un proxy, așa că serverul trebuie să fie accesibil din internet la această adresă.

---
