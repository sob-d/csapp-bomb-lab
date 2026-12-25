# CS:APP Bomb Lab

รายวิชา 204437 ความปลอดภัยระบบคอมพิวเตอร์

## สภาพแวดล้อมที่ใช้

- GitHub Codespaces (2-core), Ubuntu 24.04.5 LTS, `x86_64`
- GCC 13.3.0, GDB 15.1
- ไฟล์ `bomb`: `ELF 64-bit LSB executable, x86-64, not stripped`

```bash
cd bomb
chmod +x bomb
file bomb
```

## วิธีรัน

คำตอบของแต่ละด่านเก็บไว้ในไฟล์ `bomb/answers.txt` บรรทัดละด่าน

```bash
cd bomb
./bomb answers.txt
```

ขั้นตอนพื้นฐานที่ใช้ใน GDB ทุกด่าน

```
gdb ./bomb
break explode_bomb      # หยุดก่อนระเบิดทุกครั้ง ถ้าตอบผิดจะได้ไม่ระเบิดจริง
break phase_N           # หยุดที่ต้นด่านที่กำลังวิเคราะห์
run answers.txt         # ด่านที่ผ่านแล้วจะอ่านคำตอบจากไฟล์
disassemble phase_N     # ดูคำสั่ง Assembly ของด่าน
```

## สรุปคำตอบ

| ด่าน | คำตอบ | ผล |
|---|---|---|
| Phase 1 | `Border relations with Canada have never been better.` | ผ่าน |
| Phase 2 | `1 2 4 8 16 32` | ผ่าน |
| Phase 3 | `0 207` | ผ่าน |
| Phase 4 | `7 0` | ผ่าน |
| Phase 5 | `ionefg` | ผ่าน |
| Phase 6 | `4 3 2 1 6 5` | ผ่าน |

---

## Phase 1

### คำสั่ง GDB ที่ใช้

```
(gdb) break explode_bomb
(gdb) break phase_1
(gdb) run
hello
Breakpoint 2, 0x0000000000400ee0 in phase_1 ()
(gdb) disassemble phase_1
```

ผลลัพธ์

```
=> 0x400ee0 <+0>:   sub    $0x8,%rsp
   0x400ee4 <+4>:   mov    $0x402400,%esi
   0x400ee9 <+9>:   call   0x401338 <strings_not_equal>
   0x400eee <+14>:  test   %eax,%eax
   0x400ef0 <+16>:  je     0x400ef7 <phase_1+23>
   0x400ef2 <+18>:  call   0x40143a <explode_bomb>
   0x400ef7 <+23>:  add    $0x8,%rsp
   0x400efb <+27>:  ret
```

### การวิเคราะห์

- ใส่ `hello` เป็นคำตอบทดลอง เพื่อให้โปรแกรมเข้าไปหยุดที่ `phase_1` ก่อนจะตรวจคำตอบ
- `+4: mov $0x402400,%esi` ใส่แอดเดรส `0x402400` ลงใน `%esi` ซึ่งเป็นอาร์กิวเมนต์ตัวที่ 2 ตาม calling convention ของ x86-64 ส่วนอาร์กิวเมนต์ตัวที่ 1 (`%rdi`) คือข้อความที่ผู้ใช้พิมพ์เข้ามา
- `+9: call strings_not_equal` เปรียบเทียบข้อความทั้งสอง ถ้าเท่ากันจะคืนค่า 0 ใน `%eax`
- `+14: test %eax,%eax` และ `+16: je` ถ้า `%eax == 0` จะกระโดดข้าม `explode_bomb` ไปที่ +23 ซึ่งเป็นการจบฟังก์ชันตามปกติ
- **เงื่อนไขที่ต้องเป็นจริง:** ข้อความที่ป้อนต้องตรงกับข้อความที่แอดเดรส `0x402400` ทุกตัวอักษร

ตรวจสอบข้อความในหน่วยความจำ

```
(gdb) x/s $rdi
0x...:  "hello"
(gdb) x/s 0x402400
0x402400:  "Border relations with Canada have never been better."
```

`x/s $rdi` ยืนยันว่า `%rdi` คือข้อความที่ผู้ใช้ป้อน และ `x/s 0x402400` แสดงข้อความที่โปรแกรมนำมาเปรียบเทียบ

หมายเหตุ: ครั้งแรกพิมพ์คำตอบโดยใส่เครื่องหมาย `" "` ไปด้วย ทำให้ไม่ผ่าน เพราะ `"` ที่ GDB แสดงเป็นเพียงตัวบอกขอบเขตของข้อความ ไม่ได้เป็นส่วนหนึ่งของข้อความ

### คำตอบและผลการทดสอบ

```
Border relations with Canada have never been better.
```

```
Phase 1 defused. How about the next one?
```

---

## Phase 2

### คำสั่ง GDB ที่ใช้

```
(gdb) break explode_bomb
(gdb) break phase_2
(gdb) run
Border relations with Canada have never been better.
1 2 3 4 5 6
Breakpoint 3, 0x0000000000400efc in phase_2 ()
(gdb) disassemble phase_2
```

ผลลัพธ์

```
=> 0x400efc <+0>:   push   %rbp
   0x400efd <+1>:   push   %rbx
   0x400efe <+2>:   sub    $0x28,%rsp
   0x400f02 <+6>:   mov    %rsp,%rsi
   0x400f05 <+9>:   call   0x40145c <read_six_numbers>
   0x400f0a <+14>:  cmpl   $0x1,(%rsp)
   0x400f0e <+18>:  je     0x400f30 <phase_2+52>
   0x400f10 <+20>:  call   0x40143a <explode_bomb>
   0x400f15 <+25>:  jmp    0x400f30 <phase_2+52>
   0x400f17 <+27>:  mov    -0x4(%rbx),%eax
   0x400f1a <+30>:  add    %eax,%eax
   0x400f1c <+32>:  cmp    %eax,(%rbx)
   0x400f1e <+34>:  je     0x400f25 <phase_2+41>
   0x400f20 <+36>:  call   0x40143a <explode_bomb>
   0x400f25 <+41>:  add    $0x4,%rbx
   0x400f29 <+45>:  cmp    %rbp,%rbx
   0x400f2c <+48>:  jne    0x400f17 <phase_2+27>
   0x400f2e <+50>:  jmp    0x400f3c <phase_2+64>
   0x400f30 <+52>:  lea    0x4(%rsp),%rbx
   0x400f35 <+57>:  lea    0x18(%rsp),%rbp
   0x400f3a <+62>:  jmp    0x400f17 <phase_2+27>
   0x400f3c <+64>:  add    $0x28,%rsp
   0x400f40 <+68>:  pop    %rbx
   0x400f41 <+69>:  pop    %rbp
   0x400f42 <+70>:  ret
```

### การวิเคราะห์

แบ่งโค้ดเป็น 3 ส่วน

**1. อ่านข้อมูล (+0 ถึง +9)**
`sub $0x28,%rsp` จองพื้นที่บน stack แล้ว `mov %rsp,%rsi` ส่งแอดเดรสนั้นให้ `read_six_numbers` ดังนั้นคำตอบต้องเป็นตัวเลข 6 ตัว เก็บเป็น `int` ขนาด 4 ไบต์เรียงกันใน stack: ตัวที่ 1 อยู่ที่ `(%rsp)`, ตัวที่ 2 อยู่ที่ `4(%rsp)`, ..., ตัวที่ 6 อยู่ที่ `0x14(%rsp)`

**2. ตรวจตัวแรก (+14 ถึง +20)**
`cmpl $0x1,(%rsp)` เทียบตัวที่ 1 กับ 1 ถ้าไม่เท่ากันจะเรียก `explode_bomb`
→ **เงื่อนไขที่ 1: ตัวแรกต้องเป็น 1**

**3. ลูปตรวจตัวที่ 2–6 (+27 ถึง +62)**
- `+52: lea 0x4(%rsp),%rbx` ให้ `%rbx` ชี้ไปที่ตัวที่ 2
- `+57: lea 0x18(%rsp),%rbp` ให้ `%rbp` ชี้ไปที่ตำแหน่งถัดจากตัวที่ 6 (0x18 = 24 = 6 × 4) ใช้เป็นจุดหยุดลูป
- `+27: mov -0x4(%rbx),%eax` อ่านตัวก่อนหน้า
- `+30: add %eax,%eax` คูณสองด้วยการบวกตัวเอง
- `+32: cmp %eax,(%rbx)` เทียบกับตัวปัจจุบัน ถ้าไม่เท่ากันจะระเบิด
- `+41: add $0x4,%rbx` เลื่อนไปตัวถัดไป และวนจนกว่า `%rbx == %rbp`

→ **เงื่อนไขที่ 2: ตัวที่ i ต้องเท่ากับ 2 × ตัวที่ (i−1)**

เขียนเป็นโค้ด C ได้ประมาณนี้

```c
int a[6];
read_six_numbers(input, a);
if (a[0] != 1) explode_bomb();
for (int i = 1; i < 6; i++)
    if (a[i] != a[i-1] + a[i-1]) explode_bomb();
```

ลำดับที่ได้คือ 1 → 2 → 4 → 8 → 16 → 32 (ยกกำลังสองตั้งแต่ 2⁰ ถึง 2⁵)

ตรวจค่าที่อ่านเข้ามาใน stack หลังจาก `read_six_numbers` ทำงานเสร็จ

```
(gdb) nexti 5
(gdb) x/6dw $rsp
```

`x/6dw` แสดง 6 ค่า (`6`) เป็นเลขฐานสิบ (`d`) ขนาด 4 ไบต์ต่อค่า (`w`) ใช้ยืนยันว่าตัวเลขเรียงอยู่ใน stack ตามที่วิเคราะห์ไว้

### คำตอบและผลการทดสอบ

```
1 2 4 8 16 32
```

```
That's number 2.  Keep going!
```

---

## Phase 3

### คำสั่ง GDB ที่ใช้

```
(gdb) break explode_bomb
(gdb) break phase_3
(gdb) run answers.txt
(gdb) disassemble phase_3
```

ผลลัพธ์

```
=> 0x400f43 <+0>:   sub    $0x18,%rsp
   0x400f47 <+4>:   lea    0xc(%rsp),%rcx
   0x400f4c <+9>:   lea    0x8(%rsp),%rdx
   0x400f51 <+14>:  mov    $0x4025cf,%esi
   0x400f56 <+19>:  mov    $0x0,%eax
   0x400f5b <+24>:  call   0x400bf0 <__isoc99_sscanf@plt>
   0x400f60 <+29>:  cmp    $0x1,%eax
   0x400f63 <+32>:  jg     0x400f6a <phase_3+39>
   0x400f65 <+34>:  call   0x40143a <explode_bomb>
   0x400f6a <+39>:  cmpl   $0x7,0x8(%rsp)
   0x400f6f <+44>:  ja     0x400fad <phase_3+106>
   0x400f71 <+46>:  mov    0x8(%rsp),%eax
   0x400f75 <+50>:  jmp    *0x402470(,%rax,8)
   0x400f7c <+57>:  mov    $0xcf,%eax
   0x400f81 <+62>:  jmp    0x400fbe <phase_3+123>
   0x400f83 <+64>:  mov    $0x2c3,%eax
   0x400f88 <+69>:  jmp    0x400fbe <phase_3+123>
   0x400f8a <+71>:  mov    $0x100,%eax
   0x400f8f <+76>:  jmp    0x400fbe <phase_3+123>
   0x400f91 <+78>:  mov    $0x185,%eax
   0x400f96 <+83>:  jmp    0x400fbe <phase_3+123>
   0x400f98 <+85>:  mov    $0xce,%eax
   0x400f9d <+90>:  jmp    0x400fbe <phase_3+123>
   0x400f9f <+92>:  mov    $0x2aa,%eax
   0x400fa4 <+97>:  jmp    0x400fbe <phase_3+123>
   0x400fa6 <+99>:  mov    $0x147,%eax
   0x400fab <+104>: jmp    0x400fbe <phase_3+123>
   0x400fad <+106>: call   0x40143a <explode_bomb>
   0x400fb2 <+111>: mov    $0x0,%eax
   0x400fb7 <+116>: jmp    0x400fbe <phase_3+123>
   0x400fb9 <+118>: mov    $0x137,%eax
   0x400fbe <+123>: cmp    0xc(%rsp),%eax
   0x400fc2 <+127>: je     0x400fc9 <phase_3+134>
   0x400fc4 <+129>: call   0x40143a <explode_bomb>
   0x400fc9 <+134>: add    $0x18,%rsp
   0x400fcd <+138>: ret
```

ตรวจ format string และตาราง jump table

```
(gdb) x/s 0x4025cf
0x4025cf:  "%d %d"
(gdb) x/8gx 0x402470
0x402470:  0x0000000000400f7c  0x0000000000400fb9
0x402480:  0x0000000000400f83  0x0000000000400f8a
0x402490:  0x0000000000400f91  0x0000000000400f98
0x4024a0:  0x0000000000400f9f  0x0000000000400fa6
```

### การวิเคราะห์

**1. รูปแบบข้อมูลนำเข้า (+0 ถึง +34)**
`sscanf` รับอาร์กิวเมนต์ `%rdi` = ข้อความที่ป้อน, `%esi` = format string ที่ `0x4025cf`, `%rdx` = `0x8(%rsp)`, `%rcx` = `0xc(%rsp)` ใช้ `x/s 0x4025cf` ได้ `"%d %d"` แปลว่าต้องป้อนจำนวนเต็ม 2 ตัว ตัวแรก (เรียกว่า `x`) เก็บที่ `0x8(%rsp)` ตัวที่สอง (`y`) เก็บที่ `0xc(%rsp)`
`cmp $0x1,%eax; jg` ถ้า `sscanf` อ่านได้ไม่เกิน 1 ตัวจะระเบิด → **ต้องป้อนตัวเลข 2 ตัว**

**2. ตรวจช่วงของ x (+39 ถึง +44)**
`cmpl $0x7,0x8(%rsp); ja` เป็นการเปรียบเทียบแบบ unsigned ถ้า `x > 7` (รวมถึงค่าติดลบซึ่งเมื่อมองเป็น unsigned จะมีค่ามาก) จะกระโดดไป `explode_bomb`
→ **เงื่อนไขที่ 1: 0 ≤ x ≤ 7**

**3. switch ผ่าน jump table (+46 ถึง +118)**
`jmp *0x402470(,%rax,8)` กระโดดไปยังแอดเดรสที่เก็บในตาราง `0x402470 + 8*x` นี่คือรูปแบบที่คอมไพเลอร์สร้างจากคำสั่ง `switch` ใช้ `x/8gx 0x402470` อ่านตาราง 8 ช่อง แล้วจับคู่กับ disassembly ได้ดังนี้

| x | แอดเดรสปลายทาง | ค่าที่ใส่ใน `%eax` | ฐานสิบ |
|---|---|---|---|
| 0 | `0x400f7c` | `0xcf` | 207 |
| 1 | `0x400fb9` | `0x137` | 311 |
| 2 | `0x400f83` | `0x2c3` | 707 |
| 3 | `0x400f8a` | `0x100` | 256 |
| 4 | `0x400f91` | `0x185` | 389 |
| 5 | `0x400f98` | `0xce` | 206 |
| 6 | `0x400f9f` | `0x2aa` | 682 |
| 7 | `0x400fa6` | `0x147` | 327 |

**4. ตรวจ y (+123 ถึง +129)**
`cmp 0xc(%rsp),%eax; je` ถ้า `y` เท่ากับค่าที่ได้จาก switch จึงผ่าน
→ **เงื่อนไขที่ 2: y ต้องเท่ากับค่าในตารางของ x**

เขียนเป็นโค้ด C ได้ประมาณนี้

```c
int x, y;
if (sscanf(input, "%d %d", &x, &y) <= 1) explode_bomb();
int v;
switch (x) {
    case 0: v = 207; break;  case 1: v = 311; break;
    case 2: v = 707; break;  case 3: v = 256; break;
    case 4: v = 389; break;  case 5: v = 206; break;
    case 6: v = 682; break;  case 7: v = 327; break;
    default: explode_bomb();
}
if (v != y) explode_bomb();
```

ด่านนี้มีคำตอบได้ 8 คู่ เลือก `x = 0` ซึ่งกระโดดไป `0x400f7c` และได้ `0xcf = 207`

### คำตอบและผลการทดสอบ

```
0 207
```

```
Halfway there!
```

---

## Phase 4

### คำสั่ง GDB ที่ใช้

```
(gdb) break explode_bomb
(gdb) break phase_4
(gdb) run answers.txt
(gdb) disassemble phase_4
(gdb) disassemble func4
(gdb) x/s 0x4025cf
```

ผลลัพธ์ `phase_4`

```
=> 0x40100c <+0>:   sub    $0x18,%rsp
   0x401010 <+4>:   lea    0xc(%rsp),%rcx
   0x401015 <+9>:   lea    0x8(%rsp),%rdx
   0x40101a <+14>:  mov    $0x4025cf,%esi
   0x40101f <+19>:  mov    $0x0,%eax
   0x401024 <+24>:  call   0x400bf0 <__isoc99_sscanf@plt>
   0x401029 <+29>:  cmp    $0x2,%eax
   0x40102c <+32>:  jne    0x401035 <phase_4+41>
   0x40102e <+34>:  cmpl   $0xe,0x8(%rsp)
   0x401033 <+39>:  jbe    0x40103a <phase_4+46>
   0x401035 <+41>:  call   0x40143a <explode_bomb>
   0x40103a <+46>:  mov    $0xe,%edx
   0x40103f <+51>:  mov    $0x0,%esi
   0x401044 <+56>:  mov    0x8(%rsp),%edi
   0x401048 <+60>:  call   0x400fce <func4>
   0x40104d <+65>:  test   %eax,%eax
   0x40104f <+67>:  jne    0x401058 <phase_4+76>
   0x401051 <+69>:  cmpl   $0x0,0xc(%rsp)
   0x401056 <+74>:  je     0x40105d <phase_4+81>
   0x401058 <+76>:  call   0x40143a <explode_bomb>
   0x40105d <+81>:  add    $0x18,%rsp
   0x401061 <+85>:  ret
```

ผลลัพธ์ `func4`

```
   0x400fce <+0>:   sub    $0x8,%rsp
   0x400fd2 <+4>:   mov    %edx,%eax
   0x400fd4 <+6>:   sub    %esi,%eax
   0x400fd6 <+8>:   mov    %eax,%ecx
   0x400fd8 <+10>:  shr    $0x1f,%ecx
   0x400fdb <+13>:  add    %ecx,%eax
   0x400fdd <+15>:  sar    $1,%eax
   0x400fdf <+17>:  lea    (%rax,%rsi,1),%ecx
   0x400fe2 <+20>:  cmp    %edi,%ecx
   0x400fe4 <+22>:  jle    0x400ff2 <func4+36>
   0x400fe6 <+24>:  lea    -0x1(%rcx),%edx
   0x400fe9 <+27>:  call   0x400fce <func4>
   0x400fee <+32>:  add    %eax,%eax
   0x400ff0 <+34>:  jmp    0x401007 <func4+57>
   0x400ff2 <+36>:  mov    $0x0,%eax
   0x400ff7 <+41>:  cmp    %edi,%ecx
   0x400ff9 <+43>:  jge    0x401007 <func4+57>
   0x400ffb <+45>:  lea    0x1(%rcx),%esi
   0x400ffe <+48>:  call   0x400fce <func4>
   0x401003 <+53>:  lea    0x1(%rax,%rax,1),%eax
   0x401007 <+57>:  add    $0x8,%rsp
   0x40100b <+61>:  ret
```

### การวิเคราะห์

**1. รูปแบบข้อมูลนำเข้า**
ใช้ format string เดียวกับ Phase 3 (`0x4025cf` = `"%d %d"`) ได้ `x` ที่ `0x8(%rsp)` และ `y` ที่ `0xc(%rsp)` และ `cmp $0x2,%eax; jne` บังคับว่าต้องอ่านได้ครบ 2 ตัวพอดี

**2. ตรวจช่วงของ x (+34 ถึง +39)**
`cmpl $0xe,0x8(%rsp); jbe` (unsigned) → **เงื่อนไขที่ 1: 0 ≤ x ≤ 14**

**3. เรียก func4 (+46 ถึง +67)**
เรียก `func4(x, 0, 14)` ตาม calling convention (`%edi` = x, `%esi` = 0, `%edx` = 14) แล้ว `test %eax,%eax; jne` ถ้าผลลัพธ์ไม่ใช่ 0 จะระเบิด
→ **เงื่อนไขที่ 2: func4(x, 0, 14) == 0**

**4. ตรวจ y (+69 ถึง +74)**
`cmpl $0x0,0xc(%rsp); je` → **เงื่อนไขที่ 3: y == 0**

**5. แปล func4 กลับเป็น C**
- `+4` ถึง `+15`: `eax = (hi - lo)` แล้วบวก sign bit (`shr $0x1f`) ก่อน `sar $1` เป็นเทคนิคหารด้วย 2 แบบปัดเข้าหา 0 สำหรับเลขติดลบ ได้ `(hi - lo) / 2`
- `+17`: `mid = lo + (hi - lo) / 2`
- ถ้า `mid > x` เรียกซ้ำฝั่งซ้าย `func4(x, lo, mid-1)` แล้วคูณ 2
- ถ้า `mid < x` เรียกซ้ำฝั่งขวา `func4(x, mid+1, hi)` แล้วได้ `2*ผลลัพธ์ + 1`
- ถ้า `mid == x` คืนค่า 0

```c
int func4(int x, int lo, int hi) {
    int mid = lo + (hi - lo) / 2;
    if (mid > x)  return 2 * func4(x, lo, mid - 1);
    if (mid < x)  return 2 * func4(x, mid + 1, hi) + 1;
    return 0;
}
```

func4 คือ binary search ในช่วง 0–14 ที่คืนค่าเป็น "เส้นทาง" (เลี้ยวขวาเพิ่ม 1 บิต) จะได้ 0 ก็ต่อเมื่อเส้นทางไม่เคยเลี้ยวขวาเลย การเรียกครั้งแรก `mid = 0 + 14/2 = 7` ถ้า `x = 7` จะตรงกับ `mid` ทันทีและคืนค่า 0 ไล่ค่าอื่นได้ว่า x ที่ให้ผลเป็น 0 คือ 7, 3, 1, 0 (เลี้ยวซ้ายอย่างเดียว) เลือก `x = 7`

### คำตอบและผลการทดสอบ

```
7 0
```

```
So you got that one.  Try this one.
```

---

## Phase 5

### คำสั่ง GDB ที่ใช้

```
(gdb) break explode_bomb
(gdb) break phase_5
(gdb) run answers.txt
(gdb) disassemble phase_5
(gdb) x/s 0x4024b0
(gdb) x/s 0x40245e
```

ผลลัพธ์

```
=> 0x401062 <+0>:   push   %rbx
   0x401063 <+1>:   sub    $0x20,%rsp
   0x401067 <+5>:   mov    %rdi,%rbx
   0x40106a <+8>:   mov    %fs:0x28,%rax
   0x401073 <+17>:  mov    %rax,0x18(%rsp)
   0x401078 <+22>:  xor    %eax,%eax
   0x40107a <+24>:  call   0x40131b <string_length>
   0x40107f <+29>:  cmp    $0x6,%eax
   0x401082 <+32>:  je     0x4010d2 <phase_5+112>
   0x401084 <+34>:  call   0x40143a <explode_bomb>
   0x401089 <+39>:  jmp    0x4010d2 <phase_5+112>
   0x40108b <+41>:  movzbl (%rbx,%rax,1),%ecx
   0x40108f <+45>:  mov    %cl,(%rsp)
   0x401092 <+48>:  mov    (%rsp),%rdx
   0x401096 <+52>:  and    $0xf,%edx
   0x401099 <+55>:  movzbl 0x4024b0(%rdx),%edx
   0x4010a0 <+62>:  mov    %dl,0x10(%rsp,%rax,1)
   0x4010a4 <+66>:  add    $0x1,%rax
   0x4010a8 <+70>:  cmp    $0x6,%rax
   0x4010ac <+74>:  jne    0x40108b <phase_5+41>
   0x4010ae <+76>:  movb   $0x0,0x16(%rsp)
   0x4010b3 <+81>:  mov    $0x40245e,%esi
   0x4010b8 <+86>:  lea    0x10(%rsp),%rdi
   0x4010bd <+91>:  call   0x401338 <strings_not_equal>
   0x4010c2 <+96>:  test   %eax,%eax
   0x4010c4 <+98>:  je     0x4010d9 <phase_5+119>
   0x4010c6 <+100>: call   0x40143a <explode_bomb>
   0x4010cb <+105>: nopl   0x0(%rax,%rax,1)
   0x4010d0 <+110>: jmp    0x4010d9 <phase_5+119>
   0x4010d2 <+112>: mov    $0x0,%eax
   0x4010d7 <+117>: jmp    0x40108b <phase_5+41>
   0x4010d9 <+119>: mov    0x18(%rsp),%rax
   0x4010de <+124>: xor    %fs:0x28,%rax
   0x4010e7 <+133>: je     0x4010ee <phase_5+140>
   0x4010e9 <+135>: call   0x400b30 <__stack_chk_fail@plt>
   0x4010ee <+140>: add    $0x20,%rsp
   0x4010f2 <+144>: pop    %rbx
   0x4010f3 <+145>: ret
```

ตรวจข้อมูลในหน่วยความจำ

```
(gdb) x/s 0x4024b0
0x4024b0 <array.3449>:  "maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you?"
(gdb) x/s 0x40245e
0x40245e:  "flyers"
```

`array.3449` เป็นอาร์เรย์ขนาด 16 ตัวอักษรที่ไม่มี `\0` ปิดท้าย GDB จึงแสดงข้อความถัดไปต่อกันมาด้วย ส่วนที่ใช้จริงคือ 16 ตัวแรก `maduiersnfotvbyl`

### การวิเคราะห์

**1. ตรวจความยาว (+24 ถึง +34)**
`string_length` ต้องคืนค่า 6 → **เงื่อนไขที่ 1: ข้อความยาว 6 ตัวอักษร**
(`%fs:0x28` ที่ +8 และ +124 เป็น stack canary ไม่เกี่ยวกับเงื่อนไขของด่าน)

**2. ลูปแปลงตัวอักษร (+41 ถึง +74)**
`%rax` เป็นตัวนับ i จาก 0 ถึง 5
- `movzbl (%rbx,%rax,1),%ecx` อ่านตัวอักษรที่ i ของข้อความที่ป้อน
- `and $0xf,%edx` เก็บเฉพาะ 4 บิตล่าง (ค่า 0–15)
- `movzbl 0x4024b0(%rdx),%edx` ใช้ค่านั้นเป็น index ในอาร์เรย์ `maduiersnfotvbyl`
- `mov %dl,0x10(%rsp,%rax,1)` เก็บผลไว้ในบัฟเฟอร์ใหม่ที่ `0x10(%rsp)`

**3. เปรียบเทียบ (+76 ถึง +100)**
ปิดบัฟเฟอร์ด้วย `\0` แล้วเทียบกับ `0x40245e` = `"flyers"`
→ **เงื่อนไขที่ 2: `array[input[i] & 0xf]` ต้องสะกดได้ `flyers`**

```c
char out[7];
for (int i = 0; i < 6; i++)
    out[i] = array[input[i] & 0xf];
out[6] = '\0';
if (strings_not_equal(out, "flyers")) explode_bomb();
```

**4. หา index ที่ต้องการ**

```
index:  0 1 2 3 4 5 6 7 8 9 a b c d e f
array:  m a d u i e r s n f o t v b y l
```

| ตัวที่ต้องการ | index | ตัวอักษร ASCII ที่ 4 บิตล่างตรงกัน |
|---|---|---|
| `f` | 9 (`0x9`) | `i` = `0x69` |
| `l` | 15 (`0xf`) | `o` = `0x6f` |
| `y` | 14 (`0xe`) | `n` = `0x6e` |
| `e` | 5 (`0x5`) | `e` = `0x65` |
| `r` | 6 (`0x6`) | `f` = `0x66` |
| `s` | 7 (`0x7`) | `g` = `0x67` |

เลือกใช้ตัวพิมพ์เล็กในช่วง `0x60`–`0x6f` เพราะ 4 บิตล่างตรงกับ index พอดี (คำตอบอื่นที่ใช้ได้ก็มี เช่น `)/.%&'` หรือ `IONEFG` เพราะ 4 บิตล่างเหมือนกัน)

### คำตอบและผลการทดสอบ

```
ionefg
```

```
Good work!  On to the next...
```

---

## Phase 6

### คำสั่ง GDB ที่ใช้

```
(gdb) break explode_bomb
(gdb) break phase_6
(gdb) run answers.txt
(gdb) disassemble phase_6
(gdb) x/24wd 0x6032d0
(gdb) x/12gx 0x6032d0
```

ผลลัพธ์ `disassemble phase_6` (แบ่งเป็นส่วนตามหน้าที่)

```
# ส่วนที่ 1: อ่านตัวเลข และตรวจว่าอยู่ในช่วง 1..6 และไม่ซ้ำกัน
=> 0x4010f4 <+0>:   push   %r14
   ...
   0x4010fc <+8>:   sub    $0x50,%rsp
   0x401100 <+12>:  mov    %rsp,%r13
   0x401103 <+15>:  mov    %rsp,%rsi
   0x401106 <+18>:  call   0x40145c <read_six_numbers>
   0x40110b <+23>:  mov    %rsp,%r14
   0x40110e <+26>:  mov    $0x0,%r12d
   0x401114 <+32>:  mov    %r13,%rbp
   0x401117 <+35>:  mov    0x0(%r13),%eax
   0x40111b <+39>:  sub    $0x1,%eax
   0x40111e <+42>:  cmp    $0x5,%eax
   0x401121 <+45>:  jbe    0x401128 <phase_6+52>
   0x401123 <+47>:  call   0x40143a <explode_bomb>
   0x401128 <+52>:  add    $0x1,%r12d
   0x40112c <+56>:  cmp    $0x6,%r12d
   0x401130 <+60>:  je     0x401153 <phase_6+95>
   0x401132 <+62>:  mov    %r12d,%ebx
   0x401135 <+65>:  movslq %ebx,%rax
   0x401138 <+68>:  mov    (%rsp,%rax,4),%eax
   0x40113b <+71>:  cmp    %eax,0x0(%rbp)
   0x40113e <+74>:  jne    0x401145 <phase_6+81>
   0x401140 <+76>:  call   0x40143a <explode_bomb>
   0x401145 <+81>:  add    $0x1,%ebx
   0x401148 <+84>:  cmp    $0x5,%ebx
   0x40114b <+87>:  jle    0x401135 <phase_6+65>
   0x40114d <+89>:  add    $0x4,%r13
   0x401151 <+93>:  jmp    0x401114 <phase_6+32>

# ส่วนที่ 2: แทนแต่ละตัวด้วย 7 - a[i]
   0x401153 <+95>:  lea    0x18(%rsp),%rsi
   0x401158 <+100>: mov    %r14,%rax
   0x40115b <+103>: mov    $0x7,%ecx
   0x401160 <+108>: mov    %ecx,%edx
   0x401162 <+110>: sub    (%rax),%edx
   0x401164 <+112>: mov    %edx,(%rax)
   0x401166 <+114>: add    $0x4,%rax
   0x40116a <+118>: cmp    %rsi,%rax
   0x40116d <+121>: jne    0x401160 <phase_6+108>

# ส่วนที่ 3: หาโหนดที่ a[i] ใน linked list แล้วเก็บ pointer ลงอาร์เรย์ที่ 0x20(%rsp)
   0x40116f <+123>: mov    $0x0,%esi
   0x401174 <+128>: jmp    0x401197 <phase_6+163>
   0x401176 <+130>: mov    0x8(%rdx),%rdx
   0x40117a <+134>: add    $0x1,%eax
   0x40117d <+137>: cmp    %ecx,%eax
   0x40117f <+139>: jne    0x401176 <phase_6+130>
   0x401181 <+141>: jmp    0x401188 <phase_6+148>
   0x401183 <+143>: mov    $0x6032d0,%edx
   0x401188 <+148>: mov    %rdx,0x20(%rsp,%rsi,2)
   0x40118d <+153>: add    $0x4,%rsi
   0x401191 <+157>: cmp    $0x18,%rsi
   0x401195 <+161>: je     0x4011ab <phase_6+183>
   0x401197 <+163>: mov    (%rsp,%rsi,1),%ecx
   0x40119a <+166>: cmp    $0x1,%ecx
   0x40119d <+169>: jle    0x401183 <phase_6+143>
   0x40119f <+171>: mov    $0x1,%eax
   0x4011a4 <+176>: mov    $0x6032d0,%edx
   0x4011a9 <+181>: jmp    0x401176 <phase_6+130>

# ส่วนที่ 4: ต่อโหนดใหม่ตามลำดับในอาร์เรย์
   0x4011ab <+183>: mov    0x20(%rsp),%rbx
   0x4011b0 <+188>: lea    0x28(%rsp),%rax
   0x4011b5 <+193>: lea    0x50(%rsp),%rsi
   0x4011ba <+198>: mov    %rbx,%rcx
   0x4011bd <+201>: mov    (%rax),%rdx
   0x4011c0 <+204>: mov    %rdx,0x8(%rcx)
   0x4011c4 <+208>: add    $0x8,%rax
   0x4011c8 <+212>: cmp    %rsi,%rax
   0x4011cb <+215>: je     0x4011d2 <phase_6+222>
   0x4011cd <+217>: mov    %rdx,%rcx
   0x4011d0 <+220>: jmp    0x4011bd <phase_6+201>
   0x4011d2 <+222>: movq   $0x0,0x8(%rdx)

# ส่วนที่ 5: ตรวจว่า list ใหม่เรียงจากมากไปน้อย
   0x4011da <+230>: mov    $0x5,%ebp
   0x4011df <+235>: mov    0x8(%rbx),%rax
   0x4011e3 <+239>: mov    (%rax),%eax
   0x4011e5 <+241>: cmp    %eax,(%rbx)
   0x4011e7 <+243>: jge    0x4011ee <phase_6+250>
   0x4011e9 <+245>: call   0x40143a <explode_bomb>
   0x4011ee <+250>: mov    0x8(%rbx),%rbx
   0x4011f2 <+254>: sub    $0x1,%ebp
   0x4011f5 <+257>: jne    0x4011df <phase_6+235>
   0x4011f7 <+259>: add    $0x50,%rsp
   ...
   0x401203 <+271>: ret
```

ตรวจ linked list ที่ `0x6032d0`

```
(gdb) x/24wd 0x6032d0
0x6032d0 <node1>:  332  1  6304480  0
0x6032e0 <node2>:  168  2  6304496  0
0x6032f0 <node3>:  924  3  6304512  0
0x603300 <node4>:  691  4  6304528  0
0x603310 <node5>:  477  5  6304544  0
0x603320 <node6>:  443  6  0        0
(gdb) x/12gx 0x6032d0
0x6032d0 <node1>:  0x000000010000014c  0x00000000006032e0
0x6032e0 <node2>:  0x00000002000000a8  0x00000000006032f0
0x6032f0 <node3>:  0x000000030000039c  0x0000000000603300
0x603300 <node4>:  0x00000004000002b3  0x0000000000603310
0x603310 <node5>:  0x00000005000001dd  0x0000000000603320
0x603320 <node6>:  0x00000006000001bb  0x0000000000000000
```

แต่ละโหนดมีขนาด 16 ไบต์ ชื่อ symbol `node1`–`node6` บอกว่าเป็นโครงสร้างโหนด ใช้ `x/12gx` ยืนยันว่าไบต์ที่ 8–15 เป็น pointer ไปยังโหนดถัดไป (`6304480` = `0x6032e0`) จึงเขียนเป็น struct ได้ดังนี้

```c
struct node {
    int value;          // +0
    int id;             // +4
    struct node *next;  // +8
};
```

### การวิเคราะห์

**ส่วนที่ 1: ตรวจข้อมูลนำเข้า (+0 ถึง +93)**
`read_six_numbers` อ่านตัวเลข 6 ตัวไว้ใน `a[0..5]` ที่ `(%rsp)`
- `sub $0x1,%eax; cmp $0x5,%eax; jbe` เทียบแบบ unsigned ว่า `a[i] - 1 ≤ 5` → **เงื่อนไขที่ 1: 1 ≤ a[i] ≤ 6**
- ลูปซ้อนที่ +65 ถึง +87 เทียบ `a[i]` กับ `a[j]` ทุกตัวที่ `j > i` ถ้าเท่ากันจะระเบิด → **เงื่อนไขที่ 2: ไม่มีตัวเลขซ้ำ**

ดังนั้นคำตอบต้องเป็นการเรียงสับเปลี่ยน (permutation) ของ 1–6

**ส่วนที่ 2: แปลงค่า (+95 ถึง +121)**
วนทุกตัวแล้วเขียนทับด้วย `7 - a[i]` (`mov $0x7,%ecx; sub (%rax),%edx; mov %edx,(%rax)`)

**ส่วนที่ 3: เลือกโหนด (+123 ถึง +181)**
สำหรับแต่ละ `a[i]` เริ่มที่ `node1` (`0x6032d0`) แล้วเดิน `next` (`mov 0x8(%rdx),%rdx`) ไป `a[i] - 1` ครั้ง จะได้ pointer ของโหนดที่ `a[i]` เก็บลงอาร์เรย์ `p[i]` ที่ `0x20(%rsp)` (ใช้ `%rsi` เพิ่มทีละ 4 แต่คูณ 2 ในการอ้างแอดเดรส เพราะ pointer มีขนาด 8 ไบต์)

**ส่วนที่ 4: ต่อ list ใหม่ (+183 ถึง +222)**
ตั้ง `p[i]->next = p[i+1]` และ `p[5]->next = NULL` list ใหม่จึงเรียงตามลำดับ `p[0], p[1], ..., p[5]`

**ส่วนที่ 5: ตรวจลำดับ (+230 ถึง +257)**
`cmp %eax,(%rbx); jge` ต้องได้ `cur->value >= cur->next->value` ครบ 5 คู่
→ **เงื่อนไขที่ 3: ค่า `value` ของโหนดใน list ใหม่ต้องเรียงจากมากไปน้อย**

```c
int a[6];
read_six_numbers(input, a);
for (int i = 0; i < 6; i++) {
    if (a[i] < 1 || a[i] > 6) explode_bomb();
    for (int j = i + 1; j < 6; j++)
        if (a[i] == a[j]) explode_bomb();
}
for (int i = 0; i < 6; i++) a[i] = 7 - a[i];
struct node *p[6];
for (int i = 0; i < 6; i++) {
    struct node *n = &node1;
    for (int k = 1; k < a[i]; k++) n = n->next;
    p[i] = n;
}
for (int i = 0; i < 5; i++) p[i]->next = p[i+1];
p[5]->next = NULL;
for (struct node *n = p[0]; n->next; n = n->next)
    if (n->value < n->next->value) explode_bomb();
```

**หาคำตอบ (ย้อนกลับจากเงื่อนไขที่ 3)**

เรียงโหนดตาม `value` จากมากไปน้อย

| ลำดับ | โหนด | value | 7 − โหนด (ค่าที่ต้องป้อน) |
|---|---|---|---|
| 1 | node3 | 924 | 4 |
| 2 | node4 | 691 | 3 |
| 3 | node5 | 477 | 2 |
| 4 | node6 | 443 | 1 |
| 5 | node1 | 332 | 6 |
| 6 | node2 | 168 | 5 |

หลังส่วนที่ 2 ต้องได้ `a = 3 4 5 6 1 2` และเนื่องจาก `a[i]` ถูกแทนด้วย `7 - a[i]` ค่าที่ต้องป้อนจริงจึงเป็น `7 - 3, 7 - 4, ...` = `4 3 2 1 6 5`

### คำตอบและผลการทดสอบ

```
4 3 2 1 6 5
```

```
Congratulations! You've defused the bomb!
```

---

## ผลการทดสอบรวม

```
$ ./bomb answers.txt
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Congratulations! You've defused the bomb!
```
