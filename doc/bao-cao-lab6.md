# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Thái Trọng An  MSSV: 77482503639

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua:
ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process `\mul16.$proc$rtl/mul16.sv:0$4'.

- Dong RTL sai va cach sua:
Dòng 51 trong rtl/mul16.sv: if (mplier[0]) tong = acc + mcand;
  Khi mplier[0] = 0, tín hiệu tong không được gán giá trị nên phát sinh latch.
  Sửa thành: tong = acc + mcand;
  Đảm bảo tong luôn được gán giá trị trong mọi trường hợp.

- Vi sao smoke test va tb_mul16 van PASS voi ban loi:
 Vì tong chỉ được sử dụng khi mplier[0] = 1, đây cũng là trường hợp
  tong được gán giá trị hợp lệ. Khi mplier[0] = 0, thanh ghi acc
  không sử dụng tong nên lỗi latch không ảnh hưởng đến kết quả phép nhân.

- Sau khi sua - tong so cell (Number of cells): 364

- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87/0

## Buoc 3 - Chay flow

- Ten thu muc run:
- Thoi gian chay (phut):
- Flow ket thuc voi dong nao:

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | |
| Dien tich cell (um^2) | |
| Dien tich die (um^2) | |
| Setup worst slack (ns) | |
| Hold worst slack (ns) | |
| So vi pham setup / hold | |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz):

## Buoc 5 - Layout

- Kich thuoc die (um x um):
- Mo ta ngan: cell dat o dau, duong nguon, cay clock:

## Buoc 6 - DRC va LVS

- So loi DRC Magic:
- So loi DRC KLayout:
- Dong ket luan cua Netgen LVS:
- So vi pham antenna:
