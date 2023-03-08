 #Binary Coded Decimal
## What is BCD?
The BCD system offers relative ease of conversion between machine-readable and human-readable numerals. 
## Why BCD? 
With BCD, coders represent every decimal digit with four to eight digits, often called bits, using only zero and one. For example, you could represent a decimal value of five in BCD as 0101. The goal of BCD is to make it simpler to convert human numbers into values that a machine can understand.
## Advantage
An advantage of the Binary Coded Decimal system is each decimal digit is denoted by a group of 4 binary digits and that it allows easy conversion between decimal a base-10 system and binary a base-2 system.

![image](https://user-images.githubusercontent.com/126642704/223405221-27be0e58-d953-4c29-af7d-66622cc9faec.png)

A disadvantage is BCD code does not used all the states between binary 1010 for the decimal 10 and binary 1111 for the decimal 15. 
## Binary coded decimal disadvantage
![image](https://use r-images.githubusercontent.com/126642704/223406903-f4200322-27fa-405c-8c5e-0c17f39b7a30.png)

## BCD to Excess-3 conversion
The process of converting BCD to Excess-3 is quite simple from other conversions. The Excess-3 code can be calculated by adding 3, i.e., 0011 to each four-digit BCD code.
![image](https://user-images.githubusercontent.com/126642704/223626282-7d20c9f6-5cc3-4931-8cb4-caecd0b6ffe8.png)

Now, we will use the K-map method 

![image](https://user-images.githubusercontent.com/126642704/223627148-d42adcf2-0b99-4e56-b108-bd6561bbc3c2.png)

w=A+BC+BD

x=B' C+B' D+BC' D'

y=CD+C'D'

z=D

![image](https://user-images.githubusercontent.com/126642704/223627585-9e37448c-74ab-46d6-b4d8-2880b2f95fa6.png)

### Example: (100001011001)BCD

To find the Excess-3 code of the given Excess-3 code, first, we will make the group of 4 bits from right to left. Then, we will add 0011 in each group of 4 bits in order to get the excess-3 code.

![image](https://user-images.githubusercontent.com/126642704/223628328-562c29b5-3cfa-4baf-b848-14a34a6e0853.png)

## Excess-3 to BCD conversion
The process of converting Excess-3 to BCD is opposite to the process of converting BCD to Excess-3. The BCD code can be calculated by subtracting 3, i.e., 0011 from each four-digit Excess-3 code.

![image](https://user-images.githubusercontent.com/126642704/223629248-961df2c8-dd44-45d8-a611-22adfc3f1074.png)

on simplifying
w=AB+ACD

B=x'y'+x'z'+xyz

C=y'z+yz'

D=z'

![image](https://user-images.githubusercontent.com/126642704/223631620-80980324-e304-4662-bacf-e57dd92cebcf.png)

## Example: (101110001100)Excess-3
To find the BCD code of the given BCD number, first, we make the group of 4 bits from right to left. Then, we subtract 0011 in each group of 4 bits in order to get the BCD code.

![image](https://user-images.githubusercontent.com/126642704/223632616-1cbe55c9-f1f6-4325-b9c8-8280cdad08c9.png)






















