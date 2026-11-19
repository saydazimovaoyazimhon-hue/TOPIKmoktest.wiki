## 3. Loyihadagi rollar

1. Mehmon — tizimga kirmagan odam.
2. Foydalanuvchi — ro‘yxatdan o‘tgan talaba.
3. Administrator — tizimni boshqaruvchi.

## 4. Rollar va huquqlar jadvali

| Harakat | Mehmon | Foydalanuvchi | Administrator | API manzili |
|---|---|---|---|---|
| Testlar ro‘yxatini ko‘rish | Ha | Ha | Ha | GET /tests |
| Test ishlash | Yo‘q | Ha | Ha | POST /tests/{id}/submit |
| O‘z natijalarini ko‘rish | Yo‘q | Ha | Ha | GET /results/me |
| Boshqa foydalanuvchi natijasini ko‘rish | Yo‘q | Yo‘q | Ha | GET /users/{id}/results |
| Test qo‘shish yoki o‘chirish | Yo‘q | Yo‘q | Ha | POST /tests, DELETE /tests/{id} |
| Foydalanuvchilarni boshqarish | Yo‘q | Yo‘q | Ha | GET /users, PATCH /users/{id} |

Xavfsizlik qoidasi: Oddiy foydalanuvchi faqat o‘zining test natijalarini ko‘rishi mumkin. Boshqa foydalanuvchilarning shaxsiy ma'lumotlarini ko‘rish huquqiga ega emas.