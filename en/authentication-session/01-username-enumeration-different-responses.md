### 01 - Username enumeration via different responses
* **Endpoint:** `POST /login` -> **Flaw:** Distinct error message between non-existent user (`Invalid username`) and valid user (`Incorrect password`) -> **Payload:** `username=<VALID_USER>&password=<FUZZ_LIST>` (Sniper)
