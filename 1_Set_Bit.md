# Các hàm để tác động lên bit/thah ghi mà không làm ảnh hưởng các bit/thanh ghi khác  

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
