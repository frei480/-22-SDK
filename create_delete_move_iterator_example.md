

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


| » Нет разделов более высокого уровня « Пример использования функций навигации по объектам | Scroll |
| --- | --- |
  
//позиционирование в текущем виде текущего документа по всем элементам

void Iterator_Example (void)

{

reference itAllObj;

reference obj;

int count = 0;

char buf[128];

//Создать итератор

itAllObj = CreateIterator(ALL_OBJ , 0);

if (itAllObj)

{

if (ExistObj(obj = MoveIterator(itAllObj, 'F')))

{

// поиск первого объекта и следующего в цикле

do

{

LightObj(obj, 1);

count ;

sprintf(buf,"номер = %d", count);

Message(buf);

LightObj(obj, 0);

}

while (ExistObj (obj = MoveIterator (itAllObj, 'N')));

}

}

//Удалить итератор

DeleteIterator(itAllObj);

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |