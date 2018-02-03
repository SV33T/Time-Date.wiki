/*/////////////////////////
                        ///
Автор - CSV33T          ///
Версия - 0.01           ///
Дата - 03.02.2018       ///
                        ///
*//////////////////////////

#include "stdafx.h"`
#include <iostream>`
#include <conio.h>`

using namespace std;

int main(void)
{
	cout << "Hello World!\n\n"; // Выведем: Hello World!

	cout << "Time: " << __TIME__ << "\nDate: " << __DATE__ << endl; // Напишем Time: выведем время, Напишем Date: выведем дату

	cout << "\nPress any key\n"; // Попросим нажать любую клавишу
	_getch(); // При нажатии любой клавиши закроется консоль
    return 0; // Успешное завершение программы
}

