# Just some Math
## 1. ĐỀ BÀI
![alt text](image.png)

Khi tải tệp đề bài cho, ta nhận ra rằng server chạy đoạn code sau:
```
from Crypto.Util.number import getPrime, bytes_to_long
import math

with open('flag.txt', 'rb') as f:
    flag = f.read().strip()
    pt = bytes_to_long(flag)
    assert pt.bit_length() > 800

def try_gen():
    p = getPrime(512)
    q = getPrime(512)
    e = getPrime(256)
    N = p * q

    phi = (p - 1) * (q - 1)
    if math.gcd(phi, e) != 1:
        try_gen()

    ct = pow(pt, e, N)
    print('ct =', ct)
    print('e =', e)
    for i in [2, 3, 4, 5, 6]:
        print(f'{i}^e mod p =', pow(i, e, p))
```
=> Server chỉ in ra: ct, e, và các giá trị `2^e mod p, 3^e mod p, ..., 6^e mod p` và không in N, không in p, q.

Mặt khác, khi ta vào web, ta thấy được dường như đây sẽ là nguồn dữ liệu cho đoạn script giải bài này, và khi refresh thì nó đều được làm mới với những con số khác nhau.
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## 2. Ý TƯỞNG
- RSA chuẩn thường công khai N và e. Nhưng ở đây, server lại leak: `i^e modp (với cùng prime p)`
- Tưởng như không nguy hiểm, nhưng các giá trị này có quan hệ nhân mạnh trong modulo.
- Điểm quan trọng ta cần lưu ý: flag.txt được đọc từ file => plaintext (`pt`) là cố định vì nỗi lần refresh web chỉ random key mới (p,q,e mới)

Vì vậy, ta sẽ: 
- Khôi phục p từ các leak `i^e mod p` bằng `gcd`. 
- Từ `ct = pt^e mod N`, suy ra `ct mod p = pt^e mod p`.
- Tính pt modp bằng cách đảo mũ trong Zp\*:
`dp ​= e^−1 mod(p−1), pt modp = (ct modp) dp ​modp`	​
- Refresh web thêm 1 lần để lấy `prime p2` khác và `pt modp2`
- Dùng CRT (Chinese Remainder Theorem) ghép lại `pt`
- Chuyển `pt` => bytes để ra flag.
*Vì `pt.bit_length() > 800` và `mỗi prime p là 512-bit`: `p1p2` khoảng 1024-bit => thường chỉ cần 2 sample là đủ dựng lại `pt`.

## 3. CÁCH LÀM
**Bước 1: Khôi phục 
`p` từ leak bằng gcd**
- Gọi: `r2​ = 2^e modp,r3 ​= 3^e modp,r4 ​= 4^e modp, r6​ = 6^e modp`
- Ta dùng tính chất: `4^e = (2^2)e = 2^(2e) ≡(2^e)2 (modp)`
=> `p|(r2^2 - r4)`
`6^e = (2.3)e ≡ 2^e . 3^e (modp)`
=> `p|(r2r3 - r6)`
Vậy, `g = gcd (r2^2 ​ − r4​, r2​r3 ​− r6​)`

**Bước 2: Lấy `pt modp` từ `ct`
- Vì `N = pq` nên: `ct ≡ pt^e (modN) => ct ≡ pt^e (modp)
- Do p prime: `a^(p−1) ≡ 1(modp)(Fermat)` nên khi đảo mũ theo modulo `p-1`: `dp​ ≡ e−1 (mod p−1)` và `pt modp = (ct modp)^dp ​modp`

**Bước 3: Lặp lại 1 lần nữa để có `pt mod p2`**
- Refresh web → lấy bộ số mới → recover `p2` và tính `pt modp2`.

**Bước 4: Dùng CRT để dựng lại `pt`**`
- Ta có: `pt ≡ m1​ (modp1​), pt ≡ m2​ (modp2​)`
- Dùng CRT để tìm `pt modulo p1p2`.
- Vì `p1p2` đủ lớn (`>pt`), giá trị CRT chính là `pt` thật.
- Cuối cùng: `flag=long_to_bytes(pt)`

Từ đó ta có chương trình hoàn chỉnh và flag:
```
import re
from math import gcd
from Crypto.Util.number import inverse, long_to_bytes, isPrime

RUNS = [
r"""
ct = 30635402713573718159601622485873641283433096211751515977916153586813841976204067617926984032877412846355896188635256062908430393558696572064648465708764489962255572367747496674446047827987753646759857037851044025067549630995481676873387925687471577658858348456961292119939164447122303020574897763145268521652
e = 62626761219850718734044858764615246817142278055694025146352578923402315500293
2^e mod p = 10554675855003467612613157039323554507606126152001261794269504215223068163348835606176188062822137506251266260884910860572783233516577604210134833525972501
3^e mod p = 2805495322190300539109950196424206964045790517677055673494358881528724824504675301289687600487992794669009251334148468404768258706485671782139921581073606
4^e mod p = 4723774322371896209826256408889294039432608056688487287120614859972353142574031648482376940632872623129533297364978505797662812319737339256314711461714011
5^e mod p = 9826201419294478246039822554620441821947659292772046596525383841996333775307916703108584593558532978314325483498598207226553631263943509153478852986578073
6^e mod p = 1298226211007739108083896335847250562316399716418168124447874773148178032931785900577949577862804317424759461514977254223627528788254260088418094488005790
""",
r"""
ct = 23934143304284305340298672634783855759718548322470213650101135425123826717776063345620954648820130425275655586125270512295468840354464504413151312070641947017697703248792487471588121431983598392508764306008942246647177108800048707263066851504952204226670895671370614318767557015593738687936313303430583734475
e = 60641440257495123032692716113577547512485020425141911421660086864964328703131
2^e mod p = 3154574532164626002294975065766765696245178964525686561730360920908765696268777324243703545833694824786466039321296600385892795117200762723024960234606329
3^e mod p = 520187909575952575540091042193094685570588435252299636584179511164377886893645470834551848841644431260009793869782437462396403834629067674189040588474828
4^e mod p = 6407659638714007793127141657971886364751546248606447236341599297338308549344077267239302770689418166612367709713175109618969262437493995940478556465523356
5^e mod p = 7959329346754037907135766618917843674284283960316641254016531654950265461887737510833293949306124281592931957352835345934370963170675280130360447981949300
6^e mod p = 4988372383447357456358682806902883742872263487262357626264083600416116654224587534761993225957043396287183409955433766907871192365171113866107229911898891
""",
r"""
ct = 12469386077693906784561368467332079082452339341105689596436405936136159008937809645034537967377204928588646727217997276656337685949691299208400064911168461517593232735013056159311897150567797607990668680617478839375244125204407915231707863924433003827522762600304602231879575690071276001943027717142574874310
e = 71168213575873521653675873063978279904219729085281747934895597289087465900409
2^e mod p = 5577237197732486258482836531883121773340484358274075959437826869460053567160494273007796036537843009402015222742479068086250911502915859182971335738627582
3^e mod p = 5477017040161244158577852736219831267210134248861710992846998465159179821104687940869794920119433202097399364591480559620307146700670881155131523776703435
4^e mod p = 6505064645866052836313888393494439685843034203959886864300275172098525905410536156701292116288705702103030327338272929579012443207198968116186690819865326
5^e mod p = 2344383838643966949673516857905942973753461921989384038698711675326309059140113156987001335870050432781042437104859475883623812891073655904571985960081581
6^e mod p = 465209748697929095384920042889324890908233842285619231711433916649279015875383259034636229713586307320352579739288244101449805351086279863538037392002658
"""
]

def parse_run(s: str):
    ct = int(re.search(r'ct\s*=\s*(\d+)', s).group(1))
    e  = int(re.search(r'e\s*=\s*(\d+)', s).group(1))
    rs = {}
    for base in [2, 3, 4, 5, 6]:
        rs[base] = int(re.search(rf'{base}\^e mod p\s*=\s*(\d+)', s).group(1))
    return ct, e, rs

def recover_p(rs, target_bits=512):
    r2, r3, r4, r6 = rs[2], rs[3], rs[4], rs[6]
    g = gcd(abs(r2*r2 - r4), abs(r2*r3 - r6))
    while g % 2 == 0:
        g //= 2

    if isPrime(g) and abs(g.bit_length() - target_bits) <= 2:
        return g

    # gcd đôi khi ra bội nhỏ của p (vd 3*p), chia thử prime nhỏ
    small_primes = [3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97,101,103,107,109,113]
    for f in small_primes:
        if g % f == 0:
            cand = g
            while cand % f == 0:
                cand //= f
            if isPrime(cand) and abs(cand.bit_length() - target_bits) <= 2:
                return cand

    raise ValueError("recover_p failed; need more relations")

def crt_pair(a1, m1, a2, m2):
    t = (a2 - a1) % m2
    k = (t * inverse(m1 % m2, m2)) % m2
    x = a1 + k * m1
    return x % (m1*m2), m1*m2

mods, rems = [], []
for idx, block in enumerate(RUNS, 1):
    ct, e, rs = parse_run(block)
    p  = recover_p(rs)
    dp = inverse(e, p-1)
    mp = pow(ct % p, dp, p)   # pt mod p
    mods.append(p)
    rems.append(mp)

x, M = rems[0], mods[0]
for i in range(1, len(mods)):
    x, M = crt_pair(x, M, rems[i], mods[i])

print(long_to_bytes(x))
```
![alt text](image-4.png)
W1{i-hDPe-Y0u_DlD_noT_NEed_50-m@nY-5AMP1es33f0}