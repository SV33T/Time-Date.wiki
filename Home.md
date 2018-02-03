Welcome to the Time-Date wiki!

#include "stdafx.h"
#include <iostream>
#include <conio.h> // Консольная библиотека

using namespace std;

int main(void)
{
	cout << "Hello World!\n\n"; // Выведем: Hello World!

	cout << "Time: " << __TIME__ << "\nDate: " << __DATE__ << endl; // Напишем Time: выведем время, Напишем Date: выведем дату

	cout << "\nPress any key\n"; // Попросим нажать любую клавишу
	_getch(); // При нажатии любой клавиши закроется консоль
    return 0; // Успешное завершение программы
}

