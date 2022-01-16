## 1. Horizontal Input
**Solution 1** Menggunakan Input.GetAxis(“Horizontal”)  
**Solution 2** Menggunakan GetKey(KeyCode)  
**Solution 3** Menggunakan InputManager Package  
**Selected Implementation**  
Implementasi yang dipilih untuk saat ini adalah Solution 1.  

## 2. Horizonal Movement
**Solution 1** [PlayerRigidbody].MovePosition()  
**Solution 2** [PlayerRigidbody].velocity = [New Velocity]  
**Selected Implementation**  
Implementasi yang dipilih adalah Solution 2. Alasannya dikarenakan penggunaan velocity berjalan lebih baik dengan gravity dan vertical Movement.

## 3. Object Interaction 
Penjelasan fitur dan problem yang dihadapi, dan solusinya

## 4. Camera Follows Player
**Solution 1** Camera Always Follows Player Horizontally & Vertically  
**Solution 2** Camera Follows Player Horizontally & Vertically when certain condition is true  
**Selected Implementation**  
Implementasi yang dipilih adalah Solution 2, Dengan kondisi Tembok pembatas untuk Horizontal dan Dead Zone untuk Vertical.  
