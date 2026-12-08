# Bao cao nhom Day 22 OMS

## Seat map va bo du lieu

- Ca: chieu (class-b)
- Ma goi: class-b-student
- Seat map: `config/seat_maps/zoe_rear.json` — camera Renault Zoe nhin hang ghe sau
  - S1 (ghe lai): `not_present` — khong nhin thay, khong gan
  - S2 (ghe phu): `not_present` — khong nhin thay, khong gan
  - S3: `observable` — ghe ben trai anh (x fraction 0.00–0.35)
  - S4 (ghe giua): `observable` — giua bang sau (x fraction 0.35–0.65). Trong bo anh nay S4 thuong trong
  - S5: `observable` — ghe ben phai anh (x fraction 0.65–1.00)
- Giay phep: CC-BY-NC-SA-4.0 (SVIRO synthetic dataset, xem `data/licenses/SVIRO.md`)
- Kich thuoc anh: 960x640 pixel
- 20 anh bai lam: d22_wb01 den d22_wb20

## Before/after va ca kho

### Bat dong giua hai luot gan doc lap

Minh/Hau (lan 1) va Tho (lan 2) gan doc lap tren wb08, wb11, wb13, wb15, wb17:
- **wb08**: ca hai nhat tri — 2 person child (S3 va S5), child_seat S3. Khong bat dong.
- **wb11**: ca hai nhat tri — 2 person adult (S3 va S5). Khong bat dong. Luu y Luong da sua seat S1 thanh S3 tu prelabel.
- **wb13**: ca hai nhat tri — child_seat S3, item S5. Tho cung phat hien thieu person box cho tre trong child_seat.
- **wb15**: ca hai nhat tri — person S3 adult, person S5 child, child_seat S5. Khong bat dong.
- **wb17**: ca hai nhat tri — person S3 child, child_seat S3, child_seat S5 trong. Khong bat dong.

### Loi phat hien trong ban before

1. **d22_wb04.jpg — child S3 can_review=false**: Tre ngoi tren ghe tre (ao trang, quan jeans) xac nhan age=child. Theo guideline phai bat `can_review=true`. Da sua trong ban after.

2. **d22_wb08.jpg — child S3 can_review=false**: Tre ngoi tren ghe tre (ao xanh) xac nhan age=child. Theo guideline phai bat `can_review=true`. Da sua trong ban after.

3. **d22_wb13.jpg — thieu person box cho tre trong child_seat S3**: Anh co tre nho nam trong ghe so sinh S3 (nhin thay chan va co the). Luong bo sot khi sua prelabel — chi giu child_seat ma khong them person. Da bo sung person child S3 va skeleton pose trong ban after.

4. **d22_wb17.jpg — child S3 can_review=false**: Tre ngoi tren ghe tre (ao trang, jeans) xac nhan age=child. Theo guideline phai bat `can_review=true`. Da sua trong ban after.

### Prelabel errors da sua boi Luong (nguoi C)

Cac loi co y trong prelabel `work_noisy.xml` ma Luong da sua thanh cong:
- **wb11**: seat=S1 → S3 (S1 khong ton tai tren camera nay)
- **wb12**: person S5 (hop carton) → item S5; them belt=unknown cho person S3
- **wb14**: xoa box person trung lap (2 box giong nhau tren S3)
- **wb15**: person S5 age=adult → child; them child_seat S5
- **wb16**: person S3 (tui da) → item S3
- **wb18**: them person child S3 cho be trong ghe so sinh
- **wb19**: person S3 (tui da) → item S3; them belt=unknown cho person S5
- **wb20**: them person child S5 cho tre trong ghe tre

### Pose va scope

Pose gan tren 8 anh co pose_required=true (wb01, wb03, wb04, wb05, wb08, wb09, wb13, wb20):

| Anh | Skeleton | Visible | Occluded | Outside | Head IDs | Du scope? |
|-----|----------|---------|----------|---------|----------|-----------|
| wb01 | adult S3 | 0 | 13 | 4 | ID 1-5 occluded | Co (13 occ + head) |
| wb03 | child S3 | 10 | 3 | 4 | ID 1-3 visible | Co |
| wb03 | adult S5 | 10 | 3 | 4 | ID 1-4 visible | Co |
| wb04 | child S3 | 10 | 5 | 2 | ID 1-3 visible | Co |
| wb05 | child S3 | 4 | 9 | 4 | ID 1-3 visible | Co (4v+9occ, head co) |
| wb08 | child S3 | 10 | 5 | 2 | ID 1-3 visible | Co |
| wb08 | child S5 | 12 | 3 | 2 | ID 1-4 visible | Co |
| wb09 | adult S5 | 10 | 3 | 4 | ID 1-4 visible | Co |
| wb13 | child S3 | 4 | 9 | 4 | ID 1-3 occluded | Co (chi trong after) |
| wb20 | child S5 | 10 | 5 | 2 | ID 1-3 visible | Co |

### Ca kho

- **wb01**: Anh rat toi, nguoi S3 gan nhu khong thay — phai zoom va dieu chinh do sang. Dat occluded=1 cho tat ca diem pose vi anh toi khong xac dinh chinh xac vi tri. Belt=unknown.
- **wb05**: Be so sinh nam trong ghe so sinh, nhieu diem bi che boi ghe. 9/17 diem occluded, 4 outside. Du scope nho co moc dau.
- **wb10**: Vat dung nho tren ghe, anh toi. Phai zoom de xac nhan day la do vat chu khong phai bo phan xe.
- **wb13**: Tre nho trong ghe so sinh S3 bi toi, kho nhan dien — Luong bo sot person box. Prelabel chi co child_seat va item. Loi chi phat hien khi Luc doi chieu anh voi annotation.

## QC va quyet dinh ban giao

### Phieu QC

Lien ket: [`qc/qc_form.csv`](../../qc/qc_form.csv)

8 muc deu `yes` voi bang chung cu the:
1. Moi person ke ca tre da co box (40 box tong cong)
2. Moi child_seat ke ca ghe trong da co box (13 child_seat)
3. Seat dung seat map (chi S3, S5 la observable)
4. Age co can cu, 9 person child da bat can_review=true
5. Belt theo bang chung nhin thay (tat ca unknown)
6. Item du co va khong phai bo phan xe (5 item)
7. Box om phan nhin thay, occluded dung
8. Export CVAT for images 1.1 du thuoc tinh

### Review log

Lien ket: [`qc/review_log.csv`](../../qc/review_log.csv)

9 muc: 4 loi da sua (fixed) va 5 truong hop da xac nhan tu gan doc lap (confirmed).

### Quyet dinh

**Release** — Can cu:
- Sau khi sua 4 loi (3x can_review, 1x thieu person box), ban after co 40 box dung
- Ty le loi box sau sua: 0% (dat nguong <= 5%)
- Thuoc tinh age, seat, belt deu dung schema (dat >= 98%)
- Khong co tre bi bo sot hay gan sai thanh nguoi lon (wb13 da bo sung)
- Khong co 3 don vi cung kieu loi (can_review xuat hien 3 lan nhung la cung loai attribute, khong phai loi box)
- Phu hop dieu kien Release theo RUBRIC.md

## Phan cong va lenh chay lai

### Phan cong

Lien ket: [`TEAM.md`](../../TEAM.md)

| Thanh vien | Vai tro | Phan viec |
|---|---|---|
| Minh | Nguoi A | Anh trong w01-w05, pose w01 w03 w04 w05 |
| Hau | Nguoi B | Anh trong w06-w10, pose w08 w09 w13 w20 |
| Luong | Nguoi C | Sua OMS w11-w20 tu prelabel |
| Tho | Nguoi D | Gan doc lap lan 2 OMS (w08 w11 w13 w15 w17) va pose (w08 w13 w20), ban giao cho Luc |
| Luc | Nguoi E | Reviewer: doi chieu hai ban, phieu QC, review log, chay checker, quyet dinh ban giao |

Gan doc lap: Tho gan lai tu anh (khong mo XML cua nguoi truoc) tren 5 anh OMS va 3 anh pose. Sau khi ca hai da export, Luc doi chieu va chot vao exports/after.

### Lenh chay lai

```text
# Cai goi
python -m oms_lab install-pack --pack "../class-b-student"

# Chuan hoa va kiem ban before
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml

# Chuan hoa va kiem ban after
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml

# So sanh truoc/sau
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

# Lam sach metadata truoc khi nop
python -m oms_lab strip-metadata

# Kiem bai nop
python -m oms_lab verify-submission
```
