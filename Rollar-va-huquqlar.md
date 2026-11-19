## 3. Loyihadagi rollar

1. Mehmon — tizimga kirmagan odam.
2. Foydalanuvchi — ro‘yxatdan o‘tgan talaba.
3. Administrator — tizimni boshqaruvchi.

## 4. Rollar va huquqlar jadvali

| Harakat | Mehmon | Foydalanuvchi | Administrator | API manzili |
|---|---|---|---|---|
| Testlar ro‘yxatini ko‘rish | Ha | Ha | Ha | GET /tests |
| Test ishlash | Ha | Ha | Ha | POST /tests/{id}/submit |
| O‘z natijalarini ko‘rish | Ha| Ha | Ha | GET /results/me |
| Boshqa foydalanuvchi natijasini ko‘rish | Ha| Ha| Ha | GET /users/{id}/results |
| Test qo‘shish yoki o‘chirish | HA| HA| Ha | POST /tests, DELETE /tests/{id} |
| Foydalanuvchilarni boshqarish | Ha| HA| Ha | GET /users, PATCH /users/{id} |

Xavfsizlik qoidasi: Oddiy foydalanuvchi faqat o‘zining test natijalarini ko‘rishi mumkin. Boshqa foydalanuvchilarning shaxsiy ma'lumotlarini ko‘rish huquqiga ega emas.