# Bao cao nhom Day 22 OMS

## Seat map va bo du lieu

- Ca: sang (class-a)
- Ma goi: class-a-student
- Seat map: `config/seat_maps/zoe_rear.json` — camera Renault Zoe nhin hang ghe sau
  - S1 (ghe lai): `not_present` — khong nhin thay, khong gan
  - S2 (ghe phu): `not_present` — khong nhin thay, khong gan
  - S3: `observable` — ghe ben trai anh (x fraction 0.00–0.35)
  - S4 (ghe giua): `observable` — giua bang sau (x fraction 0.35–0.65). Trong bo anh nay S4 thuong trong
  - S5: `observable` — ghe ben phai anh (x fraction 0.65–1.00)
- Giay phep: CC-BY-NC-SA-4.0 (SVIRO synthetic dataset, xem `data/licenses/SVIRO.md`)
- Kich thuoc anh: 960x640 pixel
- Bai mau su dung 6 anh demo (d22_d01 den d22_d06) de minh hoa quy trinh day du

## Before/after va ca kho

### Bat dong giua hai luot gan doc lap

Minh (nguoi A) va Tho (nguoi D) gan doc lap tren d22_d01. Ket qua: ca hai nhat tri — 2 person (S3 adult, S5 adult), ca hai belt=unknown, ca hai occluded=1. Khong co bat dong. Luc (reviewer) chot ban nay vao after.

### Loi phat hien trong ban before

1. **d22_d02.jpg — child S3 can_review=false**: Nguoi nho ngoi tren ghe so sinh la tre (age=child). Theo guideline, age=child phai bat `can_review=true` de Coach duyet. Da sua trong ban after.

2. **d22_d05.jpg — child S3 can_review=false**: Tuong tu, nguoi nho tren ghe tre can bat `can_review=true`. Da sua trong ban after.

3. **d22_d02.jpg — adult S5 belt=fastened**: Minh gan belt=fastened nhung khi Luc doi chieu anh, khong thay day cheo vai-hong ro rang. Theo guideline: thieu bang chung thi dat unknown. Da sua tu fastened thanh unknown trong ban after.

### Pose va scope

Pose gan tren 2 anh co pose_required=true (d22_d02, d22_d05):
- **d22_d02 child S3**: 11/17 diem visible, 4 diem occluded, 4 diem outside (ID 4,5 tai va ID 16,17 co chan ngoai khung). Co moc dau (ID 1-3 visible). Du scope (>= 6 visible + co moc dau).
- **d22_d02 adult S5**: 13/17 diem visible, 4 diem occluded, 0 diem outside. Co moc dau (ID 1-5 visible). Du scope.
- **d22_d05 child S3**: 9/17 diem visible, 4 diem occluded, 4 diem outside (ID 4,5 tai va ID 16,17 co chan ngoai khung). Co moc dau (ID 1-3 visible). Du scope.

Khong co truong hop UNCERTAIN_SCOPE.

### Ca kho

- **d22_d01**: Anh rat toi, phai zoom va dieu chinh do sang de xac dinh vi tri nguoi. Ca hai nguoi bi cat o mep duoi — dat occluded=1. Belt=unknown vi khong du anh sang xac dinh day an toan.
- **d22_d03**: Chi co child_seat trong (khong co tre ngoi). Van gan child_seat theo guideline: ghe trong van can ghi nhan.
- **d22_d04**: Item (vat dung) tren ghe S3. Kich thuoc 249x253 px, lon hon nguong 20 px. Khong phai bo phan co dinh cua xe.
- **d22_d06**: Anh trong hoan toan — bang ghe sau khong co gi. Khong gan annotation nao.

## QC va quyet dinh ban giao

### Phieu QC

Lien ket: [`qc/qc_form.csv`](../../qc/qc_form.csv)

8 muc deu `yes` voi bang chung cu the:
1. Moi person ke ca tre da co box
2. Moi child_seat ke ca ghe trong da co box
3. Seat dung seat map (chi S3, S5 la observable)
4. Age co can cu, child da bat can_review
5. Belt theo bang chung nhin thay (khong co truong hop fastened sai)
6. Item du co va khong phai bo phan xe
7. Box om phan nhin thay, occluded dung
8. Export CVAT for images 1.1 du thuoc tinh

### Review log

Lien ket: [`qc/review_log.csv`](../../qc/review_log.csv)

7 muc: 3 loi da sua (fixed) va 4 truong hop da xac nhan (confirmed).

### Quyet dinh

**Release** — Can cu:
- Sau khi sua 3 loi (2x can_review, 1x belt), khong con loi box
- Ty le loi sau sua: 0% (dat nguong <= 5%)
- Thuoc tinh age, seat, belt deu dung schema (dat >= 98%)
- Khong co tre bi bo sot hay gan sai thanh nguoi lon
- Khong co 3 don vi cung kieu loi (moi loi chi xay ra 1-2 lan)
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
python -m oms_lab install-pack --pack "../class-a-student"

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
