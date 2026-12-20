# if-else yapısı

## 
programlamaya giriş sınavına çalışırken karşılaştım.

##
if-else yapısda eğer koşul doğruysa if'in yanlışsa else yapısının kullanıldığını öğrendim

##
#include <iostream>
using namespace std;

int main(int argc, char** argv)
{
    setlocale(LC_ALL, "Turkish");

    int sayi;

    cout << "Bir tamsayı giriniz: ";
    cin >> sayi;

    // Koşul doğruysa if, yanlışsa else komutu çalıştırılır.
    if (sayi % 2 == 0)
        cout << "Sayı çifttir." << endl;
    else
        cout << "Sayı tektir." << endl;

    cout << "Program sona erdi." << endl;

    return 0;


