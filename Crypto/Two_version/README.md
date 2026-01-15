# TWO VERSION
## 1. ĐỀ BÀI
![alt text](image.png)
Dựa vào đề bài và phần code trong file chall.py, ta nhận ra thử thách đã tạo ra một khoá secret 16 bytes để mã hoá flag bằng AES, rồi “bọc” secret qua hai lớp RSA (nên tên bài là two version).

Cụ thể hơn:
```
secret = os.urandom(16)
secret = int.from_bytes(secret, 'big')

FLAG = ""
with open('flag.txt', 'r') as flag:
    FLAG = flag.read()
```
Đây là đoạn code sinh khóa secret và đọc flag:
- `os.urandom(16)` sinh ngẫu nhiên 16 byte => Đây chính là AES key.
- Đổi khóa secret sang số nguyên (int) để tiện dùng trong RSA (vì RSA làm việc với số nguyên).
---
**Version 1: RSA mã hoá khoá bí mật**
Version 1 muốn “bọc” secret (AES key) bằng RSA:
```
p = getPrime(1024)
q = getPrime(1024)
N1 = p * q
phi1 = (p - 1) * (q - 1)
```
Đoạn này có 2 nhiệm vụ chính:
- Tạo RSA 2048-bit: p,q 1024-bit => N1 ~ 2048-bit.
- phi1 là Euler totient dùng để tạo khoá RSA.
---
```
hint = os.urandom(32)
e = getPrime(32) + (bytes_to_long(hint) * phi1)
hint = pow(secret, e, N1)

print(f"{N1 = }")
print(f"{e = }")
```
Đoạn này đã tạo `e` theo dạng đặc biệt, cho thấy 2 biến tên `hint` (bị “đánh tráo”):
- Lúc đầu `hint = os.urandom(32)` chỉ là 32 bytes random, dùng để tạo hệ số: `k = bytes_to_long(hint)` (một số khoảng 256-bit)
- `e` được tạo như sau `e = e0 ​+ k . φ(N1)` với `e0 = getPrime(32)` (prime 32-bit), `k = bytes_to_long(hint)`.
- Sau đó `hint` bị ghi đè thành: `hint =secret^e modN1`
=> `hint` lúc này chính là “secret đã được RSA (version1) mã hoá”.
**Output:** chỉ in `N1` và `e`, không in `hint1` trực tiếp (nhưng `hint1` sẽ đi qua version 2 bên dưới).

---
**Version 2: RSA bọc lại dữ liệu bằng N2 nhiều nguyên tố**
```
prime = getPrime(128)
phi = 1
N2 = 1
while N2.bit_length() < 2048:
    N2 *= prime
    phi *= (prime - 1)
    prime = next_prime(prime)
```
Bắt đầu từ một prime 128-bit (`prime = getPrime(128)`).
Mỗi vòng:
- Nhân prime vào `N2`
- Nhân `(prime-1)` vào `phi`
- Cập nhật prime thành **prime tiếp theo** bằng `next_prime(prime)`
=> **N2 là tích của nhiều prime 128-bit liên tiếp** cho tới khi đạt ~2048-bit.

---
**Public exponent (Số mũ công khai) và ciphertext (bản mã)**
```
assert gcd(0x10001, phi) == 1
ct = pow(hint, 0x10001, N2)
print(f"N2 = {N2}")
print(f"ct = {ct}")
```
Đoạn này có ý nghĩa:
- Dùng exponent chuẩn `65537 = 0x10001`.
- Mã hoá `hint` (`hint` hiện tại là `secret^e mod N1`) thành: `ct = hint^65537 modN2`
**Output:** in `N2` và `ct`.

---
**Mã hoá flag bằng AES-ECB với key = secret**
```
cipher = AES.new(long_to_bytes(secret), AES.MODE_ECB)
enc_flag = cipher.encrypt(pad(FLAG.encode(), 16))
print(f"enc_flag = {enc_flag}")
```
Đoạn này cung cấp thông tin trong quá trình mã hóa:
- Dùng secret (16 bytes) làm key AES.
- `Mode: ECB`
- Flag được `pad` theo PKCS#7 cho đủ block 16 bytes.
- `enc_flag` là ciphertext cuối cùng.
**Output:** in enc_flag dưới dạng bytes.

## 2. Ý TƯỞNG
Qua đó, ta thấy bài “two version” thực chất là mã hoá 2 lớp để che giấu khoá AES secret:
- Lớp trong (Phiên bản 1) tạo ra một giá trị trung gian: `hint_1 = secret^e modN1`
- Lớp ngoài (Phiên bản 2) tiếp tục mã hoá hint_1: `ct = hint_1^65537 modN2`
Cuối cùng secret dùng để `AES-ECB` mã hoá flag => `enc_flag`.

Vì vậy, ta sẽ tiến hành giải từ ngoài vào trong:

**Version 2:** 
- N2 không phải tích của 2 số nguyên tố như RSA chuẩn, mà là tích của nhiều số nguyên tố 128-bit được lấy liên tiếp bằng `next_prime`.
- Do các thừa số có kích thước gần như nhau và “đứng sát nhau”, ta có thể ước lượng thừa số trung bình rồi quét vài nghìn số nguyên tố gần đó để tìm một ước của `N2`. 
=> Khi đã có 1 thừa số, ta lần ngược/lần xuôi bằng `prev_prime/next_prime` để lấy đủ toàn bộ các thừa số.
- Khi Factor được `N2` => Ta tính được `φ(N2)` và tiến hành giải RSA để thu lại `hint_1`: `hint_1 = ct^d2 modN2`

**Version 1:**
- Số mũ được tạo theo dạng: `e = e0 + k ⋅ φ(N1)`, *trong đó e0 rất nhỏ (32-bit), còn k là số lớn sinh từ 32 byte ngẫu nhiên.*
- Mặt khác, vì `φ(N1)` rất gần `N1`, nên: `e/N1 ≈ k`. Từ đó, ta suy ra được k, rồi tính ngược ra `φ(N1)`. 
- Khi đã có `φ(N1)` thì factor được `N1` (tìm p,q), từ đó đảo RSA để lấy lại secret từ `hint_1`: `secret = hint_1^d1 modN1`

**Có secret thì giải AES ra flag**
- Khi đã khôi phục đúng secret (16 bytes), chỉ cần: `AES-ECB decrypt enc_flag`, bỏ `padding PKCS#7` là lấy được flag.

## 3. CÁCH LÀM
**Bước 1: Phân tích thừa số của N2 (RSA nhiều nguyên tố liền kề)**
Trong đề, `N2` được tạo bằng cách nhân nhiều số nguyên tố 128-bit liên tiếp (`next_prime`). 
=> Vì vậy, `N2` có dạng: `N2 = p1 ⋅ p2 ⋅⋯⋅ p17` với các pi là các số nguyên tố liền kề nhau.
- Ta ước lượng kích thước “trung bình” của các thừa số bằng: `r ≈ căn bậc 17 của N2`
- Sau đó, ta duyệt các số nguyên tố gần `r` bằng `nextprime/prevprime` để tìm một ước chia hết `N2`. Khi tìm được một ước, ta lần xuống bằng `prevprime` để tìm thừa số nhỏ nhất và lần lên bằng `nextprime` để tìm thừa số lớn nhất, sau đó thu đủ 17 thừa số.

Trong code:
`r = integer_nthroot(N2, 17)`
`find_divisor_near(N2, r) => tìm 1 thừa số gần r`
`vòng prevprime → tìm p0 (nhỏ nhất)`
`vòng nextprime → tìm plast (lớn nhất)`
*vòng lặp thu factors đủ 17 prime`

**Bước 2: Bước 2: Tính `φ(N2)` và giải RSA để lấy lại `hint_1`**
- Vì `N2` là tích các số nguyên tố khác nhau, nên: `φ(N2) = Tích 17 số nguyên số từ i=1 đến i=17 nhân (pi−1)`
- RSA dùng số mũ công khai: e2 = 65537.
=> Khoá bí mật: `d2 = (e2)^-1 (modφ(N2))1`
=> Giải mã ciphertext: `hint_1 = ct^d2 modN2`

Trong code:
`phi2 *= (pr - 1)`
`d2 = inverse(0x10001, phi2)`
`hint = pow(ct, d2, N2)` (chính là hint_1)

**Bước 3: Từ `e` và `N1` => `φ(N1)` (RSA số mũ gài φ)**
- Ở version 1, đề tạo số mũ: `e = e0 + k ⋅ φ(N1)`, trong đó: e0 là prime 32-bit, k là số 256-bit sinh từ `os.urandom(32)`
- Vì `φ(N1)` rất gần `N1` nên: `e/N1 ≈ k` 
=> Từ đó: `φ(N1) = [e/k]`, `e0 = e modk`

Trong code:
`k = (e + N1 - 1) // N1 (ceil)`
`phi1 = e // k`
`e0 = e % k`

**Bước 4: Factor N1 từ φ(N1)**
- Với RSA chuẩn `N1 = pq`: `φ(N1) = (p−1)(q−1) = pq − (p+q) + 1 = N1 − (p+q) + 1`
=> `p + q = N1 − φ(N1) + 1 = S`
- Giải phương trình: `x^2 - Sx + N1 = 0`
- Delta: `Δ = S2 − 4N1`
=> `p = (S + căn bậc 2 của Δ)/2, q = (S - căn bậc 2 của Δ)/2`

Trong code:
- `s = N1 - phi1 + 1`
- `disc = s*s - 4*N1`
- `t = isqrt(disc)`
- `p = (s+t)//2, q=(s-t)//2`

**Bước 5: Khôi phục secret và giải AES**
Từ ý tưởng ban đầu, ta chỉ cần đảo `e0`: 
- `d0 = e0^-1 (modφ(N1))`
- `secret = hint_1^d0 modN1`

Sau đó dùng secret (16 bytes) làm AES key để giải:
- `AES-ECB decrypt(enc_flag)`
- `unpad để bỏ padding PKCS#7`
=> **Plaintext flag.**

Trong code:
- `d0 = inverse(e0, phi1)`
- `secret_int = pow(hint, d0, N1)`
- `key = long_to_bytes(secret_int, 16)`
- `pt = unpad(AES.new(key, AES.MODE_ECB).decrypt(enc_flag), 16)`

Qua đó, ta có chương trình python hoàn chỉnh như sau và có được flag:

```
from Crypto.Util.number import inverse, long_to_bytes, isPrime
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad
from math import isqrt
import sympy as sp
from sympy import integer_nthroot, nextprime, prevprime
# ========= INPUT =========
N1 = 17362209236509579956069121909745118765799063323981053744694079912565491761665470166232725041911668984587357851108379264256444768723119405696823379326603919936432028254892304111890799155248313945504362228086008054153337335473581045441412224034029131473052839257492200434841614255071621144691873145779936936466540564808189303815230586143579770974537663138227520239222958954087051769031139540550385941998442389661281975075970676604559169389854098177253292054675455122805187979417072249915003812124619547817345238821993663526288499599335194728734483790328454191490869993428411439760162813987746438088527227601749820028193

e = 568582705727074893855912262854931693776520061370825795622408975722616647195254499204299022659637745471845846557420791526279013376743846402285643895966976225319567903776419747592534878785237707018847064329521965900069329553901759652438404357571363572446084085687887505441095248254418448399269726503670730040360740992133710023103279528719378138713561929468837511729721619671738503296388639260766495550559585215630589053151303089778450120428975766990144168252012620202718975328284160837828555307103092360072925443331146944544205083563459507313906353592377402822356714725646404116880466954160143406854279706045105410824643858602601732293803652038686291057500387221541409697375265891315799717338405

N2 = 174553024057014543990096002679862638088905851653879673222226052298055708844181812197941875851675416263226641449259760427101268268472069203586567587515794891047875245725162110718082616270544366434288997011409037775968719808654349176938207119625705703790242080128391560864432915193871137643173668518980792686437123926377623591683827956931115090648091374719966673705080651380216030247495007008029626444956423886177383838787824634354346012965466030223117377462983842249633655418289489207513555281526739138705675027976815421110574047635449979101326595680755121900431939859745287285869554512425317799105125963506050787144028639637446623602111823871042061393

ct = 132963375508750110982747240401551817429093402914130496323529445591699573319732182982477592602548638283213896716757534905217268537453949332314065417291803810569772825403916533444924533708208557973427355332410755739881415766694571930525562269127527531894626120363166965760452473821975744785213257372447726685728346094300092678082137396501264318071662127385515962532743128346914780190335936819653183800050104005846840953382428383415290230446004794710008750774068731703819552901643139934566602333045031459877867709818046467532841903296594824234648604109806308639955400969917946294822261213855069675091607810871889832057748335243982627101739006805995485773

enc_flag = b'\xe23\x8c\x89~\xce\\\x10\x85\xa7\x92)\x17zPu\x17Ny1\x82\x1a\xf4\x1bS\xa8\xcb\xe2\xb7\xf4\x07\x84\x93\xe6{\xc308\x94\xd0\xcfg\x96\xf2\x8dd\xa4"'

# ========= STEP A: factor N2 via "consecutive 128-bit primes" =========
m = 17
r, _ = integer_nthroot(N2, m)
r = int(r)

def find_divisor_near(n, center, window=10000):
    up = int(nextprime(center))
    down = int(prevprime(center))
    for _ in range(window):
        if n % up == 0:
            return up
        if n % down == 0:
            return down
        up = int(nextprime(up))
        down = int(prevprime(down))
    return None

p_mid = find_divisor_near(N2, r)

# go down to smallest factor
p0 = p_mid
while True:
    q = int(prevprime(p0))
    if N2 % q == 0:
        p0 = q
    else:
        break

# go up to largest factor
plast = p_mid
while True:
    q = int(nextprime(plast))
    if N2 % q == 0:
        plast = q
    else:
        break

# collect all consecutive primes
factors = []
n_tmp = N2
cur = p0
while True:
    factors.append(cur)
    n_tmp //= cur
    if cur == plast:
        break
    cur = int(nextprime(cur))

assert n_tmp == 1 and len(factors) == 17

phi2 = 1
for pr in factors:
    phi2 *= (pr - 1)

d2 = inverse(0x10001, phi2)
hint = pow(ct, d2, N2)  # exact, because N2 > N1 here

# ========= STEP B: recover k, phi1, e0 from e =========
k = (e + N1 - 1) // N1          # ceil(e/N1)
e0 = e % k                      # 32-bit prime
phi1 = e // k                   # phi(N1)

assert e0.bit_length() <= 32 and isPrime(e0)

# factor N1 from phi1
s = N1 - phi1 + 1               # p+q
disc = s*s - 4*N1
t = isqrt(disc)
assert t*t == disc
p = (s + t)//2
q = (s - t)//2
assert p*q == N1

# recover secret
d0 = inverse(e0, phi1)
secret_int = pow(hint, d0, N1)
key = long_to_bytes(secret_int, 16)

# decrypt flag
pt = unpad(AES.new(key, AES.MODE_ECB).decrypt(enc_flag), 16)
print(pt.decode())
```
![alt text](image-1.png)
