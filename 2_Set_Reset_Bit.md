# Các hàm để tác động lên bit/thanh ghi mà không làm ảnh hưởng các bit/thanh ghi khác  
*Tài liệu được biên soạn bởi **TIEU CHI** — 2025*  
## Set/reset bit 

```C
//set bit thứ n trong thanh ghi moder lên 1, mà không làm ảnh hưởng các bit còn lại
int* ptr
ptr= &moder; // trỏ con trỏ tới thanh ghi moder 

*ptr = *ptr | 10'0000'0000; // n số 0
*ptr |= (1 << n) / OR thanh ghi với 1 dịch trái 9 bit


clear bit thứ n về 0 mà không làm thay đổi các bit khác
*ptr &= ~(1 << n);   AND kết hợp với đao bit ~
```
Set nhiêu bit cùng lúc  
VD: set bit 24,25 về 0b01  
```C
*moder &= ~(0b11 << 24);// reset bit 24,25 về 00 trước
*moder |= (0b01 << 24)
```
## Access register  
Truy cập vào thanh ghi để đọc/ghi  
Có địa chỉ: 0x40020000  
Base address: xem memory mapping/ datasheet/  
Offset address: reference manual/ GPIO/ GPIO register/ GPIO pỏt mode register  
Địa chỉ = base + offset  
```C
#include <stdint.h>
unit_t* <ten_thanh_ghi> = 0x40020000

write 1 -> set bit
*<ten_thanh_ghi> |= (1 << n);

write 0 -> clear bit 
*<ten_thanh_ghi> &= ~(1 << n);
```
@2025_TIEUCHI