# Vehicle RC Verification APIs for Indian Vehicles

The provided JSON sample shows comprehensive **vehicle registration (RC) details**, such as the registration number, owner name, chassis/engine numbers, registration authority, insurance information, fitness/tax validity and other metadata.  These details come from the **VAHAN** database maintained by India’s Ministry of Road Transport & Highways.  Several third‑party APIs offer similar data to businesses (banks, insurers, fleet platforms etc.) through official or authorised channels.  Below are major API options that match the sample data and allow programmatic RC verification.

## 1. Cashfree’s Vehicle RC Verification API (Secure ID)

Cashfree provides a **Secure ID** API for verifying registration certificates (RC).  Requests are made via an HTTP `POST` request to Cashfree’s API and require a `verification_id` (a unique reference created by the integrator) and the **vehicle registration number**.  Authentication uses Cashfree client ID and secret keys.  A typical cURL request looks like this:

```
curl --request POST \
  --url https://sandbox.cashfree.com/verification/vehicle-rc \
  --header 'Content‑Type: application/json' \
  --header 'x‑client‑id: <your‑client‑id>' \
  --header 'x‑client‑secret: <your‑client‑secret>' \
  --data '{ "verification_id": "test001", "vehicle_number": "PY01MW8769" }'
```

A successful response returns an extensive JSON object containing the vehicle’s registration number (`reg_no`), class, chassis and engine numbers, manufacturer/model, colour, fuel type, registration and fitness/expiry dates, insurance company and policy number, owner details and address, financier details, chassis/engine mask flags, and multiple capacity/weight parameters【752439500862304†L215-L349】.  Each call also returns the **RC status** and the date for which the status is valid【752439500862304†L215-L349】.  Cashfree’s documentation lists the required headers (client ID and secret) and notes that a signature header (`x‑cf‑signature`) may be used if two‑factor authentication is enabled【752439500862304†L351-L374】.

## 2. Masters India Vahan/Vehicle Detail API

Masters India exposes a **Vehicle Detail API (Vahan)** that connects to the VAHAN database.  The API is a `POST` request to `https://api‑platform.mastersindia.co/api/v2/sbt/VAHAN/` with a JSON body containing the vehicle number (e.g., `{ "vehiclenumber": "AB03Y8611"}`【862795294927363†L8-L16】.  The API returns a structured response inside an XML‑like string, including:

- Registration number and date
- Owner serial number and masked owner name/father’s name
- Present and permanent addresses (masked)
- Mobile number (masked)
- Vehicle category and class description (e.g., “Goods Carrier”)
- Chassis and engine numbers (masked)
- Manufacturer description and model
- Body type, fuel description and colour
- Norms description (e.g., Bharat Stage‑IV)
- Fitness/tax validity, insurance company and policy number

The sample response shows these fields and indicates the data is pulled directly from government records【862795294927363†L18-L84】.  Masters India returns data even when the registration has expired (fields like `rc_status` or `Fitness Expired`)【862795294927363†L80-L84】, which is useful for compliance checks.

## 3. Perfios Vehicle RC Verification API

Perfios offers a **Vehicle RC Verification API** through its Perfios Verify suite.  According to Perfios documentation, the API:

- **Provides real‑time verification** by accessing authorised databases across all Indian states and union territories【183256580904233†L240-L263】.
- Returns comprehensive vehicle details such as owner name and father’s name, full registration address, registration number, maker and model, manufacturing and registration dates, chassis and engine numbers, vehicle class/body type, fuel type, seating capacity, colour, unladen weight, RC status, fitness certificate validity, pollution certificate details, RTO office, hypothecation/financer details, previous owner count and blacklist status【183256580904233†L352-L370】.
- Highlights **99.9 % uptime** and **bank‑grade security** with encryption and compliance certifications【183256580904233†L269-L278】.

Perfios positions the API for lending, insurance, mobility/logistics and used‑car platforms; it allows instant verification, fraud detection, and regulatory compliance【183256580904233†L280-L333】.  To access the API, businesses must register for an account, test in a sandbox, and then subscribe for production access【183256580904233†L333-L349】.

## 4. Surepass RC Status Check API

Surepass offers an RC Status Check API that enables real‑time RC verification with minimal input.  The API workflow involves:

1. **Input** – supply the vehicle registration number;
2. **Processing** – Surepass fetches data from the official database;
3. **Output** – returns owner’s name, vehicle class, registration date and status, and fitness certificate details【457287431760810†L1005-L1035】.

The service emphasises use cases such as insurance issuance, fleet management and vehicle loan verification and claims to reduce fraud and ensure compliance【457287431760810†L1036-L1046】.  Although the website does not display request/response samples, it describes the API’s functionality and indicates that bulk verification is supported【457287431760810†L1018-L1035】.

## 5. Eko RC Verification API

Eko’s RC Verification API provides over **30 vehicle data fields**, including owner information, RC status, insurance validity, chassis/engine numbers, financer details and more【544718941326736†L90-L102】.  It supports real‑time verification and fraud prevention by authenticating vehicle details from government databases【544718941326736†L90-L117】.  The API’s documentation notes that entering a vehicle registration number fetches data from official transport records and returns detailed RC information to ensure regulatory compliance【544718941326736†L155-L159】.  Eko emphasises seamless integration and simple documentation【544718941326736†L123-L136】; however, users must sign up to obtain API keys and access full endpoint documentation.

## 6. Attestr Vehicle RC Check API

Attestr provides a **Vehicle RC Check API** as part of its Parivahan suite.  Using Attestr’s API console (accessible after authentication), one can view the API details:

- **Endpoint:** `POST https://api.attestr.com/api/v2/public/check/rc`【180575137022647†screenshot】.
- **Headers:** `Content‑Type: application/json` and an `Authorization` header containing a basic token【180575137022647†screenshot】.
- **Request body:** JSON with the vehicle registration number (e.g., `{ "rcNumber": "TN12XX2345" }`)【551664442702611†screenshot】.

The Attestr API checks the registration number against the VAHAN database and returns vehicle data, including owner information, registration dates, chassis/engine numbers, vehicle type, insurance details and fitness/tax validity.  Full response examples are available in the Attestr dashboard.

## 7. Other RC Verification APIs

Several other providers deliver RC verification through their platforms:

- **RapidAPI – Vehicle RC Information / Verification:**  RapidAPI hosts multiple RC verification APIs (e.g., `vehicle-rc-information`, `vehicle-rc-verification-advanced` and `rc-verification`) that fetch vehicle information from VAHAN.  These APIs generally require a POST request with a registration number and return owner name, vehicle make/model, chassis & engine numbers, RC status, insurance details and more.  The advanced version supports asynchronous verification with group/task IDs.
- **AI‑Fintech Vehicle RC Verification API:**  AI‑Fintech’s API validates RC numbers and confirms RC status.  Their site notes that the API verifies information directly from the RTO department and can detect fraudulent registrations【268384911449379†L45-L56】【268384911449379†L81-L92】.  Requests may include the RC number or an uploaded RC document; the API returns RC status and all details printed on the RC【268384911449379†L102-L116】.
- **Signzy (via DrapCode integration):**  Signzy’s RC Verification API can be integrated via platforms like DrapCode.  It provides real‑time RC validation, fraud‑prevention mechanisms, owner authentication, chassis/engine verification and automated data retrieval【252482211651830†L142-L170】.

## Summary Table of Key APIs

| Provider / API | Endpoint & Method* | Data Returned / Notes |
|---|---|---|
| **Cashfree Secure ID** | POST `/verification/vehicle-rc` with `verification_id` and `vehicle_number`【752439500862304†L215-L239】 | Returns registration number, class, chassis & engine nos., manufacturer/model, colour, fuel type, owner details, addresses, RC status, insurance & financier details, fitness/tax validity【752439500862304†L215-L349】. Requires client ID & secret【752439500862304†L351-L375】. |
| **Masters India Vahan** | POST `https://api-platform.mastersindia.co/api/v2/sbt/VAHAN/` with JSON body `{ "vehiclenumber": "AB03Y8611" }`【862795294927363†L8-L16】 | Returns owner name/father’s name (masked), present/permanent addresses, chassis & engine nos., manufacturer/model, body/fuel types, colours, fitness and tax validity, insurance company & policy number, RC status etc.【862795294927363†L18-L84】. |
| **Perfios Verify** | REST API (URL provided after registration); test via sandbox. | Provides 25+ data fields: owner & father name, full registration address, vehicle reg. number, maker/model, manufacturing & reg. dates, chassis/engine nos., vehicle class/body type, fuel type, seating capacity, colour & weight, RC status, fitness & pollution certificate details, RTO office, hypothecation details, previous owners & blacklist status【183256580904233†L352-L370】. |
| **Surepass RC Status Check** | API endpoint not publicly shown; requires key. Input is the vehicle number【457287431760810†L1018-L1035】. | Returns owner’s name, vehicle class, registration date/status and fitness certificate details【457287431760810†L1018-L1035】; supports bulk verification【457287431760810†L1018-L1035】. |
| **Eko RC Verification** | Access via `rc-verification-api` (requires sign‑up). | Provides over 30 vehicle details (owner info, RC status, insurance validity, chassis/engine nos., financer details etc.)【544718941326736†L90-L145】. Real‑time verification and fraud prevention【544718941326736†L90-L117】. |
| **Attestr Vehicle RC Check** | POST `https://api.attestr.com/api/v2/public/check/rc` with JSON body containing `rcNumber`【180575137022647†screenshot】. | Returns vehicle data from VAHAN; requires authentication. |

\*Endpoints may vary between sandbox and production environments. Always consult the provider’s latest documentation for authentication and rate limits.

## Choosing an API

The best API depends on your use case and integration needs:

- **For full‑fledged vehicle details and compliance checks**, Cashfree’s Secure ID and Perfios’ RC Verification API provide comprehensive datasets (including insurance and fitness validity).  They also offer sandbox environments for testing.
- **If you need quick RC status verification or bulk checks**, Surepass’s RC Status Check API is designed for high‑throughput and returns key status information (owner name, class and registration/fitness status)【457287431760810†L1005-L1035】.
- **For simple data extraction or small projects**, RapidAPI’s Vehicle RC Information or Attestr’s RC Check API offer a quick way to fetch basic RC details without lengthy onboarding.  Keep in mind that RapidAPI often requires a subscription and rate limits apply.

Always verify that the chosen API complies with data‑protection laws (such as the Indian DPDP Act) and obtain the vehicle owner’s consent where required.  Signing up for API keys and reading provider documentation is essential before integrating these services.
