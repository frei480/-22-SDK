

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| » Нет разделов более высокого уровня « Пример использования функций работы с динамическими массивами | Scroll |
| --- | --- |
  
struct User_Data // определение структуры пользовательского массива

{

int I;

char *c;

float f;

};

//функция удаляет элемент User_Data пользовательского массива

void WINAPI DelUserFunc (void *val)

{

User_Data *tmp = (User_Data *)val;

Message(tmp->c);

delete [] tmp->c;

delete tmp;

}

//функция добавляет элемент User_Data в пользовательский массив

int CreateUserItem (reference arr, int i, char *c, float f)

{

User_Data* tmp = new User_Data;

tmp->i = I;

tmp->c = new char [strlen(c) +1];

strcpy (tmp->c, c);

tmp->f = f;

return AddArrayItem (arr, -1, tmp, 0);

}

//функция выдает содержимое элемента User_Data

void ShowUserItem (User_Data & tmp)

{

char buf[128];

sprintf (buf, " i=%d f=%f\n c=%s ", tmp.i, tmp.f, tmp.c);

Message (buf);

}

void Array_Example (void)

{

User_Data *tmp;

//создадим пользовательский массив неопределенной длины

reference userArr = CreateArray (USER_ARR, DelUserFunc);

if (!CreateUserItem (userArr, 1, "январь", 31.))

MessageBoxResult();

if (!CreateUserItem (userArr, 2, "февраль", 29.))

MessageBoxResult();

if (!CreateUserItem (userArr, 3, "март", 31.))

MessageBoxResult();

//просмотрим массив

for (int i=0; i< GetArrayCount(userArr); i++)

{

// получим указатель на элемент массива

GetUserArrayItem (userArr, i, &(void*)tmp);

ShowUserItem (*tmp);

}

ClearArray (userArr); //очистить массив

Message ("удаляем массив");

DeleteArray (userArr);

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |