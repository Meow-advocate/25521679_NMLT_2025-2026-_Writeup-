# Dual_RSA
## 1. ĐỀ BÀI
![alt text](image.png)
Từ tệp đề bài cho, ta biết được 
- p,q là hai số nguyên tố 256-bit, `n = pq`, `φ = (p−1)(q−1)`, `e=65537`, `d ≡ e^−1(modφ)`
- Flag được mã hoá: `c ≡ m^e (modn), m = bytes_to_long(flag)`
- Mặt khác, `hint = p ⋅ e + q ⋅ d` và một số dữ liệu cho sẵn
## 2. Ý TƯỞNG
- Trong RSA ta luôn có: 
`ed ≡ 1 (modφ) => ed −1 = kφ` với k là số nguyên dương.
- Vì `0<d<φ` nên:
`ed < eφ => k = (ed−1)/φ ​< e` (Tức `1 <= k <= e -1`)
- Ngoài ra, với `e=65537` thì brute-force 
k tối đa 65536 giá trị là rất khả thi.
- Ta có hint: `hint = pe + qd` và `p = n/p`.
- Ngoài ra, `φ = (p−1)(q−1) = pq − p − q + 1 = n − p − q + 1 = n − n/q ​− q + 1`
- Thế tất cả vào 
`hint = pe + qd` và quy đồng theo q sẽ rút ra được **một đa thức bậc 3 theo q**: `kq^3 − (kn + k + 1)q^2 + (kn + e⋅hint)q − ne^2 = 0`
=> Từ đó, với mỗi k (từ 1 đến e−1), q là nghiệm nguyên của đa thức trên.
=> Khi tìm được q, ta có `p=n/q`, tính lại `φ`, suy ra `d`, rồi giải mã `m = c^d modn`

## 3. CÁCH LÀM
**Bước 1**: Duyệt k = 1..e - 1
**Bước 2**: Lập đa thức `fk(q) = kq^3 − (kn + k + 1)q^2 + (kn + e⋅hint)q − ne^2`
**Bước 3**: Tìm nghiệm gần đúng của `q` (do `q` khoảng căn bậc hai của n)
Mình dùng cách tối ưu:
- Lấy xấp xỉ từ một phương trình bậc 2 gần đúng để có “điểm bắt đầu”
- Dùng vài vòng Newton để hội tụ nhanh về nghiệm nguyên
- Kiểm tra quanh nghiệm xem có q nào chia hết n hay không
**Bước 4**: Khi có `q` đúng: 
Bước 4. Khi có `q` đúng:
- `p=n//q`
- `φ = (p−1)(q−1)`
- `d = e^−1 modφ`
- `m = c^d modn`
- Đổi m ra bytes → flag.

Đây là chương trình hoàn chỉnh và flag
```
from math import isqrt
from Crypto.Util.number import long_to_bytes

c = 519532614147274895343338282847612455024770925322967741876186772972688707464735548748114276855714088240613325903671184345763214563286596178351359418251471
e = 65537
n = 5525190662051722389398876030739412137775938774790992602567049718278780220882647212045017447852382983250859977157638406889457452433877216946759540980558617
hint = 163390612248405216952422980053072618261066844986739856118768985945155558215222184475851962909161628806655516868219220339423593381547066084266538543418276501410521426782956172908562676847833099242113566651238300013430118494859297562

eH = e * hint
C = n * e * e

def f(k, x):
    return k*x**3 - (k*n + k + 1)*x**2 + (k*n + eH)*x - C

def fp(k, x):
    return 3*k*x**2 - 2*(k*n + k + 1)*x + (k*n + eH)

for k in range(1, e):
    A = k*n + k + 1
    B = k*n + eH
    D = B*B - 4*A*C
    if D < 0:
        continue

    # nghiệm lớn của x^2*A - x*B + C ~= 0 (xấp xỉ q)
    x = (B + isqrt(D)) // (2*A)

    # Newton refine trên đa thức bậc 3 (vài vòng là đủ)
    for _ in range(6):
        denom = fp(k, x)
        if denom == 0:
            break
        step = f(k, x) // denom
        if step == 0:
            break
        x -= step

    # check quanh nghiệm x (tránh sai lệch do làm tròn)
    for q in range(x - 200, x + 201):
        if q > 1 and n % q == 0:
            p = n // q
            phi = (p - 1) * (q - 1)
            d = pow(e, -1, phi)
            if p*e + q*d == hint:
                m = pow(c, d, n)
                print(long_to_bytes(m))
                raise SystemExit
```
![alt text](image-1.png)