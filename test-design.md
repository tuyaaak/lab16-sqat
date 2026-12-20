# Лаб 16 — Тест дизайны хүснэгт (Хэсэг 1)

Спецификаци нь `TicketPricing.java`-гийн Javadoc. Хүлээгдэх үр дүн бүрийг зөвхөн спецификациас тооцсон, кодын зан төлөвөөс авсангүй.

## 1. Equivalence partitioning — ангиуд

`basePrice(age)`:

| № | Анги | Муж | Хүлээгдэх үр дүн |
|---|------|-----|------------------|
| E1 | Хүчингүй доод | age < 0 | IllegalArgumentException |
| E2 | Багачууд | 0 <= age <= 5 | 0 |
| E3 | Хүүхэд | 6 <= age <= 17 | 5000 |
| E4 | Том хүн | 18 <= age <= 64 | 10000 |
| E5 | Ахмад | 65 <= age <= 120 | 4000 |
| E6 | Хүчингүй дээд | age > 120 | IllegalArgumentException |

`finalPrice(age, weekend, groupSize)`-ийн нэмэлт хэмжигдэхүүнүүд:

| № | Анги | Муж/утга | Хүлээгдэх нөлөө |
|---|------|----------|-----------------|
| F1 | Энгийн өдөр | weekend = false | Нэмэгдэлгүй, суурь үнэтэй тэнцүү |
| F2 | Амралтын өдөр | weekend = true | Суурь үнэ дээр 20% нэмэгдэнэ |
| F3 | Хүчингүй бүлэг | groupSize < 1 | IllegalArgumentException |
| F4 | Жижиг бүлэг | 1 <= groupSize <= 9 | Хөнгөлөлтгүй |
| F5 | Том бүлэг | groupSize >= 10 | Нэмэгдлийн дараах үнээс 15% хөнгөлөлт |
| F6 | Хоёулаа | weekend = true ба groupSize >= 10 | Эхлээд 20% нэмж, дараа нь 15% хасна |
| F7 | Хүчингүй нас | age < 0 эсвэл age > 120 | basePrice-ийн exception finalPrice-д дамжина |

## 2. Boundary value analysis — зааг утгууд

| Зааг | Тестлэх утгууд | Яагаад |
|------|----------------|--------|
| -1 / 0 | -1, 0 | Хүчингүй доод / багачуудын зааг (E1/E2) |
| 5 / 6 | 5, 6 | Багачууд / хүүхдийн зааг (E2/E3) |
| 17 / 18 | 17, 18 | Хүүхэд / том хүний зааг (E3/E4) |
| 64 / 65 | 64, 65 | Том хүн / ахмадын зааг (E4/E5) |
| 120 / 121 | 120, 121 | Ахмад / хүчингүй дээдийн зааг (E5/E6) |
| groupSize 0 / 1 | 0, 1 (мөн -1) | Хүчингүй / хамгийн бага зөв бүлэг (F3/F4) |
| groupSize 9 / 10 | 9, 10, 11 | Хөнгөлөлт эхлэх зааг (F4/F5) |
| weekend false / true | false, true, түүнчлэн 0 үнэтэй насанд | Нэмэгдэл үнэтэй насанд л нөлөөлнө (F1/F2) |
| Хосолсон | weekend=true + groupSize 10 | Нэмэгдэл ба хөнгөлөлтийн дараалал (F6) |

## 3. Тестийн төлөвлөгөө

Мөр бүр нэг JUnit тест (параметртэй тестийн нэг орц).

| ID | Дуудлага | Хүлээгдэх үр дүн | EP/BVA эх |
|----|----------|------------------|-----------|
| T1 | basePrice(-1) | IllegalArgumentException | E1 зааг |
| T2 | basePrice(0) | 0 | E2 зааг |
| T3 | basePrice(5) | 0 | E2/E3 зааг |
| T4 | basePrice(6) | 5000 | E2/E3 зааг |
| T5 | basePrice(17) | 5000 | E3/E4 зааг |
| T6 | basePrice(18) | 10000 | E3/E4 зааг |
| T7 | basePrice(64) | 10000 | E4/E5 зааг |
| T8 | basePrice(65) | 4000 | E4/E5 зааг |
| T9 | basePrice(120) | 4000 | E5/E6 зааг |
| T10 | basePrice(121) | IllegalArgumentException | E6 зааг |
| T11 | finalPrice(30, false, 1) | 10000 | F1, F4 |
| T12 | finalPrice(12, false, 1) | 5000 | F1 |
| T13 | finalPrice(70, false, 1) | 4000 | F1 |
| T14 | finalPrice(30, true, 1) | 12000 | F2 |
| T15 | finalPrice(12, true, 1) | 6000 | F2 |
| T16 | finalPrice(70, true, 1) | 4800 | F2 |
| T17 | finalPrice(3, true, 1) | 0 | F2, үнэ 0 |
| T18 | finalPrice(30, false, 9) | 10000 | F4 зааг |
| T19 | finalPrice(30, false, 10) | 8500 | F5 зааг |
| T20 | finalPrice(30, false, 11) | 8500 | F5 |
| T21 | finalPrice(30, true, 10) | 10200 | F6 |
| T22 | finalPrice(12, true, 10) | 5100 | F6 |
| T23 | finalPrice(70, true, 10) | 4080 | F6 |
| T24 | finalPrice(3, true, 10) | 0 | F6, үнэ 0 |
| T25 | finalPrice(30, false, 0) | IllegalArgumentException | F3 зааг |
| T26 | finalPrice(30, false, -1) | IllegalArgumentException | F3 |
| T27 | finalPrice(-1, false, 1) | IllegalArgumentException | F7 |
| T28 | finalPrice(121, false, 1) | IllegalArgumentException | F7 |

Хүлээгдэх утгын жишээ тооцоо: том хүн, амралтын өдөр, 10 хүний бүлэг. 10000 + 10000 / 5 = 12000, дараа нь 12000 * 85 / 100 = 10200.
