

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


| » Нет разделов более высокого уровня « ksGetDimensionVariableName - пример использования | Scroll |
| --- | --- |
  
reference iter = ::CreateIterator(LDIMENSION_OBJ, 0); // создаем итератор по линейным размерам

if (iter) {

reference obj = ::MoveIterator(iter, 'F'); // первый объект

char buf[128]; // буфер для имени переменной

while (::ExistObj(obj)) { // размер существует

if (::ksGetDimensionVariableName(obj, buf, 128)) // получим имя параметрической переменной размера

::Message(buf); // выведем имя переменнной

else // у размера нет переменной

::Message("Размер не имеет переменной"); // сообщение

obj = ::MoveIterator(iter, 'N'); // следующий объект

}

::DeleteIterator(iter); // удалим итератор

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |