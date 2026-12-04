# Инструкция по проверке подписи

**Версия 2, 30.11.2026.** Что изменилось по сравнению с прошлой версией: строка собирается из значений ровно в том виде, в каком они записаны в JSON; принимаются только перечисленные поля; описано, что проверять после проверки подписи; добавлены тестовые данные, на которых можно проверить свой код.

---

## 1. Что подписывается

Когда оплата приходит в конечный статус, MIA POS отправляет `POST` на `callbackUrl` мерчанта с телом в JSON (`Content-Type: application/json; charset=utf-8`):

```json
{
  "result": {
    "terminalId": "YOUR_TERMINAL_ID",
    "orderId": "ORD-1001",
    "paymentId": "5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10",
    "status": "SUCCESS",
    "amount": 50.00,
    "currency": "MDL",
    "paymentType": "qr",
    "paymentDate": "2026-10-25T09:00:00",
    "swiftMessageId": "FT26298XYZ01",
    "swiftPayerBank": "AGRNMD2X"
  },
  "signature": "BASE64_SIGNATURE"
}
```

`signature` — подпись `SHA256withRSA` (RSA, дополнение PKCS#1 v1.5, SHA-256) в Base64 над строкой, собранной из объекта `result`.

Поля `result`:

| Поле | Когда есть | Значение |
| --- | --- | --- |
| `amount` | всегда | десятичное число с двумя знаками после точки: `50.00`, `145.25` |
| `currency` | всегда | `MDL` |
| `orderId` | всегда | номер заказа мерчанта |
| `paymentDate` | всегда | `yyyy-MM-dd'T'HH:mm:ss`, без часового пояса. Для `SUCCESS` — время оплаты, которое сообщил банк; для остальных статусов — время создания запроса на оплату |
| `paymentId` | всегда | UUID запроса на оплату в MIA POS |
| `paymentType` | всегда | `qr` или `rtp` (строчными) |
| `status` | всегда | `SUCCESS`, `EXPIRED` или `FAILED` |
| `swiftMessageId` | если банк его сообщил (`SUCCESS`) | |
| `swiftPayerBank` | если банк его сообщил (`SUCCESS`) | |
| `terminalId` | всегда | |

Поле без значения не отправляется совсем: `null` в `result` не бывает.

---

## 2. Получение публичного ключа

```text
GET https://{ecomm_host}/ecomm/api/v1/public-key
Authorization: Bearer {accessToken}
```

`accessToken` — токен из `POST /ecomm/api/v1/token` (тот же, что для `POST /ecomm/api/v1/pay`). Без него ответ `401`.

```json
{ "publicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..." }
```

`publicKey` — Base64 от структуры X.509 `SubjectPublicKeyInfo` RSA-ключа в кодировке DER, без заголовка PEM. Ключ принадлежит установке MIA POS, а не мерчанту: у тестовой среды и у каждого банка свой ключ. Храните его в кэше. Если подписи колбэков перестали сходиться, запросите ключ заново, но не чаще раза в несколько минут: один несошедшийся колбэк — не повод менять ключ. Берите ключ только этим запросом, по HTTPS; никогда не из колбэка и не из другого источника.

---

## 3. Сборка строки для проверки

1. Возьмите поля `result` **в том виде, в каком они пришли в JSON**. Отсутствующее поле в строку не входит.
2. Отсортируйте поля по имени, по алфавиту, с учётом регистра (как `String.compareTo` в Java или `sorted()` в Python).
3. Соедините **значения как текст** через `;`: числа ровно так, как записаны в JSON (`50.00`), строки — их декодированным значением JSON (тем, что возвращает парсер JSON для строки). Ничего не преобразуйте.

Значения соединяются через `;` без экранирования. Поэтому:

- не используйте `;` в своём `orderId`;
- принимайте только поля из списка в разделе 1 и отвергайте тело, в котором у `result` есть любое другое поле или значение с `;`. Примеры в разделах 5 и 6 это проверяют. Если MIA POS добавит поле в `result`, она заранее об этом объявит; пока вы не добавите его в свой список, такие колбэки не пройдут проверку.

Когда есть все поля, порядок такой:

```text
amount;currency;orderId;paymentDate;paymentId;paymentType;status;swiftMessageId;swiftPayerBank;terminalId
```

Для JSON выше строка такая:

```text
50.00;MDL;ORD-1001;2026-10-25T09:00:00;5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10;qr;SUCCESS;FT26298XYZ01;AGRNMD2X;YOUR_TERMINAL_ID
```

У оплаты `EXPIRED` полей банка нет:

```json
{"terminalId":"YOUR_TERMINAL_ID","orderId":"ORD-1002","paymentId":"0b1d7a52-6f2e-4c8a-9d13-2e5f8a7c4b90","status":"EXPIRED","amount":12.00,"currency":"MDL","paymentType":"qr","paymentDate":"2026-10-25T09:10:00"}
```

```text
12.00;MDL;ORD-1002;2026-10-25T09:10:00;0b1d7a52-6f2e-4c8a-9d13-2e5f8a7c4b90;qr;EXPIRED;YOUR_TERMINAL_ID
```

---

## 4. Проверка

Проверьте `signature` (после декодирования из Base64) над **байтами UTF-8** строки алгоритмом `SHA256withRSA` и публичным ключом из раздела 2.

**Отказ при любой ошибке.** Принимайте колбэк, только если проверка прошла. При любой неудаче или исключении: не выполняйте заказ, отвечайте статусом не `2xx` (MIA POS повторит колбэк, см. раздел 8), запишите неудачу в журнал, не доверяя ни одному полю тела, и проверьте ожидающие заказы через `GET /ecomm/api/v1/payment/{paymentId}` по сохранённому у вас `paymentId`.

Верная подпись доказывает, что этот `result` отправила MIA POS, но не то, что он про ваш заказ: один ключ подписывает колбэки всех мерчантов установки. После проверки и до выполнения заказа сверьте проверенные значения:

- `status` равен `SUCCESS`; при `EXPIRED` и `FAILED` заказ не выполняется никогда;
- `paymentId` — тот, что вы получили от `POST /ecomm/api/v1/pay` для этого заказа (одного `orderId` мало: MIA POS не проверяет его уникальность);
- `amount` и `currency` совпадают с заказом, `terminalId` — ваш терминал. Сравнивайте `amount` как десятичное число (`BigDecimal.compareTo` в Java, `Decimal` в Python), никогда как число с плавающей точкой.

Ищите заказ по проверенному `paymentId`, а не по `orderId`. Никогда не убирайте сверку `paymentId` и `terminalId`.

Берите эти значения только из проверенных полей (их возвращают примеры ниже), никогда из повторного разбора тела. Перед отгрузкой товара подтвердите статус через `GET /ecomm/api/v1/payment/{paymentId}`: он отвечает только по вашим оплатам. Проверьте в его ответе, что `status` равен `SUCCESS`, а `amount`, `currency` и `terminalId` совпадают с заказом.

Эти проверки решают, выполнять ли заказ, а не что ответить: если подпись верна, отвечайте `2xx`, в том числе на `EXPIRED`, `FAILED` и повторы. Иначе MIA POS будет повторять колбэк. Колбэк, который не прошёл проверку, по-прежнему получает ответ не `2xx`.

---

## 5. Пример на Java

Нужен только `jackson-core` 2.10 или новее (потоковый парсер), Java 11 или новее. Передавайте тело запроса ровно таким, каким оно пришло: если фреймворк уже превратил его в объект или `Map`, исходный текст `amount` потерян. `verify` возвращает проверенные поля `result` или ничего; исключений не бросает.

```java
import com.fasterxml.jackson.core.JsonFactory;
import com.fasterxml.jackson.core.JsonParser;
import com.fasterxml.jackson.core.JsonToken;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;
import java.security.KeyFactory;
import java.security.PublicKey;
import java.security.Signature;
import java.security.spec.X509EncodedKeySpec;
import java.util.Base64;
import java.util.Collections;
import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.TreeMap;

/** Verifies the signature of a MIA POS ecomm callback. Needs only jackson-core 2.10+ (streaming API). */
public final class MiaCallbackSignature {

    /** The fields MIA POS signs. Any other field name is rejected. */
    private static final Set<String> SIGNED_FIELDS = Set.of("amount", "currency", "orderId", "paymentDate",
            "paymentId", "paymentType", "status", "swiftMessageId", "swiftPayerBank", "terminalId");

    private MiaCallbackSignature() {
    }

    /**
     * @param rawBody         the callback request body exactly as received, decoded as UTF-8
     * @param publicKeyBase64 the publicKey from GET /ecomm/api/v1/public-key
     * @return the fields of result, as text, when the signature is valid; empty otherwise (fail closed).
     *         Read orderId, paymentId, status, amount, currency and terminalId only from this map.
     */
    public static Optional<Map<String, String>> verify(String rawBody, String publicKeyBase64) {
        try {
            Map<String, String> result = null;
            String signature = null;
            try (JsonParser parser = new JsonFactory().createParser(rawBody)) {
                if (parser.nextToken() != JsonToken.START_OBJECT) {
                    return Optional.empty();
                }
                while (parser.nextToken() == JsonToken.FIELD_NAME) {
                    String name = parser.currentName();
                    JsonToken value = parser.nextToken();
                    if ("result".equals(name)) {
                        if (result != null || value != JsonToken.START_OBJECT) {
                            return Optional.empty(); // result sent twice or not an object
                        }
                        result = readResult(parser);
                        if (result == null) {
                            return Optional.empty();
                        }
                    } else if ("signature".equals(name)) {
                        if (signature != null || value != JsonToken.VALUE_STRING) {
                            return Optional.empty(); // signature sent twice or not a string
                        }
                        signature = parser.getText();
                    } else {
                        parser.skipChildren(); // a top-level field this code does not know: not signed, not used
                    }
                }
                if (parser.nextToken() != null) {
                    return Optional.empty(); // something after the JSON object
                }
            }
            if (result == null || result.isEmpty() || signature == null) {
                return Optional.empty();
            }

            String signString = String.join(";", result.values());

            PublicKey publicKey = KeyFactory.getInstance("RSA")
                    .generatePublic(new X509EncodedKeySpec(Base64.getDecoder().decode(publicKeyBase64)));
            Signature verifier = Signature.getInstance("SHA256withRSA");
            verifier.initVerify(publicKey);
            verifier.update(signString.getBytes(StandardCharsets.UTF_8));
            return verifier.verify(Base64.getDecoder().decode(signature))
                    ? Optional.of(Collections.unmodifiableMap(result))
                    : Optional.empty();
        } catch (IOException | GeneralSecurityException | RuntimeException e) {
            return Optional.empty(); // malformed or missing body, signature or key: not verified
        }
    }

    /**
     * The fields of result as written in the JSON, sorted by name; null if a field is unknown, repeated, not a plain
     * value or contains ';'.
     */
    private static Map<String, String> readResult(JsonParser parser) throws IOException {
        Map<String, String> result = new TreeMap<>(); // sorted by field name, as String.compareTo
        while (parser.nextToken() == JsonToken.FIELD_NAME) {
            String field = parser.currentName();
            JsonToken value = parser.nextToken();
            // MIA POS sends only plain values: an object, an array or null is not its body
            if (!SIGNED_FIELDS.contains(field) || !value.isScalarValue() || value == JsonToken.VALUE_NULL) {
                return null;
            }
            String text = parser.getText(); // the value as written in the JSON: 50.00 stays "50.00"
            if (text.contains(";") || result.put(field, text) != null) {
                return null;
            }
        }
        return result;
    }
}
```

---

## 6. Пример на Python

Python 3.9 или новее, пакет `cryptography`. `verify_callback` возвращает проверенные поля `result` или `None`; на плохое тело, подпись или ключ исключений не бросает.

```python
import base64
import json
from typing import Dict, Optional

from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding

# The fields MIA POS signs. Any other field name is rejected.
SIGNED_FIELDS = frozenset({"amount", "currency", "orderId", "paymentDate", "paymentId", "paymentType", "status",
                           "swiftMessageId", "swiftPayerBank", "terminalId"})


def _reject_duplicates(pairs):
    names = [name for name, _ in pairs]
    if len(names) != len(set(names)):
        raise ValueError("a field is sent twice: MIA POS never sends such a body")
    return dict(pairs)


def _as_text(value) -> str:
    if isinstance(value, bool):
        return "true" if value else "false"
    return value  # strings, and numbers kept as text by parse_float/parse_int


def verify_callback(raw_body: str, public_key_base64: str) -> Optional[Dict[str, str]]:
    """Returns the fields of result, as text, when the signature is valid; None otherwise (fail closed).

    raw_body: the request body exactly as received (bytes decoded as UTF-8).
    Read orderId, paymentId, status, amount, currency and terminalId only from the returned dict.
    """
    try:
        # parse_float/parse_int keep numbers as the text written in the JSON: "50.00" stays "50.00"
        data = json.loads(raw_body, parse_float=str, parse_int=str, object_pairs_hook=_reject_duplicates)
        result, signature = data["result"], data["signature"]
        if not isinstance(result, dict) or not result or not isinstance(signature, str):
            return None
        # MIA POS sends only plain values: an object, a list or null in result is not its body
        if any(value is None or isinstance(value, (dict, list)) for value in result.values()):
            return None
        fields = {name: _as_text(value) for name, value in result.items()}
        # accept only the listed fields, with values without ';'
        if not fields.keys() <= SIGNED_FIELDS or any(";" in value for value in fields.values()):
            return None
        sign_string = ";".join(fields[name] for name in sorted(fields))
        public_key = serialization.load_der_public_key(base64.b64decode(public_key_base64, validate=True))
        public_key.verify(base64.b64decode(signature, validate=True), sign_string.encode("utf-8"),
                          padding.PKCS1v15(), hashes.SHA256())
        return fields
    except Exception:  # noqa: BLE001 - fail closed: any error means not verified
        return None  # malformed body, signature or key, or InvalidSignature
```

---

## 7. Частые ошибки

| Ошибка | Что происходит |
| --- | --- |
| `amount` разобран как число с плавающей точкой (`json.loads` по умолчанию, Jackson в `Map`, `JSON.parse` в JavaScript, `json_decode` в PHP) | `50.00` превращается в `50.0` или `50`, строка не совпадает, проверка не проходит для любой суммы, которая кончается на `0` |
| `paymentType` пропущен | строка не совпадает у каждого колбэка |
| К `paymentDate` добавлен часовой пояс или дата переформатирована | строка не совпадает |
| Отсутствующие поля добавлены пустыми значениями (`;;`) | строка не совпадает у колбэков `EXPIRED` и `FAILED` |
| Тело пересериализовано перед проверкой | значения полей могут поменять вид; всегда берите тело как пришло |
| Подпись проверена, а `status`, `paymentId`, `amount` и `terminalId` с заказом не сверены | настоящий колбэк другой оплаты или другого мерчанта принимается за ваш заказ |
| Принимаются поля вне списка из раздела 1 или значения с `;` | нарушено правило раздела 3: такое тело нужно отвергать |
| Значения взяты из повторного разбора тела, а не из проверенных полей | тело с повторённым полем может пройти проверку и всё равно отдать вашему коду другое значение |
| Исключение при проверке записано в журнал и проигнорировано | поддельные колбэки принимаются; любое исключение считайте неудачной проверкой |
| Публичный ключ запрошен по `/api/v1/public-key` или без токена доступа | вместо ключа ошибка (`401` без токена, статус ошибки с токеном): адрес — `/ecomm/api/v1/public-key`, с `Authorization: Bearer` |

---

## 8. Доставка колбэка, коротко

- Отправляется только с конечным статусом: `SUCCESS`, `EXPIRED`, `FAILED`.
- Любой ответ `2xx` в течение 60 секунд принимает колбэк. Иначе он повторяется через 30 с, 2 мин, 10 мин, 30 мин, 2 ч, 6 ч, 12 ч и 24 ч (не больше 9 попыток) с **тем же телом и той же подписью**.
- Колбэк может прийти больше одного раза, и времени отправки в нём нет (`paymentDate` — время оплаты, а не колбэка): обрабатывайте его идемпотентно по `paymentId` и `status` (повтор с тем же статусом ничего не меняет) и выполняйте каждый заказ один раз. `SUCCESS` окончателен: никогда не уводите заказ из `SUCCESS` из-за пришедшего позже колбэка `EXPIRED` или `FAILED`, колбэки могут прийти не по порядку. Если колбэк принёс не тот статус, который вы уже обработали, подтвердите его через `GET /ecomm/api/v1/payment/{paymentId}`, прежде чем действовать. Если колбэк не пришёл, проверьте оплату через `GET /ecomm/api/v1/payment/{paymentId}`.
- Указывайте в `callbackUrl` конечный адрес с HTTPS и не полагайтесь на перенаправления. По обычному HTTP колбэк могут прочитать по дороге.
- Начиная с выпуска декабря 2026 года `callbackUrl` — только публичный адрес в интернете. Если эта проверка включена у вашего банка, колбэк не отправляется на частные, внутренние, локальные, служебные и зарезервированные адреса, на имена, которые в них разрешаются, и на такой адрес после перенаправления. MIA POS вызывает ваш адрес напрямую, без прокси.

Подробнее — в [Описании протокола](./protocol-overview.md), раздел 5, и в [документации API](../mia-ecomm-api.html) (разделы «Callback delivery» и «Verifying the callback signature»).

---

## 9. Тестовые данные

**ТОЛЬКО ДЛЯ ТЕСТОВ. Не используйте этот ключ нигде, кроме модульных тестов.** Тестовый ключ сделан только для этого документа и больше нигде не используется. С ним код из разделов 5 и 6 должен вернуть проверенные поля для тела ниже (непустой `Optional` в Java, `dict` в Python) и ничего (`Optional.empty()` / `None`), если изменить любой символ в `result`. Настоящие колбэки подписаны ключом установки из раздела 2. Никогда не настраивайте этот тестовый ключ в боевой или промежуточной среде: там колбэк, подписанный им, должен отвергаться.

Публичный ключ:

```text
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAg4KwfZRagKequQRYafbzOyzlvdcjJyWdMl/f2wHmC41UJ9hqBoIP61mPViaAaToZsbG1EUlL1Ro9EtvarBVRFm48jf6+uW2+2bu2eH37l+awbUydiS0s4/rTT88Blk5mSMm0Eyv+0Eni/IIhhPJMW9T7fATzlg51RixqxA14hUz3RXhJC25eKvBgjQL/rJlMOMGQm5CyaZA94ymk8K84qz10Y2lA7IPszSk9BWzyBCa9WVvuTa9Cq/bKgLRStOh7r4DglSj+cHF/jOQKcG8IWE9E2CDVupOE0TdesfYn7fU6XsTotirSUYAe5KWcnejTpgx2dtNKI/FiB7Uf22ioIQIDAQAB
```

Тело колбэка (одной строкой, ровно как отправляется):

```text
{"result":{"terminalId":"YOUR_TERMINAL_ID","orderId":"ORD-1001","paymentId":"5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10","status":"SUCCESS","amount":50.00,"currency":"MDL","paymentType":"qr","paymentDate":"2026-10-25T09:00:00","swiftMessageId":"FT26298XYZ01","swiftPayerBank":"AGRNMD2X"},"signature":"P/TaAy92eWHyqrSTLIdNEhQfXn2zi4+nFjrFz4FXPkHulG5hHazNl6CMi03Qm4bNlq3riw8xTRM5O7MuZHgh8OSkiemu6hEVNrDn2SpXNbENJtNqTd3lYUkxygUFNNXnggb4uSURQXtjB79NfD5rusLOxiN5MUTpir5JRNPiPl5ZfK5BawYjiJx8KLj90Lym3LSuh9O4IGZomhmK/j9sPuJEvnnXxnzbs6lH+MoB9HCsZGvG1ae01RDeKCz7wImQyveqr14svanEGXIFqMzgMdMbCAjrPzlSMsB5Ulx1nJZpmBuz3Q+XsX3zqMo6v2HduYjV/tpTJ8ruUhEJmiM4Jg=="}
```

Строка для проверки:

```text
50.00;MDL;ORD-1001;2026-10-25T09:00:00;5f0c2b9e-3c1d-4d3e-9a51-0b6f7c2d8e10;qr;SUCCESS;FT26298XYZ01;AGRNMD2X;YOUR_TERMINAL_ID
```
