### `!autobet <amount> <times>`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Automatically gamble multiple times  
- **TH:** พนันอัตโนมัติหลายครั้ง

**Aliases:**  
- **EN:** `ab`  
- **TH:** None

**Arguments:**

| Name   | Type | Description | Required |
|--------|------|-------------|----------|
| amount | number | EN: Amount of money per bet <br> TH: จำนวนเงินต่อการพนัน | Yes |
| times  | number | EN: Number of times to auto-bet <br> TH: จำนวนครั้งที่จะพนันอัตโนมัติ | Yes |

**Examples:**  
- `!autobet 100 5`  

---

### `!balance [user]`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Check your balance  
- **TH:** ตรวจสอบยอดเงินของคุณ

**Aliases:**  
- **EN:** `bal`, `money`  
- **TH:** None

**Arguments:**

| Name | Type | Description | Required |
|------|------|-------------|----------|
| user | user | EN: User to check balance <br> TH: ผู้ใช้ที่ต้องการตรวจสอบยอดเงิน | No |

**Examples:**  
- `!balance`  
- `!balance @friend`  

---

### `!gamble [amount]`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** For you, gambling addict  
- **TH:** สำหรับคนติดพนันอย่างคุณ

**Aliases:**  
- **EN:** `bet`  
- **TH:** None

**Arguments:**

| Name   | Type | Description | Required |
|--------|------|-------------|----------|
| amount | number | EN: Amount of money to gamble <br> TH: จำนวนเงินที่ต้องการพนัน | No |

**Examples:**  
- `!gamble 50`  

---

### `!give <user> <amount>`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Give money to someone else  
- **TH:** ให้เงินผู้อื่น

**Aliases:**  
- **EN:** `transfer`  
- **TH:** None

**Arguments:**

| Name   | Type | Description | Required |
|--------|------|-------------|----------|
| user   | user | EN: The user you want to give money <br> TH: ผู้ใช้ที่คุณต้องการให้เงิน | Yes |
| amount | number | EN: The amount of money you want to give <br> TH: จำนวนเงินที่คุณต้องการให้ | Yes |

**Examples:**  
- `!give @friend 100`  

---

### `!leaderboard`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** View the leaderboard  
- **TH:** ดูอันดับคะแนน

**Aliases:**  
- **EN:** `leader`, `ld`, `lb`, `top`, `baltop`  
- **TH:** None

**Arguments:**  
None

**Examples:**  
- `!leaderboard`  

---

### `!set <user> <amount>`

**Moderators Only:** ✅  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Set user's money  
- **TH:** ตั้งค่าเงินของผู้ใช้

**Aliases:**  
- **EN:** `s`  
- **TH:** `ตั้งเงิน`

**Arguments:**

| Name   | Type | Description | Required |
|--------|------|-------------|----------|
| user   | user | EN: The user you want to set money <br> TH: ผู้ใช้ที่คุณต้องการตั้งค่าเงิน | Yes |
| amount | number | EN: The amount of money you want to set <br> TH: จำนวนเงินที่คุณต้องการตั้งค่า | Yes |

**Examples:**  
- `!set @friend 1000`  
