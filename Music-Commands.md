### `!song-default <action> <song(s)>`

**Moderators Only:** ❌  
**Broadcaster Only:** ✅  

**Description:**  
- **EN:** Set a default song(s)  
- **TH:** ตั้งเพลงเริ่มต้น

**Aliases:**  
- **EN:** `sd`  
- **TH:** `เพลงเริ่ม`

**Arguments:**

| Name     | Type | Description | Required |
|----------|------|-------------|----------|
| action   | text | EN: The action to perform (should be: set, add) <br> TH: คำสั่งที่ต้องการทำ (ควรเป็น: set, add) | Yes |
| song(s)  | URL, text | EN: The song(s) you want to set as default, separated by commas (,) <br> TH: เพลงที่คุณต้องการตั้งเป็นเพลงเริ่มต้น, คั่นด้วยเครื่องหมายคอมม่า (,) | Yes |

**Examples:**  
- `!song-default set Royals,Team`  
- `!sd add https://www.youtube.com/watch?v=0bwWy67MsOU,https://www.youtube.com/watch?v=mO1QBTG6EXs`

---

### `!song-playing`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Display the currently playing song  
- **TH:** แสดงเพลงที่กำลังเล่นอยู่

**Aliases:**  
- **EN:** `playing`, `nowplaying`, `np`  
- **TH:** `เพลงอะไร`, `เพลงไร`

**Arguments:**  
None

**Examples:**  
- `!song-playing`  
- `!np`

---

### `!song-queue [page]`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Check song queue  
- **TH:** ตรวจสอบคิวเพลง

**Aliases:**  
- **EN:** `queue`, `sq`  
- **TH:** `คิว`

**Arguments:**

| Name  | Type | Description | Required |
|-------|------|-------------|----------|
| page  | number | EN: Page number <br> TH: หมายเลขหน้า | No |

**Examples:**  
- `!song-queue`  
- `!queue 2`  

---

### `!song-remove <index>`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Remove a song  
- **TH:** ลบเพลงออกจากคิว

**Aliases:**  
- **EN:** `remove`, `rm`  
- **TH:** `ลบ`

**Arguments:**

| Name  | Type | Description | Required |
|-------|------|-------------|----------|
| index | number | EN: The index of the song to remove <br> TH: ลำดับของเพลงที่ต้องการลบ | Yes |

**Examples:**  
- `!song-remove 3`  
- `!remove 3`

---

### `!song-request <song>`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Request a song  
- **TH:** ขอเพลงที่ต้องการ

**Aliases:**  
- **EN:** `sr`  
- **TH:** `ข`, `ขอ`

**Arguments:**

| Name  | Type | Description | Required |
|-------|------|-------------|----------|
| song  | URL, text | EN: The song you want to request <br> TH: เพลงที่คุณต้องการขอ | Yes |

**Examples:**  
- `!song-request Yellow Flicker Beat`  
- `!sr https://www.youtube.com/watch?v=3PdILZ_1P74`

---

### `!song-skip`

**Moderators Only:** ❌  
**Broadcaster Only:** ❌  

**Description:**  
- **EN:** Skip a song  
- **TH:** ข้ามเพลงปัจจุบัน

**Aliases:**  
- **EN:** `skip`, `sk`  
- **TH:** `ช้าม`

**Arguments:**  
None

**Examples:**  
- `!song-skip`  
- `!skip`
