# Sử dụng chân GPIO, chức năng Input / Output  
*Tài liệu được biên soạn bởi **TIEU CHI** — 2025*  
___

VD: PD12: Output - LED  
+ PD12: Output  
Set bit: 24, 25  
Thanh ghi: GPIOD_MODER  
Value: 0b01  
```C
#define GPIOD_BASE_ADDR  0x40020C00
void LedInit()
{
	uint32_t* GPIOD_MODER = GPIOD_BASE_ADDR + 0x00;
	*GPIOD_MODER &= ~(0b1111 << 24);
	*GPIOD_MODER |= (0b01 << 24);
}
```

PA0: Input - Button  
```C
#define GPIOA_BASE_ADDR  0x40020000

void ButtonInit()
{
	uint32_t* GPIOA_MODER = GPIOA_BASE_ADDR + 0x00
	*GPIOA_MODER &= ~(0b11 << 0);
}
```
## LED control




























@2025_TIEUCHI