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

## 5. Save Gameplay Data
**Selected Implementation**  
Menggunakan json file dengan melakukan serialisasi sebuah class berisi data.  

## 6. Save Game Option Data
**Selected Implementation**  
Menggunakan Player Preference yang datanya berasal dari serialisasi class.  

## 6. Ladder Climb
**Selected Implementation**  
Menggunakan collider di area tangga, apabila player berada pada area collider, maka player dapat melakukan vertical movement.  

## 7. Climb Ledge
**Selected Implementation**  
Memainkan animasi sambil mengubah posisi player sesuai dengan frame animasi tertentu.  

## 8. Jump
**Selected Implementation**  
Menggunakan fungsi AddForce pada rigidbody.  

## 9. Pop Up Object
**Selected Implementation**  
Menggunakan UI Canvas untuk menampilkan pop up object.  

## 10. 2D Light
**Selected Implementation**  
Menggunakan Universal Render Pipeline dengan 2D renderer.  

## 11. Post Processing
**Selected Implementation**  
Menggunakan Bloom.  

## 12. Interactive Object
**Selected Implementation**  
Menggunakan collider untuk mendeteksi apakah player berada di area object.  